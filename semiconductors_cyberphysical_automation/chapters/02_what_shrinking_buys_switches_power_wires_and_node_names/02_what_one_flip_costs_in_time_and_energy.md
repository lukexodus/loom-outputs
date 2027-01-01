## What one flip costs in time and energy

### Advance Organizer

**Where you are:** Chapter 2 of 9. You have met the transistor as a switch with no moving parts. This unit attaches a **time** and an **energy** to each use of that switch.

**Two refreshers:**

- **Charge, energy, power, heat:** a capacitor is a bucket for charge, energy is measured in joules, power is joules per second, and current pushed through a resistance makes heat.
- **The switch:** a voltage on the gate controls whether current can pass between source and drain, and switches wired together make logic.

**Problem solved:** when a pitch says "faster" or "lower power", you can ask which physical quantity changed and what it cost elsewhere.

> [!question] Entry Prediction  
> A block of logic has its supply lowered from 1.0 V to 0.8 V, a 20% cut. Commit to an answer for each:
>
> 1. Does each switch change its output sooner, later, or in the same time?
> 2. Does the energy per change fall by less than 20%, exactly 20%, or more?
> 3. If all changes stop but the supply stays connected, is the power zero?

> [!check]- Answer & Why
>
> 1. **Later**, for typical chip switches. Less charge has to move, but the current that moves it drops by an even larger fraction.
> 2. **More than 20%.** Voltage counts twice in the energy, so it falls by 36%.
> 3. **No.** A switch that is "off" still lets a little current through.

### Concrete-to-Abstract Model

#### A grounded case

Picture a camera controller in a sealed box above a bottling line (an illustrative case). The box runs warmer when the chip processes more images per second. It also stays slightly warm when the line stops and the chip is doing no work. So there are two kinds of spending: one for **doing things**, one for **being powered**.

#### Inside one stage

Call one **stage** a pair of switches that drives one output. The upper switch connects the output to the supply, and the lower switch connects it to **ground** (the 0 V reference). Normally one is on and the other off.

The output feeds the gates of later switches through a thin metal strip. Together they act as one bucket for charge, called the **load capacitance** $C$. A **flip** is the output changing from empty to full, or from full to empty.

```mermaid
flowchart TD
    S["Supply at voltage V"] -->|"filling: supply gives C × V²"| U["Upper switch, on while filling<br/>half the energy becomes heat here"]
    U -->|"charge Q = C × V arrives at current I"| N["Output: load capacitance C<br/>stores half the energy"]
    N -->|"emptying: the same charge leaves"| L["Lower switch, on while emptying<br/>stored half becomes heat here"]
    L --> G["Ground, 0 V"]
    S -.->|"small leak through the switch pair, even with no flips"| G
```

#### Time for one flip

The bucket needs charge $Q = C \times V$. Current is charge per second, so the time is charge divided by current:

$$
t \approx \frac{C \times V}{I}
$$

This is the **switching delay**. A bigger bucket or a higher fill level takes longer, and a stronger current takes less time.

#### Energy for one flip

The supply pushes all the charge $Q$ out at the full voltage $V$, so it spends $Q \times V = CV^2$. The bucket's voltage rises from 0 to $V$, averaging $V/2$, so the bucket ends up holding only $\tfrac{1}{2}CV^2$.

The other $\tfrac{1}{2}CV^2$ became heat in the upper switch. When the bucket empties, the stored half becomes heat in the lower switch.

$$
E_{\text{fill and empty}} = CV^2
$$

Current $I$ does not appear. A stronger current finishes sooner but produces the same heat per flip.

#### From one flip to power

A **clock** is a steady beat that paces the chip. Its frequency $f$ is in **hertz** (Hz), meaning beats per second. Not every output changes on every beat, so let $\alpha$ (the **activity factor**) be the fraction of beats on which a stage does one fill, later followed by one empty.

**Switching power** is energy per fill-and-empty times how often it happens:

$$
P_{\text{sw}} = \alpha \times C \times V^2 \times f
$$

**Leakage power** comes from the small current $I_{\text{leak}}$ that gets past an off switch:

$$
P_{\text{leak}} = V \times I_{\text{leak}}
$$

Clock frequency does not appear in leakage power.

#### The link between delay and clock

Stages often work in a chain, each waiting for the one before. The whole chain must finish within one beat:

$$
\text{stages in chain} \times t \le \frac{1}{f}
$$

### Worked → Faded Practice + Misconception Repair

#### Worked example: a block at 1.0 V

All values are made-up round numbers. Small-unit prefixes: **femto** (f) is $10^{-15}$, **pico** (p) is $10^{-12}$, and **nano** (n) is $10^{-9}$.

| Quantity | Value |
| --- | --- |
| Load per stage, $C$ | 2 fF |
| Supply, $V$ | 1.0 V |
| Current while flipping, $I$ | 50 µA |
| Leak current per stage, $I_{\text{leak}}$ | 20 nA |
| Longest chain | 20 stages |
| Stages in block | 10 million |
| Activity factor, $\alpha$ | 0.1 |
| Clock, $f$ | 1.0 GHz ($10^9$ beats per second) |

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Charge | $2\text{ fF} \times 1.0\text{ V} = 2\text{ fC}$ | Find how much must move (C here is coulombs, the unit of charge) |
| 2. Delay | $2\text{ fC} \div 50\text{ µA} = 40\text{ ps}$ | Charge ÷ rate gives time |
| 3. Chain | $20 \times 40 = 800\text{ ps}$ | A 1 GHz beat lasts 1000 ps, so it fits. The limit is 1.25 GHz |
| 4. Energy | $2\text{ fF} \times (1.0)^2 = 2\text{ fJ}$ | Heat from one fill and empty |
| 5. Switching | $0.1 \times 2\text{ fJ} \times 10^9 = 0.2\text{ µW}$ per stage, **2.0 W** for the block | Count how often the energy is spent |
| 6. Leakage | $1.0 \times 20\text{ nA} = 20\text{ nW}$ per stage, **0.2 W** for the block | Every powered stage leaks |
| 7. Total | **2.2 W** | The two costs add |

#### Same block at 0.8 V

At this voltage, suppose measurement gives $I = 32$ µA and $I_{\text{leak}} = 15$ nA.

The current falls because a gate must reach a certain level before its switch turns on well, and the current depends on how strongly the gate is driven beyond that level. Lowering the supply weakens that drive. Here a 20% voltage cut costs 36% of the current.

| Result | 1.0 V | 0.8 V |
| --- | --- | --- |
| Delay per stage | 40 ps | $2 \times 0.8 \div 32\text{ µA} \to$ 50 ps |
| Fastest clock for 20 stages | 1.25 GHz | 1.0 GHz |
| Switching power at 1.0 GHz | 2.0 W | $2.0 \times 0.8^2 = 1.28$ W |
| Leakage power | 0.2 W | $0.8 \times 15\text{ nA} \times 10^7 = 0.12$ W |
| Total at 1.0 GHz | 2.2 W | 1.40 W |

Power fell by about 36%, and the spare speed disappeared. The block still meets 1 GHz, but with no margin.

#### Faded example: push the clock to 1.5 GHz

> [!question] Complete steps 2 to 4  
> At 1.2 V, suppose $I = 72$ µA and $I_{\text{leak}} = 27$ nA. Everything else matches the first table.
>
> 1. *(Done)* A 1.5 GHz beat lasts about 667 ps. At 1.0 V the chain needs 800 ps, so the voltage must rise.
> 2. Find the delay per stage at 1.2 V. Does the chain fit?
> 3. Find the switching power and leakage power.
> 4. Compare total power with 2.2 W. Is it 1.5 times as much?

> [!check]- Answer & Why  
> 2. $t = 2\text{ fF} \times 1.2\text{ V} \div 72\text{ µA} \approx 33.3$ ps. The chain takes about 667 ps, so it just fits, with no margin.  
> 3. Switching: $2.0 \times (1.2)^2 \times 1.5 = 4.32$ W. Leakage: $1.2 \times 27\text{ nA} \times 10^7 = 0.324$ W.  
> 4. The total is about 4.64 W, roughly **2.1 times** as much for 1.5 times the clock. The faster beat raises how often you pay, and the higher voltage needed to reach that beat raises the price of each payment.

#### Misconception repair

**"A switched-off transistor draws no power."** An off switch is a very poor path, but it is still a path. Stop the clock in the 1.0 V block and switching power drops to zero, while 0.2 W of leakage remains. Disconnecting the block's supply removes that leakage, although whatever the block was holding is usually lost unless saved first.

**"Lowering voltage saves power with no effect on speed."** The energy formula alone hides the cost. The delay formula contains both $V$ and $I$, and $I$ depends on $V$. In the example, the delay rose from 40 ps to 50 ps. A clock running at 1.2 GHz would have worked at 1.0 V and failed at 0.8 V.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Two stages have the same $C$ and $V$, but one supplies twice the current. Explain what happens to the time and the heat for one fill.

> [!check]- Answer & Why  
> The time halves because the same charge $CV$ moves at twice the rate. The heat stays at $\tfrac{1}{2}CV^2$ because it is the gap between what the supply gives ($CV^2$) and what the bucket keeps ($\tfrac{1}{2}CV^2$). Neither amount depends on how fast the charge moved.

> [!question] 2. Audit a new pitch  
> A vendor says: "Halve the clock on our motor-vibration monitor and you halve its energy use."
>
> The monitor uses the block above. Each second it has a job of 100 million beats, then stops its clock. The supply stays connected. It currently runs at 1.0 V and 1 GHz.
>
> 1. Compare energy per second at 1 GHz and 0.5 GHz, both at 1.0 V.
> 2. What happens at 0.5 GHz if the supply is also lowered to 0.8 V?
> 3. What further change would reduce leakage energy?

> [!check]- Answer & Why  
> At 1.0 V the whole block spends 2 nJ of switching energy per beat (2.0 W ÷ $10^9$ beats per second).
>
> 1. At **both** clock speeds, switching energy is $10^8 \times 2\text{ nJ} = 0.2$ J and leakage is $0.2\text{ W} \times 1\text{ s} = 0.2$ J, for **0.4 J**. The claim is false here. The slower clock halves switching *power*, but the job runs twice as long, and leakage lasts the full second either way.
> 2. Each stage now takes 50 ps, so the chain takes 1000 ps and fits easily in the 2000 ps beat. Switching energy is $0.2 \times 0.64 = 0.128$ J and leakage is 0.12 J, for **0.248 J**, a 38% saving. The slower clock helps because it *permits* a lower voltage.
> 3. Disconnect the supply after the job. At 0.8 V the job lasts 0.2 s, so leakage becomes $0.12 \times 0.2 = 0.024$ J and the total becomes 0.152 J. This assumes disconnecting and restarting cost nothing, which a real proposal would have to show.

### Retention Anchors

**Core primitives**

| Idea | Relation | Plain meaning |
| --- | --- | --- |
| Switching delay | $t \approx CV/I$ | Time to move the charge |
| Switching power | $P_{\text{sw}} = \alpha CV^2 f$ | Cost of doing things |
| Leakage power | $P_{\text{leak}} = V I_{\text{leak}}$ | Cost of being powered |

**Causal edges**

- Lower $V$ → much less switching energy, but less current → longer delay → lower maximum clock.
- Faster clock at the same $V$ → proportionally more switching power, if the chain still fits the beat.
- Faster clock that needs more $V$ → power rises faster than the clock.
- Longer powered time → more leakage energy.

**Boundary conditions**

- $CV/I$ is an estimate, since the current changes during a flip. It is most useful for comparing cases.
- $CV^2$ assumes the output swings fully between 0 and $V$. It omits a smaller loss while both switches are briefly partly on.
- Leakage current rises noticeably as a chip gets hotter.
- The model treats the load as a single capacitor and the connection to it as ideal.
- A nanometre figure in a roadmap does not by itself tell you $C$, $V$, $I$ or $I_{\text{leak}}$. Do not assume speed or power improves in proportion to it. Ask for the values and the test conditions.

**Next:** *The free lunch and why it ended* uses these quantities to examine what shrinking the switch buys.
