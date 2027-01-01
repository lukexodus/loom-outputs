## Reading curves without calculus

### Advance Organizer

**Goal.** Given a table or graph, say how fast something changes, and tell **steady adding** apart from **steady multiplying**.

**What you already have**

- **ch00.it01:** Metric prefixes let you move between scales, so 1 mm = 1,000 µm = 1,000,000 nm.
- **ch00.it02:** Repeated percentage changes multiply, so +10% twice is ×1.21, not +20%.

**When to use this.** Use it whenever a chip roadmap, factory dashboard or sales pitch shows you numbers changing and invites you to assume what happens next.

**Three ideas**

| Idea | Plain meaning |
| --- | --- |
| **Axes and trend** | The *across* line and *up* line of a graph, and the overall direction of the data (rising, falling, flat, bending) |
| **Slope** | Change per step: how much the *up* value moves for each one step *across* |
| **Logarithmic (log) axis** | An axis where equal distances mean equal *multiplications* instead of equal *additions* |

> [!question] Entry Prediction  
> A chip factory starts a new product. Its **yield** (the percentage of chips started that come out working) is recorded below. These numbers are illustrative.
>
| Month | 0 | 3 | 6 | 9 | 12 |
| --- | --- | --- | --- | --- | --- |
| Yield | 30% | 54% | 69% | 78% | 81% |
>
> Yield is highest at month 12. Is that also when the factory is improving fastest?

> [!check]- Answer & Why  
> **No.** Between months 9 and 12 yield gained only 3 points. Between months 0 and 3 it gained 24. "Highest" describes where you *are*. "Fastest" describes how much you *moved* in a step.

### Conceptual Why + Worked Example 1: the yield curve

**Step 1: Read the axes.** Across is time in months. Up is yield in percent. *Why:* a number means nothing until you know what it counts and per what.

**Step 2: State the trend.** Yield rises, and the rise gets gentler. *Why:* a rough picture first helps you catch arithmetic slips later.

**Step 3: Subtract neighbors, then divide by the step size.** *Why:* subtracting gives the movement, and dividing by the months taken makes stretches of different lengths comparable.

$$
\text{slope}=\frac{\text{later value}-\text{earlier value}}{\text{later time}-\text{earlier time}}
$$

A **percentage point** is the plain subtraction of two percentages. Going from 30% to 54% is +24 points, although as a ratio it is ×1.8 (an 80% increase).

| Months | Change | Slope (points per month) | Ratio (later ÷ earlier) |
| --- | --- | --- | --- |
| 0 → 3 | +24 | 8 | ×1.80 |
| 3 → 6 | +15 | 5 | ×1.28 |
| 6 → 9 | +9 | 3 | ×1.13 |
| 9 → 12 | +3 | 1 | ×1.04 |

**Step 4: Classify.** The changes are not equal, so this is not steady adding. The ratios are not equal, so it is not steady multiplying. It is **leveling off**.

**Step 5: Locate the fastest change.** Look for the steepest piece, not the tallest point.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" font-family="sans-serif" font-size="13" role="img" aria-label="Yield curve: steepest at the start, highest at the end (svg_diagram)">  
<title>Steepest is not highest (svg_diagram)</title>  
<rect width="640" height="360" fill="`#ffffff`" />  
<path d="M70 30V300H610" fill="none" stroke="#333" stroke-width="1.5" />  
<g stroke="#ddd"><path d="M70 235H610M70 170H610M70 105H610M70 40H610" /></g>  
<g fill="#333" text-anchor="end"><text x="62" y="304">0%</text><text x="62" y="239">25%</text><text x="62" y="174">50%</text><text x="62" y="109">75%</text><text x="62" y="44">100%</text></g>  
<g fill="#333" text-anchor="middle"><text x="70" y="318">0</text><text x="200" y="318">3</text><text x="330" y="318">6</text><text x="460" y="318">9</text><text x="590" y="318">12</text><text x="330" y="345">Months since production started (across)</text></g>  
<text x="80" y="24" fill="#333">Yield (up)</text>  
<polyline points="70,222 200,159.6 330,120.6 460,97.2 590,89.4" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<g fill="`#1f5fbf`"><circle cx="70" cy="222" r="4" /><circle cx="200" cy="159.6" r="4" /><circle cx="330" cy="120.6" r="4" /><circle cx="460" cy="97.2" r="4" /><circle cx="590" cy="89.4" r="4" /></g>  
<path d="M70 222H200V159.6" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="5 4" />  
<path d="M460 97.2H590V89.4" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="5 4" />  
<g fill="`#c0392b`"><text x="80" y="242">STEEPEST: +24 points in 3 months</text><text x="590" y="70" text-anchor="end">HIGHEST, but only +3 points in 3 months</text></g>  
</svg>

**Misconception to drop:** *"A curve changes fastest where it is highest."* Height and steepness are separate readings. They sometimes coincide, as in the next example, but you have to check.

### Worked Example 2: the log axis

A **transistor** is a tiny on-off switch on a chip. Suppose one product line's transistor count goes like this (illustrative):

| Year | 0 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| Transistors (billions) | 1 | 2 | 4 | 8 | 16 | 32 |
| Change from previous |  | +1 | +2 | +4 | +8 | +16 |
| Ratio to previous |  | ×2 | ×2 | ×2 | ×2 | ×2 |

**Step 1: Subtract.** The changes grow (+1 up to +16), so this is not steady adding.

**Step 2: Divide.** Every ratio is ×2, so this is **steady multiplying**. After $n$ two-year steps the count is $1 \times 2^n$ billion.

**Step 3: Convert to one year with care.** Doubling every two years is *not* +50% per year. Two equal yearly multipliers must make ×2, and $1.41 \times 1.41 \approx 2$, so it is about +41% per year. This is compounding from ch00.it02.

**Step 4: Plot it two ways.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" font-family="sans-serif" font-size="12" role="img" aria-label="Same doubling data on an ordinary axis and a logarithmic axis (svg_diagram)">  
<title>Same data, two vertical axes (svg_diagram)</title>  
<rect width="640" height="350" fill="`#ffffff`" />  
<g fill="#222" font-size="14" text-anchor="middle"><text x="170" y="20">Ordinary axis: equal gaps ADD 8</text><text x="490" y="20">Log axis: equal gaps MULTIPLY by 2</text></g>  
<g stroke="#ddd"><path d="M50 220H290M50 160H290M50 100H290M50 40H290" /><path d="M370 232H610M370 184H610M370 136H610M370 88H610M370 40H610" /></g>  
<path d="M50 40V280H290M370 40V280H610" fill="none" stroke="#333" stroke-width="1.5" />  
<g fill="#333" text-anchor="end"><text x="42" y="284">0</text><text x="42" y="224">8</text><text x="42" y="164">16</text><text x="42" y="104">24</text><text x="42" y="44">32</text><text x="362" y="284">1</text><text x="362" y="236">2</text><text x="362" y="188">4</text><text x="362" y="140">8</text><text x="362" y="92">16</text><text x="362" y="44">32</text></g>  
<g fill="#333" text-anchor="middle"><text x="50" y="298">0</text><text x="98" y="298">2</text><text x="146" y="298">4</text><text x="194" y="298">6</text><text x="242" y="298">8</text><text x="290" y="298">10</text><text x="370" y="298">0</text><text x="418" y="298">2</text><text x="466" y="298">4</text><text x="514" y="298">6</text><text x="562" y="298">8</text><text x="610" y="298">10</text><text x="170" y="320">Year</text><text x="490" y="320">Year</text><text x="320" y="342">Vertical values: transistors, in billions</text></g>  
<polyline points="50,272.5 98,265 146,250 194,220 242,160 290,40" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<polyline points="370,280 418,232 466,184 514,136 562,88 610,40" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<g fill="`#1f5fbf`"><circle cx="50" cy="272.5" r="4" /><circle cx="98" cy="265" r="4" /><circle cx="146" cy="250" r="4" /><circle cx="194" cy="220" r="4" /><circle cx="242" cy="160" r="4" /><circle cx="290" cy="40" r="4" /><circle cx="370" cy="280" r="4" /><circle cx="418" cy="232" r="4" /><circle cx="466" cy="184" r="4" /><circle cx="514" cy="136" r="4" /><circle cx="562" cy="88" r="4" /><circle cx="610" cy="40" r="4" /></g>  
</svg>

**Misconception to drop:** *"A straight line on a log axis means growth by equal amounts."* It means growth by equal **ratios**. Here the line is perfectly straight while the yearly additions keep getting bigger.

Log axes are often marked 1, 10, 100, 1,000, with each gap meaning ×10. Halfway between 10 and 100 is then about 32, not 55, because $10 \times 3.2 = 32$ and $32 \times 3.2 \approx 100$.

### The procedure in one picture

```mermaid
flowchart TD
  A["1. Read both axes: quantity and units"] --> B["2. Check the gaps: do they add or multiply?"]
  B --> C["3. State the trend"]
  C --> D["4. Over equal steps, subtract and divide neighbors"]
  D --> E{"What stays about the same?"}
  E -->|"Differences"| F["Steady adding: straight on an ordinary axis"]
  E -->|"Ratios"| G["Steady multiplying: straight on a log axis"]
  E -->|"Neither"| H["Say where it is steepest and how it bends"]
  F --> I["5. Stop at the edge of the measured data"]
  G --> I
  H --> I
```

If the steps across are unequal, divide each change by its step length before comparing slopes.

### Faded Example: how many chiplets?

A **chiplet** is one of several small pieces of chip joined inside a single outer case, called the **package**. A company tests building the same product from 1 to 6 chiplets. Smaller pieces mean less good material gets thrown out when one is faulty. More pieces mean more joining steps that can go wrong. **Final yield** is the percentage of finished packages that work (illustrative).

| Chiplets per package | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Final yield | 50% | 64% | 72% | 75% | 73% | 68% |

> [!question] Complete the missing steps
>
> 1. **Axes (done):** across is the number of chiplets; up is final yield in percent.
> 2. **Slopes:** 1→2 is +14 points per added chiplet; 2→3 is +8. **You fill in** 3→4, 4→5 and 5→6.
> 3. **Trend:** ______
> 4. **Where is the rise steepest? Where is the curve highest?** ______
> 5. A pitch says: "The second chiplet gained 14 points, so six chiplets will reach $50 + 5 \times 14 = 120\%$." What two things are wrong?

> [!check]- Answer & Why  
> 2. **+3, −2, −5.** A negative slope means the value is falling.  
> 3. **Rises, flattens, then falls.** There is a hump.  
> 4. **Steepest rise: 1→2. Highest: 4 chiplets.** At the top, the slope is changing from positive to negative.  
> 5. First, the pitch assumes steady adding, but the gains shrink and then reverse. Second, yield cannot exceed 100%. The trade-off is visible in the curve: the benefit of smaller pieces is eventually outweighed by the cost in failed joins. These data favor 4 chiplets for yield; they say nothing about speed or price.

### Boundary Conditions & Failure Modes

#### 1. The across axis may not be a real measurement

Chip generations carry **node names** such as "7 nm" or "3 nm". Today these are product labels, not the measured size of any particular feature on the chip. Look at this illustrative roadmap:

| Node label | "7 nm" | "5 nm" | "3 nm" |
| --- | --- | --- | --- |
| Speed score | 100 | 115 | 129 |
| Price per chip | 100 | 115 | 140 |

The label number fell by 57%, while speed rose 29% and price went *up*. So a smaller label does not promise a chip that is proportionally faster, or cheaper at all. Compare measured speed and price, and treat the label as a name. A "slope per nanometer" here would be meaningless.

#### 2. Jitter can look like a trend

A factory heater should hold 200 °C. Its sensor reports once per second:

| Second | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Reading (°C) | 200.0 | 200.4 | 199.7 | 200.5 | 199.8 | 200.3 |

The one-second slopes are +0.4, −0.7, +0.8, −0.7 and +0.5 °C per second. This wobble is called **sensor noise**. A controller that reacts hard to every slope keeps flipping the heater up and down, and can create real temperature swings while chasing false ones.

Over the whole stretch, the slope is only $(200.3 - 200.0) / 5 = 0.06$ °C per second. A longer step shrinks the effect of jitter on the slope. The catch is that a real, sudden change gets noticed later.

#### 3. A trend holds only where you measured it

A factory automates its assembly tasks in stages (illustrative):

| Share of tasks automated | 0% | 25% | 50% | 75% | 100% |
| --- | --- | --- | --- | --- | --- |
| Good units per hour | 40 | 55 | 64 | 62 | 45 |

Extending the first step's +15 predicts 100 units at full automation. The measured result is 45. In this example the last tasks handed to robots were fiddly ones, such as routing floppy cables, where people adjust more easily. Keeping people for those tasks (**human-in-the-loop** work) beats full automation here, though a different line could give a different curve.

A real case: in 2018, Tesla chief executive Elon Musk publicly called excessive automation at Tesla a mistake, during trouble raising Model 3 output. The table above is not Tesla data.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: unassisted  
> Cameras on an inspection line store this many images per day (illustrative):
>
| Month | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Images | 500 | 600 | 720 | 864 |
>
> Is this steady adding or steady multiplying? What shape would it have on an ordinary axis and on a log axis? If the pattern held, what would month 5 be?

> [!check]- Answer & Why  
> Differences are +100, +120, +144, which are not equal. Ratios are ×1.2 every month, so it is **steady multiplying** (+20% per month). It bends upward on an ordinary axis and is a straight line on a log axis. Month 5 is $864 \times 1.2 \times 1.2 \approx 1{,}244$. Adding 144 twice would give 1,152, which misses the compounding. The forecast depends on the pattern continuing, which the data cannot guarantee.

> [!question] Problem B: a falling line in a pitch  
> A slide shows weekly machine stoppage hours on a log axis marked 1, 2, 4, 8, 16, 32, 64 with equal gaps. The line falls straight through 64, 32, 16 and 8 for weeks 1 to 4. The presenter says, "We remove a steady number of hours each week, so we will soon hit zero." Judge the claim.

> [!check]- Answer & Why  
> The claim is **wrong**. The hours removed were 32, 16 and 8, which shrink each week. The straight line on a log axis shows a steady *ratio*: stoppage is multiplied by ½ each week. If that continued, the next values would be 4 and 2. Repeated halving gets small but does not reach zero.

> [!question] Problem C: transfer to a digital twin  
> A **digital twin** is a computer model of a real machine. A vendor's twin predicts a packaging machine's output. Speed is in items attempted per minute; output is good items per minute (illustrative).
>
| Speed setting | 10 | 20 | 30 | 40 | 50 |
| --- | --- | --- | --- | --- | --- |
| Twin predicts | 10 | 20 | 30 | 40 | 50 |
| Real machine | 10 | 20 | 29 | 33 | 31 |
>
> The vendor says, "Run the twin with finer detail and more often, and it will find the best speed." Compare the slopes and respond.

> [!check]- Answer & Why  
> Per step of 10 in speed, the twin gains +10, +10, +10, +10. The real machine gains +10, +9, +4, −2. The real curve levels off and falls, with the best *tested* setting at 40. The twin's shape suggests it assumes every attempted item comes out good. Running that same wrong rule more often, or in finer detail, repeats the error. Someone has to find the physical cause (for instance, slipping or vibration at high speed, both still to be checked), change the model, and test it against new measurements. A digital twin does not repair a bad underlying model by itself.

### Retention Anchors

**Decision triggers**

| When you see... | Do this |
| --- | --- |
| Any graph | Read both axes and units first |
| Evenly spaced marks like 1, 10, 100 | Treat it as a log axis: gaps multiply |
| "It keeps growing like this" | Subtract *and* divide neighbors, then ask how far the data really go |
| A jumpy signal | Compare slopes over longer stretches before reacting |
| A model's prediction | Set its curve beside real measurements |

**Invariants**

- Equal differences over equal steps mean steady adding.
- Equal ratios over equal steps mean steady multiplying.
- Slope tells you how fast; height tells you how much.

**Error traps**

- A straight line on a log axis is **not** growth by equal amounts.
- The highest point is **not** automatically the fastest-changing one.
- A label such as "3 nm" is **not** a measurement you can do slope arithmetic with.
- More chiplets, more automation or more computing is **not** automatically better. Read the curve.
