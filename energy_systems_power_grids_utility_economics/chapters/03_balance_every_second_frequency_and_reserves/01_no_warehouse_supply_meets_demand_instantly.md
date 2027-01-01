## No Warehouse: Supply Meets Demand Instantly

### Advance Organizer

So far you have added up energy hour by hour, using rectangles under a power-versus-time graph. This chapter zooms in from one hour to **one second**.

An hourly total can look perfectly balanced while something goes badly wrong inside that hour. To read a blackout post-mortem or judge a storage claim, you need to know what happens at the moment demand changes.

Three refreshers:

- **Stocks and flows:** a stock (water in a bathtub) changes only when its inflow and outflow differ.
- **Plant to socket:** power goes from generation through transmission and distribution to the load.
- **Making electricity:** many power plants use a **turbine** (a bladed wheel pushed by steam, water or gas) to spin a generator.

> [!question] Entry Prediction  
> At 2:00:00 pm a cement works switches on a huge motor, adding 30 MW of demand. The power plants need several seconds to let in more steam or water.
>
> Where does the energy for the motor's **first second** come from?
>
> - A. Spare electricity sitting in the power lines
> - B. A stockpile of electricity made earlier
> - C. The motion of generators that are already spinning
> - D. Nowhere, so the motor waits until the plants catch up

> [!check]- Answer & Why  
> **C.** The motor draws power at once. The turbines have not yet increased their push, so the difference comes out of the spinning machines, which **slow down slightly**.
>
> A and B assume the grid keeps a tank of electricity, but wires carry energy and do not stock it up for later. D would require the motor to know about the power plants, and it simply draws power when its switch closes.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: pedaling against a brake

Picture yourself on an exercise bike with a heavy wheel, pedaling steadily. Someone suddenly presses a brake pad harder against the wheel.

Before your legs react, the wheel **starts to slow**. The extra work against the brake is being paid for by the wheel's motion. To stop the slowing, you must push harder.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A cyclist on a stationary bike; a brake pad is pressed onto the heavy wheel, which begins to slow before the rider pushes harder.](Attachments/ch03_it01_v1.jpg)
*The extra drag is felt by the spinning wheel before the legs respond.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

In this picture, your legs are the turbines, the wheel is the spinning generators, and the brake is the demand. The analogy breaks in one way: a real grid has many generators spread over a wide area, not one wheel under one rider.

#### Representational: an island grid, moment by moment

A small island's turbines supply 500 MW. Customers receive 480 MW, and 20 MW is lost in delivery. Then the motor starts, and the generators must now send out 30 MW more (including any extra delivery loss).

| Moment | Turbine input | Electrical output (loads + losses) | Taken from the spin | Machines |
| --- | --- | --- | --- | --- |
| Before | 500 MW | 500 MW | 0 MW | steady |
| First second after | 500 MW | 530 MW | 30 MW | slowing |
| Turbines raised to 530 | 530 MW | 530 MW | 0 MW | steady, but slower than before |
| Turbines raised to 540 | 540 MW | 530 MW | −10 MW (put back) | speeding back up |

Notice the last two rows. Matching the new demand only **stops** the slowing. Winning back the lost speed takes a little extra.

```mermaid
flowchart LR
    T["Turbines<br/>power in"] --> G["Spinning generators"]
    G --> W["Power lines<br/>carry, do not stockpile"]
    W --> L["Loads and delivery losses<br/>power out"]
    S["Motion of the spin"] -->|"covers a shortfall, machines slow"| G
    G -->|"absorbs a surplus, machines speed up"| S
```

#### Abstract: two rules

**Instantaneous power balance** means that at *every single moment*, not just on average over an hour, the power going out must be coming from somewhere.

$$
P_{\text{turbines}} + P_{\text{from spin}} = P_{\text{loads}} + P_{\text{losses}}
$$

**The imbalance is drawn from the spinning machines.** Rearranged:

$$
P_{\text{from spin}} = (P_{\text{loads}} + P_{\text{losses}}) - P_{\text{turbines}}
$$

- **Positive:** demand exceeds turbine input, so the machines slow.
- **Negative:** turbine input exceeds demand, so the machines speed up.
- **Zero:** speed holds steady.

(We ignore the generators' own small conversion losses to keep the books simple.)

#### Worked example

**Problem:** On the island, how much energy comes out of the spin in the first second after the motor starts?

1. **Find the power going out.** $500 + 30 = 530$ MW. *Why:* the motor draws as soon as it is switched on.
2. **Find the turbine input.** It is still 500 MW. *Why:* moving valves and building up steam or water flow involves a delay.
3. **Find the gap.** $530 - 500 = 30$ MW. *Why:* this power is being delivered, so it must have a source, and the spin is what supplies it.
4. **Turn power into energy.** $30 \text{ MW} \times 1 \text{ s} = 30 \text{ MJ}$. *Why:* energy equals power times time.
5. **Convert to a familiar unit.** $30 \text{ MJ} \div 3.6 \text{ MJ/kWh} \approx 8.3 \text{ kWh}$. *Why:* this shows the scale, roughly a day of electricity for a modest household, taken from the machines in one second.

#### Your turn (faded example)

> [!question] A factory switches off  
> The island is steady at 500 MW in and 500 MW out. A factory drawing 40 MW (including its share of losses) suddenly switches off. The turbines have not yet responded.
>
> 1. Electrical output is now 460 MW. *(given)*
> 2. Turbine input is still 500 MW. *(given)*
> 3. **You:** find $P_{\text{from spin}}$, say what happens to the machines, and find the energy moved in 2 seconds in kWh.

> [!check]- Answer & Why  
> $P_{\text{from spin}} = 460 - 500 = -40$ MW. The negative sign means 40 MW is going **into** the spin, so the machines speed up.
>
> Over 2 s: $40 \times 2 = 80$ MJ, and $80 \div 3.6 \approx 22.2$ kWh.
>
> The surplus does not pile up in the wires as saved electricity. It shows up as faster spinning.

### First-Principles Mechanism & Misconceptions

#### Why the machines slow down

A generator that is delivering more electrical power is **physically harder to turn**. A bicycle lamp dynamo gives the same feeling: connect the lamp and pedaling gets a little harder.

So when the cement motor switches on, the generators feel more resistance right away. The turbine push has not changed. More resistance with the same push means slowing. No message or decision is needed.

The reverse also holds. Less demand means less resistance, and the same push speeds the machines up.

#### Where the rule applies, and where it stops

- **It lasts seconds, not hours.** The spin is a cushion that buys time. If the shortfall continues, the machines keep slowing until protective equipment has to disconnect parts of the system.
- **It needs spinning machines.** A solar panel has no spinning part, so it has no motion to give up in this way. What that means for grids with much solar is a later question.
- **Balance is not the same as good health.** The energy books balance even during the slowdown, because the spin fills the gap. The warning sign is that the machines are changing speed.

#### Misconception: "Electricity is made ahead of time and stockpiled like fuel"

> [!question] Predict  
> Every plant on a grid has weeks of fuel on site. Then a few large sources of generation suddenly stop delivering. Can customers still lose power within minutes?

> [!check]- Answer & Why  
> **Yes.** Fuel is a stockpile of *energy that has not yet become electricity*. It helps only as fast as working plants can convert it.

**Refute with a real case.** On 9 August 2019 in Great Britain, a lightning strike on a power line was followed within about a minute or so by the loss of well over 1,000 MW of generation. Protective equipment disconnected around a million customers. The trigger was not a fuel shortage. The problem was a sudden shortage of **power being produced right then**, larger than the grid's fast backup could cover.

**Repair the model.** Fuel is a stock. Electricity on the grid is a flow. To keep surplus electricity for later, you must first **convert** it into something that can wait, such as water raised uphill or chemicals in a battery, and then convert it back. Each conversion loses some energy.

### Contrasting Cases

#### Noon on a duck-curve day

At noon the island has sunny skies and modest demand:

| Item at noon | Power |
| --- | --- |
| Demand, including delivery losses | 400 MW |
| Solar panels could produce | 250 MW |
| Lowest workable output of the fuel plants | 200 MW |
| Surplus: $250 + 200 - 400$ | **50 MW** |

With no warehouse, the operator cannot simply "leave the extra in the grid." Over 3 hours the surplus is $50 \times 3 = 150$ MWh, and there are choices:

- **Curtail** it, meaning deliberately produce less solar than the panels could. The 150 MWh is never made.
- **Convert** it, for example by pumping water uphill. If 80% comes back (an illustrative figure), you get 120 MWh later and lose 30 MWh.

#### Side by side

| Situation | Can supply and use differ for hours? | What takes up a sudden mismatch? |
| --- | --- | --- |
| Big motor switches on | No | Spinning machines give up motion and slow |
| Large factory switches off | No | Spinning machines gain motion and speed up |
| Noon solar surplus | No | It must be prevented, curtailed or converted |
| **Non-example:** town water tank | **Yes** | Stored water; the level falls or rises |

The water tank is a true warehouse: pumps can fill it overnight and households can drain it in the morning. The grid's wires have no such tank.

#### Reading a storage claim

Suppose a utility's rate filing says a proposed battery will "store electricity in the grid." Read it as follows: while charging, the battery is an extra **load**; while discharging, it is a **source** holding a limited amount of energy. It can move energy from noon to evening, but supply and demand must still balance at every instant. Ask how much power it can deliver, how much energy it holds and how much is lost on the round trip.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A large load switches on. Without looking back, explain where the extra energy comes from in the first second, and why the machines change speed.

> [!check]- Answer & Why  
> It comes from the motion of the spinning generators. Delivering more electrical power makes them harder to turn, while the turbine push has not yet increased, so they slow and give up energy.
>
> A complete answer has all three links: **more draw → more resistance with the same push → slowing**.

> [!question] 2. Discrimination  
> Which one is **not** a stock of energy: (a) a coal pile, (b) water in a raised reservoir, (c) 500 MW moving along a transmission line, (d) a charged battery?

> [!check]- Answer & Why  
> **(c).** It is measured in MW, a rate of energy per unit time, so it is a flow. The other three are amounts that can sit and wait, and each must be converted before it becomes electrical power on the grid.

> [!question] 3. Novel transfer: a post-mortem  
> A grid is steady with 800 MW from turbines and 800 MW going out. A 120 MW plant disconnects. For the next 3 seconds, demand and the other turbines do not change. How much power comes from the spin, and how much energy in kWh? A report says, "We had 30 days of fuel, so supply was secure." What is wrong with that?

> [!check]- Answer & Why  
> Turbine input falls to 680 MW while output stays at 800 MW, so **120 MW** comes from the spin of the machines still connected.
>
> Energy: $120 \times 3 = 360$ MJ, and $360 \div 3.6 = 100$ kWh.
>
> Thirty days of fuel says something about supply over weeks. It says nothing about whether enough **power** can be produced in the next few seconds.

> [!question] 4. Spiral link: back to the bathtub  
> Map the bathtub onto this unit. What plays the inflow, the outflow and the water level? Where does the comparison break?

> [!check]- Answer & Why  
> Inflow is turbine power. Outflow is loads plus delivery losses. The water level is how fast the machines are spinning: it falls when outflow exceeds inflow and rises when inflow exceeds outflow.
>
> It breaks on **how long the buffer lasts**. A tub can hold water for days, while the spin can cover a large gap only briefly and cannot be saved up for the evening peak.

### Retention Anchors

**Primitives**

- **Instantaneous power balance:** at every moment, power going out has a source.
- **Imbalance drawn from spinning machines:** the first-moment gap between turbine input and demand changes the speed of the generators.

**Causal edges**

- Demand up → generators harder to turn → machines slow
- Demand down → generators easier to turn → machines speed up
- Turbines match demand → speed stops changing
- Turbines briefly exceed demand → lost speed is recovered
- Surplus with nowhere to go → prevent, curtail or convert

**Refuted**

- "Electricity is stockpiled like fuel." Fuel, raised water and batteries are stocks; power on the grid is a flow.
- "The wires hold spare electricity." They carry it.
- "Plenty of fuel means secure supply." What matters each second is power that can be delivered *now*.

**Carry forward:** if the machines slow whenever demand outruns turbine input, their speed tells you something. The next unit shows how to read it.
