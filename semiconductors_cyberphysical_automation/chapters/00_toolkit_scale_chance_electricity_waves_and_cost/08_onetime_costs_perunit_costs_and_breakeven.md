## One-time costs, per-unit costs and break-even

### Advance Organizer

A factory is offered a robot that drives screws into circuit boards. Each board costs far less to do by robot than by hand. Should the factory buy it? You can't tell until you know **how many boards** it will make.

**Goal:** split costs into two kinds, derive the volume at which two options cost the same, and predict which is cheaper below and above it.

**Refresher (ch00.it03):** on a graph, a straight line starts at its value at zero and climbs by its slope at each step, and you can rearrange an equation to find where two lines meet.

**Use this procedure when** you are choosing between two ways of making or doing the same thing, and one costs more up front but less each time.

Three terms carry the unit:

| Term | Plain meaning | Example |
| --- | --- | --- |
| **One-time (fixed) cost**, $F$ | Paid once, however many you make | Buying the robot |
| **Per-unit (variable) cost**, $v$ | Paid again for every item | Electricity used on each board |
| **Break-even volume**, $n^*$ | The number of items at which two options cost the same in total | The tipping point |

**Volume** means the total number of items that the one-time cost will serve.

> [!question] Entry Prediction  
> By hand: $2,000 one-time, then $1.50 per board.  
> By robot: $62,000 one-time, then $0.30 per board.
>
> The robot is five times cheaper per board. For an order of **10,000 boards**, which is cheaper in total? Guess before calculating.

> [!check]- Answer & Why  
> **By hand**, by a wide margin.
>
> - Hand: $2{,}000 + 1.50 \times 10{,}000 =$ $17,000
> - Robot: $62{,}000 + 0.30 \times 10{,}000 =$ $65,000
>
> The robot saves $1.20 per board, which is only $12,000 over this order. That doesn't recover its extra $60,000 one-time cost.

### Conceptual Why + Worked Example

#### Why it works

The expensive-up-front option starts **behind**. Every item it makes wins back a little of that gap. Break-even is the moment the gap is fully repaid.

#### Step 1: Sort every cost

Ask of each cost: **"If I make one more board, does this bill grow?"** No means one-time. Yes means per-unit.

| Cost | By hand | By robot |
| --- | --- | --- |
| Equipment (bench and tools, or robot arm) | $500 one-time | $45,000 one-time |
| Custom holder that keeps the board in place | none | $5,000 one-time |
| Training or programming | $1,500 one-time | $12,000 one-time |
| Labor, or supervision and upkeep | $1.48 per board | $0.25 per board |
| Tool wear and electricity | $0.02 per board | $0.05 per board |
| **Totals** | $F =$ $2,000, $v =$ $1.50 | $F =$ $62,000, $v =$ $0.30 |

The screws are left out because both options use the same ones, so they add equally to both sides and cannot change the winner. We treat upkeep as a steady amount per board to keep the model simple.

#### Step 2: Write each total

$$
\text{Total} = F + v \times n
$$

- Hand: $2{,}000 + 1.50n$
- Robot: $62{,}000 + 0.30n$

*Why:* $F$ is where the line starts, and $v$ is its slope.

#### Step 3: Set them equal and solve

$$
2{,}000 + 1.50n = 62{,}000 + 0.30n
$$

$$
1.20n = 60{,}000 \quad\Rightarrow\quad n^* = 50{,}000 \text{ boards}
$$

*Why set them equal:* break-even is defined as the volume where neither option is ahead. In general:

$$
n^* = \frac{F_{\text{robot}} - F_{\text{hand}}}{v_{\text{hand}} - v_{\text{robot}}} = \frac{\text{extra one-time cost}}{\text{saving per unit}}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 405" width="100%" role="img" aria-label="Total cost against number of boards. The hand line starts low and climbs steeply. The robot line starts high and climbs gently. They cross at 50,000 boards and 77,000 dollars.">  
<title>Total cost against volume (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="340" y="18" text-anchor="middle" font-size="14">Total cost against volume (svg_diagram)</text>  
<path d="M80 30 V350 H600" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M75 270 H80 M75 190 H80 M75 110 H80 M75 30 H80 M210 350 V355 M340 350 V355 M470 350 V355 M600 350 V355" stroke="currentColor" />  
<g text-anchor="end"><text x="72" y="354">0</text><text x="72" y="274">40</text><text x="72" y="194">80</text><text x="72" y="114">120</text><text x="72" y="34">160</text></g>  
<g text-anchor="middle"><text x="80" y="370">0</text><text x="210" y="370">25,000</text><text x="340" y="370">50,000</text><text x="470" y="370">75,000</text><text x="600" y="370">100,000</text><text x="340" y="394">Boards made (n)</text><text x="210" y="338">Below 50,000: hand wins</text><text x="470" y="338">Above 50,000: robot wins</text></g>  
<text transform="translate(24 190) rotate(-90)" text-anchor="middle">Total cost (thousand USD)</text>  
<line x1="80" y1="346" x2="600" y2="46" stroke="`#2f80d0`" stroke-width="3" />  
<line x1="80" y1="226" x2="600" y2="166" stroke="`#d9701f`" stroke-width="3" stroke-dasharray="9 5" />  
<line x1="340" y1="196" x2="340" y2="350" stroke="currentColor" stroke-dasharray="3 4" />  
<circle cx="340" cy="196" r="5" fill="currentColor" />  
<text x="475" y="72" text-anchor="end">Hand (solid)</text>  
<text x="598" y="153" text-anchor="end">Robot (dashed)</text>  
<text x="352" y="220">Break-even: 50,000</text>  
</g>  
</svg>

#### Step 4: Test both sides and watch the all-in cost

The **all-in cost per board** is the total divided by the number of boards. It spreads the one-time cost across everything made.

| Boards | Hand, all-in per board | Robot, all-in per board | Cheaper |
| --- | --- | --- | --- |
| 1,000 | $3.50 | $62.30 | Hand |
| 10,000 | $1.70 | $6.50 | Hand |
| 50,000 | $1.54 | $1.54 | Tie |
| 100,000 | $1.52 | $0.92 | Robot |
| 1,000,000 | about $1.50 | about $0.36 | Robot |

This table breaks two tempting beliefs:

- **"Each unit costs the same at any volume."** False. The per-unit cost $v$ stays fixed in this model, but the all-in cost $F/n + v$ falls as volume grows. The robot's goes from $62.30 to about $0.36.
- **"The lowest per-unit cost is always cheapest."** False. The robot has the lower $v$ at every volume, yet loses below 50,000 boards.

#### The whole procedure (structural diagram)

```mermaid
flowchart TD
    A["List every cost for both options"] --> B["Sort into one-time F and per-unit v"]
    B --> C{"Does one option have higher F but lower v?"}
    C -->|No| D["No trade-off: one option is never worse, or they are identical"]
    C -->|Yes| E["Break-even = extra F / saving per unit"]
    E --> F{"Where is the expected volume?"}
    F -->|Below break-even| G["Choose the lower one-time cost"]
    F -->|Above break-even| H["Choose the lower per-unit cost"]
    F -->|Close to it| I["Cost barely decides: examine risk and flexibility"]
```

### Faded Example

A company needs a chip for a new gadget. These numbers are invented for practice.

- **Ready-made programmable chip:** $200,000 one-time (design work), $40 per unit.
- **Custom chip, designed from scratch:** $5,000,000 one-time, $8 per unit.

> [!question] Fill the gaps
>
> 1. Totals: ready-made $= 200{,}000 + 40n$; custom $=$ **____**
> 2. Extra one-time cost of custom $=$ **____**; saving per unit $=$ **____**
> 3. $n^* =$ **____**
> 4. At 40,000 units, choose **____**. At 500,000 units, choose **____**. Show both totals.

> [!check]- Answer & Why
>
> 1. $5{,}000{,}000 + 8n$. The design bill is paid once, and $8 repeats with each chip.
> 2. $4,800,000 and $32. These are the gap to repay and the amount each unit repays.
> 3. $4{,}800{,}000 / 32 = 150{,}000$ units. Check: both totals equal $6,200,000.
> 4. At 40,000, **ready-made**: $1.8 million against $5.32 million. At 500,000, **custom**: $9 million against $20.2 million. The winner flips because the lines cross between these volumes.

### Boundary Conditions & Failure Modes

The formula assumes two straight lines: one-time costs paid once, and per-unit costs that never change. Check these cases before trusting it.

#### No useful crossing

If one option has both a lower $F$ and a lower $v$, it wins at every volume, and the formula gives a negative number. If the two values of $v$ are equal, the lines are parallel, so just pick the lower $F$.

#### Capacity steps

Suppose one robot can handle only 80,000 boards, and a second arm and holder add $50,000. At 90,000 boards:

- Hand: $2{,}000 + 135{,}000 =$ $137,000
- Robot: $112{,}000 + 27{,}000 =$ $139,000

Hand wins **again**, even though 90,000 is above the first break-even. The robot line has a jump in it. It regains the lead at about 91,700 boards.

#### Redesigns and lost flexibility

If the board's design changes once, the robot needs a new holder and new programming ($17,000), while people need retraining ($1,500). Break-even moves from 50,000 to about **62,900** boards:

$$
\frac{79{,}000 - 3{,}500}{1.20} \approx 62{,}900
$$

So full automation does not always beat keeping people in the process. In April 2018, while Tesla was struggling to raise Model 3 output, chief executive Elon Musk publicly called the company's excessive automation a mistake. A break-even sum takes for granted that the automated line works as planned and can cope with change. Test both assumptions.

#### A smaller chip label is not automatically cheaper

A chip-making process is often named with a nanometer (nm) label. On recent processes this is mainly a generation name, not a measurement of one particular feature, and speed and cost do not improve in proportion to it.

Invented example: an older process costs $2 million one-time and $5 per chip. A newer, smaller-label one costs $20 million and $4. Break-even is **18 million chips**. At 1 million chips, the older process costs $7 million and the newer one $24 million.

#### Other traps

- **Changing per-unit cost:** bulk discounts, faster workers or rejected items bend or shift the lines.
- **Uncertain volume:** calculate at both the low and high forecasts. If the winner changes, the forecast is driving the decision.
- **Money already spent:** if a one-time cost is paid and cannot be recovered, leave it out of a new comparison.
- **Timing:** this simple model ignores interest and the advantage of paying later.

### Exit Check (Unassisted Problem & Transfer)

Try both without looking back.

> [!question] 1. Unassisted problem  
> Testing boards by hand costs $3,000 one-time and $2.00 per board. An automated tester costs $93,000 one-time and $0.50 per board. You expect 45,000 boards.
>
> Derive the break-even volume, say which option wins below and above it, and choose one.

> [!check]- Answer & Why
>
> $$
> 3{,}000 + 2.00n = 93{,}000 + 0.50n \;\Rightarrow\; 1.50n = 90{,}000 \;\Rightarrow\; n^* = 60{,}000
> $$
>
> Below 60,000, hand testing wins. Above it, the automated tester wins. At 45,000, **test by hand**: $93,000 against $115,500, a saving of $22,500. There are not enough boards to repay the tester's extra one-time cost.

> [!question] 2. Transfer  
> A product can use **chiplets** (several small chips joined inside one protective case) or one large custom chip. In this invented case:
>
> - Chiplets: $4 million one-time, $30 per unit
> - Large chip: $12 million one-time, $20 per unit
>
> A pitch says: "The large chip is one-third cheaper per unit, so choose it." Expected sales are 300,000. Do you agree? What if the forecast ranges from 300,000 to 1,200,000?

> [!check]- Answer & Why  
> **Disagree at 300,000.** Break-even is $8{,}000{,}000 / 10 = 800{,}000$ units. At 300,000, chiplets cost $13 million and the large chip $18 million.
>
> The per-unit claim is true but incomplete, because it leaves out the extra $8 million paid up front.
>
> **Across the wider range, the answer is not settled.** At 1,200,000, chiplets cost $40 million and the large chip $36 million. The range crosses break-even, so you need to know how likely high sales are, and how much it would hurt to guess wrong.
>
> These numbers do not show that chiplets are generally cheaper up front or dearer per unit. Each real case needs its own costs.

### Retention Anchors

**Decision triggers**

- "Cheaper per unit!" → Ask: **what is the one-time cost, and how many units?**
- "Automate it!" → Ask: **how often will the product change, and what is the capacity limit?**

**Invariants of the simple model**

- Total $= F + vn$
- All-in cost per unit $= F/n + v$
- Break-even $=$ extra one-time cost $\div$ saving per unit
- Below break-even, low $F$ wins. Above it, low $v$ wins. This applies when there is a real trade-off between the two.

**Error traps**

- Comparing only $v$
- Treating the all-in cost at one volume as true at every volume
- Forgetting that redesigns and extra machines add new one-time costs
- Using yearly volume when the equipment serves several years

**Next:** *A wafer full of dead chips* looks at what a **working** chip really costs, when some of what you pay to make cannot be sold.
