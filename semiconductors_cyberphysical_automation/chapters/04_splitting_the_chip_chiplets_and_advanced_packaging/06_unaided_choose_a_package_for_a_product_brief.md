## Unaided: choose a package for a product brief

**[Unverified] This label covers the whole unit.** All products, prices, yields, heat values and supply limits below are invented for practice. The arithmetic follows from those inputs, with rounding, but the results do not describe any real chip or supplier.

### Advance Organizer

**Goal.** Given a new product brief, you will choose a package, defend it with numbers, and say what change would reverse your choice.

**When to use this.** Use it when someone asks how a chip should be built, or claims that one way of building it is best.

The three options:

| Option | What it is |
| --- | --- |
| **Single die** | One piece of silicon in one package |
| **2.5D** | Smaller dies (chiplets) side by side on an **interposer**, a thin slab carrying very fine wires |
| **3D** | Dies stacked on top of each other with vertical connections |

What you need first, because each step below uses one of these:

| Earlier idea | One-line refresher |
| --- | --- |
| Die yield | The fraction of dies that work: $Y = e^{-D \times A}$, where $D$ is defects per cm² and $A$ is die area in cm² |
| Known good die | Test chiplets before assembly, so bad ones are not built into good packages |
| Reticle limit | The largest area that can be printed as one die, about 858 mm² on standard lithography tools |
| Thermal resistance | Temperature rise = power × resistance |
| Break-even (ch00.it08) | A higher one-time cost pays off only if the per-unit saving adds up to more than it |
| One big die or small ones (ch04.it01) | Small dies yield better, but joining them costs money, power and assembly losses |
| When packaging sets supply and cost (ch04.it05) | The scarcest input caps output, and losses at assembly raise the cost of every good part |

> [!question] Entry Prediction  
> A team says: "3D has the shortest links and uses the least energy per bit, so it is the best package."
>
> Their chip uses 150 W for computing plus 0.5 W for the 3D links. The stack's thermal resistance is 0.50 °C per watt. The temperature may rise by at most 60 °C. Is 3D the best choice?

> [!check]- Answer & Why  
> **No. It is not even allowed.** The rise is $150.5 \times 0.50 \approx 75$ °C, above the 60 °C limit.
>
> A strength in one measure (link energy) cannot make up for breaking a hard limit (temperature). In a stack, some heat has to pass through other silicon to get out, which is why this stack has a high thermal resistance.

### Conceptual Why + Worked Example

#### Start with a sofa

You rent a vehicle to move a sofa. First you cross off every vehicle the sofa will not fit in. Only then do you compare prices. A cheap small car is not a bargain, because it cannot do the job.

A **design brief as a set of constraints** means reading the brief as two lists:

- **Musts:** pass or fail limits, such as size, temperature and supply.
- **Score:** what you compare among the survivors, here the total cost per good packaged part.

The analogy has one limit. A sofa stays the same size in every vehicle, but a chip's power changes with the package, because each package spends different energy on its links. So you must check every option with its own numbers.

#### What a flip point is

A bus costs you per ride, while a monthly pass costs a fixed amount. At some number of rides, the cheaper choice switches.

A **flip point** is the value of one input at which your choice reverses, with the other inputs held fixed. A decision stated with its flip point tells the reader when to stop trusting it.

#### The procedure

```mermaid
flowchart TD
    A["Read the brief"] --> B["1. Sort into musts and score"]
    B --> C{"2. Does this option pass every must?"}
    C -- "No" --> X["Drop it and record the failed limit"]
    C -- "Yes" --> D["3. Cost per good packaged part"]
    D --> E["4. Add one-time cost divided by volume"]
    E --> F["Pick the lowest"]
    F --> G["5. Change one input until the winner changes"]
    G --> H["6. State choice, numbers and flip points"]
```

#### Brief A: a video-processing chip

The design needs 600 mm² of silicon as one die. Split in two, it needs two chiplets of 315 mm² each, the extra area being link circuits. The halves exchange 10 Tbit/s (10 trillion bits each second).

**Musts:** printable dies, temperature rise of 60 °C or less, and enough supply for 400,000 good parts.  
**Score:** total cost per good part.

| Input | Single die | 2.5D | 3D |
| --- | --- | --- | --- |
| Computing power | 150 W | 150 W | 150 W |
| Energy per bit on the new link | none | 0.5 pJ | 0.05 pJ |
| Thermal resistance (°C per W) | 0.30 | 0.30 | 0.50 |
| Package and assembly | $40 | $140 | $180 |
| Assembly yield | 99% | 95% | 90% |
| One-time cost (design, masks) | $20M | $29M | $35M |

One pJ (picojoule) is $10^{-12}$ joules. Other inputs: a wafer costs $12,000, $D = 0.2$ per cm², and testing costs $12 per part for either the one big die or the two chiplets together. The interposer supplier promises 500,000 units.

#### Step 2: check the musts

**Why first:** there is no point pricing something you cannot ship.

Link power is bits per second × energy per bit. For 2.5D that is $10 \times 10^{12} \times 0.5 \times 10^{-12} = 5$ W. For 3D it is 0.5 W.

| Check | Single die | 2.5D | 3D |
| --- | --- | --- | --- |
| Largest die ≤ 858 mm² | 600, pass | 315, pass | 315, pass |
| Temperature rise ≤ 60 °C | $150 \times 0.30 = 45$, pass | $155 \times 0.30 = 46.5$, pass | $150.5 \times 0.50 = 75$, **fail** |
| Supply | pass (assumed) | needs $400{,}000 / 0.95 = 421{,}053$ interposers, pass | not needed, already failed |

#### Step 3: cost per good packaged part

**Why divide by yield:** you pay for everything you start, but you sell only what works.

| Quantity | Single die (600 mm²) | One chiplet (315 mm²) |
| --- | --- | --- |
| Die yield | $e^{-0.2 \times 6} = 0.30$ | $e^{-0.2 \times 3.15} = 0.53$ |
| Gross dies per wafer (given) | 90 | 186 |
| Good dies per wafer | about 27 | about 99 |
| Cost per good die | $443 | $121 |

Then add testing and packaging, and divide by assembly yield, because a failed assembly throws away the good dies inside it.

- Single die: $(443 + 12 + 40) / 0.99 = 500$, so **$500**.
- 2.5D: $(242 + 12 + 140) / 0.95 = 415$, so **$415**.

#### Step 4: add the one-time cost

**Why:** a lower per-unit cost can hide a higher entry fee.

- Single die: $500 + 20{,}000{,}000 / 400{,}000 = 550$, so **$550**.
- 2.5D: $415 + 29{,}000{,}000 / 400{,}000 = 487.5$, so **about $488**.

**Choose 2.5D.** It saves about $62 per part, roughly $25M over the program.

#### Step 5: find the flip points

**Why:** the inputs are forecasts, so you need to know how far each can move.

**Volume.** 2.5D costs $9M more up front and saves $85 per part.

$$
V^* = \frac{9{,}000{,}000}{500 - 415} \approx 106{,}000 \text{ parts}
$$

Below this volume, choose the single die.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 350" role="img" style="max-width:100%;height:auto">  
<title>Flip point in volume for Brief A (svg_diagram)</title>  
<text x="300" y="18" text-anchor="middle" font-size="14" fill="currentColor">Brief A: total program cost against volume (svg_diagram)</text>  
<line x1="80" y1="300" x2="570" y2="300" stroke="currentColor" />  
<line x1="80" y1="300" x2="80" y2="35" stroke="currentColor" />  
<g font-size="11" fill="currentColor">  
<text x="80" y="316" text-anchor="middle">0</text>  
<text x="200" y="316" text-anchor="middle">100k</text>  
<text x="320" y="316" text-anchor="middle">200k</text>  
<text x="440" y="316" text-anchor="middle">300k</text>  
<text x="560" y="316" text-anchor="middle">400k</text>  
<text x="72" y="304" text-anchor="end">$0</text>  
<text x="72" y="192" text-anchor="end">$100M</text>  
<text x="72" y="79" text-anchor="end">$200M</text>  
<text x="320" y="338" text-anchor="middle">Good parts sold</text>  
</g>  
<line x1="80" y1="277.5" x2="560" y2="52.5" stroke="`#d9730d`" stroke-width="3" />  
<line x1="80" y1="267.4" x2="560" y2="80.6" stroke="`#2f80ed`" stroke-width="3" stroke-dasharray="8 5" />  
<line x1="207" y1="218" x2="207" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
<circle cx="207" cy="218" r="5" fill="currentColor" />  
<g font-size="12" fill="currentColor">  
<text x="390" y="105" text-anchor="end">Single die (solid)</text>  
<text x="480" y="145">2.5D (dashed)</text>  
<text x="215" y="240">Flip point: about 106k</text>  
</g>  
</svg>

**Defect density.** As a factory process matures, $D$ usually falls (the yield learning curve). Rather than solving the equation, try several values and repeat steps 3 and 4.

| $D$ (per cm²) | Single die, total per part | 2.5D, total per part | Winner |
| --- | --- | --- | --- |
| 0.20 | $550 | $488 | 2.5D |
| 0.17 | $476 | $465 | 2.5D |
| 0.16 | $454 | $457 | Single die, barely |
| 0.15 | $434 | $450 | Single die |
| 0.10 | $348 | $419 | Single die |

The flip is **near 0.16**. Better yield helps the big die more, because it had more to gain.

**Assembly yield.** Set the 2.5D total equal to $550 and solve for its yield $y$:

$$
\frac{394}{y} + 72.5 = 550 \quad\Rightarrow\quad y \approx 0.825
$$

Below about 83%, the single die wins.

**Power.** 2.5D passes only while $(P + 5) \times 0.30 \le 60$, so $P \le 195$ W. The single die passes up to 200 W. Between 195 and 200 W the choice flips to the single die, and above 200 W nothing passes.

#### Step 6: state the verdict

> "Choose 2.5D: about $488 per part against $550 for a single die, and 3D overheats. Switch to a single die if volume falls below about 106,000, $D$ falls to about 0.16, or assembly yield falls below about 83%. Recheck if computing power exceeds 195 W."

> [!question] Checkpoint  
> Suppose computing power in Brief A drops to 100 W. 3D now passes the temperature check. Does it become the choice?

> [!check]- Answer & Why  
> **No.** The rise is $100.5 \times 0.50 \approx 50$ °C, so 3D is now allowed. Its cost is $(242 + 12 + 180)/0.90 = 482$ dollars, plus $35\text{M}/400{,}000 = 87.5$, for about $570. That is still above 2.5D at $488. Passing the musts only lets an option compete.

### Faded Example

#### Brief B: a data-heavy accelerator

The design has 500 mm² of computing circuits and 500 mm² of fast memory circuits, which exchange 200 Tbit/s. Computing power is 80 W. The temperature rise limit is 50 °C. Volume is 200,000.

| Input | 2.5D | 3D |
| --- | --- | --- |
| Energy per bit | 0.5 pJ | 0.05 pJ |
| Thermal resistance (°C per W) | 0.30 | 0.50 |
| Dies and test per part | $300 | $300 |
| Package and assembly | $180 | $240 |
| Assembly yield | 96% | 90% |
| One-time cost | $30M | $40M |

A useful shortcut: 1 Tbit/s at 1 pJ per bit is exactly 1 W.

**Already done:** a single die would be 1,000 mm², which is above 858 mm², so it fails.

> [!question] Your turn: complete the missing steps
>
> 1. 2.5D temperature rise = ______. Pass or fail?
> 2. 3D temperature rise = ______. Pass or fail? Which package do you choose?
> 3. At what traffic level does 2.5D just pass?
> 4. If traffic is only 150 Tbit/s, which package wins, and at what total cost per part?

> [!check]- Answer & Why
>
> 1. Link power is $200 \times 0.5 = 100$ W. Rise is $(80 + 100) \times 0.30 = 54$ °C, so it **fails**.
> 2. Link power is $200 \times 0.05 = 10$ W. Rise is $(80 + 10) \times 0.50 = 45$ °C, so it **passes**. Choose **3D**, the only survivor. Its worse heat path is outweighed by the 90 W it saves on links.
> 3. $(80 + 0.5T) \times 0.30 = 50$ gives $T \approx 173$ Tbit/s. That is the flip point: below it, 2.5D is allowed and cost decides.
> 4. Both pass: 2.5D rises 46.5 °C and 3D about 44 °C.
>    - 2.5D: $480 / 0.96 = 500$, plus $30\text{M}/200{,}000 = 150$, for **$650**.
>    - 3D: $540 / 0.90 = 600$, plus $40\text{M}/200{,}000 = 200$, for **$800**.
>
>    **2.5D wins.** 3D's lower temperature earns nothing extra once both are within the limit.

In Brief A, 3D failed on heat. In Brief B, 3D was the only package that passed. **No package is best for every product.**

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| Inputs move together | More traffic also raises power. A flip point assumes only one input changes | Recalculate with the linked inputs changed together |
| A close result | A $3 gap at $D = 0.16$ is small beside the doubt in any forecast | Call it a near tie and say which input needs better evidence |
| Defects cluster or come from the design | The simple yield formula assumes scattered, independent defects | Use measured yield for that product and process |
| Testing lets bad chiplets through | Assembly yield will be lower than assumed | Include the test escape losses |
| A must is missing | Schedule, board space or supply may rule out your winner | Audit the brief for unstated limits |
| Numbers come from a lab demo | A demo does not show volume-production yield or cost | Ask which rung of the evidence ladder each input comes from |
| "A smaller nm label will make it cheaper" | The node name is a product label. Wafer price, yield and the mix of circuit types all matter | Price the new process as its own option |

If **no** option passes, do not pick the least bad one and call it a solution. Report which must failed and what would have to change.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Problem: an industrial camera processor  
> It needs 100 mm² of silicon as one die, or two chiplets of 55 mm² each. Computing power is 8 W, the temperature rise limit is 40 °C, and volume is 500,000. A wafer costs $9,000. Testing costs $1 per good die.
>
| Input | Single die | 2.5D | 3D |
| --- | --- | --- | --- |
| Gross dies per wafer | 640 | 1,190 | 1,190 |
| Die yield | 0.82 | 0.90 | 0.90 |
| Link power | 0 W | 0.5 W | 0.1 W |
| Thermal resistance (°C per W) | 2.0 | 2.0 | 3.0 |
| Package and assembly | $6 | $30 | $40 |
| Assembly yield | 99% | 97% | 93% |
| One-time cost | $6M | $9M | $11M |
>
> a) Choose a package and justify it.  
> b) Is there a volume that reverses your choice against 2.5D?  
> c) Is there a 2.5D package price that reverses it?  
> d) How large would the single die's one-time cost have to be for 2.5D to win?

> [!check]- Answer & Why  
> **a) Single die.** All three pass on heat, with rises of 16, 17 and about 24 °C, and all dies are printable.
>
|  | Single die | 2.5D | 3D |
| --- | --- | --- | --- |
| Good-die cost, all dies | $17.15 | $16.81 | $16.81 |
| Per good packaged part | $24.39 | $50.32 | $63.23 |
| With one-time cost | **$36.39** | $68.32 | $85.23 |
>
> Splitting a small die saves only $0.34 of silicon, which is far less than the added packaging cost.
>
> **b) No.** The single die is cheaper both up front and per part, so the two cost lines never cross at a positive volume.
>
> **c) No.** A tie needs $(p + 18.81)/0.97 + 18 = 36.39$, which gives $p \approx -0.97$. Even a free 2.5D package would not quite win. "No flip point in this input" is a valid and useful answer.
>
> **d) About $22M.** $(68.32 - 24.39) \times 500{,}000 \approx 21.97$ million.

> [!question] Transfer: a roadmap pitch  
> A company says: "Chiplets are right for our whole roadmap." Assume every option passes its musts, and each product sells 200,000 units.
>
> - **Single die:** each product costs $20M once and $200 per good part.
> - **Chiplets:** one shared chiplet design costs $25M once. Each product then adds $2M once and costs $215 per good part.
>
> a) Which wins for one product? For three?  
> b) From how many products do chiplets win?  
> c) With three products, what volume per product reverses the choice?  
> d) Rewrite the pitch so that it is defensible.

> [!check]- Answer & Why  
> **a)** One product: single die costs $60M and chiplets $70M, so **single die** wins. Three products: single dies cost $180M and chiplets $160M, so **chiplets** win.
>
> **b)** $60n = 25 + 45n$ (in millions) gives $n \approx 1.67$. Chiplets win from **two products**, because reuse spreads the shared design cost.
>
> **c)** $60\text{M} + 600V = 31\text{M} + 645V$ gives $V \approx 644{,}000$. **Above** that volume, single dies win, because their lower per-part cost outweighs the extra design bills. In Brief A, high volume favored 2.5D. Here it favors single dies. Check which option is cheaper per part before saying what volume does.
>
> **d)** "Chiplets are cheaper for our roadmap if at least two products really can share the design and, for three products, each sells fewer than about 644,000 units." The claim of sharing still needs evidence.

### Retention Anchors

**Decision triggers**

- "Best package" → ask: best for which brief?
- A die area near or above 858 mm² → check printability first.
- Heavy traffic between dies → convert it into watts.
- "It pays off at volume" → compute the flip point.
- Several products share a die → spread the shared one-time cost.

**Things that stay true in this procedure**

- Musts come before the score.
- Each option is checked and priced with its own numbers.
- A verdict has a choice, the numbers behind it, and what would reverse it.

**Traps**

- Treating the newest package as the winner.
- Comparing die costs while leaving out testing, assembly losses or one-time costs.
- Assuming that more volume always favors chiplets.
- Forcing a flip point where none exists.
