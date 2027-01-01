## Rooftop Solar, Net Metering and the Cost Shift

### Advance Organizer

Two papers land on a utility commissioner's desk. One is a **duck-curve chart**, which plots net load (demand minus solar output). It sags at midday, when solar floods the grid and some output may be curtailed, then climbs steeply in the evening. The other is a **rate-case filing** that asks for a higher price per kilowatt-hour (kWh), partly because homes with rooftop solar are buying less.

This unit connects the two. You have studied the physics, the grid, the value of power at different hours and the way utilities are paid. Here they meet in one question: **when a home is credited for its solar power, who gains and who pays?**

Four ideas you will reuse:

- **Stocks and feedback (ch00.it05):** a reinforcing loop amplifies a change, and a balancing loop pushes back against it.
- **Same cost, different worth (ch06.it05):** two sources with the same levelized cost can be worth different amounts because they deliver at different hours.
- **Rate-case lag (ch07.it07):** between rate cases the price stays fixed, so lower sales cost the utility money unless its revenue is decoupled from sales.
- **Peaks and price signals (ch08.it02):** an hourly price can signal when supplying power is costly.

> [!question] Entry Prediction  
> A home's panels produce exactly as many kWh in a year as the home uses. Each kWh it sends to the grid cancels one kWh it takes from the grid. There is no fixed monthly charge.
>
> What does this home pay for the year? Could its neighbors' bills change? Commit to an answer.

> [!check]- Answer & Why  
> It pays **zero**. Its neighbors' bills can go up, go down or stay the same. That depends on whether the home's lost payment is bigger or smaller than the costs the utility no longer has to pay. In the common case worked below, the neighbors pay more.

---

### Intuition to Formalism

#### Concrete: one sunny day at one house

A solar home does two things with the grid. It **imports** (takes power in) when its panels make less than it needs. It **exports** (sends power out) when they make more.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Hourly home demand and solar output showing midday export and evening import (svg_diagram)">  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="`#111111`">One solar home, one sunny day (svg_diagram, illustrative)</text>  
<polygon points="235.7,206.6 244,188.5 267,139 290,100.5 336,67.5 382,100.5 405,139 428,188.5 432.6,198.4 405,221.5 336,227 267,221.5" fill="`#f6c453`" opacity="0.6" />  
<polygon points="432.6,198.4 451,183 497,139 543,166.5 612,227 612,260 474,260 451,238" fill="`#7fb2e5`" opacity="0.6" />  
<polygon points="60,232.5 129,238 198,221.5 221,199.5 235.7,206.6 221,238 198,260 60,260" fill="`#7fb2e5`" opacity="0.6" />  
<line x1="60" y1="260" x2="612" y2="260" stroke="`#333333`" />  
<line x1="60" y1="260" x2="60" y2="40" stroke="`#333333`" />  
<polyline points="60,232.5 129,238 198,221.5 221,199.5 267,221.5 336,227 405,221.5 451,183 497,139 543,166.5 612,227" fill="none" stroke="`#1f4e8c`" stroke-width="3" />  
<polyline points="198,260 221,238 244,188.5 267,139 290,100.5 336,67.5 382,100.5 405,139 428,188.5 451,238 474,260" fill="none" stroke="`#b86e00`" stroke-width="3" stroke-dasharray="7 4" />  
<text x="336" y="155" text-anchor="middle" font-size="13" fill="`#111111`">EXPORT</text>  
<text x="525" y="225" text-anchor="middle" font-size="13" fill="`#111111`">IMPORT</text>  
<text x="125" y="253" text-anchor="middle" font-size="12" fill="`#111111`">IMPORT</text>  
<text x="497" y="128" text-anchor="middle" font-size="12" fill="`#1f4e8c`">home demand (solid)</text>  
<text x="395" y="62" text-anchor="middle" font-size="12" fill="`#8a5200`">solar output (dashed)</text>  
<text x="52" y="264" text-anchor="end" font-size="11" fill="`#111111`">0</text>  
<text x="52" y="154" text-anchor="end" font-size="11" fill="`#111111`">2 kW</text>  
<text x="52" y="44" text-anchor="end" font-size="11" fill="`#111111`">4 kW</text>  
<text x="60" y="277" text-anchor="middle" font-size="11" fill="`#111111`">00:00</text>  
<text x="198" y="277" text-anchor="middle" font-size="11" fill="`#111111`">06:00</text>  
<text x="336" y="277" text-anchor="middle" font-size="11" fill="`#111111`">12:00</text>  
<text x="474" y="277" text-anchor="middle" font-size="11" fill="`#111111`">18:00</text>  
<text x="612" y="277" text-anchor="middle" font-size="11" fill="`#111111`">24:00</text>  
<text x="320" y="305" text-anchor="middle" font-size="12" fill="`#111111`">The evening peak arrives after the panels have stopped producing.</text>  
</svg>

**Net metering** is a billing rule under which each exported kWh cancels one imported kWh. The home is billed only for the difference. In effect, an export earns the full **retail rate**, the price a household pays per kWh. Real programs differ in how long credits carry over and how any yearly surplus is paid. We net over one year.

#### Representational: a small rate-case filing

A town utility serves 1,000 identical homes, each using 6,000 kWh a year. All numbers here are invented for teaching.

| Filing line | How it is found | Per year |
| --- | --- | --- |
| Network costs (wires, transformers, upkeep, depreciation, return on rate base) | Do not change with kWh sold this year | $540,000 |
| Midday energy | 1,000 × 2,000 kWh × $0.05 | $100,000 |
| Energy at other hours | 1,000 × 4,000 kWh × $0.11 | $440,000 |
| **Revenue requirement** | Sum | **$1,080,000** |
| **Rate** | $1,080,000 ÷ 6,000,000 kWh | **$0.18/kWh** |

Each home pays 6,000 × $0.18 = **$1,080**.

#### Worked example: 100 homes add solar

Each new system makes 6,000 kWh a year, all in the midday hours (a simplification). The home uses 2,000 kWh directly, exports 4,000 and imports 4,000 at other times.

**Step 1: How much does each solar home's bill fall?** Imports minus exports is 4,000 − 4,000 = 0 kWh. The bill falls by the full **$1,080**. *Why:* net metering values every exported kWh at $0.18.

**Step 2: How much cost does the utility avoid?** **Avoided cost** means money the utility no longer has to spend. Here each solar home's 6,000 kWh replaces midday energy worth $0.05, so it saves 6,000 × $0.05 = **$300**. The network cost stays. *Why:* this town peaks in the evening, so the same wires and transformers are still needed.

**Step 3: What is the gap?** $1,080 − $300 = **$780** per solar home, or **$78,000** for all 100.

**Step 4: Reset the rate.** At the next rate case, the remaining costs are spread over the remaining billed kWh.

$$
\text{new rate}=\frac{1{,}080{,}000-100\times 300}{6{,}000{,}000-100\times 6{,}000}=\frac{1{,}050{,}000}{5{,}400{,}000}\approx\$0.1944/\text{kWh}
$$

**Step 5: Find who pays.** A non-solar home now pays about $1,167, which is about $87 more. Across 900 homes that is $78,000, exactly the gap.

#### Abstract: the invariant

A **cost shift between customers** is cost that moves from one group's bills to another's because one group's payments fell by a different amount than the costs it causes.

$$
\text{Shift to others}=N\times(B-A)
$$

- $N$ = number of solar homes
- $B$ = bill reduction per solar home
- $A$ = cost the utility avoids per solar home

If $B > A$, others pay more. If $B < A$, others pay less. The panel's own levelized cost appears nowhere in this formula. It tells the owner what solar power costs to make, not what it saves everyone else.

> [!question] Faded Example  
> Same town and 100 solar homes. Now so much other solar is on the system that these homes' output saves the utility only $0.03/kWh. Step 1 is done for you: $B$ = $1,080.
>
> Find (2) $A$, (3) the total shift and (4) the new rate and the extra cost per non-solar home.

> [!check]- Answer & Why  
> 2. $A$ = 6,000 × $0.03 = **$180**.  
> 3. 100 × ($1,080 − $180) = **$90,000**.  
> 4. Rate = ($1,080,000 − $18,000) ÷ 5,400,000 ≈ **$0.1967**. A non-solar home pays $1,180, or **$100** more.
>
> **Why it grew:** the noon kWh became less valuable to the system, but net metering still credits it at retail. This is value self-cannibalization showing up on the neighbors' bills.

---

### First-Principles Mechanism & Misconceptions

#### Why the gap exists

A volumetric rate (a price per kWh) collects the cost of wires through energy sales. Many of those wires are sized for **power** at the peak, not for **energy** over the year. When billed kWh fall but network costs do not, the price of each remaining kWh must rise for the utility to collect its revenue requirement.

#### The rising-rate feedback spiral

A higher rate makes solar save its owner more. That can bring more adopters, which raises the rate again. This reinforcing loop is the **rising-rate feedback spiral**.

```mermaid
flowchart LR
    A[More homes add solar] --> B[Fewer kWh billed]
    B --> C[Rate reset spreads costs over fewer kWh]
    C --> D[Higher price per kWh]
    D --> E[Bigger bill saving from solar]
    E --> A
    F[Costs avoided by solar] -. offset .-> C
    G[Evening price peaks, fixed charges, rule changes] -. weaken .-> E
    H[Limited suitable roofs] -. slow .-> A
```

The number of solar homes is a **stock**, and new installations are the flow into it. In our town (still $A$ = $300), each extra block of 100 homes pushes the rate up by more than the last:

| Solar homes | 0 | 100 | 200 | 300 | 400 |
| --- | --- | --- | --- | --- | --- |
| Rate ($/kWh) | 0.180 | 0.194 | 0.213 | 0.236 | 0.267 |

The table shows what the rate *would be* at each level of adoption. Whether the town actually moves along it depends on how strongly households respond to price. A spiral is a possible behavior, not a guaranteed one. Berkeley Lab modeling describes this loop and also an opposing one, in which more solar shifts the timing of peak prices and dampens adoption among time-of-use customers. [newscenter.lbl.gov](https://newscenter.lbl.gov/?p=33795)

#### Where the arithmetic changes

- **Timing.** Before the rate is reset, the $78,000 gap comes out of the **utility's** earnings. After a rate case, or a decoupling true-up (a periodic price correction), it moves to **customers**.
- **Fixed charge.** With a $300 yearly fixed charge, the town's starting energy price would be $0.13. A net-zero solar home would still pay $300, so the gap would shrink from $780 to $480. The cost is higher bills for some low-use households.
- **Lower export credit.** Often called **net billing**, this pays exports less than the retail rate. It shrinks $B$.
- **Scale.** A Berkeley Lab study from 2017 found that in most places the price effect of distributed (rooftop and other small local) solar was small compared with many other drivers of electricity prices, though at very high adoption it could approach their scale. [emp.lbl.gov](https://emp.lbl.gov/news/new-berkeley-lab-study-benchmarks)

#### Misconception 1: "Net zero over the year means no grid cost"

> [!question] Predict  
> A net-zero home used 6,000 kWh and produced 6,000 kWh. Roughly what yearly cost does it still place on this town's system?

> [!check]- Refute and Repair  
> **$780**, while paying $0.
>
> - **Network:** its share is $540,000 ÷ 1,000 = **$540**. Its evening draw (about 2 kW in the sketch) is the same with or without panels, so the equipment serving it is still needed.
> - **Energy swap:** it sends out 4,000 kWh worth $0.05 each and takes back 4,000 kWh costing $0.11 each. The difference is **$240**.
>
> **Why the intuition fails:** the grid is not a tank that holds your noon kWh until evening. Power must balance instant by instant. Your export is used by someone else at noon, and your evening power is generated in the evening. Electricity can be *converted* into stored forms, such as battery charge or raised water, but that takes equipment and loses some energy. A billing credit stores nothing.
>
> **Repair:** "net zero" describes an **annual energy total**. Grid cost also depends on **when** power flows and **how much capacity** must stand ready.

#### Misconception 2: "Rooftop solar can never lower costs for others"

> [!question] Predict  
> A different town peaks on hot afternoons. A local transformer is near its thermal limit. Its retail rate is $0.12, solar output saves $0.10/kWh of energy, and each solar home also postpones upgrade spending worth $200 a year. Do non-solar homes pay more or less?

> [!check]- Refute and Repair  
> **Less.** $B$ = 6,000 × $0.12 = $720. $A$ = 6,000 × $0.10 + $200 = $800. So $B - A$ = **−$80** per solar home, a gain for the others once rates reset.
>
> **Why:** the output arrives when energy is costly and equipment is strained, and the credit is modest.
>
> **Repair:** the sign of $B - A$ is found by calculation, not assumed. The network saving counts only if the sun coincides with the local peak **and** an upgrade is really postponed. Note also that rate-of-return regulation does not reward the utility for this saving. A transformer never built adds nothing to its rate base, so it earns no return on it.

---

### Contrasting Cases

| Case | Bill drop $B$ | Avoided $A$ | $B-A$ | Effect on others after reset |
| --- | --- | --- | --- | --- |
| Evening-peak town, net metering | $1,080 | $300 | +$780 | Pay more |
| Same town, exports credited at $0.05 | $560 | $300 | +$260 | Pay more, but less so |
| Afternoon-peak town with strained transformer | $720 | $800 | −$80 | Pay less |

In the second row, the home pays for 4,000 imported kWh ($720), minus a $200 export credit, for a bill of $520. A gap remains because the 2,000 kWh used at home still avoids $0.18 each while saving the utility $0.05.

**Non-example:** a large solar farm sells its output to the utility at a contract price. No household's imports are being cancelled, so there is no net-metering shift. You would instead ask what that power costs and what it is worth at the hours it arrives.

#### A real dispute: California

California moved new applicants from net metering to net billing for applications from April 15, 2023, and a state appeals court upheld that tariff in March 2026. The size and even the direction of the shift remain argued over. [ratereliefca](https://ratereliefca.com/blog/nem-3-lawsuit)[pv-magazine](https://www.pv-magazine.com/2026/03/11/u-s-court-upholds-current-net-billing-mechanism-dealing-blow-to-rooftop-solar-in-california/)

- The state utility commission's Public Advocates Office, which represents ratepayers, estimates an $8.5 billion cost shift to customers without rooftop solar for 2024. [cpuc.ca.gov](https://www.publicadvocates.cpuc.ca.gov/press-room/commentary/241125-nem-cost-shift-rebuttal)
- A consultant analysis for the solar and storage industry association instead found a $1.5 billion net benefit to all ratepayers. [pv-magazine](https://www.pv-magazine.com/2026/10/13/us-power-prices-fall-with-utility-scale-solar-rise-with-rooftop/)

A central disagreement is whether solar power used at home should count. The industry analysis sets this self-use aside and counts saved utility investment. The Public Advocates Office rejects that critique and argues that past savings do not belong in an estimate for 2024 alone. In your terms, they disagree about what belongs in $B$ and in $A$. [mcubedecon](https://mcubedecon.com/2024/11/14/how-californias-rooftop-solar-customers-benefit-other-ratepayers-financially-to-the-tune-of-1-5-billion/)[cpuc.ca.gov](https://www.publicadvocates.cpuc.ca.gov/press-room/commentary/241125-nem-cost-shift-rebuttal)

Cause can also run both ways. A later Berkeley Lab study suggested that lower sales from net metering raised prices, but because high prices also encourage adoption, its authors could not attribute an exact amount. That two-way link is what a feedback loop looks like in data. [insideclimatenews](https://insideclimatenews.org/?p=101183)

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, give the causal chain from "a home installs net-metered solar" to "a neighbor's bill rises." Who bears the gap before the rate is reset?

> [!check]- Answer & Why  
> Exports cancel imports, so billed kWh fall. The bill drops by more than the utility's costs do, because much of the network cost stays. At the reset, the remaining costs are divided over fewer kWh, the rate rises and the neighbor pays more. **Before the reset, the utility bears the gap**, because the price has not changed. With decoupling, a true-up moves it to customers.

> [!question] 2. Discrimination  
> All bills are purely per kWh. Which of these can create the same kind of shift? (a) A net-metered solar home. (b) A home that replaces an old air conditioner and buys 30% less. (c) A solar farm selling to the utility under a contract.

> [!check]- Answer & Why  
> **(a) and (b).** Both reduce a household's payments, so both need $B$ compared with $A$. Only (a) is net metering. In (b), the result depends on when the cooling load falls, and an afternoon-peaking system may avoid a lot. (c) cancels no household's billed kWh.

> [!question] 3. Novel transfer  
> A utility has 500 homes using 8,000 kWh each. Network cost is $400,000 and energy cost is $400,000. The rate is per kWh only. Then 50 homes add net-zero solar under net metering, and their output saves $0.06/kWh with no network saving. Find the shift and each non-solar home's new bill.

> [!check]- Answer & Why
>
> - Old rate: $800,000 ÷ 4,000,000 = $0.20, so the old bill is $1,600.
> - $B$ = $1,600 and $A$ = 8,000 × $0.06 = $480.
> - Shift = 50 × $1,120 = **$56,000**.
> - New rate = ($800,000 − $24,000) ÷ 3,600,000 ≈ $0.2156.
> - New non-solar bill ≈ **$1,724**, about $124 more.
>
> Check: 450 × $124.44 ≈ $56,000.

> [!question] 4. Spiral link  
> A flyer says: "Our panels' levelized cost is below the retail price, so they lower everyone's electricity costs." What is wrong, and which feedback loop might follow if many people buy?

> [!check]- Answer & Why  
> Levelized cost below retail price suggests the **owner** may save money. It says nothing about $A$, what the utility actually avoids, which depends on the hour and place of delivery (same cost, different worth). Others gain only if $A > B$.
>
> If $B > A$ and adoption responds to price, a **reinforcing** loop can form: more solar, fewer billed kWh, a higher rate, a bigger saving from solar and more solar.

---

### Retention Anchors

**Primitives**

- **Net metering:** exported kWh cancel imported kWh, so exports are credited at the retail rate.
- **Cost shift:** $N \times (B - A)$, the bill reduction minus the avoided cost.
- **Rising-rate spiral:** a reinforcing loop through price and adoption.

**Causal edges**

- Billed kWh fall while costs stay → the rate rises at the next reset.
- Higher rate → bigger solar saving → possibly more adoption.
- Sun matches the peak and defers equipment → $A$ rises → the shift shrinks or reverses.
- Before the reset the utility bears the gap; after it, customers do.

**Refuted**

- "Net zero means no grid cost." Timing and standing capacity still cost money.
- "The grid banks my kWh." A bill credit stores no energy.
- "Rooftop solar always raises, or can never lower, others' costs." Calculate $B - A$.
- "Low levelized cost settles it." Value depends on when and where the power arrives.
- "Rate-of-return regulation rewards saving capital." Equipment not built earns the utility no return.
