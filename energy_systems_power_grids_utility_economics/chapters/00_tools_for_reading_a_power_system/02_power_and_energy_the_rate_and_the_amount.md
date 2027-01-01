## Power and Energy: The Rate and the Amount

### Advance Organizer

In the last unit you read "500 MW" and "900 kWh" as a number, a prefix and a unit. This unit explains why those two units measure **different kinds of thing**.

The difference matters whenever you check a claim about a **grid** (the network connecting power stations to users):

- A blackout report says how much generation switched off, and for how long.
- A battery announcement says it is "100 MW". For how many hours?
- A solar farm is told to turn down on a sunny afternoon. How much electricity went unmade?
- In a **rate case** (a formal review of a power company's request to set its prices), filings list power stations in MW and electricity sales in MWh.

**The problem this unit solves:** given how fast something delivers energy and how long it runs, work out how much it delivers.

> [!question] Entry Prediction  
> The power goes out. You have a fully charged backup battery labelled **2 kWh**. Assume it can run any one of these appliances and that all 2 kWh reaches them.
>
> - An electric kettle, rated **2,000 W**, kept boiling nonstop
> - A few LED lamps and a Wi-Fi router, **40 W** in total
>
> How long does the battery last in each case? Write down two numbers, even if they are guesses.

> [!check]- Answer & Why  
> The kettle: **1 hour**. The lamps and router: **50 hours**.
>
> The battery holds one fixed amount, 2,000 watt-hours. The kettle takes 2,000 of them every hour, while the lamps and router take only 40 every hour. The label "2 kWh" tells you *how much* is there. It does not tell you *how long* it lasts until you know *how fast* it is being used.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Stay in the blackout. Here is the same 2 kWh battery used four different ways (illustrative appliances).

| What you run | How fast it uses energy | How long the battery lasts | Total amount delivered |
| --- | --- | --- | --- |
| Kettle | 2,000 W | 1 hour | 2,000 Wh |
| Room heater | 1,000 W | 2 hours | 2,000 Wh |
| Television | 100 W | 20 hours | 2,000 Wh |
| Lamps and router | 40 W | 50 hours | 2,000 Wh |

Read across any row and multiply the second column by the third. You always get the last column. A fast user for a short time and a slow user for a long time can take the **same amount**.

#### Step 2: A bridge you already know

A car dashboard shows two different things. The **speedometer** says how fast you are covering distance right now. The **odometer** (the trip counter) says how much distance you have covered in total.

<!-- tapestry-visual:start id=ch00.it02.v1 -->
![Side-by-side diagram pairing a speedometer with electrical power as a rate, and a trip distance counter with electrical energy as an amount.](Attachments/ch00_it02_v1.jpg)
*Speed is to distance as power is to energy.*
<!-- tapestry-visual:end id=ch00.it02.v1 -->

**What carries over:** speed × time = distance, and power × time = energy. A speedometer reading alone never tells you how far you went.

**Where the analogy breaks:** the unit names are built the opposite way round.

|  | Rate | Amount |
| --- | --- | --- |
| Driving | km **per hour** (the "per" is visible) | km |
| Electricity | kW (the "per" is **hidden** inside the name) | kW **× hour** |

This reversal causes much of the confusion between kW and kWh.

#### Step 3: Naming the pieces

**Energy** is an amount: how much gets delivered to do something, such as heating water or lighting a room. Its basic unit is the **joule (J)**. One joule is roughly what it takes to lift a small apple (about 100 g) by one metre.

**Power** is energy per unit of time: how much energy is delivered in each second. Its unit is the **watt (W)**, and it means exactly this:

$$
1\ \text{W} = 1\ \text{joule every second}
$$

So a 100 W lamp takes 100 J in the first second, another 100 J in the next, and so on. After 5 seconds it has taken $100 \times 5 = 500$ J. You have just multiplied power by time.

Joules are tiny for grid work, so the industry counts in **watt-hours (Wh)**. One watt-hour is the energy delivered by 1 W running for 1 hour. An hour has 3,600 seconds, so:

$$
1\ \text{Wh} = 1\ \tfrac{\text{J}}{\text{s}} \times 3{,}600\ \text{s} = 3{,}600\ \text{J}
$$

The prefixes work as usual, so $1\ \text{kWh} = 1{,}000\ \text{Wh} = 3{,}600{,}000\ \text{J}$.

#### Step 4: The invariant rule

```mermaid
flowchart LR
    P["Power: the rate<br/>W, kW, MW"] --> X(("multiply"))
    T["Running time<br/>seconds, hours"] --> X
    X --> E["Energy: the amount<br/>J, Wh, kWh, MWh"]
```

For a **steady** power $P$ running for a time $t$, the energy $E$ is:

$$
E = P \times t \qquad P = \frac{E}{t} \qquad t = \frac{E}{P}
$$

Keep the units matched: kW with hours gives kWh, MW with hours gives MWh, and W with seconds gives J.

---

### First-Principles Mechanism & Misconceptions

#### Why multiplication?

"Power" already means "this much energy in **each** unit of time". If each hour brings the same delivery, then the total is that delivery counted once per hour:

- 3 kW means 3 kWh arrives in each hour.
- Over 4 hours: $3 + 3 + 3 + 3 = 12$ kWh.
- Multiplication is the short way to write it: $3\ \text{kW} \times 4\ \text{h} = 12\ \text{kWh}$.

Nothing here needs memorising. If you forget the formula, ask "how much each hour, and how many hours?"

#### Boundary conditions

- **The power must be steady.** If it changes during the run, one multiplication using a single reading gives the wrong total. A later unit handles changing power.
- **A rating is not a measurement.** The number printed on an appliance or plant (its **rating**) describes what it is built to draw or deliver. A fridge that switches itself on and off does not draw its rated power all day. A 500 MW plant may be delivering 200 MW, or nothing.
- **A battery has two separate limits.** Its kW or MW figure limits how *fast* it can deliver. Its kWh or MWh figure limits how *much* it can deliver. Passing one check does not mean it passes the other.
- **Real equipment loses some energy** as unwanted heat. The examples here ignore that.

#### Misconception 1: "kW and kWh are basically the same thing"

> [!question] Predict  
> Two batteries are offered to cover a blackout in which a district needs a steady 100 MW.
>
> - Battery A: 100 MW, 100 MWh
> - Battery B: 100 MW, 400 MWh
>
> A salesperson says, "Both are 100 MW batteries, so they do the same job." Is that right? How long does each one last?

> [!check]- Answer & Why  
> It is wrong. A lasts $100 \div 100 = 1$ hour. B lasts $400 \div 100 = 4$ hours.
>
> **Refute:** if MW and MWh meant the same thing, the matching "100 MW" would settle the comparison. It does not, because a district still dark in hour two gets nothing from A.
>
> **Repair:** MW answers "how fast can it deliver?" MWh answers "how much can it deliver in total?" A storage claim with only one of the two is incomplete.

#### Misconception 2: "Electricity use is measured in kilowatts per hour"

> [!question] Predict  
> Someone writes: "This heater uses 1.5 kW per hour, so in 4 hours it uses 6 kW." The number 6 looks sensible. Cancel the units and see what you actually get.

> [!check]- Answer & Why  
> Written as stated, the calculation is:
>
> $$
> 1.5\ \tfrac{\text{kW}}{\text{h}} \times 4\ \text{h} = 6\ \text{kW}
> $$
>
> **Refute:** the answer comes out in kW, which is a rate. But the question was about a total amount. The number is right by luck of the wording, and the unit is wrong.
>
> **Repair:** "The heater draws 1.5 kW. In 4 hours it uses $1.5\ \text{kW} \times 4\ \text{h} = 6$ kWh." It is also correct to say it uses 1.5 kWh each hour.

A kW is already "per second". Writing "kW per hour" divides by time a second time. That would describe how quickly the *power itself* is changing, for example a town's draw climbing by 2 MW every hour. That can be a meaningful statement, but it is not an amount of energy.

```mermaid
flowchart TD
    A["Read the unit in the claim"] --> B{"What form is it?"}
    B -->|"J, Wh, kWh, MWh"| C["An amount of energy"]
    B -->|"W, kW, MW"| D["A rate: power"]
    B -->|"MW per hour"| E["How fast a power is changing"]
    D --> F["Need a running time<br/>before you can get an amount"]
```

---

### Contrasting Cases

#### Worked Example 1: Solar turned down

On some sunny days, a grid has more solar power available than it can use, and the grid's controllers order farms to deliver less. This is called **curtailment**. (You may see it discussed with a chart nicknamed the "duck curve", which a later unit teaches you to read.)

**Illustrative case:** a solar farm could deliver 200 MW but is held to 50 MW for 3 hours. Both figures stay steady. How much energy went undelivered?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Find the missing rate | $200 - 50 = 150$ MW | Only the gap went undelivered. The farm still supplied 50 MW. |
| 2. Check the units match | MW and hours | These combine directly into MWh. |
| 3. Multiply by the time | $150\ \text{MW} \times 3\ \text{h} = 450$ MWh | Each hour loses 150 MWh, and there are 3 such hours. |
| 4. Make it tangible | $450{,}000\ \text{kWh} \div 900 = 500$ | This equals a month's use for 500 homes that each use 900 kWh a month. |

Step 4 compares *amounts* only. It does not show that those homes could have used the energy at those particular hours.

#### Worked Example 2: A clinic in a blackout

**Illustrative case:** a clinic's essential equipment draws a steady 7.5 kW. Its battery holds 60 kWh and can deliver at most 10 kW. How long can it run?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Check the rate limit | $7.5$ kW is below $10$ kW | If the equipment needed power faster than the battery can give it, stored energy would not help. |
| 2. Choose the form of the rule | $t = E / P$ | Time is the unknown. |
| 3. Divide | $60\ \text{kWh} \div 7.5\ \text{kW} = 8$ h | Count how many hourly portions of 7.5 kWh fit into 60 kWh. |

#### Faded Example A: Solve for the rate

A utility's filing shows that a plant rated 500 MW delivered 6,000 MWh over one 24-hour day, at a steady output.

- Step 1: the unknown is power, so use $P = E / t$.
- Step 2: you complete it.

> [!question] Your turn  
> What was the plant's output, and how does it compare with its rating?

> [!check]- Answer & Why
>
> $$
> P = \frac{6{,}000\ \text{MWh}}{24\ \text{h}} = 250\ \text{MW}
> $$
>
> The plant ran at 250 MW, which is 250 MW below its rating. **Why:** the delivered energy reveals the actual rate. The 500 MW rating alone would have suggested $500 \times 24 = 12{,}000$ MWh, twice what was delivered.

#### Faded Example B: Watch the time unit

> [!question] Your turn  
> A 1,500 W heater runs for 40 minutes. How many kWh does it use? Choose your own steps.

> [!check]- Answer & Why
>
> 1. Convert the power: $1{,}500\ \text{W} = 1.5$ kW.
> 2. Convert the time: $40\ \text{min} \times \frac{1\ \text{h}}{60\ \text{min}} = \frac{2}{3}$ h.
> 3. Multiply: $1.5\ \text{kW} \times \frac{2}{3}\ \text{h} = 1$ kWh.
>
> **Why the conversions:** kWh means kilowatts multiplied by hours. Using 40 directly would give 60, a figure in kilowatt-minutes.

#### Side by side

| Case | Power | Time | Energy | What it shows |
| --- | --- | --- | --- | --- |
| Kettle, one boil | 2 kW | 3 min (0.05 h) | 0.1 kWh | High power, little energy |
| Wi-Fi router, one day | 10 W | 24 h | 0.24 kWh | Low power, **more** energy than the boil |
| Power station | 500 MW | 2 h | 1,000 MWh, or 1 GWh | Same rule at grid size |
| **Non-example:** "a 300 MW solar farm" | 300 MW rating | not given | **cannot be found** | No time, and a rating is not actual output |

---

### Exit Check (Unassisted Production)

Answer without looking back, then open each explanation.

> [!question] 1. Mechanism recall  
> Explain to a friend why energy equals power multiplied by time. Start from what a rate means, not from the formula.

> [!check]- Answer & Why  
> A strong answer says: power tells you how much energy is delivered in **each** unit of time. If that stays the same, the total is that amount counted once for every unit of time that passes, which is multiplication.
>
> **Why it matters:** this reasoning also tells you when the rule fails. If each hour does not bring the same delivery, you cannot count one amount repeatedly.

> [!question] 2. Discrimination  
> Which statements use the units sensibly? Fix the others.
>
> - (a) "The plant is rated at 800 MW."
> - (b) "The city used 800 MW last year."
> - (c) "The home used 350 kWh in June."
> - (d) "The heater consumes 2 kW per hour."

> [!check]- Answer & Why
>
> - (a) **Sensible.** A rating describes a rate.
> - (b) **Faulty.** A year's use is an amount, so it needs a unit such as MWh or GWh. The figure 800 MW cannot simply be relabelled without knowing what was meant.
> - (c) **Sensible.** An amount over a stated period.
> - (d) **Faulty.** Say "draws 2 kW" or "uses 2 kWh each hour".

> [!question] 3. Novel transfer: a storage claim  
> An announcement says: "Our 50 MW, 200 MWh battery can keep a town that draws a steady 80 MW running for 2.5 hours." Do you accept it? What if the town drew 40 MW?

> [!check]- Answer & Why  
> **Reject the 80 MW claim.** The energy arithmetic works, since $80 \times 2.5 = 200$ MWh. But the battery can deliver at most 50 MW, so it cannot supply 80 MW for any length of time on its own.
>
> At 40 MW it passes the rate check, and it could run for $200 \div 40 = 5$ hours (ignoring losses).
>
> **Why:** the amount and the rate are separate limits, and the claim must satisfy both.

> [!question] 4. Novel transfer: a blackout report  
> A power station delivering a steady 400 MW switches itself off for safety and stays off for 90 minutes. A report says: "The system lost 400 MW per hour, or 600 MW in total." Rewrite it correctly.

> [!check]- Answer & Why  
> "The system lost 400 MW of power for 1.5 hours, so 600 MWh of energy went undelivered by this station."
>
> $400\ \text{MW} \times 1.5\ \text{h} = 600$ MWh.
>
> **Why:** the loss of output is a rate (400 MW), and the total is an amount (600 MWh). This assumes the station would otherwise have held 400 MW. It also does not say how much electricity customers lost, because other stations may have filled some of the gap.

> [!question] 5. Spiral link: back to "500 MW" and "900 kWh"  
> Say what kind of quantity each one is. Then express 900 kWh in MWh and in joules, and find how long a plant delivering a steady 500 MW takes to deliver that much.

> [!check]- Answer & Why  
> 500 MW is a **rate** (power). 900 kWh is an **amount** (energy).
>
> - $900\ \text{kWh} = 0.9$ MWh
> - $900 \times 3{,}600{,}000 = 3{,}240{,}000{,}000$ J, or 3.24 GJ
> - $t = 0.9\ \text{MWh} \div 500\ \text{MW} = 0.0018$ h, which is **6.48 seconds**
>
> **Why:** you can only compare the two after bringing in time. The plant's rate, run for a few seconds, produces the amount a 900 kWh-a-month home uses in a month.

---

### Retention Anchors

**Primitives**

- **Energy:** an amount. Units: J, Wh, kWh, MWh.
- **Power:** energy per unit time. Units: W, kW, MW. $1\ \text{W} = 1$ J/s.
- **Watt-hour:** 1 W sustained for 1 hour, equal to 3,600 J.

**Causal edges**

- Steady power + longer running time → proportionally more energy.
- Fixed stored energy + higher power draw → shorter running time.
- Power need above a battery's power limit → the battery cannot meet it, however much it stores.

**Refuted misconceptions**

- ✗ "kW and kWh are interchangeable." → kW is how fast. kWh is how much.
- ✗ "Use is measured in kW per hour." → Use is measured in kWh, which is kW **times** hours.
- ✗ "A MW rating tells you the energy delivered." → You need the actual power and the time it ran.
