## Unaided: Physical Audit of a Generation Proposal

### Advance Organizer

A brochure lands on your desk: **"600 MW of reliable power."** A megawatt (MW) is a *rate* of producing energy. It does not say how much arrives in a year, how much fuel is burned, or how much land is used.

This unit turns a brochure into a **ledger**, a short chain of yearly quantities, and then tests each claim against what physics allows.

You already have the parts:

- **Stepping through a day:** a loop adds hourly values into a running total, and an `if` condition can cap or drop values.
- **Land footprint:** watts per square meter is average power divided by land area.
- **Loss chain:** you multiply efficiencies along a chain, and what goes missing mostly leaves as heat.
- **From earlier in this chapter:** energy per kilogram sets fuel mass, **capacity factor** (actual yearly energy ÷ energy from running at full rating all year) separates rating from output, and the **Carnot limit** caps any engine that runs on heat.

> [!question] Entry Prediction  
> A solar farm and a nuclear plant are each rated 100 MW. Over one year, how much more electricity does the nuclear plant produce: about the same, about 1.3 times, or about 4 times? Commit to one, and say why.

> [!check]- Answer & Why  
> **About 4 times.** In 2025 the US averages were 91.1% for nuclear and 24.0% for solar panels (capacity factors, utility-scale).  
> [eia](https://www.eia.gov/electricity/annual/html/epa_04_08_b.html)  
> Nuclear: $100 \times 8760 \times 0.911 \approx 798{,}000$ MWh.  
> Solar: $100 \times 8760 \times 0.240 \approx 210{,}000$ MWh.
>
> **Why:** the rating is a ceiling on output at a moment. Yearly energy depends on how close the plant gets to that ceiling, hour after hour. These are averages for one country and one year, so a particular site will differ.

### Concrete-to-Abstract Model

#### Concrete: one day, same rating

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 260" width="100%" role="img">  
<title>Power versus time for two 100 MW plants (svg_diagram)</title>  
<rect x="60" y="55" width="500" height="155" fill="`#3b82f6`" fill-opacity="0.15" stroke="`#3b82f6`" stroke-width="2" />  
<path d="M185,210 C225,140 262,82 310,82 C358,82 395,140 435,210 Z" fill="`#f59e0b`" fill-opacity="0.45" stroke="`#f59e0b`" stroke-width="2" />  
<line x1="60" y1="40" x2="560" y2="40" stroke="currentColor" stroke-dasharray="6 4" />  
<line x1="60" y1="210" x2="560" y2="210" stroke="currentColor" />  
<line x1="60" y1="210" x2="60" y2="30" stroke="currentColor" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="70" y="30">100 MW rating (both plants)</text>  
<text x="75" y="80">Steady plant</text>  
<text x="310" y="160" text-anchor="middle">Solar</text>  
<text x="52" y="44" text-anchor="end">100</text>  
<text x="52" y="214" text-anchor="end">0</text>  
<text x="20" y="130">MW</text>  
<text x="60" y="230" text-anchor="middle">0 h</text>  
<text x="185" y="230" text-anchor="middle">6</text>  
<text x="310" y="230" text-anchor="middle">12</text>  
<text x="435" y="230" text-anchor="middle">18</text>  
<text x="560" y="230" text-anchor="middle">24 h</text>  
<text x="310" y="252" text-anchor="middle">Schematic day: energy is the shaded area, not the dashed line</text>  
</g>  
</svg>

The solar shape sits in front of the steady plant's rectangle. Both share one rating, but their areas, which are their energies, differ greatly.

#### Representational: the ledger

```mermaid
flowchart LR
    A["Rating (MW)"] -->|"× 8,760 h × capacity factor"| B["Electricity per year (MWh)"]
    B -->|"÷ efficiency"| C["Fuel energy per year"]
    C -->|"÷ energy per kg"| D["Fuel mass per year"]
    C -->|"minus electricity"| H["Rejected heat"]
    B -->|"÷ 8,760 h, then ÷ W per m²"| L["Land area"]
    B -->|"× share surviving the grid"| U["Reaches customers"]
```

#### Abstract: the invariants

The **annual energy and fuel ledger** is:

$$
E_{\text{year}} = P_{\text{rating}} \times 8760\ \text{h} \times CF
$$

$$
E_{\text{fuel}} = \frac{E_{\text{year}}}{\eta} \qquad m_{\text{fuel}} = \frac{E_{\text{fuel}}}{\text{energy per kg}}
$$

Here $CF$ is capacity factor and $\eta$ (eta) is efficiency. You **divide** by efficiency because fuel going in must be *larger* than electricity coming out.

A **plausibility check** compares a claim with a physical limit:

| Check | The claim must satisfy |
| --- | --- |
| Full-time ceiling | Yearly energy ≤ rating × 8,760 h |
| Night | A solar farm with no storage has $CF$ below about 50% |
| Sunlight | Output per m² ≤ sunlight in × panel efficiency |
| Energy in and out | Electricity out ≤ energy in |
| Heat engine | $\eta \le 1 - T_{\text{cold}}/T_{\text{hot}}$, temperatures in kelvin |
| Raised water | Energy out ≤ mass × $g$ × height |

Give each claim one of three verdicts:

- **Breaks a limit:** at least one of the stated numbers is wrong.
- **Needs evidence:** physically allowed, but far from normal performance.
- **Passes:** not ruled out. This does not prove it true.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a coal brochure

*Harbor Point (invented):* 600 MW, capacity factor 75%, efficiency 38%, 3.9 TWh per year (1 TWh is 1,000,000 MWh). Its coal holds 18.9 MJ per kg, and it burns **1 million tonnes a year**. Steam is at 540 °C and cooling water at 30 °C.

The 18.9 figure matches the IPCC default for sub-bituminous coal, a middle grade. Note that 18.9 MJ/kg equals 18.9 GJ per tonne. [legislation](https://legislation.gov.uk/eur/2018/2066/annex/VI/2020-12-31/data.xht)

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Electricity | $600 \times 8760 \times 0.75 = 3{,}942{,}000$ MWh | Turns a rating into a yearly amount. The 3.9 TWh claim agrees. |
| 2. Fuel energy | $3{,}942{,}000 / 0.38 \approx 10.37$ million MWh | Losses mean more must go in than comes out. |
| 3. Change units | $10.37 \times 3.6 \approx 37.3$ million GJ | 1 MWh = 3.6 GJ, so it now matches the coal figure. |
| 4. Fuel mass | $37.3 / 18.9 \approx 1.98$ million t | About **twice** the brochure's tonnage. |
| 5. Test their tonnage | $1 \times 18.9 = 18.9$ million GJ $= 5.25$ million MWh, so $\eta = 3.942/5.25 \approx 75\%$ | Asks what efficiency their own numbers require. |
| 6. Ceiling | $1 - 303/813 \approx 63\%$ | Kelvin = °C + 273. No engine between these temperatures can beat this. |

**Verdict: breaks a limit.** The brochure needs 75% where even an ideal engine reaches 63%. The check does not tell you *which* number is wrong, only that they cannot all be true.

At the claimed 38%, the **heat rate** (fuel energy per unit of electricity) is $3.6/0.38 \approx 9.5$ GJ per MWh, and about 6.4 million MWh leaves as rejected heat.

#### Your turn: a solar brochure

> [!question] Faded step  
> *Sunfield (invented):* 200 MW of solar, no storage, on 400 hectares (1 hectare = 10,000 m²). It claims **1,200 GWh per year** (1 GWh = 1,000 MWh). Clear overhead sunlight at the ground delivers about 1,000 W/m².  
> [energyresearch.ucf.edu](https://energyresearch.ucf.edu/resources/use/USE-32-TriangleGame.pdf)  
> Step 1 is done: at full rating all year, $200 \times 8760 = 1{,}752$ GWh.
>
> 2. Implied capacity factor = ______
> 3. Average W per m² of land = ______
> 4. Verdict, and which check decides it: ______
> 5. Yearly energy at a 24% capacity factor = ______

> [!check]- Answer & Why  
> 2. $1200/1752 \approx 68\%$.  
> 3. $1{,}200{,}000/8760 \approx 137$ MW on average. Divided by 4,000,000 m², that is about 34 W/m².  
> 4. **Breaks a limit, by the night check.** 68% requires output while the sun is down, which is about half of all hours.  
> 5. $200 \times 8760 \times 0.24 \approx 420$ GWh, so the claim is nearly 2.9 times higher. The land figure then becomes about 12 W/m².
>
> **Why it matters:** the claim *passes* the simple sunlight check, since 34 is far below 1,000 times any panel efficiency. Passing one check proves little. Run every check that applies.

#### Misconception repair: "the megawatts tell me how much electricity we get"

This is tempting because the megawatt figure is large, precise, and printed first. It is **wrong** because MW is a rate, like the 2 kW label on a kettle. The label alone cannot tell you the yearly electricity used; you also need the hours.

**Replace it with:** rating sets the ceiling, capacity factor sets the yearly amount, and losses set what arrives.

Two adjustments often hide between "produced" and "used":

- **Curtailment** (output deliberately switched off, as in a midday solar surplus) lowers delivered energy. Check whether the quoted capacity factor already includes it, so you do not subtract it twice.
- **"Powers 400,000 homes"** needs a stated yearly use per home. Even then, matching a yearly total does not mean supplying those homes at night.

#### Three things this ledger does not settle

| Tempting belief | Correction |
| --- | --- |
| "Electricity can be stored like fuel." | A coal pile is a source. A battery or raised reservoir returns only part of what you put in. US averages in 2019 were 82% for large batteries and 79% for pumped water storage. |
| "The cheapest lifetime cost per MWh is the cheapest system." | That figure, called LCOE (levelized cost of electricity), can leave out *when* energy arrives, backup, and new power lines. |
| "A regulated utility's profit rule rewards spending capital wisely." | If it earns an allowed percentage on money invested, more investment can mean more earnings. At an assumed 10%, $1 billion earns $100 million a year and $1.5 billion earns $150 million. The commission has to test whether the spending was needed. [eia](https://www.eia.gov/todayinEnergy/detail.php?id=46756) |

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences: why can two plants with the same rating and the same efficiency need very different amounts of fuel each year?

> [!check]- Answer & Why  
> Fuel follows **energy**, not rating. Different capacity factors give different yearly electricity, and dividing each by the same efficiency keeps that difference in the fuel. For example, running at 80% instead of 40% doubles the fuel.

> [!question] Transfer: a storage brochure  
> *Ridge Lake (invented)* raises 10,000,000 m³ of water by 300 m. Use 1,000 kg per m³ and $g = 9.81$ N/kg. It is advertised as a "new source of clean power."
>
> 1. It claims **12 GWh** per full release. Is that possible?
> 2. Suppose a release actually delivers **7 GWh** and the round trip (electricity out ÷ electricity in) is 79%. How much electricity refills it?
> 3. With one full cycle every day, what is its net yearly entry in the ledger?

> [!check]- Answer & Why
>
> 1. **Breaks a limit.** $10^{10} \times 9.81 \times 300 \approx 2.94 \times 10^{13}$ J. Since 1 GWh is $3.6 \times 10^{12}$ J, that is about **8.2 GWh** even with a perfect turbine.
> 2. $7/0.79 \approx 8.9$ GWh.
> 3. Out: $365 \times 7 = 2{,}555$ GWh. In: $2{,}555/0.79 \approx 3{,}234$ GWh. **Net: about −679 GWh.**
>
> **Why:** storage moves energy to a different time and loses some on the way. It can be very useful, but it is not a source, so its yearly net entry is negative. (This assumes no natural inflow of water into the upper reservoir.)

### Retention Anchors

**Core primitives**

- Rating is a rate (MW). Yearly output is an amount (MWh).
- Capacity factor links the two. Efficiency links electricity to fuel. Energy per kg links fuel energy to mass.

**Causal edges**

- Higher capacity factor → more electricity → more fuel.
- Higher efficiency → less fuel and less rejected heat for the same electricity.
- More energy per kg → fewer kilograms for the same fuel energy.

**Boundary conditions**

- 8,760 hours applies to an ordinary year.
- The Carnot limit applies to heat engines, not to solar panels or water turbines.
- Fleet averages help you judge what is *normal*. Only physical limits show what is *impossible*.
- A yearly ledger says nothing about any particular hour.

**The unaided routine:** rating → yearly energy → fuel or land → efficiency → check every limit → give a verdict.
