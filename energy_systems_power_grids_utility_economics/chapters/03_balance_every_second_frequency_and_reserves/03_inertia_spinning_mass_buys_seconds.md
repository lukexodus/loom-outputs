## Inertia: Spinning Mass Buys Seconds

### Advance Organizer

So far in this chapter, you have seen that supply must match demand at every instant, and that frequency shows when it doesn't. This unit asks the next question: **when a power plant suddenly drops out, how fast does frequency start to fall?**

| Step in the chapter | Question it answers |
| --- | --- |
| No warehouse | Why must supply and demand match right now? |
| Frequency | How can anyone tell they don't match? |
| **Inertia (this unit)** | **How fast does the mismatch show up, and how much time is there?** |
| Next unit | How do machines start pushing back? |

Two quick refreshers:

- **Turning something into electricity:** many power plants spin a generator, while a solar panel makes electricity with no spinning generator.
- **Frequency:** it is the grid's shared speedometer, measured in hertz (Hz, cycles per second), and it falls when demand exceeds supply.

> [!question] Entry Prediction  
> Two grids run at 50 Hz. Each suddenly loses the same 1 gigawatt (GW) power plant. Grid A has **twice as much energy stored in its spinning machines** as Grid B.
>
> At the first instant, how fast does Grid B's frequency fall compared with Grid A's: the same, about 1.4 times as fast, twice as fast, or four times as fast? Commit to one and give a reason.

> [!check]- Answer & Why  
> **Twice as fast.** Both grids have the same power gap, so each draws the same energy from its spinning machines every second. Grid B has half as much stored, so each second takes twice as big a share of it. The rest of this unit shows why that share sets the speed of the fall.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a real blackout

On 9 August 2019, lightning struck a power line in Great Britain. Almost at once, an offshore wind farm and a gas-fired power station lost output. Further losses followed, and about a million customers lost electricity.

A blackout like this has a trigger and several contributing conditions. Here we isolate just one piece: **the first instant after supply suddenly disappears.**

Homes and factories were still drawing power. No one had yet had time to decide anything. The missing power came out of the machines that were already spinning.

#### A hand-held version

Lift a bicycle's back wheel, spin it, and touch the tyre lightly. The wheel slows. A heavier wheel spinning at the same speed slows more gradually, because it holds more energy.

- The **wheel** stands for all the grid's large spinning machines, locked together.
- Your **touch** stands for the power gap.
- The **wheel's speed** stands for grid frequency.

**Where the comparison breaks:** you can let a wheel coast to a stop. A grid has to stay very close to its normal frequency.

#### The store: energy in rotating mass

A generator's spinning part, the **rotor**, can weigh hundreds of tonnes. A spinning object holds energy. It holds more when it is heavier, when its mass sits farther from the axle, and when it spins faster.

The grid's total store of this energy is what people call its **inertia**. We measure it in **gigawatt-seconds (GW·s)**: 1 GW·s is the energy delivered by 1 GW for one second. (Grid operators often write GVA·s. For this unit, read it as GW·s.)

#### Representational: the chain of causes

```mermaid
flowchart LR
    A["A plant trips<br/>(protective disconnection)"] --> B["Supply is now<br/>less than demand"]
    B --> C["The gap is drawn from<br/>spinning rotors"]
    C --> D["Rotors slow down"]
    D --> E["Frequency falls"]
    S["More stored<br/>rotating energy"] -. "less slowing each second" .-> D
```

#### From the chain to a rule

**Step 1: speed and frequency move together.** The synchronous machines are locked to the grid. If frequency is 1% lower, they are all spinning 1% slower.

**Step 2: stored energy depends on speed squared.** At 99% of normal speed, the energy left is $0.99 \times 0.99 = 0.9801$, or about 98%. So **a 1% fall in frequency releases about 2% of the store.**

**Step 3: the gap sets the draining time.** Let $E$ be the stored energy at normal frequency and $\Delta P$ ("delta P") the size of the power gap. The time needed to release 2% of the store is:

$$
\text{time} = \frac{0.02 \times E}{\Delta P}
$$

**Step 4: divide the fall by the time.** With normal frequency $f_0$, a 1% fall is $0.01 \times f_0$. Dividing this by the time above gives the **rate of change of frequency**, shortened to **RoCoF** ("ROH-koff"):

$$
\text{RoCoF} = \frac{f_0 \times \Delta P}{2 \times E}
$$

The units work out: $\text{Hz} \times \text{GW} \div \text{GW·s} = \text{Hz per second}$. After a loss of supply, this is a rate of **fall**.

**The invariant:** the starting rate of fall grows with the size of the gap and shrinks as stored energy grows. **Halve the inertia and the starting rate doubles.**

### Worked Example, Then Your Turn

The numbers here are illustrative. A 50 Hz grid stores 200 GW·s and suddenly loses 1 GW.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find the gap | $\Delta P = 1$ GW | Only the sudden mismatch drains the store. |
| 2. Apply the rule | $50 \times 1 \div (2 \times 200) = 0.125$ Hz/s | This turns energy drain into speed of fall. |
| 3. Time to fall 0.5 Hz | $0.5 \div 0.125 = 4$ s | This shows how much time the store buys. |
| 4. Check with energy | 0.5 Hz is 1% of 50 Hz. 2% of 200 is 4 GW·s. At 1 GW, that lasts 4 s. | Two routes agree. |
| 5. Halve the inertia | $50 \times 1 \div (2 \times 100) = 0.25$ Hz/s | Half the store means twice the rate, so only 2 s to fall 0.5 Hz. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" role="img" aria-label="Frequency against time for two grids after losing 1 GW. The grid with 100 GW·s falls twice as steeply as the grid with 200 GW·s.">  
<title>Halving inertia doubles the starting slope (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="380" fill="`#ffffff`" />  
<text x="320" y="26" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#222222`">Same 1 GW loss, two stores (svg_diagram)</text>  
<line x1="80" y1="60" x2="80" y2="300" stroke="`#555555`" stroke-width="1.5" />  
<line x1="80" y1="300" x2="560" y2="300" stroke="`#555555`" stroke-width="1.5" />  
<line x1="80" y1="60" x2="560" y2="60" stroke="`#bbbbbb`" stroke-dasharray="4 4" />  
<line x1="80" y1="180" x2="560" y2="180" stroke="`#bbbbbb`" stroke-dasharray="4 4" />  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="72" y="64" text-anchor="end">50.0 Hz</text>  
<text x="72" y="184" text-anchor="end">49.5 Hz</text>  
<text x="72" y="304" text-anchor="end">49.0 Hz</text>  
<text x="80" y="320" text-anchor="middle">0</text>  
<text x="200" y="320" text-anchor="middle">1</text>  
<text x="320" y="320" text-anchor="middle">2</text>  
<text x="440" y="320" text-anchor="middle">3</text>  
<text x="560" y="320" text-anchor="middle">4</text>  
<text x="320" y="342" text-anchor="middle">Seconds after the trip</text>  
<text x="320" y="364" text-anchor="middle">Schematic: starting slopes extended, assuming nothing else acts</text>  
</g>  
<line x1="80" y1="60" x2="560" y2="180" stroke="`#1f6fc5`" stroke-width="3" />  
<line x1="80" y1="60" x2="560" y2="300" stroke="`#c45a00`" stroke-width="3" stroke-dasharray="9 5" />  
<text x="360" y="105" font-family="sans-serif" font-size="14" fill="`#1f6fc5`">200 GW·s: 0.125 Hz/s</text>  
<text x="150" y="250" font-family="sans-serif" font-size="14" fill="`#c45a00`">100 GW·s: 0.25 Hz/s</text>  
</svg>

> [!question] Faded Example  
> A 60 Hz grid stores 300 GW·s and loses 2 GW.
>
> - Step 1 is done for you: $\Delta P = 2$ GW.
> - Step 2: find the starting RoCoF.
> - Step 3: at that rate, how long does it take to fall 1 Hz?
> - Step 4: repeat steps 2 and 3 with half the inertia.

> [!check]- Answer & Why
>
> - **RoCoF:** $60 \times 2 \div (2 \times 300) = 0.2$ Hz/s.
> - **Time to fall 1 Hz:** $1 \div 0.2 = 5$ s.
> - **With 150 GW·s:** $60 \times 2 \div (2 \times 150) = 0.4$ Hz/s, so 2.5 s.
>
> The gap did not change. The store that it drains is half as large, so the same frequency fall arrives in half the time.

### First-Principles Mechanism & Misconceptions

#### Why it happens without anyone acting

Inertia needs no sensor, message or decision. The rotors give up energy **by slowing down**. The energy release and the frequency fall are the same physical event.

#### When the rule applies

- It gives the **starting** rate, in the first instant after the loss.
- It assumes no other source has yet added power.
- It assumes demand stays unchanged. In real grids, some equipment draws a little less as frequency falls, which eases the fall slightly.
- $E$ counts only spinning machines that are locked to grid frequency.

#### Misconception 1: "Inertia can cover a shortfall for as long as needed"

> [!question] Predict  
> A grid stores 200 GW·s and has a 1 GW gap. Since $200 \div 1 = 200$, can inertia cover the gap for 200 seconds?

> [!check]- Answer & Why  
> **No.** Taking all 200 GW·s would mean bringing every machine to a standstill.
>
> **Refute:** even a fall from 50 to 49 Hz, which is large for a grid, releases only about 4% of the store: 8 GW·s. That is roughly **8 seconds** of a 1 GW gap.
>
> **Repair:** inertia buys time. It changes how steeply frequency falls, but it does not close the gap. Added supply or reduced demand must do that.

This connects to "no warehouse". A store of 200 GW·s is about 56 megawatt-hours. If total demand were 30 GW, the whole store would equal under 7 seconds of demand, and only a small slice is usable. It is a **shock absorber, not a fuel tank**.

#### Inverter-connected sources

An **inverter** is an electronic converter. It turns the one-way electricity from a solar panel or battery into the alternating form the grid uses. Many modern wind turbines also connect through this kind of electronics.

A source connected this way is not mechanically locked to grid frequency. By default, it supplies **no automatic inertia**.

#### Misconception 2: "Batteries and inverters cannot help hold frequency"

> [!question] Predict  
> A grid battery has no spinning parts. After a plant trips, can it do anything to slow or stop the fall in frequency?

> [!check]- Answer & Why  
> **Yes, if it is set up to do so.**
>
> **Refute:** an inverter can measure frequency and raise the battery's output within a fraction of a second. This shrinks the gap itself. Some newer designs, called **grid-forming** inverters, can also be programmed to react much like a spinning machine.
>
> **Repair:** "No automatic physical inertia" does not mean "no help". The help must be designed in, and it needs both stored energy and spare output capacity above what the device is already delivering.

The fast response forms a balancing loop: frequency falls, the battery adds power, the gap shrinks, and the fall slows. Any delay in that loop matters. Lower inertia means frequency travels farther while the response is still getting started.

### Contrasting Cases

#### Which things provide what?

A **synchronous condenser** is a generator-like machine with no engine. The grid keeps it spinning in step.

| Case | Has spinning parts? | Automatic inertia? | Can add power quickly after a trip? |
| --- | --- | --- | --- |
| Synchronous gas, coal, nuclear or hydro generator that is connected | Yes | **Yes** | Inertia does this briefly. A sustained increase needs more fuel or water input (next unit). |
| Synchronous condenser | Yes | **Yes** | Only the brief release from its rotor |
| Typical modern wind turbine behind electronics | Yes | **Not by default** | Only with special controls, within physical limits |
| Battery with fast-response controls | No | **Not physical inertia** | Yes, with stored energy and spare capacity |
| **Non-example:** solar at full available output, standard controls | No | **No** | No extra power available |

The test for automatic inertia is not "does it spin?" It is **"does it spin locked to grid frequency?"**

#### Same rule, different causes

All three grids run at 50 Hz.

| Grid | Stored energy | Sudden loss | Starting RoCoF |
| --- | --- | --- | --- |
| X | 200 GW·s | 1 GW | 0.125 Hz/s |
| Y | 100 GW·s | 1 GW | 0.25 Hz/s |
| Z | 200 GW·s | 2 GW | 0.25 Hz/s |

Y and Z fall equally fast for different reasons: Y has less stored energy, while Z has a bigger gap. A post-mortem needs both numbers.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without quoting the formula, explain why frequency falls after a plant trips and why more inertia slows the fall.

> [!check]- Answer & Why  
> Demand now exceeds supply, so the gap is drawn from the energy in the locked spinning machines. Losing energy makes them slow, and frequency is tied to their speed. With a larger store, the same drain each second is a smaller share of the total, so speed changes more gradually.

> [!question] 2. Discrimination  
> A planner wants more **automatic physical inertia**. Which option provides it: more solar panels, a battery with fast-response controls, or a synchronous condenser? Does that make the other two useless for frequency?

> [!check]- Answer & Why  
> **The synchronous condenser** provides it, because its rotor spins locked to the grid. The battery can still help by adding power quickly. Solar with suitable controls and spare output could also help, but adding panels alone does not provide inertia.

> [!question] 3. Novel transfer: a generation proposal  
> A 60 Hz island grid stores 6 GW·s. Its largest plant supplies 0.3 GW. A proposal would replace other spinning plants with solar, cutting the store to 3 GW·s. The 0.3 GW plant stays.
>
> Compare the starting RoCoF before and after if that plant trips. What would you ask the developer?

> [!check]- Answer & Why
>
> - **Before:** $60 \times 0.3 \div (2 \times 6) = 1.5$ Hz/s.
> - **After:** $60 \times 0.3 \div (2 \times 3) = 3$ Hz/s.
>
> A 1.5 Hz fall would take 1 second before and 0.5 seconds after, if the starting rate held.
>
> Ask what will add power, how quickly it acts, how much spare capacity and stored energy it has, and whether synchronous condensers or grid-forming inverters are included. The calculation exposes a problem to solve. It does not by itself prove that the proposal must be rejected.

> [!question] 4. Novel transfer: check a claim  
> "Our 50 Hz grid has 250 GW·s of inertia, so it can ride through a 2 GW loss for two minutes." Evaluate this claim.

> [!check]- Answer & Why  
> **It is wrong.** The starting RoCoF is $50 \times 2 \div (2 \times 250) = 0.2$ Hz/s. A 1 Hz fall takes only about 5 seconds if nothing else acts. The claim comes from $250 \div 2 = 125$ seconds, which assumes the rotors can give up all their energy and stop.

> [!question] 5. Spiral link  
> Use what you know about generators, solar panels and "no warehouse" to explain this: why can a grid with inertia survive the first instant of a mismatch, yet still need supply and demand to match?

> [!check]- Answer & Why  
> Connected spinning generators already hold motion energy, which can cover a gap immediately. A solar panel has no such locked rotor. The spinning store is small, and using it changes frequency. It can absorb a brief mismatch, but it cannot replace continuing supply.

### Retention Anchors

**Primitives**

- **Inertia:** energy stored in spinning mass that is locked to grid frequency.
- **RoCoF:** how many hertz frequency changes each second.
- **Inverter-connected source:** connected through electronics, with no automatic inertia by default.

**Causal edges**

- Plant trips → power gap → rotors give up energy → rotors slow → frequency falls.
- Bigger gap → faster starting fall.
- More inertia → slower starting fall.
- Half the inertia → twice the starting RoCoF for the same gap.
- Fast added power → smaller gap → slower fall.

**The rule**

$$
\text{RoCoF} = \frac{f_0 \times \Delta P}{2 \times E}
$$

**Refuted**

- ~~Inertia covers a shortfall indefinitely.~~ It buys seconds.
- ~~Batteries and inverters cannot help.~~ They can add power very quickly when designed and supplied to do it.
- ~~Anything that spins provides inertia.~~ Automatic inertia requires spinning locked to the grid.
