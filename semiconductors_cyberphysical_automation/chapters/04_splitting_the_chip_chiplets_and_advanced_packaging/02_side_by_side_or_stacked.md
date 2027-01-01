## Side by side or stacked

[Inference] **This label covers the whole unit:** parts of it are my own reasoning or simplification. Those parts are tagged, and the worked-example numbers are chosen assumptions rather than data about a real product.

### Advance Organizer

**You need these first:**

- **From last unit:** small dies yield better than one big die and can be tested before assembly (known good die), but the separate pieces must then be connected.
- **Wire delay:** a longer wire has more resistance and more capacitance, so its signal arrives later.
- **Power density:** watts divided by the area they come from.
- **Area scaling:** if the spacing in a square grid shrinks 3 times, 9 times as many points fit.

**The new question:** once you have split the chip, where do the pieces go?

Start with a picture. Houses can stand along a street, or floors can be stacked in a tower. The tower gives short trips between floors, but the middle floors are harder to air out. [Inference] The analogy breaks in one important way: a chip's heat leaves mostly through one side, where the cooler (the metal block, often with a fan) is attached, not through windows all round.

Three terms before you predict:

- **Package:** the assembly that holds the die or dies and connects them to the circuit board.
- **Bump:** a tiny dot of solder that joins a die to whatever is under it.
- **Pitch:** the distance from the centre of one connection to the centre of the next.

> [!question] Entry Prediction  
> Two square dies must exchange signals. You can put them side by side, or one on top of the other. Predict which gives (a) more places to connect, (b) shorter wires, and (c) easier cooling.

> [!check]- Answer & Why  
> [Inference] For typical designs: (a) stacked, because whole faces overlap instead of only neighbouring edges; (b) stacked, because the trip is down through a thin layer instead of across; (c) side by side, because each die has its own patch of surface facing the cooler. No arrangement wins all three.

### Chunked Structure & Dual Coding

#### Three arrangements

**1. Package substrate.** This is a small, fine circuit board under the dies. Its wires connect die to die, and also spread the dies' tiny contacts out to larger ones that the main board can accept. In a common version, bumps between die and substrate are spaced 150–200 µm apart. [arxiv](https://arxiv.org/pdf/2211.13989)

**2. Silicon interposer (called "2.5D").** This is a thin slab of silicon placed *between* the dies and the substrate. Because it is patterned with chip-making tools, its wires can be much finer. The small bumps used on it, called microbumps, are spaced about 30–60 µm apart, and neighbouring dies can sit less than 50 µm from each other. [arxiv](https://arxiv.org/pdf/2211.13989)[imec-int](https://www.imec-int.com/en/articles/chiplets-piecing-together-next-generation-chips-part-i)

**3. 3D stacking.** One die sits on another. Signals travel through vertical connections, including metal posts that pass right through a die, called **through-silicon vias**. The faces can be joined by microbumps, or by bonding copper pads directly to copper pads (**hybrid bonding**), which targets pitches of 10 µm and below. [semiengineering](https://semiengineering.com/bumps-vs-hybrid-bonding-for-advanced-packaging)

**These combine.** Stacked memory is a tower of memory dies on a base die, linked by through-silicon vias. That tower is 3D. It is then often set *beside* a processor, with a silicon interposer under both. That placement is 2.5D. [spectrum.ieee.org](https://spectrum.ieee.org/stacking-chips-sideways)[image-ppubs.uspto.gov](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11990461)

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Three cross-sections. Two dies side by side on a substrate with widely spaced bumps. A processor beside a memory tower on a silicon interposer with finer bumps. Two dies stacked vertically, where heat from the lower die must pass through the upper die to reach the cooler.](Attachments/ch04_it02_v1.jpg)
*Schematic, not to scale: substrate only, interposer with stacked memory, and die-on-die stacking. Follow each heat arrow to the cooler.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

> [!question] Checkpoint 1  
> Does a silicon interposer replace the package substrate?

> [!check]- Answer & Why  
> No. The order from bottom to top is substrate, interposer, dies. The interposer supplies very fine die-to-die wiring, and the substrate still spreads connections out to the circuit board.

#### Worked example: two dies, three arrangements

**Assumptions:** two dies, each 10 mm × 10 mm and each using 50 W. Pitches are 150 µm (substrate), 50 µm (interposer) and 10 µm (hybrid-bonded stack).

**Step 1: connections per mm².** One mm is 1000 µm, so a square grid holds $(1000 \div \text{pitch})^2$ points.

- Substrate: $(1000 \div 150)^2 \approx 44$
- Interposer: $(1000 \div 50)^2 = 400$
- Stack: $(1000 \div 10)^2 = 10{,}000$

*Why square it?* A finer pitch packs more points along both length and width.

**Step 2: how much area can link the two dies?** Side by side, assume only a strip 1 mm deep along the facing edge is used: $10 \times 1 = 10$ mm². Stacked, the whole $10 \times 10 = 100$ mm² face is available.

*Why the difference?* Side-by-side links are limited by how many wires fit along the side of the chip. [spectrum.ieee.org](https://spectrum.ieee.org/hbm-on-gpu-imec-iedm)

**Step 3: multiply.**

| Arrangement | Calculation | Connections, at most |
| --- | --- | --- |
| Substrate | 10 × 44 | about 440 |
| Interposer | 10 × 400 | 4,000 |
| Stack | 100 × 10,000 | 1,000,000 |

These are ceilings, because real designs also use many contacts to deliver power.

**Step 4: wire length.** [Inference] The substrate route is usually longest, the interposer route shorter, and the vertical route shortest (tens of µm through a thinned die, compared with a sideways trip that can be millimetres). Shorter wires mean less wire delay.

**Step 5: watts per footprint.** *Footprint* means the area the arrangement covers, seen from above.

- Side by side: $100\text{ W} \div 200\text{ mm}^2 = 0.5$ W/mm²
- Stacked: $100\text{ W} \div 100\text{ mm}^2 = 1.0$ W/mm²

*Why does this matter?* The cooler is on top. In typical packages, about 95 percent of the heat leaves that way. Stacking doubles the watts under each mm², and the lower die's heat must also get through the upper die. [spectrum.ieee.org](https://spectrum.ieee.org/hbm-on-gpu-imec-iedm)

**Step 6: extra cost.** A plain substrate is the simplest of the three. An interposer adds a piece of silicon, and chip fabrication costs more than circuit-board manufacturing. [Inference] Stacking adds thinning, vertical connections and precise bonding. Which of interposer or stacking costs more depends on the design, so do not assume an order. [image-ppubs.uspto.gov](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11488944)

#### The pattern

[Inference] These are tendencies for comparable designs, not guarantees:

|  | Substrate | Interposer (2.5D) | 3D stack |
| --- | --- | --- | --- |
| Connection density | Lowest | Higher | Can be highest |
| Die-to-die wire | Longest | Shorter | Shortest |
| Extra packaging cost | Lowest | Higher | Higher |
| Heat escape | Easiest | Easy to moderate | Hardest |

#### Your turn (faded example)

A processor die uses 30 W and a memory die uses 2 W. Each is 8 mm × 8 mm. Use a 50 µm pitch for both arrangements, and a 1 mm deep edge strip for side by side.

> [!question] Step A  
> Find the maximum number of connections, side by side and stacked.

> [!check]- Answer & Why  
> Side by side: $8 \times 1 \times 400 = 3{,}200$. Stacked: $8 \times 8 \times 400 = 25{,}600$. That is 8 times as many, purely from using the face instead of an edge strip, since the pitch did not change.

> [!question] Step B  
> Find the watts per mm² of footprint for each.

> [!check]- Answer & Why  
> Side by side: $32 \div 128 = 0.25$ W/mm². Stacked: $32 \div 64 = 0.5$ W/mm². The same power now leaves through half the area.

> [!question] Step C  
> If you stack them, which die goes next to the cooler, and why?

> [!check]- Answer & Why  
> [Inference] The 30 W processor, so most of the heat does not have to pass through another die. The catch is that the processor's power and signals may now have to come up through the memory die, which takes extra design work.

### Discriminative Contrast

**Refute: "Packaging is only a protective case."** The package does protect, but in the examples above it also set how many connections were possible, how long the wires were and how hard cooling would be. Those are performance limits.

**Refute: "3D stacking always beats side by side."** Two cases show why not:

- AMD first stacked extra on-chip memory *on top of* the processor cores. It blocked heat on its way to the cooler, forcing lower voltage and clock speeds (clock speed is how many working steps a chip takes per second). In the next design, AMD moved that memory underneath, improving heat transfer from the cores. [techspot](https://www.techspot.com/review/3114-amd-ryzen-9-9950x3d2/)[idc](https://www.idc.com/resource-center/blog/amd-ryzen-7-9800x3d-processor-review/)
- In a computer *simulation* by the research centre imec, simply stacking memory on an AI-style processor drove its temperature sharply up compared with the usual side-by-side layout. Recovering took several design changes, including slowing down the processor. [spectrum.ieee.org](https://spectrum.ieee.org/hbm-on-gpu-imec-iedm)

```mermaid
flowchart TD
    S[Stack one die on another] --> A[Whole faces can connect]
    S --> B[Vertical wires are short]
    S --> C[More watts per footprint]
    S --> D[One die blocks the other from the cooler]
    A --> G[Gain: more connections]
    B --> H[Gain: less wire delay]
    C --> T[Higher temperature]
    D --> T
    T --> L[May force a slower clock]
```

| Easy to confuse | The test that separates them |
| --- | --- |
| Substrate vs interposer | Is it the board-like base, or a silicon layer added on top of that base? |
| 2.5D vs 3D | Are the dies beside each other on a shared layer, or on top of each other? |
| Stacked memory vs stacked processor system | Is only the memory a tower beside the processor, or is something sitting on the processor itself? |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Sketch it  
> From memory, draw side views of all three arrangements, including stacked memory. Mark the cooler and where the connections are finest.

> [!check]- Answer & Why  
> Bottom to top: (i) substrate, dies side by side, cooler; (ii) substrate, interposer, then processor beside a memory tower, cooler; (iii) substrate, die, die, cooler. [Inference] The finest connections are typically between directly bonded faces in (iii). The memory tower in (ii) is itself 3D, so one product can use both ideas.

> [!question] 2. Pitch  
> Pitch improves from 40 µm to 10 µm over the same area. How many times as many connections fit?

> [!check]- Answer & Why  
> $(40 \div 10)^2 = 16$ times. Answering 4 counts only one direction of the grid.

> [!question] 3. Judge the pitch  
> "We stacked our two 150 W processor dies instead of placing them side by side, so the product is strictly better." What is missing?

> [!check]- Answer & Why  
> "Better" has no metric or conditions. If the dies are the same size and keep the same power, watts per footprint double. Ask for temperature and *sustained* clock speed under load, with the cooler specified, against the side-by-side baseline. Also ask for cost and for the evidence level: simulation, lab demo, trial production or volume production.

> [!question] 4. Transfer  
> "Our die uses a smaller node label than our rival's, so how we package it hardly matters." Respond.

> [!check]- Answer & Why  
> A node label is a product name, not a measure of speed or cost, and it says nothing about how dies are connected or cooled. Two products with similar dies can differ in connection count, wire length and heat escape because of packaging.

### Retention Anchors

- **Substrate:** the fine board underneath.
- **Interposer:** silicon between dies and substrate, for finer wiring.
- **2.5D is beside. 3D is on top.**
- **Density goes with pitch squared:** half the pitch, four times the connections.
- **Stacking trades space for heat:** shorter links, but more watts under each mm².
- **Before saying "3D is better," ask:** which die is hot, and where is the cooler?
