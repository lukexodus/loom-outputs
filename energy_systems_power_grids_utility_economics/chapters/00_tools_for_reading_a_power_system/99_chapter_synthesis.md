## Chapter 0 Synthesis: Tools for Reading a Power System

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Quantity = number + unit<br/>prefixes change size only"] --> PE["Power (MW) is a rate<br/>Energy (MWh) is an amount"]
    PE --> LG["Load graph<br/>height = power, area = energy"]
    LG --> SIZE["Peak sizes equipment<br/>Area sets energy to supply"]
    SIZE --> IN["Input needed = output ÷ survival"]
    PCT["Percentages<br/>multiply survival, weight by share"] --> IN
    PE --> SF["Stocks and flows<br/>storage: MWh held, MW in or out"]
    SF --> FB["Feedback and delay<br/>balance or amplify"]
    FB --> NET["Networks<br/>shared signals, redundancy, cascades"]
    SIZE --> NET
    NET --> COST["Costs<br/>fixed, variable, marginal, opportunity"]
    IN --> COST
    TIME["Money across time<br/>capital recovery"] --> COST
    COST --> INC["Incentives<br/>who decides, what changes for them"]
    INC -->|"shapes what gets built and run"| NET
    PROG["Programs, loops, conditions<br/>repeat and check calculations"] -.-> LG
    PROG -.-> IN
    PROG -.-> TIME
```

**The chapter in one line:** read the units, find *how much* and *how fast*, trace what is lost or stored, check what happens when something fails, then ask what it costs and who has a reason to act.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **Power (MW)** vs **energy (MWh)** | Asking how fast, or whether equipment can keep up | Asking how much, or how long storage lasts | A large battery may still be too slow, and a powerful one may run out |
| **Prefix conversion** vs **W to Wh** | Changing size only (MW to kW) | A time is known, so you multiply power by it | Relabelling W as Wh invents a duration |
| **Peak** vs **average** demand | Sizing lines, plants and battery MW | Finding total energy over a period | Equipment sized to the average is overloaded at the peak |
| **Multiplying survivals** vs **weighting by share** | Losses happen one after another | Flow is split across different routes | Stages get averaged, or parallel routes get chained |
| **Stock** vs **flow** | Counting what is there now | Describing how quickly it changes | You think a stock stops rising because inflow stopped growing |
| **Balancing** vs **reinforcing** loop | The response shrinks the disturbance | The response makes it bigger | A cascade is mistaken for self-correction |
| **Shared signal** vs **central command** | Parts can act on a common reading with local rules | A job needs one decision-maker to instruct parts | You assume coordination always needs a controller, or never does |
| **Average** vs **marginal** cost | Describing cost per unit across all output | Deciding whether to make one more unit | Fixed costs distort a short-run choice |
| **Dividing by $n$** vs **capital recovery** | Only when the interest rate is zero | Money has a yearly rate | The yearly cost of an investment looks too low |
| **Running total** vs **running maximum** | You need a sum or a count | You need the highest value | Energy gets reported as a peak, or the reverse |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: The evening squeeze  
> A town can import at most 80 MW. Its demand in four one-hour blocks from 17:00 to 21:00 is **70, 95, 105, 80 MW**. A full battery in the town is rated **30 MW** and can deliver **50 MWh**. Its round-trip efficiency is 80%.
>
> 1. Can the battery cover the demand above the import limit?
> 2. How much energy must be bought later to refill what was used?
> 3. Would your answer to 1 change if demand were 80, 80, 120, 80 MW?

> [!check]- Answer & Why  
> **1. Yes.** Only the part above 80 MW counts: 0, 15, 25 and 0 MW.
>
> - Energy: 15 MWh + 25 MWh = **40 MWh**, which is within 50 MWh.
> - Power: the largest gap is **25 MW**, which is within 30 MW.
>
> **2.** Refill energy = 40 MWh ÷ 0.80 = **50 MWh**. You divide because 40 MWh is what survived the round trip.
>
> **3. Yes, it now fails.** The energy needed is still 40 MWh, but the gap is **40 MW** and the battery can give only 30 MW. The town is 10 MW short for that hour.
>
> **Lesson:** storage must pass two separate tests, MW and MWh.

> [!question] Problem 2: Is the line upgrade worth it?  
> A utility sends energy to town by two routes. Of the energy **sent in**, 75% takes a route that loses 4% and 25% takes a route that loses 12%. Customers receive **470 MWh every day**, and each MWh sent in costs $50.
>
> An upgrade costing **$800,000** would cut the 12% loss to 8%, with the same split. It lasts 10 years, and money costs 8% a year.
>
> 1. What is the combined loss now?
> 2. Do the yearly savings cover the yearly capital charge?
> 3. If the utility passes all loss costs straight to customers, what problem appears?

> [!check]- Answer & Why  
> **1.** Weight the survival fractions by share:
>
> $$
> 0.75 \times 0.96 + 0.25 \times 0.88 = 0.94
> $$
>
> The combined loss is **6%**. It is not 4% + 12% = 16%.
>
> **2. No.**
>
> - Energy sent in now: 470 ÷ 0.94 = 500 MWh per day.
> - After the upgrade, survival is 0.95, so the input is 470 ÷ 0.95 ≈ 494.74 MWh per day.
> - Yearly saving: 5.26 MWh × $50 × 365 ≈ **$96,100**.
> - Yearly capital charge: the capital recovery factor is about 0.14903, so $800,000 × 0.14903 ≈ **$119,200**.
>
> The saving falls short by about $23,100 a year. Dividing $800,000 by 10 gives $80,000 and would wrongly approve the project. This assumes a constant price and demand, and counts no other benefits.
>
> **3.** The utility would pay for the upgrade while customers received the loss savings. Even a worthwhile upgrade might then be ignored unless the pay rules let the utility recover its cost or share the benefit.

> [!question] Problem 3: The program that says "no problem"  
> Demand is recorded every half hour. This program should report the energy above an 80 MW limit.
>
> 
>
```python
demand_mw = [60, 90, 110, 70]
step_hours = 0.5
limit_mw = 80

for power_mw in demand_mw:
    over_mwh = 0
    if power_mw > limit_mw:
        over_mwh = over_mwh + power_mw

print("Energy above limit:", over_mwh, "MWh")
```
>
> What does it print? Find all the errors and give the correct result.

> [!check]- Answer & Why  
> It prints **0 MWh**. There are three errors:
>
> 1. `over_mwh = 0` is inside the loop, so each pass wipes the total. The last reading, 70, is below the limit.
> 2. It adds the whole reading, not the part above the limit.
> 3. It never multiplies by the time step, so it adds MW and calls the result MWh.
>
> 
>
```python
over_mwh = 0
for power_mw in demand_mw:
    if power_mw > limit_mw:
        over_mwh = over_mwh + (power_mw - limit_mw) * step_hours
```
>
> Hand check: (10 MW + 30 MW) × 0.5 h = **20 MWh**.
>
> **Lesson:** a program can run without any error message and still answer the wrong question.

> [!question] Problem 4: Two lines, one town  
> A town draws a steady **100 MW** through two identical lines, each able to carry **70 MW**. The load splits equally. The town also has a battery rated **40 MW** that can deliver **20 MWh**.
>
> 1. One line fails and nothing else acts. What happens?
> 2. If the battery responds at once, how long can it hold things together?
> 3. The repair takes 2 hours. How much must demand be reduced, from the start, for the battery to last?

> [!check]- Answer & Why  
> **1.** The surviving line is asked to carry 100 MW with a 70 MW limit. Its protection can be expected to disconnect it, leaving the town without power. Two lines did not mean full backup.
>
> **2.** The gap is 100 − 70 = 30 MW. The battery can supply that rate, for 20 MWh ÷ 30 MW = ⅔ h, or **40 minutes**.
>
> **3.** To last 2 hours, the battery can average only 20 MWh ÷ 2 h = 10 MW. Line plus battery then give 80 MW, so demand must fall by **20 MW**.
>
> **Lesson:** the battery buys time. Someone still has to use that time, and it helps to decide in advance who reduces demand and what they are paid.

### Novel Transfer Challenge

> [!question] The overnight bus depot  
> A depot must recharge **20 electric buses** between midnight and 05:00.
>
> - Each bus needs **240 kWh** stored in its battery.
> - Charging is **90%** efficient.
> - Each charger draws up to **100 kW** from the grid and can be turned down.
> - The rest of the depot uses a steady **200 kW**.
> - The grid connection is limited to **1,500 kW**.
>
> A consultant says: "All 20 chargers at full power would exceed the limit, so you must pay **$600,000** for a bigger connection." A charging controller would cost **$120,000**. Assume both last 10 years and money costs 8% a year.
>
> 1. Is the consultant right that full-power charging exceeds the limit?
> 2. Is a bigger connection necessary?
> 3. Would charging in two full-power batches work, with each bus staying plugged in until full?
> 4. Compare the yearly capital charges.
> 5. Each charger is told to speed up when the site has spare power and slow down when it does not. The site meter reading arrives late. What could go wrong?
> 6. What would you ask about the consultant before accepting the advice?

> [!check]- Answer & Why  
> **1. Yes.** 20 × 100 kW + 200 kW = **2,200 kW**, well above 1,500 kW.
>
> **2. No, not on these figures.**
>
> - Grid energy needed: 20 × 240 kWh ÷ 0.90 ≈ **5,333 kWh**.
> - Spare capability: (1,500 − 200) kW × 5 h = **6,500 kWh**.
> - Spreading the charging evenly takes about 1,067 kW, or about 53 kW per bus. The site total is about **1,267 kW**.
>
> A short program makes the check repeatable:
>
> 
>
```python
bus_count = 20
need_kwh = 240
efficiency = 0.90
window_hours = 5
other_kw = 200
limit_kw = 1500

grid_kwh = bus_count * need_kwh / efficiency
total_kw = grid_kwh / window_hours + other_kw
print("Site power:", round(total_kw), "kW")
if total_kw > limit_kw:
    print("Over the limit")
else:
    print("Within the limit")
```
>
> **3. No.** At most 13 chargers can run at full power (1,300 kW ÷ 100 kW). Each bus needs about 2.67 h, so two batches take about **5.33 h**, longer than the window. Having enough energy capability does not guarantee that a particular schedule works. Turning chargers down, or swapping buses partway, solves it.
>
> **4.** Using a factor of about 0.14903:
>
> - Bigger connection: about **$89,400** a year.
> - Controller: about **$17,900** a year.
>
> The controller is cheaper by about $71,500 a year. This leaves out running costs and future growth, such as more buses.
>
> **5.** All chargers read the same late signal. They may all speed up together, overshoot the limit, all slow down together, and repeat. Delay plus strong correction causes oscillation. Gentler steps and a safety margin below 1,500 kW help. A safe fallback setting is also needed if the signal is lost.
>
> **6.** Ask **who decides, and what changes for them**. A consultant paid a percentage of construction cost earns more from the bigger connection. That does not prove the advice is wrong, but it is a reason to check the calculation yourself.
