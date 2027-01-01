## Nameplate Megawatts and Capacity Factor

### Advance Organizer

**Start with a blackout.** On 14 and 15 August 2020, California's grid operator ordered rolling outages during a severe regional heat wave. Its later review named several causes. One was that planning had not secured enough supply for the **early evening**, when demand was still high and solar output was falling. A list of how big each plant is could not answer the question that mattered: *what can it deliver, and when?*

**Goal.** Given two plants and their sizes in megawatts (MW), you will:

1. Work out how many megawatt-hours (MWh) each produces in a year.
2. Compare them fairly.
3. Say whether each can be called on when needed.

**Prerequisite refreshers**

| Earlier unit | One-sentence refresher |
| --- | --- |
| Percentages, Loss Chains and Weighted Averages | 25% means multiply by 0.25. |
| Load Graphs | On a graph of power against time, energy is the area under the line. |
| Turning Something Into Electricity | A plant turns a source such as fuel, sunlight, wind or raised water into electricity. |

**Use this procedure** whenever a proposal, news story or utility filing describes a plant by its MW.

> [!question] Entry Prediction  
> A region can build a 100 MW solar farm or a 100 MW nuclear unit. Over one full year, will they produce about the same energy, will one produce about 1.5 times as much, or about 4 times as much? What makes the "obvious" answer tempting?

> [!check]- Answer & Why  
> The nuclear unit typically produces **about 3.5 to 4 times** as much. The tempting mistake is to read "100 MW" as an amount of energy. MW is a *rate*: energy per unit time. The label gives the highest rate the plant is built for, not how much of the year it runs near that rate.

### Conceptual Why + Worked Example

#### Concrete first: a kettle

Your kettle is rated 2 kW. Left on for all 24 hours of a day (do not try this), it would use $2 \times 24 = 48$ kWh. Suppose you actually run it for 1 hour in total, using 2 kWh.

It reached $2 / 48 \approx 4\%$ of what its rating would allow. That 4% says **nothing about how well it heats water**. It only says how much you used it. Power plants are described the same way.

#### Three terms

| Term | Plain meaning | Unit |
| --- | --- | --- |
| **Nameplate capacity** | The maximum rate of output the equipment is built to deliver, as if stamped on its label | MW |
| **Capacity factor (CF)** | Energy actually produced in a period, divided by the energy it would produce at nameplate for every hour of that period | % (no unit) |
| **Dispatchable vs variable output** | *Dispatchable*: an operator can order output up or down, within limits, because the source is on hand (stored fuel, water behind a dam). *Variable*: output follows the weather. It can be turned down, but not up beyond what the weather offers. | a category |

#### The picture: same nameplate, different area

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 320" width="100%" role="img" aria-label="Two daily power graphs with the same 100 MW nameplate. The nuclear unit fills nearly the whole area. The solar farm fills only a midday hump and produces nothing at 7 p.m.">  
<title>(svg_diagram) Same 100 MW nameplate, different energy over one day</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="175" y="28" text-anchor="middle" font-weight="bold">Nuclear, 100 MW (svg_diagram)</text>  
<text x="495" y="28" text-anchor="middle" font-weight="bold">Solar, 100 MW (svg_diagram)</text>  
<rect x="50" y="64" width="250" height="196" fill="`#4a90d9`" fill-opacity="0.35" stroke="`#4a90d9`" />  
<path d="M432.5,260 C455.3,168.5 472.4,100 495,100 C517.6,100 534.7,168.5 557.5,260 Z" fill="`#e6a100`" fill-opacity="0.45" stroke="`#e6a100`" />  
<line x1="50" y1="260" x2="300" y2="260" stroke="currentColor" />  
<line x1="370" y1="260" x2="620" y2="260" stroke="currentColor" />  
<line x1="50" y1="60" x2="300" y2="60" stroke="currentColor" stroke-dasharray="6 4" />  
<line x1="370" y1="60" x2="620" y2="60" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="55" y="52">nameplate 100 MW</text>  
<text x="375" y="52">nameplate 100 MW</text>  
<text x="175" y="165" text-anchor="middle">area = energy</text>  
<line x1="370" y1="210" x2="620" y2="210" stroke="currentColor" stroke-dasharray="2 3" />  
<text x="372" y="204">day average ≈ 25 MW</text>  
<line x1="568" y1="130" x2="568" y2="260" stroke="currentColor" />  
<text x="580" y="122" text-anchor="middle">7 p.m.: 0 MW</text>  
<text x="50" y="278" text-anchor="middle">0 h</text>  
<text x="175" y="278" text-anchor="middle">12 h</text>  
<text x="300" y="278" text-anchor="middle">24 h</text>  
<text x="370" y="278" text-anchor="middle">0 h</text>  
<text x="495" y="278" text-anchor="middle">12 h</text>  
<text x="620" y="278" text-anchor="middle">24 h</text>  
<text x="330" y="308" text-anchor="middle">Schematic clear day, not measured data</text>  
</g>  
</svg>

The dashed line is the same on both sides. The shaded areas are not. A yearly capacity factor is this "fraction of the box filled", averaged over every day, including cloudy days, short winter days and shutdowns.

#### The abstract rule

A year of 365 days has $24 \times 365 = 8{,}760$ hours.

$$
E_{\text{year}} \text{ (MWh)} = P_{\text{nameplate}} \text{ (MW)} \times 8{,}760 \text{ h} \times CF
$$

Rearranged to find CF from a plant's records:

$$
CF = \frac{E_{\text{actual}}}{P_{\text{nameplate}} \times 8{,}760}
$$

**Why it works:** MW × hours gives the energy of a completely filled rectangle. CF is the share of that rectangle the plant really filled.

```mermaid
flowchart LR
    A["Nameplate (MW)"] --> B["Multiply by 8,760 h"]
    B --> C["Full-year ceiling (MWh)"]
    C --> D["Multiply by capacity factor"]
    D --> E["Expected yearly energy (MWh)"]
    E --> F{"Is it there when needed?"}
    F --> G["Dispatchable: can be ordered, if available"]
    F --> H["Variable: depends on weather at that hour"]
```

#### Worked Example: the utility filing

*An invented rate-case exhibit:* "Option N buys a 100 MW share of a nuclear unit. Option S builds a 100 MW solar farm. Each adds 100 MW." Assume CF is 90% for N and 25% for S.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Identify what "100 MW" is | Nameplate, a rate | It is not yet energy. |
| 2. Find the ceiling | $100 \times 8{,}760 = 876{,}000$ MWh | Both plants share it because nameplates match. |
| 3. Apply each CF | N: $876{,}000 \times 0.90 = 788{,}400$ MWh S: $876{,}000 \times 0.25 = 219{,}000$ MWh | This converts the ceiling into expected output. |
| 4. Compare | $788{,}400 / 219{,}000 = 3.6$ | N supplies 3.6 times the energy. |
| 5. Size solar to match | $788{,}400 / (8{,}760 \times 0.25) = 360$ MW | Solve the same equation for nameplate. |
| 6. Check the timing | At 7 p.m. in the picture, solar gives 0 MW, at 100 MW or 360 MW | Matching *yearly* energy does not match *hourly* supply. |

**Verdict:** "Each adds 100 MW" is true of the labels and misleading about the service.

#### Real reference points

- US figures for 2025 from the Energy Information Administration (EIA), as quoted in a 2026 review, were 48.7% for coal, 58.4% for natural gas, 91.0% for nuclear, 34.2% for wind and 24.4% for utility-scale solar. These are fleet averages, not promises for any one site. [nacleanenergy](https://www.nacleanenergy.com/solar/new-solar-wind-battery-capacity-additions-swamped-fossil-fuels-nuclear-power-in-2025-and-are-projected-to-do-so-again-in-2026)
- [Inference] The gas figure appears to describe combined-cycle plants, which are built to run many hours. Gas units kept for short peaks run far less.

#### CF is not fuel-conversion efficiency

| Question | Ratio | What changes it |
| --- | --- | --- |
| **Capacity factor:** how much was the plant's size used? | MWh produced ÷ MWh at nameplate all year | Weather, demand, operator orders, repairs, curtailment |
| **Conversion efficiency:** how much of the input came out as electricity? | Electrical energy out ÷ source energy in | Mainly the equipment and how it is run |

Run a gas plant at full output for half as many hours and its CF halves, while each running hour uses fuel about as well as before. The EIA notes that petroleum-fired plants have the lowest capacity factors because they are mostly run when demand is very high. That is a decision about use. [eia](https://www.eia.gov/tools/faqs/faq.php?id=104)

A solar panel may convert about 20% of incoming sunlight, and a solar farm may have a 25% CF. The numbers look alike but answer different questions.

### Faded Example

A filing compares a **150 MW wind farm** (CF 35%) with a **150 MW gas plant** (CF 55%).

> [!question] Fill the missing steps
>
> 1. Full-year ceiling for either plant: $150 \times ___ = ___$ MWh
> 2. Wind energy: $\_\_\_ \times \_\_\_ = \_\_\_$ MWh
> 3. Gas energy: $\_\_\_ \times \_\_\_ = \_\_\_$ MWh
> 4. Wind nameplate needed to match the gas plant's yearly energy: $\_\_\_$ MW
> 5. A witness says, "The gas plant's 55% means it wastes 45% of its fuel." Correct the witness.
> 6. Label each plant dispatchable or variable.

> [!check]- Answer & Why
>
> 1. $150 \times 8{,}760 = 1{,}314{,}000$ MWh. This is the filled rectangle.
> 2. $1{,}314{,}000 \times 0.35 = 459{,}900$ MWh.
> 3. $1{,}314{,}000 \times 0.55 = 722{,}700$ MWh.
> 4. $722{,}700 / (8{,}760 \times 0.35) \approx 235.7$ MW. More nameplate makes up yearly energy, but not calm hours.
> 5. The 55% is the share of the plant's full-year *output ceiling* that it produced. Fuel appears nowhere in that ratio.
> 6. Gas is dispatchable, provided it is in working order and has fuel. Wind is variable.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Plant opened partway through the year | Using 8,760 makes CF look too low | Use the hours it was actually in service |
| Leap year | The year has 8,784 hours | Use 8,784 |
| Solar rated two ways: panel output (DC) and grid-connection output (AC) | 219,000 MWh is 25% of 100 MW AC, but about 19% of 130 MW of DC panels | Compare like ratings |
| A different size measure is used | EIA's capacity factors are based on net summer capacity, not the nameplate label | Check the denominator |
| Curtailment | Actual CF falls below what the weather allowed | State whether CF is *potential* or *delivered* |
| "Dispatchable" read as "guaranteed" | In Texas in February 2021, many plants failed in the freeze, gas units being the largest group | Ask about outages and fuel supply |
| Nuclear called dispatchable | It is steady but usually run flat, not moved up and down much | Separate *steady* from *flexible* |
| Batteries | They supply only what was first put into them | Ask for both MW and MWh, and where the charge comes from [eia](https://www.eia.gov/TOTALENERGY/data/monthly/pdf/sec7_26.pdf) |

#### Three claims CF alone cannot settle

**"The cheaper cost per MWh wins."** A published lifetime cost per MWh, often called *levelized cost*, spreads a plant's costs over the energy it produces. By itself it does not show *when* that energy arrives, or what must be bought to cover the other hours.

**"Store the midday surplus, like a coal pile."** Fuel can sit in a pile. Surplus electricity must first be turned into something else, such as raised water or a charged battery, and then turned back. That takes equipment with its own cost and size limit, and you get back less than you put in.

**"Regulation rewards a utility for using its plants well."** Under traditional rate-of-return regulation, the commission lets a utility earn a percentage on the money it has *invested* in approved plant. With an illustrative 9% on $200 million, that is $18 million a year. The formula itself does not raise or lower that return with CF. Pressure to avoid an underused plant has to come from the commission's review or from added rules.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Read a plant's record  
> A 500 MW coal unit produced 2,190,000 MWh in a non-leap year. Find its CF. What does your answer tell you about how much of its fuel's energy became electricity?

> [!check]- Answer & Why  
> $CF = 2{,}190{,}000 / (500 \times 8{,}760) = 2{,}190{,}000 / 4{,}380{,}000 = 50\%$.
>
> It tells you **nothing** about fuel conversion. You would need the energy in the fuel burned, which does not appear in this calculation.

> [!question] Problem 2: A duck-curve spring  
> An 80 MW solar farm could reach a 27% CF from its weather. The operator curtails 6% of that potential energy. Find the delivered energy and delivered CF.

> [!check]- Answer & Why  
> Potential: $80 \times 8{,}760 \times 0.27 = 189{,}216$ MWh.  
> Delivered: $189{,}216 \times 0.94 \approx 177{,}863$ MWh.  
> Delivered CF: $0.27 \times 0.94 \approx 25.4\%$.
>
> The panels did not get worse. Some available output was not used.

> [!question] Transfer 1: The "like-for-like" proposal  
> A proposal retires a 200 MW gas plant that produced 946,080 MWh last year and builds 200 MW of wind with a 36% CF. It calls this "a like-for-like replacement, MW for MW." Evaluate the claim.

> [!check]- Answer & Why
>
> - Gas CF: $946{,}080 / (200 \times 8{,}760) = 54\%$.
> - Wind energy: $200 \times 8{,}760 \times 0.36 = 630{,}720$ MWh.
> - Yearly shortfall: $315{,}360$ MWh.
> - Wind needed to match energy: $946{,}080 / (8{,}760 \times 0.36) = 300$ MW.
>
> Only the nameplates are like-for-like. Even 300 MW of wind matches only the yearly total. It is variable, so the proposal must also show what supplies high-demand, low-wind hours. This does not by itself make wind a bad choice. It means the comparison is incomplete.

> [!question] Transfer 2: The blackout commentator  
> A region had 7,000 MW of dispatchable plants and 5,000 MW of solar. After a 7 p.m. outage, a commentator says: "Peak demand is only 9,000 MW and we had 12,000 MW installed, so shortage was impossible." At 7 p.m., demand was 8,600 MW, solar gave 300 MW, and 800 MW of dispatchable plant was broken. Evaluate the claim.

> [!check]- Answer & Why  
> Available supply was $(7{,}000 - 800) + 300 = 6{,}500$ MW. Against 8,600 MW of demand, the region was **2,100 MW short**, so the operator might have to disconnect some load to protect the grid.
>
> The claim adds nameplates as if every one could deliver at that hour. The broken units and the fallen solar output both contributed. Reliance on the installed total is a planning weakness a post-mortem should name.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| "A 100 MW plant" | Ask for its CF, then calculate MWh |
| "Same size" or "replaces" | Compare MWh, then compare the hours that matter |
| A CF value | Ask which capacity rating and period, and whether output was curtailed |
| "Installed capacity exceeds peak demand" | Ask what was available at the hour in question |

**Invariants**

- MW is a rate. MWh is an amount.
- Yearly MWh = nameplate MW × 8,760 × CF.
- At equal nameplate and period, energy is proportional to CF.

**Error traps**

- ✗ "Equal MW means equal yearly energy."
- ✗ "CF is how efficiently fuel is converted."
- ✗ "Equal yearly MWh means equal service at 7 p.m."
- ✗ "Dispatchable means it cannot fail."
