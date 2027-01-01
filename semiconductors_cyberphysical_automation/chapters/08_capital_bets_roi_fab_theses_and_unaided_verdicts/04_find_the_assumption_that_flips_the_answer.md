## Find the assumption that flips the answer

### Advance Organizer

**Goal.** Take a chip or factory money pitch, find which assumptions matter most, and find where its net present value (NPV) crosses zero. NPV is today's value of all future cash minus what you pay. Above zero, the plan beats your required return.

**Use this when** a plan's answer rests on numbers nobody has measured yet.

**Three refreshers**

- **A model is a simplified stand-in:** it keeps some mechanisms, drops others, and can be trusted only where the kept ones dominate.
- **A dollar later is worth less:** at a 10% discount rate, divide cash arriving in year $t$ by $1.10^t$.
- **Idle capital is expensive:** a fab (chip factory) has large costs that continue while its tools sit empty.

**Where plans break.** You have met each of these failures. Here they become inputs to a money model.

| What happens on the floor | Model input it can damage |
| --- | --- |
| The yield curve stalls because a design-related defect does not fade with practice | Die yield, ramp date (when volume selling starts) |
| A product built from chiplets (small dies sharing one package) runs short of one part | Sales volume |
| A controller chases random sensor noise and pushes wafers off target | Die yield |
| A highly automated line meets more product variety than it was built for | Uptime, running cost |

### The pitch

All numbers in this unit are invented for practice.

> "Spend $1,000 million today on a chip line. It sells for 5 years. NPV is positive and it pays back in under 4 years."

| Input | Base case (the pitch's own guess) |
| --- | --- |
| Line capacity if tools never stopped | 125,000 wafers per year |
| Uptime (share of time the tools work) | 80% |
| Utilization (share of working time loaded with wafers) | 80% |
| Gross dies per wafer | 500 |
| Die yield | 80% |
| Price per good die | $20 |
| Running cost per wafer processed | $2,000 |
| Fixed running cost | $200 million per year |
| Ramp | Selling from the start of year 1 |

The base case gives 80,000 wafers and 32 million good dies per year. Revenue is $640 million. Subtract $160 million of wafer cost and $200 million of fixed cost, leaving **$280 million** of yearly net cash.

The five yearly discount factors (0.909, 0.826, 0.751, 0.683, 0.621) add to 3.790, so:

$$
\text{NPV} = -1000 + 280 \times 3.790 = +61 \text{ million}
$$

> [!question] Entry Prediction  
> The team tests two small misses separately. Yield of 79% instead of 80% leaves NPV positive (+31 million). A price of $19.60 instead of $20 also leaves it positive (+13 million). The team concludes that small misses are safe.
>
> What is NPV if **both** happen? Predict the sign before calculating.

> [!check]- Answer & Why  
> **About −17 million.** Good dies fall to 31.6 million and revenue to $619 million. Yearly cash is $619 - 160 - 200 = 259$ million, and $-1000 + 259 \times 3.790 = -17$.
>
> Each miss used part of the same cushion. Passing two tests separately does not mean passing them together.

### Conceptual Why + Worked Example

A spreadsheet turns assumptions into an answer. More rows and more decimals do not make the assumptions truer. A 5,000-row model that assumes 80% yield is still wrong if the line delivers 70%.

So ask a different question from "what is the NPV?" Ask **"what would have to be true for the NPV to be below zero, and could that happen?"**

The procedure has five steps:

1. Build the smallest model that links each input to NPV.
2. Vary one input at a time and rank the effects.
3. Find each flip point (the input value where NPV equals zero).
4. Move linked inputs together.
5. Name the assumption that can sink the plan.

Step 1 is done above. Notice that no nanometer label appears in it. A node name is a product label, so it enters the money only through measured things such as dies per wafer, yield, wafer cost and price.

Suppose a "smaller" process gave 650 gross dies instead of 500, at 65% yield and $4,000 per wafer. Wafer running cost per good die would rise from $5.00 to about $9.47. A smaller label does not promise a proportionally faster or cheaper chip.

#### Step 2: one input at a time

**One-input-at-a-time sensitivity** means changing a single input to a believable low and high value, holding all others at base, and recalculating NPV. The distance between the two results is that input's **swing**.

*Why hold the others still?* Any change in NPV then has only one possible source.

| Input | Low → high tested | Why this range (assumed) | NPV, millions | Swing |
| --- | --- | --- | --- | --- |
| Utilization | 65% → 90% | Orders are only forecast | −280 → +289 | 569 |
| Price | $17 → $21 | Prices more likely to fall than rise | −303 → +183 | 485 |
| Die yield | 70% → 85% | Trial production shows 72% | −242 → +213 | 455 |
| Ramp | 1 year late → on time | No volume production yet | −375 → +61 | 436 |
| Uptime | 75% → 85% | Same tools run in volume elsewhere | −53 → +175 | 227 |

For the late ramp, year 1 has no sales or wafer cost, but the $200 million fixed cost is still paid. The market closes after year 5, so the lost year is not recovered.

**Ranked swing chart (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="100%" role="img">  
<title>Ranked swing chart (svg_diagram): net present value range for each input</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="300" y="20">Loses money</text>  
<text x="430" y="20">Makes money</text>  
<text x="8" y="54">Utilization 65–90%</text>  
<rect x="230.6" y="40" width="188" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="40" width="194" height="20" fill="`#2f8f7a`" />  
<text x="8" y="86">Price 17–21</text>  
<rect x="215.1" y="72" width="203.5" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="72" width="122.8" height="20" fill="`#2f8f7a`" />  
<text x="8" y="118">Die yield 70–85%</text>  
<rect x="256.1" y="104" width="162.5" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="104" width="143" height="20" fill="`#2f8f7a`" />  
<text x="8" y="150">Ramp 0–1 year late</text>  
<rect x="166.8" y="136" width="251.8" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="136" width="40.9" height="20" fill="`#2f8f7a`" />  
<text x="8" y="182">Uptime 75–85%</text>  
<rect x="383" y="168" width="35.6" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="168" width="117.4" height="20" fill="`#2f8f7a`" />  
<line x1="418.6" y1="28" x2="418.6" y2="196" stroke="currentColor" stroke-width="2" />  
<line x1="459.5" y1="32" x2="459.5" y2="196" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<text x="217" y="210" text-anchor="middle">−300</text>  
<text x="418.6" y="210" text-anchor="middle">0</text>  
<text x="620" y="210" text-anchor="end">+300</text>  
<text x="150" y="230">NPV, millions (solid line: zero; dashed line: base case)</text>  
</g>  
</svg>

Every bar crosses zero. The ranking depends on the ranges you chose, so a narrow range can make a dangerous input look harmless.

#### Step 3: find the flip points

*Why?* A flip point needs no guess about the range. It shows how much room the plan has.

NPV is zero when yearly cash equals $1000 \div 3.790 = 263.9$ million. The pitch has only about $16 million per year of cushion. For yield:

$$
800 \times Y - 160 - 200 = 263.9 \quad\Rightarrow\quad Y = 0.780
$$

Here 800 is the revenue in millions at 100% yield.

| Input | Base | Flip point | Room before NPV is negative |
| --- | --- | --- | --- |
| Price | $20 | $19.50 | 2.5% lower |
| Die yield | 80% | 78.0% | 2 points |
| Utilization | 80% | 77.3% | 2.7 points |
| Uptime | 80% | 77.3% | 2.7 points |
| Ramp | On time | About 7 weeks late | About 7 weeks |

The ramp figure assumes year-1 sales and wafer cost are lost evenly with each week of delay.

#### Step 4: move linked inputs together

Real inputs often share a cause. Suppose yield learning is slow. The ramp slips, competitors ship first, and customers buy elsewhere.

```mermaid
flowchart LR
    S["Shared cause: slow yield learning"] --> R["Ramp slips"]
    S --> Y["Lower die yield"]
    R --> P["Lower price"]
    R --> U["Lower utilization"]
    A["Uptime"] --> W["Wafers per year"]
    U --> W
    W --> G["Good dies per year"]
    Y --> G
    G --> V["Revenue"]
    P --> V
    V --> C["Yearly net cash"]
    W --> K["Wafer running cost"]
    K --> C
    F["Fixed running cost"] --> C
    R --> C
    C --> N["Net present value"]
    B["Build cost"] --> N
```

A **linked-input scenario** is one consistent story in which a named cause moves several inputs at once.

| Input | Base | Slow-learning scenario | Causal reason |
| --- | --- | --- | --- |
| Ramp | On time | 1 year late | Process not ready |
| Yield, years 2–5 | 80% | 70% | Learning still behind |
| Price | $20 | $18 | Competitors arrived first |
| Utilization | 80% | 70% | Customers moved elsewhere |
| Uptime | 80% | 80% | No link argued, so unchanged |

In years 2 to 5, the line runs 70,000 wafers and makes 24.5 million good dies. Yearly cash is $441 - 140 - 200 = 101$ million. Year 1 is −200 million.

$$
\text{NPV} = -1000 - 200(0.909) + 101(3.790 - 0.909) = -891 \text{ million}
$$

That is far below any single bar. Recalculate the whole model rather than adding swings, because inputs multiply each other. Adding the four separate losses would give about −1,148 million, which is also wrong.

**Linking changes the odds too.** Give each of the four bad inputs a 1-in-5 chance. If they were independent, all four would occur with chance $0.2^4$, or 16 in 10,000. If one 1-in-5 cause drives all four, the chance is 2,000 in 10,000.

#### Step 5: name the assumption that can sink the plan

A **thesis-killing assumption** is one whose believable failure, along with whatever it drags with it, pushes NPV below zero. A thesis here means the argument for spending the money. Check two things: how little room there is, and how weak the support is.

Here it is: **"yield learning will reach 80% in time for volume selling in year 1."**

- The room is tiny: 2 yield points or about 7 weeks.
- The support is weak: trial production shows 72%. Under the simple exponential yield model, reaching 80% means cutting defect density by about one third at the same die size.
- The failure spreads into price and utilization.

Utilization has the widest bar, but much of its downside can follow from this same assumption. The widest bar alone does not identify the root risk.

### Faded Example

You chose a package for a product brief earlier. Now test whether a chiplet choice survives the money.

**Pitch:** spend $300 million on an assembly line. It sells for 4 years at a 10% discount rate (factors add to 3.169).

- It starts 1,000,000 packages per year, each carrying five chiplets on a silicon interposer (a slab of silicon carrying the wiring between them).
- Assembly yield is 90%, and the price is $400 per good package.
- Each package started costs $220. Fixed running cost is $40 million per year.

**Step 1 (done for you).** Good packages number 900,000. Yearly cash is $360 - 220 - 40 = 100$ million, so $\text{NPV} = -300 + 100 \times 3.169 = +17$ million.

> [!question] Step 2: your turn  
> At what assembly yield does NPV reach zero?

> [!check]- Answer & Why  
> Required yearly cash is $300 \div 3.169 = 94.7$ million. Then $400 \times Y - 220 - 40 = 94.7$, so $Y = 0.887$, or **88.7%**.
>
> The room is only 1.3 points. Assembly yield compounds: 90% is about $0.979^5$. If each attachment succeeds 97% of the time instead of 97.9%, package yield is $0.97^5 = 85.9\%$, well past the flip point.

> [!question] Step 3: your turn  
> The interposer supplier falls short. Starts drop to 850,000. A hastily added second supplier lowers assembly yield to 88%. Price is unchanged. Find NPV.

> [!check]- Answer & Why  
> Good packages are $850{,}000 \times 0.88 = 748{,}000$. Revenue is $299.2 million and package cost is $0.85 \times 220 = 187$ million.
>
> Yearly cash is $299.2 - 187 - 40 = 72.2$ million, so NPV is about **−71 million**.
>
> Both inputs move because one shortage causes both: fewer parts, then a substitute part that assembles less well.

> [!question] Step 4: your turn  
> State the thesis-killing assumption in one sentence, and say why.

> [!check]- Answer & Why  
> "The qualified interposer supplier will deliver enough for 1,000,000 starts."
>
> Supply is capped by the scarcest input. Starts of 850,000 alone give about −50 million, and the replacement supplier adds a yield loss. Good dies and a proven assembly step cannot make up for missing interposers. In a real case, you would check what firm supply commitment supports this number.

### Boundary Conditions & Failure Modes

| When the method misleads | Why | What to do |
| --- | --- | --- |
| A mechanism is missing from the model | Changing inputs cannot reveal an effect the model does not contain | Ask what physical or market effect could act that no input represents |
| Ranges are chosen to be comfortable | Swings shrink and the ranking changes | Give a reason for each end and report flip points |
| A limit switches on | If tools are the bottleneck, extra orders add no sales | Recheck the binding constraint in every scenario |
| Definitions overlap | Some reports already include uptime inside utilization | Read the definition so downtime is not counted twice |
| Every worst value is stacked together | A pile of bad numbers may not be a believable story | Move an input only when you can name the causal link |
| The cash model is too thin | This one omits taxes, resale value and later extra spending | Add them if they could move NPV across zero; depreciation matters here through its effect on tax |

**Digital twins.** A pitch may say, "Our digital twin removes ramp risk." A digital twin is a model updated by live data. If it lacks a heating effect that shifts the pattern, calibration can adjust other settings until old data fit. Its predictions may still fail under new conditions.

Keep the ramp and yield ranges wide until the twin has been validated on conditions it was not tuned on. Live data does not repair bad underlying physics by itself.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: factory automation  
> Compare two designs over 5 years at 10% (factors add to 3.790). Both options are measured against today's manual line. Money is in millions. Each hour of unplanned stoppage costs $6,000.
>
|  | Full automation | Hybrid (people handle exceptions) |
| --- | --- | --- |
| Up-front cost | 12 | 6 |
| Yearly labor saving | 5.0 | 2.8 |
| Yearly added upkeep | 1.0 | 0.5 |
| Added stoppage hours per year | 40 | 30 |
>
> If product variety widens, full automation gets upkeep of 1.6 and 200 stoppage hours. Hybrid gets upkeep of 0.6 and 60 hours.
>
> (a) Find both base NPVs. (b) Find the stoppage-hour flip point for full automation. (c) Find both NPVs under wider variety. (d) Name the thesis-killing assumption for full automation.

> [!check]- Answer & Why  
> **(a)** Full: cash is $5.0 - 1.0 - 0.24 = 3.76$, so NPV is **+2.25**. Hybrid: cash is $2.8 - 0.5 - 0.18 = 2.12$, so NPV is **+2.03**. Full automation leads slightly.
>
> **(b)** Required cash is $12 \div 3.790 = 3.166$. Stoppage cost can be $5.0 - 1.0 - 3.166 = 0.834$ million, or about **139 hours**, with upkeep held at base.
>
> **(c)** Full: cash is $5.0 - 1.6 - 1.2 = 2.2$, so NPV is **−3.66**. Hybrid: cash is $2.8 - 0.6 - 0.36 = 1.84$, so NPV is **+0.97**.
>
> **(d)** "Product variety will stay narrow." One cause raises both upkeep and stoppages. Full automation wins only under some conditions; people handling exceptions can be worth more than the extra labor saving. Keeping those people practiced also matters if they are to take over when the system fails.

> [!question] Transfer: a lithography bottleneck  
> A line runs 80,000 wafers per year, with 500 gross dies, 80% yield, a $20 die price and $2,000 running cost per wafer. Exposure is the bottleneck step.
>
> A pitch says: "Lower the exposure dose and get 20% more wafers. It costs nothing up front."
>
> What yield makes the change break even? Which two assumptions would you test?

> [!check]- Answer & Why  
> Today, cash before fixed cost is $80{,}000 \times (500 \times 0.80 \times 20 - 2{,}000) = 480$ million dollars.
>
> At 96,000 wafers, break-even requires $96{,}000 \times (10{,}000Y - 2{,}000) = 480{,}000{,}000$, so $Y = 0.70$.
>
> **Test 1: yield stays above 70%.** A lower dose means fewer photons, more random variation and possibly more stochastic defects. Speed and yield are linked, so varying throughput alone overstates the case.
>
> **Test 2: all 96,000 wafers can be finished and sold.** Another step may become the bottleneck, or orders may stop at 80,000. With no extra sales, any yield loss simply reduces cash.
>
> Either can kill the pitch. Which is more urgent depends on the support for each.

### Retention Anchors

**Decision triggers**

- When a pitch gives one NPV, ask where it crosses zero.
- When two inputs could share a cause, move them together.
- When an input has little room and weak support, examine it as a possible thesis-killer.

**Invariants**

- A swing is only as sensible as the range behind it.
- A flip point is calculated with stated values for every other input.
- A linked scenario needs a causal reason for each change.

**Common traps**

- Treating a detailed spreadsheet as an accurate forecast.
- Assuming that separate tests cover combined failures.
- Adding swings instead of rerunning the model.
- Letting a node name, automation level or digital twin stand in for measured performance.

The compact habit is **vary, rank, flip, link, name**. The next unit asks you to apply it to a fab investment thesis without help.
