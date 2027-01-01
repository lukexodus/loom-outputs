## Why 3D Printing Does Not Scale Like Injection Molding

### Advance Organizer

**Where this fits.** In *One Bracket, Three Routes* you met machining (carve), casting (pour) and additive manufacturing (stack). In *The Crossover Volume* you compared two routes using a fixed cost and a variable cost per part. Those costs were handed to you. This unit shows **where the variable cost comes from**, and why it is tiny for a mold and stubbornly large for a printer.

**Two refreshers.**

- **Polymers:** plastics are long chain molecules, and a *thermoplastic* softens when heated and firms up again when cooled.
- **Crossover:** a mold pays for itself once the quantity exceeds the tooling premium ÷ saving per part.

**The problem it solves.** A 3D printer needs no mold, so it looks like the cheap choice. You need to know at what quantity that stops being true, and why. This unit compares cost only, between routes that both make a part strong enough for its job.

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Nozzle | The small heated tip of a printer that lays down a thin line of melted plastic |
| Mold | A hollow metal tool shaped like the outside of the part |
| Cavity | One part-shaped hollow inside a mold (a mold can have several) |
| Shot | The plastic pushed into the mold in one go |
| Cycle | One full round of a machine, after which it starts again |
| Machine rate | The charge for one hour of machine use, covering the machine, power and attention |

> [!question] Entry Prediction  
> An order for a small plastic cable clip grows from 100 to 10,000. Printing costs $20 to set up, then $1.60 per clip.
>
> 1. By about how much does the printed **cost per clip** fall: 99%, 50% or 11%?
> 2. If the shop runs 20 printers instead of 1, what happens to cost per clip?
>
> Commit to both answers before opening the block.

> [!check]- Answer & Why
>
> 1. **About 11%.** At 100 clips each costs $20/100 + 1.60 = \$1.80$. At 10,000 each costs $20/10{,}000 + 1.60 = \$1.602$. Only the setup share can shrink, and it was small to begin with.
> 2. **Essentially nothing.** The clips are finished sooner, but each still needs the same printer time, and that time is what you pay for.

### Intuition to Formalism

#### Concrete: two ways to make 1 clip, then many

**Printing.** One nozzle draws the clip as a thin line, layer on top of layer. To make a second clip, the nozzle must draw the whole shape again.

**Injection molding.** A machine clamps a steel mold shut, pushes melted plastic into it, waits for the plastic to cool until it holds its shape, then opens and drops the parts. With four cavities, all four clips fill and cool **at the same time**.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![Side-by-side comparison: a printer nozzle partway through a single cable clip, and an opened four-cavity mold dropping four identical clips onto a pile.](Attachments/ch04_it04_v1.jpg)
*One nozzle traces one clip; one mold opening releases four.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

In the picture, compare **One nozzle** on the left with **Four cavities** on the right. The nozzle can work on only one spot at a time. The mold works on four whole clips at once.

#### Representational: the two loops

```mermaid
flowchart TB
  subgraph M["Molding: one cycle of about 30 s gives 4 clips"]
    direction LR
    A[Clamp mold shut] --> B[Inject melted plastic]
    B --> C[Cool all 4 together, longest step]
    C --> D[Open and drop 4 clips]
    D --> A
  end
  subgraph P["Printing: about 30 min gives 1 clip"]
    direction LR
    E[Nozzle traces one thin layer] --> F{Clip finished?}
    F -- No --> E
    F -- Yes --> G[Remove 1 clip]
  end
```

**Per-part machine time** is the machine time that one part uses up. For a mold, cavities share the cycle:

$$
\text{per-part time} = \frac{\text{cycle time}}{\text{number of cavities}} = \frac{30\text{ s}}{4} = 7.5\text{ s}
$$

For the printer it is 30 minutes, or 1,800 s. That is **240 times longer**.

#### Worked Example: where does molding overtake printing?

All prices here are illustrative, chosen to show the method. Plastic is set at the same price for both routes so that the effect of time stands out.

|  | Printing | Molding (4 cavities) |
| --- | --- | --- |
| Fixed cost | $20 (setup) | $8,000 (mold and setup) |
| Material per clip | $0.10 | $0.10 |
| Machine rate | $3 per hour | $60 per hour |
| Per-part machine time | 0.5 h | 7.5 s |

**Step 1. Turn time into money**, because a part is charged for the machine time it occupies.

$$
\text{Print: } 0.5 \times 3 = \$1.50 \qquad \text{Mold: } \frac{7.5}{3600} \times 60 = \$0.125
$$

The molding machine costs 20 times more per hour, but each clip uses it 240 times more briefly. Its machine cost per clip is therefore $240/20 = 12$ times smaller.

**Step 2. Add material to get the variable cost**, because both are spent again on every clip.

$$
\text{Print: } 0.10 + 1.50 = \$1.60 \qquad \text{Mold: } 0.10 + 0.125 = \$0.225
$$

**Step 3. Find the tooling premium**, the extra fixed cost the mold must earn back.

$$
8{,}000 - 20 = \$7{,}980
$$

**Step 4. Find the saving per part**, which is how fast the mold earns it back.

$$
1.60 - 0.225 = \$1.375
$$

**Step 5. Divide.**

$$
\frac{7{,}980}{1.375} \approx 5{,}804 \text{ clips (rounded up)}
$$

Below this quantity, print. From 5,804 clips upward, mold.

#### What quantity does to each route

| Quantity | Printed, per clip | Molded, per clip |
| --- | --- | --- |
| 1 | $21.60 | $8,000.23 |
| 10 | $3.60 | $800.23 |
| 100 | $1.80 | $80.23 |
| 1,000 | $1.62 | $8.23 |
| 10,000 | $1.602 | $1.03 |
| 100,000 | $1.600 | $0.31 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" width="100%" role="img" aria-label="(svg_diagram) Unit cost against quantity on powers-of-ten axes. The printing curve flattens near 1.60 dollars. The molding curve falls steeply and crosses it near 5,804 clips.">  
 <text x="330" y="16" text-anchor="middle" font-size="14" fill="currentColor">Unit cost vs. quantity (svg_diagram)</text>  
 <g stroke="currentColor" stroke-opacity="0.18" stroke-width="1">  
 <path d="M80 30H580M80 90H580M80 150H580M80 210H580M80 270H580M80 330H580" />  
 <path d="M180 30V330M280 30V330M380 30V330M480 30V330M580 30V330" />  
 </g>  
 <path d="M80 30V330H580" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <g font-size="11" fill="currentColor" text-anchor="end">  
 <text x="73" y="34">10,000</text>  
 <text x="73" y="94">1,000</text>  
 <text x="73" y="154">100</text>  
 <text x="73" y="214">10</text>  
 <text x="73" y="274">1</text>  
 <text x="73" y="334">0.1</text>  
 </g>  
 <g font-size="11" fill="currentColor" text-anchor="middle">  
 <text x="80" y="348">1</text>  
 <text x="180" y="348">10</text>  
 <text x="280" y="348">100</text>  
 <text x="380" y="348">1,000</text>  
 <text x="480" y="348">10,000</text>  
 <text x="580" y="348">100,000</text>  
 <text x="330" y="372">Quantity (clips)</text>  
 <text x="18" y="180" transform="rotate(-90 18 180)">Unit cost (USD)</text>  
 </g>  
 <polyline points="80,190 130,216 180,237 230,249 280,255 380,257 480,258 580,258" fill="none" stroke="`#d9730d`" stroke-width="3" />  
 <polyline points="80,36 180,96 280,156 330,186 380,215 430,244 456,258 480,269 530,289 580,301" fill="none" stroke="`#2f80ed`" stroke-width="3" />  
 <path d="M456 258V330" stroke="currentColor" stroke-dasharray="4 4" />  
 <circle cx="456" cy="258" r="5" fill="currentColor" />  
 <text x="456" y="232" text-anchor="middle" font-size="12" fill="currentColor">Crossover 5,804</text>  
 <text x="140" y="240" font-size="12" fill="`#d9730d`">Printing: flattens early</text>  
 <text x="195" y="90" font-size="12" fill="`#2f80ed`">Molding: keeps falling</text>  
</svg>

On these powers-of-ten axes, the printing curve goes flat by about 100 clips. The molding curve is still falling at 100,000.

> [!question] Faded Example: a cable holder  
> Printing: $10 setup, $0.20 material, 15 minutes per part at $4 per hour.  
> Molding: $3,000 mold, $0.20 material, 24 s cycle, 2 cavities, $60 per hour.
>
> Step 1 (done for you): printed variable cost $= 0.20 + 0.25 \times 4 = \$1.20$.  
> Step 2: molded per-part time = ?  
> Step 3: molded variable cost = ?  
> Step 4: crossover quantity = ?

> [!check]- Answer & Why  
> **Step 2:** $24/2 = 12$ s, because the two cavities share one cycle.  
> **Step 3:** $0.20 + \frac{12}{3600}\times 60 = \$0.40$.  
> **Step 4:** $(3{,}000 - 10)/(1.20 - 0.40) = 2{,}990/0.80 = 3{,}737.5$, so molding is cheaper from **3,738 parts**. Round up because you cannot make half a part, and 3,737 is still just short.

#### Abstract: the invariant rule

With fixed cost $F$, quantity $Q$, material cost per part $M$, machine rate $r$ and per-part machine time $t$:

$$
\text{unit cost} = \frac{F}{Q} + M + r\,t
$$

- Quantity shrinks **only** $F/Q$.
- As $Q$ grows very large, unit cost approaches the **floor** $M + r\,t$.
- A mold accepts a large $F$ in order to buy a very small $t$.

### First-Principles Mechanism & Misconceptions

#### Why the time behaves so differently

In nozzle printing, the shape is created by the **path of one small point**. Twice as many clips means about twice as much path, so about twice as much time. Putting nine clips on the printer bed does not change this: one nozzle still has to trace all nine.

In molding, the shape is **stored in the steel**. You pay once to carve it, and every cycle copies it. All cavities cool side by side, so waiting time is shared.

#### Extra machines add capacity, not savings

**Capacity** is how much you can make in a given time. Take an order of 10,000 clips at 30 minutes each, which is 5,000 printer-hours.

| Printers | Calendar time, running nonstop | Printer-hours paid for | Machine cost per clip |
| --- | --- | --- | --- |
| 1 | about 208 days | 5,000 | $1.50 |
| 20 | about 10.4 days | 5,000 | $1.50 |

Twenty printers divide the **waiting**, not the **work**. The same 10,000 clips on the four-cavity mold take about 21 machine-hours.

#### Misconception 1: "3D printing scales like injection molding"

> [!question] Predict  
> A manager says: "Our clips cost $1.80 each at 100. If we buy 50 printers and order 100,000, economies of scale will get them under $0.50." Is this right?

> [!check]- Answer & Why  
> **Refute:** No. The floor is $0.10 + 1.50 = \$1.60$. At 100,000 clips the cost is about $1.60, however many printers share the job.
>
> **Repair:** "Making more" and "making each one more cheaply" are different things. Volume dilutes fixed cost, and printing has very little fixed cost to dilute. To lower the floor you must change $M$, $r$ or $t$, for example with a faster printer or cheaper material.

#### Misconception 2: "No tooling means cheapest at every volume"

> [!question] Predict  
> Printing avoids an $8,000 mold. At 50,000 clips, how much does that avoidance save or cost?

> [!check]- Answer & Why  
> **Refute:** Printing costs $20 + 1.60 \times 50{,}000 = \$80{,}020$. Molding costs $8{,}000 + 0.225 \times 50{,}000 = \$19{,}250$. Avoiding the mold **costs** $60,770.
>
> **Repair:** No tooling gives a low starting cost, not a low cost per part. It wins while the quantity is too small to earn back the mold.

#### Boundary conditions

- **Layer-at-once printers** (for example, resin printers that use light to harden a whole layer together) do share time among parts on the bed. Their per-part time falls as the bed fills, then stops falling once it is full.
- **Cavities are not free.** More cavities usually mean a dearer mold and may need a larger machine with a higher rate.
- **The rule assumes** a steady machine rate and one mold that lasts the whole order.
- **Real material prices differ.** Printer filament usually costs more per kilogram than molding pellets, which would widen the gap.

### Contrasting Cases

Add a cheaper **one-cavity** mold: $4,000, same 30 s cycle and $60 rate. Its per-part time is 30 s, so its variable cost is $0.10 + 0.50 = \$0.60$.

| Total order cost | Printing | 1-cavity mold | 4-cavity mold |
| --- | --- | --- | --- |
| **Case A:** 200 clips | **$340** | $4,120 | $8,045 |
| **Case B:** 5,000 clips | $8,020 | **$7,000** | $9,125 |
| **Case C:** 100,000 clips | $160,020 | $64,000 | **$30,500** |

Each route wins somewhere. A bigger tooling spend pays off only when enough parts follow it.

**Non-example of scaling:** a farm of 20 printers producing 5,000 clips. Output per day rises twentyfold, but the total stays about $8,020. A few extra setup charges would only raise it slightly. This is added capacity with no saving per part.

> [!question] Which mold?  
> With all three routes available, over what range of quantities is the one-cavity mold cheapest?

> [!check]- Answer & Why  
> **From 3,981 to 10,666 clips.**  
> Against printing: $(4{,}000 - 20)/(1.60 - 0.60) = 3{,}980$, where the two tie.  
> Against four cavities: $(8{,}000 - 4{,}000)/(0.60 - 0.225) \approx 10{,}667$.  
> So the earlier crossover of 5,804 answers only the two-way question. A new option can change the best choice.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without formulas, explain why printed unit cost barely falls with volume while molded unit cost falls sharply.

> [!check]- Answer & Why  
> Printing has a small fixed cost and a large cost that repeats on every part, because one nozzle must trace each part. There is little to dilute. Molding has a large fixed cost that spreads over more parts, leaving only material and a few seconds of machine time.

> [!question] 2. Discrimination  
> Which change lowers the **floor** $M + rt$?  
> (a) Buying 9 more printers  
> (b) Printing 4 clips per job on one single-nozzle printer  
> (c) Going from 4 to 8 cavities with the same cycle and machine rate  
> (d) Doubling the molded order

> [!check]- Answer & Why  
> **Only (c).** Per-part time halves from 7.5 s to 3.75 s.  
> (a) adds capacity only. (b) makes each job about four times longer, so time per clip is unchanged. (d) lowers $F/Q$, which brings unit cost closer to the floor without moving the floor.  
> In practice (c) also needs a dearer mold, so it raises $F$.

> [!question] 3. Novel transfer  
> A firm needs 3,000 appliance knobs.  
> Printing: $30 setup, $0.40 material, 1 hour per knob at $2 per hour.  
> Molding: $6,000 mold, $0.40 material, 40 s cycle, 2 cavities, $54 per hour.  
> Which route is cheaper? Would running 25 printers change your answer?

> [!check]- Answer & Why  
> Printed variable cost: $0.40 + 2.00 = \$2.40$.  
> Molded per-part time: $40/2 = 20$ s. Variable cost: $0.40 + \frac{20}{3600}\times 54 = \$0.70$.  
> Crossover: $(6{,}000 - 30)/(2.40 - 0.70) \approx 3{,}512$.  
> At 3,000, **print**: $7,230 against $8,100 for molding.  
> Running 25 printers cuts nonstop time from 125 days to 5 days, but the cost stays about the same. It changes how soon the knobs exist, not which route is cheaper. A likely repeat order would matter, because passing 3,512 total knobs on one mold changes the comparison.

> [!question] 4. Spiral link  
> (a) In *One Bracket, Three Routes*, is machining more like printing or molding in **how time is spent per part**?  
> (b) From *The Crossover Volume*: if the clip mold cost $16,000 instead of $8,000, what happens to the crossover?

> [!check]- Answer & Why  
> **(a)** More like printing: a cutting tool follows a path over each part, so machine time repeats for every part. A mold, including a casting mold, stores the shape and reuses it.  
> **(b)** $(16{,}000 - 20)/1.375 \approx 11{,}622$ clips. The saving per part is unchanged, so a premium about twice as large needs about twice as many parts to recover.

### Retention Anchors

**Primitives**

- Molding cycle: clamp → inject → cool → eject.
- Per-part time for a mold = cycle time ÷ cavities.
- Unit cost = $F/Q + M + rt$.

**Causal edges**

- One nozzle traces each part → machine time grows with quantity → high floor.
- Shape stored in mold → parts form in parallel → seconds per part → low floor.
- Larger quantity → smaller $F/Q$ → unit cost approaches the floor.
- More machines → more output per day → **same** machine-hours per part.

**Refuted misconceptions**

- ✗ "Printing scales like molding." → Printed cost levels off early.
- ✗ "No tooling is always cheapest." → It is cheapest only below the crossover.
- ✗ "A printer farm gives economies of scale." → By itself it gives capacity, not savings.
