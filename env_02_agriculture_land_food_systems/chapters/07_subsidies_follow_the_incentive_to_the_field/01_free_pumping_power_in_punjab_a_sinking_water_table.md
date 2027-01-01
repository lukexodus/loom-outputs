## Free pumping power in Punjab, a sinking water table

### Advance Organizer

**Where you are.** Chapter 7, Unit 53 of 66. This chapter follows a subsidy past the farmer's bank account and into the field.

**Two refreshers:**

- **Price, cost and margin** (ch00.it11): margin is what is left after costs are taken from sales.
- **Pumping faster than rain refills** (ch02.it07): when more water leaves an underground store than returns to it, the water table (the level below which the ground is soaked) falls.

**The problem this solves.** "Free power helps farmers" describes who receives something. It doesn't tell you what happens to the water.

**Words you need first:**

| Term | Plain meaning |
| --- | --- |
| Tubewell | A narrow pipe drilled into the ground, with a pump |
| Paddy | Rice grown in a field that is often kept flooded |
| kWh | One "unit" of electricity on a power bill |
| Lakh, crore | 100,000 and 10 million |

**The real case.** Punjab, a farming state in north-west India, made farm electricity free in 1997-98. A 2025 news report counted about 14 lakh (1.4 million) tubewells and put the cost of the free power at nearly ₹10,000 crore (₹100 billion). [wtocentre.iift.ac.in](https://wtocentre.iift.ac.in/workingpaper/CWS_WorkingPaper_87_07072025.pdf)[tribuneindia](https://www.tribuneindia.com/news/punjab/plea-filed-in-ngt-against-early-sowing-of-paddy/amp)

The state's 2025-26 groundwater assessment, as reported in the news, found that yearly pumping was 152.22% of the amount that can safely be taken, down from 163.80% in 2021-22. That is an improvement, but anything above 100% still means more is being taken than that limit allows. [indianmasterminds](https://indianmasterminds.com/news/punjab-groundwater-levels-rise-2026-229618/)

---

> [!question] Entry Prediction  
> Power for pumping becomes free. Which result do you expect?
>
> **A.** Farmers have more money, and water use stays about the same.  
> **B.** Farmers pump somewhat longer, but grow the same crops.  
> **C.** Pumping time and the choice of crop can both change, and so can other people's wells.
>
> Pick one, and name the decision that would carry the effect to the water.

> [!check]- Answer & Why  
> **C.** Free power adds to income, but it also changes what the *next hour of pumping* costs the farmer. That cost enters two decisions: how long to run the pump, and which crop to plant. Both move water. A shares the most common error, which is stopping at income. B is partly right but misses crop choice, which can matter far more, as the worked example shows.

---

### Concrete-to-Abstract Model

#### Step 1: Picture the field

Look for six things in the picture: the **free-power pump**, the **flooded rice paddy**, **water seeping back**, the **old water table**, the **water table now**, and an **old dry well** beside a **deeper new bore**.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Cross-section of rice paddies fed by pumps, with the water table lowered from an earlier level, leaving a shallow well dry while a deeper bore still reaches water.](Attachments/ch07_it01_v1.jpg)
*Water pumped up is only partly returned; when the balance stays negative, the table sinks past older wells. Not to scale.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Step 2: Name the parts

**Input subsidy.** An *input* is something used up to produce a crop, such as seed, power or water. An input subsidy means the government pays part or all of its price. The more of the input you use, the more support you receive.

**Cost of one more unit to the user.** This is what the user pays for the *next* hour, litre or bag. Economists call it *marginal cost*. With free power, the electricity for one more pumping hour costs the farmer ₹0. It is not free to the state, which pays the power bill.

Free does not mean unlimited. Power arrives for limited hours each day (the same 2025 report used an average of eight hours). Pumps also wear out and cost money to repair. [tribuneindia](https://www.tribuneindia.com/news/punjab/plea-filed-in-ngt-against-early-sowing-of-paddy/amp)

**Incentive-to-physics chain.** This is the habit of tracing a policy one link at a time:

```mermaid
flowchart TD
    A[Policy: pumping power is free] --> B[Next pumping hour costs the farmer nothing for power]
    B --> C[Decision: how many hours to pump]
    B --> D[Decision: which crop to plant]
    C --> E[Flow: water withdrawn and partly returned]
    D --> E
    F[Flow: recharge from rain and canals] --> G[Stock: water stored underground]
    E --> G
    G --> H[Water table falls if more leaves than returns]
    H --> I[Deeper bores and bigger pumps needed]
    I --> J[More electricity per litre, paid by the state]
    H --> K[Older shallow wells stop working]
```

#### Step 3: Find the broken brake

Normally a falling water table pushes back. Water must be lifted further, each litre costs more, and farmers pump less. That is a feedback loop that slows itself.

Free power **cuts the link between depth and the farmer's power bill**. The extra electricity is still used, but someone else pays. A weaker brake remains: the farmer may have to pay for a deeper bore and a bigger motor.

#### Step 4: Turn water into metres

An aquifer (an underground layer that holds water) is not an open tank. Most of its volume is sand and other solid material. Call the fraction that is drainable water the **drainable share**.

If the share is 0.2, removing a 1 mm layer of water lowers the table by 5 mm.

$$
\text{change in water table} = \frac{\text{recharge} + \text{seep-back} - \text{pumped}}{\text{drainable share}}
$$

All water amounts are depths in mm over the same land. A negative answer means the table falls.

**Invariant:** a subsidy moves the water table only through decisions that change flows. Follow **price → decision → flow → stock**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: one hectare, one rice season

All numbers below are **illustrative**, chosen for easy arithmetic. They are not Punjab measurements. We look at one season and leave other crops out.

The pump delivers 50 m³ per hour. On one hectare (10,000 m²), one hour is therefore a depth of 5 mm.

**1. What does one more hour cost?** The motor uses 10 kWh an hour, and power is worth ₹6 per kWh. The hour costs ₹60. Under free power the state pays it, and the farmer pays ₹0.

**2. How long does the rice farmer pump?**

| Pumping hours | Extra harvest value per hour | Worth it at ₹0? | Worth it at ₹60? |
| --- | --- | --- | --- |
| 1 to 160 | Above ₹100 | Yes | Yes |
| 161 to 200 | ₹100 | Yes | Yes |
| 201 to 240 | ₹20 | Yes | No |

*Why:* returns diminish. With a free hour, even a small gain is worth taking, so the farmer runs to 240 hours. At ₹60, the farmer stops at 200.

**3. Which crop?** Compare rice with maize, which needs less water here. "Margin before power" means sales minus every cost except electricity.

|  | Rice | Maize |
| --- | --- | --- |
| Margin before power, free case | ₹80,000 (240 h) | ₹74,000 (80 h) |
| Margin when power is free | **₹80,000** | ₹74,000 |
| Margin when the farmer pays | 80,000 − 800 − 12,000 = ₹67,200 (200 h) | 74,000 − 4,800 = **₹69,200** |

The ₹800 is the harvest lost by skipping 40 hours worth ₹20 each. Free power makes rice the better choice. Paid power makes maize the better choice.

**4. What happens underground?** Recharge from rain and canals is 350 mm. The drainable share is 0.2.

| Case | Pumped | Seep-back | Water balance | Table change |
| --- | --- | --- | --- | --- |
| Rice, 240 h | 1,200 mm | 700 mm | −150 mm | **0.75 m fall** |
| Rice, 200 h | 1,000 mm | 520 mm | −130 mm | 0.65 m fall |
| Maize, 80 h | 400 mm | 150 mm | +100 mm | **0.50 m rise** |

*Why trimming hours helps so little here:* much of the extra water was seeping back anyway. The crop switch changes how much water is **consumed** (gone to the air and not returned). So count consumption, not only pumping.

**5. Who else feels it?** Suppose many neighbouring farms grow rice, and the table starts 3 m down. A pump sitting at the surface can usually lift water by suction from only about 7 m. At 0.75 m a year, the table passes that depth during the sixth year. A neighbour's surface pump then fails, even though the neighbour received the same "benefit".

---

#### Your turn (faded)

Same hectare and pump (1 hour = 5 mm). Recharge is 400 mm and drainable share is 0.2. Power is worth ₹50 an hour. Ignore any trimming of hours.

|  | Rice | Other crop |
| --- | --- | --- |
| Hours | 260 | 100 |
| Margin before power | ₹90,000 | ₹84,000 |
| Seep-back | 700 mm | 200 mm |

Step one is done for you: rice pumps $260 \times 5 = 1{,}300$ mm.

> [!question] Complete the chain
>
> 1. Which crop wins with free power, and which when the farmer pays?
> 2. What is the water table change for each crop?
> 3. How much does the state pay per hectare for the rice farmer's power?

> [!check]- Answer & Why
>
> 1. **Free:** rice, ₹90,000 against ₹84,000. **Paid:** rice is 90,000 − 13,000 = ₹77,000, and the other crop is 84,000 − 5,000 = ₹79,000, so the other crop wins. The crop that pumps more loses more when each hour has a price.
> 2. **Rice:** 400 + 700 − 1,300 = −200 mm, and −200 ÷ 0.2 = −1,000 mm, a **1 m fall**. **Other crop:** 400 + 200 − 500 = +100 mm, a **0.5 m rise**.
> 3. 260 × ₹50 = **₹13,000**. This money keeps the price signal away from the farmer.

---

#### Misconception repair: "A subsidy's effect ends at the farmer's income"

Run an imaginary test on the first worked example. Give the farmer the same ₹14,400 that the free power was worth (240 h × ₹60), but as a fixed sum. The farmer gets it whatever is planted, and now pays for each hour.

| Gift | Best choice | Total | Water table |
| --- | --- | --- | --- |
| Free power | Rice | ₹80,000 | 0.75 m fall |
| Fixed ₹14,400 | Maize | 69,200 + 14,400 = ₹83,600 | 0.50 m rise |

The state spends the same amount on this farmer in both rows as the original 240-hour bill. The field behaves differently because **the cost of the next hour differs**. This test isolates the cause. It is not a ready-made policy.

**What the evidence says.** A study of Indian districts found that subsidy-driven pumping raised the value of water-intensive output and the area growing those crops. The response was real but modest: the estimated price elasticity was −0.18, meaning roughly 1.8% less pumping for a 10% higher power price. Do not expect every farm to flip crops as neatly as our example. [nber](https://www.nber.org/books-and-chapters/agricultural-productivity-and-producer-behavior/electricity-prices-groundwater-and-agriculture-environmental-and-agricultural-impacts-electricity)[m.nber.org](https://m.nber.org/conferences/2017/PGAs17/summary.html)

**Other things changing at the same time.** Rainfall, canal supply, seeds and how easily each crop sells also shape water use. Free power is one cause, not the only one. The reported recent improvement should not be credited to any single change without more evidence.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain why free power can keep a farmer pumping even as the water table sinks.

> [!check]- Answer & Why  
> As the table falls, each litre needs more electricity to lift. Normally the higher bill would discourage pumping. With free power the state pays that bill, so the farmer's cost for power on the next hour stays at ₹0. The self-slowing loop is largely cut, although the cost of deeper bores and repairs still pushes back a little.
>
> A full answer names **who pays**, the **next unit** and the **missing feedback**.

> [!question] 2. A new case  
> A government offers to pay 90% of the price of solar pumps to farmers who now use diesel pumps. A headline says: "Clean power, lower bills, everybody wins."
>
> Trace the chain. What happens to the cost of one more pumping hour, and what would you need to know before judging the water effect?

> [!check]- Answer & Why  
> **Classify it:** paying for part of a pump is an input subsidy on equipment.
>
> **Next hour:** with diesel, each hour burns fuel the farmer buys. With solar, sunlight costs nothing, so the next daylight hour costs close to ₹0, apart from wear.
>
> **Likely chain:** longer pumping and possibly thirstier crops, then more water consumed, then a lower table *if* consumption exceeds recharge. Sunlight hours still cap how long the pump can run.
>
> **Missing evidence:** recharge, current water table trend, crops likely to be planted, how much water seeps back, and any limit on pumping or on pump size.
>
> **Verdict:** the headline may be right about fuel and emissions from running the pumps, but it does not establish "everybody wins". Lower fuel use and greater water depletion can happen together. If the area is waterlogged (water table too close to the surface), extra pumping could even help.

---

### Retention Anchors

**Core primitives**

- **Input subsidy:** government pays part of the price of something used in production.
- **Cost of one more unit:** what the user pays for the next hour or litre; this guides "a bit more or not?"
- **Incentive-to-physics chain:** policy → price → decision → flow → stock → who else is affected.

**Causal edges**

- Free power → cheaper next hour → more pumping and thirstier crops become attractive.
- Consumption above recharge → falling table → older wells fail.
- Falling table → more electricity per litre → a larger public bill.

**Boundary conditions**

- Pumped is not the same as consumed, so subtract seep-back.
- The table falls only if the balance is negative.
- Limited power hours, repair costs and equipment costs restrain pumping.
- How large the crop response is must be measured, not assumed.

**One line to keep:** ask what the subsidy does to the *next unit*, then follow the water.
