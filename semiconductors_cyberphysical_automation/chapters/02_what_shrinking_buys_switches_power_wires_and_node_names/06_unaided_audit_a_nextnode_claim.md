## Unaided: audit a next-node claim

### Advance Organizer

This unit closes a line of ideas about switches, power, wires and node names. You will use them to judge a sentence that appears on many chip roadmaps: **"Our next node is faster, lower power and cheaper."**

You already have three things to build on:

- **Break-even:** a one-time cost is repaid once the gain per unit, times units sold, covers it.
- **Sellable chip cost:** the cost of a good die, plus packaging and testing.
- **Node names:** "3 nm" is a product label, not a measured length on the chip.

This unit adds three tools:

| New tool | Plain meaning |
| --- | --- |
| **Same-power versus same-speed comparison** | Two separate ways of spending a new node's improvement: run faster, or use less power |
| **Cost per transistor** | Cost of a good die divided by the number of transistors on it |
| **One-time design and mask cost** | Money spent before the first chip is sold: engineering the design, plus its **mask set** (custom master patterns the factory needs for that design; how they work comes in Chapter 3) |

> [!question] Entry Prediction  
> A slide says: "Move our chip to the next node: **18% faster**, **30% lower power**, and **cheaper**." The company expects to sell 5 million chips.
>
> 1. Can one chip be 18% faster **and** use 30% less power at the same time?
> 2. Will the move save money at 5 million chips?
>
> Commit to yes or no, with one reason for each.

> [!check]- Answer & Why
>
> 1. **Usually no.** Figures like these normally describe two different settings of the chip. Faster comes from holding the voltage up. Lower power comes from turning it down, which gives up the speed.
> 2. **The slide cannot tell you.** A die can be cheaper to manufacture while the project still loses money, because the one-time cost is spread over too few chips. You need the die cost on both nodes, the extra one-time cost and the sales volume.

---

### Concrete-to-Abstract Model

#### Case 1: one new transistor, two settings

Take an illustrative chip. Its **clock** is the steady tick that paces its work, and its speed is the number of ticks per second. Call the old chip's speed 1.00 and its power 1.00.

The new node's transistors and connections have 15% less capacitance (0.85 of the old value), so there is less charge to move on each switch. Two relations you know decide what happens:

- Speed is one over the switching delay, so it follows $I \div (C \times V)$.
- Switching power follows $C \times V^2 \times \text{speed}$.

The designer chooses the supply voltage $V$:

| Setting (old = 1.00) | $C$ | $V$ | Current $I$ | Speed | Power |
| --- | --- | --- | --- | --- | --- |
| Old chip | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| New, voltage kept | 0.85 | 1.00 | 1.00 | **1.18** | 1.00 |
| New, voltage lowered | 0.85 | 0.91 | 0.77 | 1.00 | **0.70** |

Why does a 9% voltage cut remove 23% of the current? A transistor's drive current depends on how far the voltage sits *above* its switch-on point. That margin is smaller than the whole voltage, so trimming the supply takes a bigger bite out of it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 360" role="img" aria-label="Power against speed. The new chip's settings lie on a curve from same speed with 0.70 power to 1.18 speed with same power. The point with both gains lies off the curve.">  
<title>Speed and power settings of one new chip (svg_diagram)</title>  
<text x="310" y="18" text-anchor="middle" font-size="14" fill="currentColor">One new chip, many settings (svg_diagram)</text>  
<line x1="70" y1="300" x2="600" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="300" x2="70" y2="35" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="92" x2="496" y2="92" stroke="currentColor" stroke-dasharray="3 5" opacity="0.4" />  
<line x1="163" y1="248" x2="496" y2="248" stroke="currentColor" stroke-dasharray="3 5" opacity="0.4" />  
<line x1="163" y1="300" x2="163" y2="92" stroke="currentColor" stroke-dasharray="3 5" opacity="0.4" />  
<line x1="496" y1="300" x2="496" y2="92" stroke="currentColor" stroke-dasharray="3 5" opacity="0.4" />  
<path d="M163,248 Q345,190 496,92" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<circle cx="163" cy="92" r="6" fill="currentColor" />  
<circle cx="163" cy="248" r="6" fill="`#2f7ed8`" />  
<circle cx="496" cy="92" r="6" fill="`#2f7ed8`" />  
<circle cx="320" cy="188" r="5" fill="`#2f7ed8`" />  
<path d="M489,241 L503,255 M503,241 L489,255" stroke="`#d9534f`" stroke-width="3" />  
<text x="172" y="82" font-size="13" fill="currentColor">Old chip</text>  
<text x="496" y="70" text-anchor="middle" font-size="13" fill="currentColor">Same power, 18% faster</text>  
<text x="172" y="270" font-size="13" fill="currentColor">Same speed, 30% less power</text>  
<text x="332" y="204" font-size="13" fill="currentColor">Mix: part of each</text>  
<text x="496" y="278" text-anchor="middle" font-size="13" fill="`#d9534f`">Both in full: off the curve</text>  
<text x="63" y="96" text-anchor="end" font-size="12" fill="currentColor">1.00</text>  
<text x="63" y="252" text-anchor="end" font-size="12" fill="currentColor">0.70</text>  
<text x="163" y="316" text-anchor="middle" font-size="12" fill="currentColor">1.00</text>  
<text x="496" y="316" text-anchor="middle" font-size="12" fill="currentColor">1.18</text>  
<text x="330" y="345" text-anchor="middle" font-size="13" fill="currentColor">Speed</text>  
<text x="22" y="170" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 22 170)">Power</text>  
</svg>

The blue curve is what you can actually buy. A middle setting gives roughly 8% faster **and** 18% less power. You can have some of both, but not the full amount of both.

Real announcements follow this pattern. TSMC, a large contract chipmaker, states that its A14 process offers up to a 15% speed improvement at the same power, or up to a 30% power reduction at the same speed compared with its N2 process. The important word is **or**. [cld.tsmc.com](https://www.cld.tsmc.com/english/dedicatedFoundry/technology/platform_HPC_tech_advancedTech)

#### Case 2: the money side

The new node usually changes several costs at once: each wafer costs more, different circuit types shrink by different amounts, and the design and mask bill rises. So "cheaper" has to be calculated, using this path.

```mermaid
flowchart TD
    A["Claim: faster, lower power, cheaper"] --> B["Split speed and power<br/>Same-power OR same-speed?"]
    B --> C["New die area<br/>Shrink each circuit type separately"]
    C --> D["Cost per good die<br/>Wafer price, gross dies, yield"]
    D --> E["Gain per chip =<br/>die cost saved + extra selling price"]
    E --> F{"Is gain per chip above zero?"}
    F -->|No| G["No sales volume repays it"]
    F -->|Yes| H["Break-even volume =<br/>extra one-time cost / gain per chip"]
    H --> I{"Are realistic sales above it?"}
    I -->|No| J["Project loses money"]
    I -->|Yes| K["Project repays the move"]
```

**The rule that always holds:**

$$
\text{break-even volume} = \frac{\text{extra one-time cost}}{\text{gain per chip}}
$$

It applies only when the gain per chip is positive.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a logic-heavy chip

A company is designing a **new** product and can build it on either node. All figures are illustrative. Packaging and test costs are assumed equal on both, so they cancel.

| Input | Old node | New node |
| --- | --- | --- |
| Die area | 100 mm² | to be found |
| Wafer price (300 mm wafer) | $10,000 | $14,000 |
| Defect density $D$ | 0.1 per cm² | 0.1 per cm² |
| Design and mask cost | $60 million | $210 million |

On the old die, 80% of the area is logic, 15% is on-chip memory and 5% is analog. On the new node their areas multiply by 0.55, 0.90 and 1.00.

**Step 1: new die area.** Shrink each part separately, *because one headline density number does not apply to every circuit type.*

$$
100 \times (0.80 \times 0.55 + 0.15 \times 0.90 + 0.05 \times 1.00) = 62.5 \text{ mm}^2
$$

**Step 2: gross dies.** Use the area of the wafer divided by die area $A$, minus edge loss, *because partial dies at the rim are unusable.* With radius $r = 150$ mm and diameter $d = 300$ mm:

$$
\text{gross} \approx \frac{\pi r^2}{A} - \frac{\pi d}{\sqrt{2A}}
$$

This gives 640 dies on the old node and 1,046 on the new.

**Step 3: yield**, $e^{-D \times A}$ with $A$ in cm², *because a smaller die is a smaller target.*

- Old: $e^{-0.1 \times 1.00} = 0.905$, so 579 good dies.
- New: $e^{-0.1 \times 0.625} = 0.939$, so 982 good dies.

**Step 4: cost per good die.**

- Old: $\$10{,}000 \div 579 = \$17.27$
- New: $\$14{,}000 \div 982 = \$14.26$

**Step 5: cost per transistor.** The design has the same transistor count on both, *so the ratio of die costs is the ratio of costs per transistor*: $14.26 \div 17.27 = 0.83$. That is 17% cheaper, even though the die is 37.5% smaller, because the wafer costs 40% more.

**Step 6: break-even volume.**

$$
\frac{\$210\text{M} - \$60\text{M}}{\$17.27 - \$14.26} \approx 50 \text{ million chips}
$$

**Step 7: check against volume** by adding each chip's share of the one-time cost.

| Chips sold | Old: die + share | New: die + share | Cheaper choice |
| --- | --- | --- | --- |
| 5 million | $17.27 + $12.00 = $29.27 | $14.26 + $42.00 = $56.26 | Old, by far |
| 50 million | $17.27 + $1.20 = $18.47 | $14.26 + $4.20 = $18.46 | About equal |
| 100 million | $17.27 + $0.60 = $17.87 | $14.26 + $2.10 = $16.36 | New |

#### Stress test: the yield curve is not there yet

Suppose the new node launches with $D = 0.3$ while the old, mature node stays at 0.1.

- New yield falls to $e^{-0.1875} = 0.829$, giving 867 good dies.
- Die cost rises to $16.15.
- The saving shrinks from $3.01 to $1.12.
- Break-even jumps from 50 million to about **134 million** chips.

The one-time cost did not change. A thinner saving per chip needs far more chips to repay it, so always ask which defect density a "cheaper" claim assumes.

#### Faded example: your turn

Use the same nodes, prices and mature $D = 0.1$. This chip is 40% logic, 35% memory and 25% analog on its 100 mm² old die.

**Step 1 (done):** new area $= 40 \times 0.55 + 35 \times 0.90 + 25 \times 1.00 = 78.5$ mm².

**Step 2 (done):** gross dies = 825.

> [!question] Complete steps 3 to 6  
> 3. Find the yield and the number of good dies.  
> 4. Find the new cost per good die and compare cost per transistor with the old node's $17.27 die.  
> 5. Find the break-even volume, if one exists.  
> 6. The lower-power setting lets the company charge $2.00 more per chip. Now find the break-even volume.

> [!check]- Answer & Why  
> 3. $e^{-0.0785} = 0.9245$, and $825 \times 0.9245$ gives **762 good dies**.  
> 4. $\$14{,}000 \div 762 = \$18.37$. Cost per transistor is $18.37 \div 17.27 = 1.06$, so **6% more expensive**. The die shrank only 21.5%, which is not enough to offset a 40% dearer wafer.  
> 5. **None exists.** The gain per chip is $-\$1.10$, so each extra sale adds to the loss. The formula would give a negative volume, which means "never".  
> 6. Gain per chip is $\$2.00 - \$1.10 = \$0.90$. Break-even is $\$150\text{M} \div 0.90 \approx$ **167 million chips**. The move can now pay off, but only because customers pay for the power saving.

#### Misconception repair

**"I get the full speed gain and the full power gain."** The full speed figure needs the voltage kept up. The full power figure needs it turned down. One transistor cannot be at both settings at the same moment. Ask: *"At what voltage and speed was each number measured?"*

**"A newer node is cheaper per chip at any volume."** It fails in two ways. At low volume, the one-time cost swamps the die saving (5 million chips in the table). For some chips, the die itself costs more, so no volume helps (the faded example).

**"A smaller nanometer number means proportionally faster and cheaper."** If "3 nm to 2 nm" described real lengths, density would rise by about $(3/2)^2 = 2.25$ times. For N2 against the earlier 3 nm-class process N3E, TSMC's published figures are a 10% to 15% performance improvement, a 25% to 30% power reduction, and a 15% increase in transistor density, again with speed and power as alternative ways of using the node. Read the published figures, not the name. [tomshardware](https://www.tomshardware.com/tech-industry/tsmcs-2nm-n2-process-node-enters-production-this-year-a16-and-n2p-arriving-next-year)

---

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] 1. Explain the cause  
> A colleague says: "Lower the voltage to get the 30% power saving, and keep the clock at the 18% faster setting." Explain, link by link, why this fails.

> [!check]- Answer & Why  
> Lower voltage leaves a smaller margin above the transistor's switch-on point. The drive current therefore falls, by more in proportion than the voltage. Charging the same capacitance with that current takes longer, so the switching delay grows. The clock cannot tick faster than the switches can finish, so the 18% speed gain is lost.
>
> The power saving and the speed gain both draw on the same capacitance improvement, and the voltage setting decides where it goes.

> [!question] 2. Audit an unseen pitch  
> A security-camera maker hears: **"The next node gives 20% faster, 35% lower power, 1.8 times denser logic, and cheaper chips."**
>
> - The old die is 90 mm²: half logic, half memory and analog. Assume only the logic shrinks.
> - Old node: $9,800 per wafer, 653 good dies.
> - New node: $12,100 per wafer, 867 good dies (for the new die size, at mature yield).
> - Moving costs an extra $40 million in design and masks.
> - Forecast sales are 5 million chips, at an unchanged selling price.
>
> Give a verdict on each part of the claim, find the break-even volume and name one missing assumption.

> [!check]- Answer & Why  
> **Speed and power:** treat them as "20% faster **or** 35% less power" unless the vendor shows both measured at one setting.
>
> **Density:** the new area is $45 \div 1.8 + 45 = 70$ mm². The chip shrinks by $90 \div 70 = 1.29$ times, not 1.8, because only half of it benefits.
>
> **Die cost:** old is $9{,}800 \div 653 = \$15.01$. New is $12{,}100 \div 867 = \$13.96$. The saving is $1.05 per chip, and cost per transistor is about 7% lower.
>
> **Break-even:** $\$40\text{M} \div \$1.05 \approx$ **38 million chips**.
>
> **At 5 million chips:** the savings total about $5.3 million against $40 million spent, a shortfall of about **$35 million**. "Cheaper to manufacture each die" is true, but "cheaper for this company" is false.
>
> **Missing assumptions (any one):** the defect density at launch (mature yield is optimistic); the voltage, circuit and baseline behind the speed and power figures; whether lower power would let the maker charge more.

---

### Retention Anchors

**Core primitives**

- **Same power or same speed:** two settings of one improvement.
- **Cost per transistor:** cost per good die divided by transistor count.
- **Extra one-time cost:** what must be repaid by gain per chip.

**Causal edges**

- Lower voltage → less power, but less current → longer delay.
- Dearer wafer, or weak shrink of memory and analog → saving shrinks or turns negative.
- Higher defect density → fewer good dies → higher break-even volume.
- Smaller gain per chip → more chips needed to repay the move.

**Boundary conditions**

- The speed-power table is a simplified model. It ignores leakage power and wire delay, either of which can change the real gains.
- If the old design already exists and is paid for, the *whole* new design and mask bill is extra. In the worked example, break-even would rise from about 50 million to about 70 million chips.
- A move can be justified by higher selling price even when dies cost more, if the gain per chip stays positive and sales are large enough.

**One-line audit:** *Which setting, which die, which yield, how many chips?*
