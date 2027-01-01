## You Cannot Tank Electricity: Storage Is Conversion

### Advance Organizer

You have seen the duck-curve problem. Around midday, solar can offer more than customers are using, and some is **curtailed** (deliberately not produced or not accepted). A few hours later the sun sets and other sources must ramp up fast. The obvious idea is to save the noon surplus for the evening. This unit asks how much of it comes back.

Two ideas carry over:

- **No warehouse (ch03.it01):** supply must match demand at every instant.
- **Loss chain (ch02.it07):** when energy passes through several stages, you multiply the fractions that survive each one.

You will add three ideas: **storage as conversion**, **round-trip efficiency** and **standing losses**.

The stakes are practical. In California's main grid area, 3.4 million megawatt-hours (MWh) of large-scale wind and solar output was curtailed in 2024, and solar made up 93% of it. [eia](https://www.eia.gov/todayinEnergy/detail.php?id=65364)

> [!question] Entry Prediction  
> At noon you send 100 MWh of spare solar electricity into a **pumped-hydro** station, which uses electricity to pump water uphill and later lets it fall to make electricity again. Nothing breaks. At 7 pm you run all that water back down. How much electricity returns to the grid?
>
> A) 100 MWh B) about 99 MWh C) about 80 MWh D) none, because electricity cannot be saved
>
> Commit to a letter and a reason before opening.

> [!check]- Answer & Why  
> **C.** The water has to be pushed up by machines and later has to drive machines on the way down. Both passes lose some energy. **A** treats storage as a box. **B** counts only a small leak while waiting and misses the two conversions. **D** goes too far: you can save the *energy*, but in another form and at a cost.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one spring day

These figures are illustrative.

| Hour | Customers use | Situation | Operator's problem |
| --- | --- | --- | --- |
| 12:00–13:00 | 500 MWh | 600 MWh of supply on offer | 100 MWh has no user |
| 19:00–20:00 | 700 MWh | Solar nearly gone | Other supply must fill in |

At noon the operator cannot set 100 MWh aside as electricity. It must be curtailed, or something must **use it right now** to change the state of some material: lift water, drive chemical reactions in a battery, or spin a heavy wheel.

A fuel tank is different. Fuel is already a lump of stored chemical energy. You pour it in, it sits there, and keeping it requires no change of form.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![Left, a still fuel tank. Right, water pumped from a lower to an upper reservoir and later released through a turbine, with heat leaving both machines and evaporation leaving the upper reservoir.](Attachments/ch05_it04_v1.webp)
*Fuel waits in the form it arrived in. Electricity has to become something else, then be turned back.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

In the picture, the **pump** and **turbine** (a wheel spun by flowing water, which drives a generator) are the two places where energy changes form. The **upper reservoir** is where it waits, and waiting can cost something too.

#### Representational: follow the 100 MWh

**Worked example.** The pumping side (motor, pump, pipe) keeps 88% of what enters it. The generating side (pipe, turbine, generator) keeps 90% of what enters it. These are illustrative values.

```mermaid
flowchart LR
  A["Electricity in<br/>100 MWh"] --> B["Way up<br/>motor, pump, pipe<br/>keeps 88%"]
  B --> C["Raised water<br/>88 MWh stored by height"]
  C --> D["Way down<br/>pipe, turbine, generator<br/>keeps 90%"]
  D --> E["Electricity out<br/>79.2 MWh"]
  B -. "12 MWh" .-> H["Heat in the surroundings"]
  D -. "8.8 MWh" .-> H
  C -. "grows with waiting" .-> S["Evaporation and seepage"]
```

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Pump the water up | $100 \times 0.88 = 88$ MWh | Only this much ends up as height energy |
| 2. Wait 7 hours | about 88 MWh | We assume evaporation and seepage are negligible over a few hours |
| 3. Let it fall | $88 \times 0.90 = 79.2$ MWh | The 90% applies to what is **left**, not to the original 100 |
| 4. Compare out with in | $79.2 / 100 = 79.2\%$ | This is the fraction that made the whole trip |

The total loss is 20.8 MWh: 12 on the way up and 8.8 on the way down.

For a sense of scale, one cubic metre of water (1,000 kg) raised 360 m holds $1000 \times 9.81 \times 360$ joules, about 0.98 kWh. Holding 88 MWh therefore takes roughly 90,000 cubic metres of water.

#### Abstract: the invariant rule

**Storage is conversion.** Electricity goes into another form, waits, and is converted back.

**Round-trip efficiency** is electricity out divided by electricity in. The Greek letter $\eta$ ("eta") stands for efficiency:

$$
\eta_{\text{round trip}} = \frac{E_{\text{out}}}{E_{\text{in}}}
$$

**Standing losses** are energy that drains away while the store waits. If a fraction $s$ of what remains is lost in each time period, then after $n$ periods the fraction still there is $(1-s)^n$. It is compound interest running backwards.

$$
E_{\text{out}} = E_{\text{in}} \times \eta_{\text{up}} \times (1-s)^{n} \times \eta_{\text{down}}
$$

Here $\eta_{\text{up}}$ covers the way into storage and $\eta_{\text{down}}$ the way out, whether or not anything physically moves up or down.

> [!question] Faded example: a battery  
> A battery site takes in 200 MWh. An **inverter** (electronics that convert between the grid's alternating current and the battery's one-way current) and the cells keep 92% on the way in. The site loses 1% of what remains per day and waits 3 days. The way out keeps 90%.
>
> 1. Energy stored: $200 \times 0.92 = $ ____
> 2. Left after waiting: (step 1) $\times\ 0.99^{3} = $ ____
> 3. Delivered: (step 2) $\times$ ____ $=$ ____
> 4. Round-trip efficiency: ____

> [!check]- Answer & Why
>
> 1. **184 MWh** is stored.
> 2. $184 \times 0.970299 \approx$ **178.5 MWh**. Each day's 1% comes out of what is still there, so the fractions multiply.
> 3. $178.5 \times 0.90 \approx$ **160.7 MWh**.
> 4. $160.7 / 200 \approx$ **80.3%**.
>
> Waiting changed the answer. With no wait it would have been $0.92 \times 0.90 = 82.8\%$.

### First-Principles Mechanism & Misconceptions

#### Why something always goes missing

Every real conversion has a side effect that makes heat. Current heats wires and battery internals (current squared times resistance). Water rubs against pipes and churns in the turbine. Bearings have friction.

That energy is not destroyed. It ends up as slightly warmed surroundings. From your entropy ledger, heat at close to the surroundings' temperature is nearly useless for making electricity again. So each pass keeps less than 100%, and two passes compound the shortfall.

This means a store is **not a source**. While filling it is a load, while emptying it is a supplier, and over a full round trip it consumes energy. What it offers is a shift in **time**. Getting 79 MWh back in the evening can still be far better than curtailing 100 MWh at noon.

You can also run the rule backwards. To **get** 100 MWh out of the pumped-hydro example, you must put in $100 / 0.792 \approx 126$ MWh.

#### Misconception 1: "Electricity can be stored like fuel in a tank"

> [!question] Predict  
> A plant uses spare solar electricity to make hydrogen from water and keeps the gas in a tank. Someone says, "See, we tanked the electricity." What is in the tank, and what must happen before a light bulb can use it?

> [!check]- Refute & Repair  
> **Refute:** the tank holds hydrogen, a fuel that was *manufactured* using electricity. No electricity is inside. A fuel cell or turbine must convert it back.
>
> **Repair:** the fuel may sit like fuel, but you paid a conversion to create it and will pay another to use it. A 2021 industry note put this hydrogen round trip at less than 40%. [projectfinance](https://www.projectfinance.law/publications/storage-efficiencies)

One boundary: **capacitors** do hold energy electrically, without making a chemical or lifting anything. They still lose some in use and leak while waiting, and they are not how grids move large amounts of solar from noon to evening.

#### Misconception 2: "A battery gives back everything put into it"

> [!question] Predict  
> A battery takes 100 MWh from the grid and is emptied again an hour later, so there is hardly any time to leak. Will 100 MWh come back?

> [!check]- Refute & Repair  
> **Refute:** no. A short wait shrinks standing losses but leaves both conversions. US data for 2019 showed large grid batteries averaging 82% round-trip efficiency and pumped storage 79%.  
> [eia](https://www.eia.gov/todayinEnergy/detail.php?id=46756)  
> **Repair:** expect a loss on the way in, another on the way out, and a further one that depends on waiting and on equipment such as cooling that runs meanwhile.

Those two percentages are historical fleet averages, not constants of nature. A particular site can differ with its design, age and operation.

#### When the ratio can mislead

- **Which meters?** A figure for battery cells alone leaves out inverters, transformers and cooling, so it will look better than a figure measured where the site meets the grid.
- **How long a wait?** "Round-trip efficiency" without a waiting time may omit standing losses.
- **Same start and end?** The store must finish holding what it held at the start. Otherwise energy saved earlier gets counted as output.
- **Any outside help?** A reservoir also fed by a river receives energy that the pumps never supplied.

> [!question] Quick check: backup for a blackout  
> A battery is filled and set aside to help restart equipment after a blackout. It loses 2% of what remains each month and is left untopped for 6 months. What fraction remains inside, and what does keeping it full cost?

> [!check]- Answer & Why  
> $0.98^{6} \approx 0.886$, so about **88.6%** remains, before any loss on the way out. Keeping it full means buying replacement energy again and again, even if no blackout ever happens. Readiness has an energy cost.

### Contrasting Cases

The values in the first three rows are illustrative.

| Store | Form while waiting | Way in × way out | Loss while waiting | Returned after 10 hours |
| --- | --- | --- | --- | --- |
| Pumped hydro | Height of water | $0.88 \times 0.90 = 79\%$ | Negligible over hours | about 79% |
| Battery | Chemical | $0.91 \times 0.90 = 82\%$ | Small; assume 0.05% per hour | about 81% |
| Flywheel (heavy spinning wheel) | Motion | $0.95 \times 0.95 = 90\%$ | Large; assume 5% per hour | about **54%** |

The flywheel has the best conversions and the worst waiting. After one minute it would return nearly 90%. After 10 hours, $0.90 \times 0.95^{10} \approx 0.54$. The same spinning-mass physics that steadies grid frequency for seconds is a poor way to carry noon energy into the night.

**Non-examples: these look like storage of electricity but are not.**

| Case | Why it is not |
| --- | --- |
| An oil tank beside a power station | No electricity went in. It is a fuel supply awaiting its first conversion into electricity. |
| A tariff that credits your bill for rooftop solar sent out at noon, which you "use" at night | The credit is bookkeeping. Your noon electricity was used at noon, and your night electricity is produced at night. |

As a rough scale check, suppose all 3.4 million MWh curtailed in California in 2024 could have entered stores returning 80%. About 2.7 million MWh would have come back and 0.7 million MWh would have been lost. This sketch does not show that enough equipment existed to take it in.

### Exit Check (Unassisted Production)

Answer each on paper before opening it.

> [!question] 1. Mechanism recall  
> Explain to a neighbour why less electricity comes out of a store than went in. Name the two kinds of loss and say which one depends on time.

> [!check]- Answer & Why  
> Electricity cannot be set aside as it is, so it is converted to another form and later converted back. **Conversion losses** occur on both passes, mostly ending as heat. **Standing losses** drain the store while it waits, so they depend on time. The energy is not destroyed; it is no longer available as electricity.

> [!question] 2. Discrimination  
> Store A keeps 90% through its two conversions and loses 2% of what remains per hour. Store B keeps 80% through its conversions and has negligible standing loss. Which returns more after 1 hour? After 12 hours?

> [!check]- Answer & Why  
> **1 hour:** A gives $0.90 \times 0.98 = 88.2\%$, beating B's 80%.
>
> **12 hours:** A gives $0.90 \times 0.98^{12} \approx 70.6\%$, so B wins.
>
> Neither store is "more efficient" until you say how long it must wait.

> [!question] 3. Novel transfer: a utility filing  
> A utility asks its commission to approve a battery. The filing says: "The 400 MWh of solar we curtail on a spring day will be stored, and all 400 MWh will serve evening customers." The way in keeps 92%, the way out keeps 91%, and the wait is short enough to ignore. Test the claim. How much would have to go in to deliver 400 MWh?

> [!check]- Answer & Why  
> $400 \times 0.92 \times 0.91 = 334.9$ MWh returns at the battery site. The claim overstates it by about **65 MWh**.
>
> Delivering 400 MWh takes $400 / 0.8372 \approx 478$ MWh in, which is more than the stated surplus.
>
> Ask where each efficiency is metered and whether cooling and other site use is included. Losses between the battery and customers would reduce the delivered figure further.

> [!question] 4. Spiral link: the whole chain  
> A pumped-hydro station takes in 50 MWh and returns it with 79% round-trip efficiency. Grid delivery then keeps 95%. How much reaches customers? While pumping, does the station count as supply or demand in the instant-by-instant balance?

> [!check]- Answer & Why  
> $50 \times 0.79 \times 0.95 \approx$ **37.5 MWh**. Storage adds links to the loss chain from ch02.it07.
>
> While pumping, the station is **demand**. While generating, it is **supply**. Storage does not suspend the rule from ch03.it01: the grid still balances at every instant.

### Retention Anchors

**Primitives**

- **Storage as conversion:** electricity becomes height, chemical or motion energy, then is converted back.
- **Round-trip efficiency:** electricity out ÷ electricity in, with meters and waiting time stated.
- **Standing loss:** drain during waiting; multiply by $(1-s)$ once per period.

**Causal edges**

- Two conversions → losses multiply → output is less than input.
- Longer wait → more standing loss → lower round trip.
- Surplus at noon → store acts as extra demand → part returns as evening supply.

**Refuted misconceptions**

- ✗ "Electricity sits in storage like fuel in a tank." ✓ Something else is stored, and conversion is paid for in both directions.
- ✗ "A battery gives back everything." ✓ It returns only a fraction, even after a short wait.

Sources:

- [US EIA: utility-scale batteries and pumped storage round-trip efficiency](https://www.eia.gov/todayinEnergy/detail.php?id=46756)
- [US EIA: solar and wind curtailments in California](https://www.eia.gov/todayinEnergy/detail.php?id=65364)
- [Project Finance NewsWire: storage efficiencies](https://www.projectfinance.law/publications/storage-efficiencies)
