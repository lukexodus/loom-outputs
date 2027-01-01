## Frequency: The Grid's Shared Speedometer

### Advance Organizer

**Where you are:** Chapter 3, *Balance Every Second*. You know the grid has no warehouse, so supply must meet demand at every instant, and that any gap is drawn from spinning machines.

**The problem this solves:** A large grid has many power stations and millions of customers. No one can count every appliance as it switches on. How can anyone tell, right now, whether supply is keeping up?

**Two refreshers**

- **Networks of independent parts:** separately run parts can coordinate by reading a shared signal, without a central command for every move.
- **No warehouse:** electricity is not held in the grid like fuel in a tank, so a shortfall must be covered the instant it appears.

> [!question] Entry Prediction  
> A large power station in the far north of a connected grid suddenly disconnects. You are watching a meter at a wall socket 600 km to the south, where nothing has broken. What does the meter's **frequency** (the rhythm of the electricity) do?
>
> A) Nothing, because the fault is far away  
> B) It rises  
> C) It falls  
> D) It falls only near the failed station
>
> Commit to one answer and one reason before reading on.

> [!check]- Answer & Why  
> **C.** The southern socket and the northern station are part of one locked system. Removing supply anywhere lowers the frequency they share. The rest of this unit shows why. If you chose A or D, keep your reason in mind so you can test it.

---

### Intuition to Formalism

#### Concrete: a Friday afternoon in Great Britain

On 9 August 2019, shortly before 5 pm, lightning struck a power line in England. Almost at once, an offshore wind farm off the Yorkshire coast and a gas-fired station in Cambridgeshire lost output, along with a number of smaller generators. Well over 1,000 MW of supply vanished.

The frequency, normally close to 50, fell to about 48.8, and it fell **across Great Britain**, not just near the lightning or the two stations. Protective equipment then disconnected about a million customers, many of them far from where the trouble began.

In post-mortem language, the lightning was the **trigger**. To see how its effects reached so far, you need three ideas.

#### Idea 1: Alternating-current frequency

The electricity at your socket is **alternating current (AC)**: it pushes one way, then the other, over and over. One complete back-and-forth is a **cycle**. **Frequency** is the number of cycles each second, measured in **hertz (Hz)**.

$$
\text{frequency} = \frac{\text{number of cycles}}{\text{time in seconds}}
$$

Each grid has a target value, called its **nominal frequency**: 50 Hz in Europe, 60 Hz in North America. At 50 Hz, one cycle lasts $1/50 = 0.02$ seconds.

#### Idea 2: Synchronous machines locked together

In most large power stations, a turbine spins a generator, and the spinning part of the generator is a magnet. A magnet with one north-south pair makes one cycle per turn. A machine with two pairs makes two cycles per turn.

A **synchronous** ("in step") machine is one whose spin is tied to the grid's frequency:

$$
\text{turns per second} = \frac{\text{frequency}}{\text{number of north-south pairs}}
$$

| Station | Magnet pairs | Turns per minute at 50 Hz | Turns per minute at 49.5 Hz |
| --- | --- | --- | --- |
| A (steam turbine) | 1 | 3,000 | 2,970 |
| B (steam turbine) | 2 | 1,500 | 1,485 |
| C (water turbine) | 20 | 150 | 148.5 |

The three shafts turn at very different speeds, yet all produce **the same frequency**. When that frequency drops by 1%, every shaft slows by 1%.

Picture several riders whose pedals are all joined to one chain.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A five-seat bicycle climbs a hill with all pedals on one shared chain. Four riders pedal, one has lifted their feet, and the speedometer needle is dropping.](Attachments/ch03_it02_v1.jpg)
*One chain, one speed: when one rider stops pushing, the whole bicycle slows.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

**How the picture maps:** each rider is a generator, the **shared chain** is the lock between them, **chain speed** is frequency and the **uphill slope** is demand. The rider with **lifted feet** is a station that has disconnected. The hill is just as steep, so the others now have more to carry.

**Where the picture breaks:**

- The grid has no physical chain. The lock is electrical and magnetic, acting through the wires over hundreds of kilometres.
- It has a little give, so machines can briefly jostle before settling into step.
- Riders notice the slowdown and push harder by choice. Nothing in the picture tells you how a grid adds push. That comes later.

#### Idea 3: Frequency as an imbalance signal

Each turbine **pushes** its shaft. Supplying customers **drags** on it, and more power delivered means more drag.

```mermaid
flowchart TD
    A["A station disconnects"] --> B["Its turbine's push no longer reaches the grid"]
    B --> C["Demand is unchanged, so remaining machines carry more drag"]
    C --> D["The gap is drawn from the spinning machines"]
    D --> E["All locked machines slow together"]
    E --> F["Frequency FALLS across the connected grid"]
    G["A block of demand disconnects"] --> H["Drag drops while push is unchanged"]
    H --> I["Surplus speeds up all locked machines"]
    I --> J["Frequency RISES across the connected grid"]
```

#### Abstract: the invariant rule

Within one connected AC system:

| Right now | Frequency is |
| --- | --- |
| Supply **greater than** demand | rising |
| Supply **less than** demand | falling |
| Supply **equal to** demand | holding steady |

Here **supply** includes imports, and **demand** includes exports and grid delivery losses.

Notice the last row. Frequency behaves like a **stock**, and the imbalance acts like the **net flow** changing it. A steady 49.7 Hz means supply and demand match *now*, although an earlier shortfall left the level below 50.

---

### First-Principles Mechanism & Misconceptions

#### Why can't a machine leave the group?

The lock is a **balancing feedback**:

1. Suppose one generator starts to creep ahead of the others.
2. Because it is ahead, it automatically delivers more power into the grid.
3. Delivering more power increases the drag on its shaft.
4. The extra drag pulls it back into step.

A machine that lags delivers less, feels less drag, and is caught up by its turbine. If a disturbance is too violent for this to work, the machine falls out of step and protective disconnection removes it.

#### Misconception 1: "Each power station sets its own frequency"

**Predict:** An operator at Station A, on a large grid, feeds more steam to its turbine. Does Station A now run at a higher frequency than its neighbors?

**Refute:** No. The lock holds A in step. A delivers **more power** at the **same frequency** as everyone else.

**Repair:** A station controls mainly how hard it **pushes**. Frequency results from the total push and total drag of the whole system. A's extra push raises the shared frequency for everyone, often by too little to notice.

#### Misconception 2: "A plant failure only disturbs its own neighborhood"

**Predict:** A small grid has Station A (500 MW), B (300 MW) and C (200 MW), with demand of 1,000 MW. C disconnects. Do only C's neighbors see a change?

**Refute, with a worked example:**

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Draw the boundary | A, B, C and all customers are one connected AC grid | The rule applies to the whole locked system |
| 2. Name what was lost | 200 MW of **supply** | Losing supply and losing demand push opposite ways |
| 3. Compare | $800 - 1{,}000 = -200$ MW | The sign gives the direction |
| 4. State the result | Frequency **falls** everywhere | A and B are locked to every part of the grid |

The gap also has a size in energy. If it stayed at 200 MW for 5 seconds, then $200 \text{ MW} \times 5 \text{ s} = 1{,}000 \text{ MJ}$ would be drawn from the spinning machines.

**Repair:** Damage and dark streets can be local. A change in frequency is **system-wide**. The signal tells everyone *that* there is an imbalance, but not *which* station failed or *where*.

> [!question] Faded Example  
> Same starting grid: 1,000 MW of supply and 1,000 MW of demand. C (200 MW) disconnects, and at the same instant a line fault cuts off customers using 250 MW.
>
> 1. Boundary: one connected AC grid (given).
> 2. Supply now = ______. Demand now = ______.
> 3. Supply minus demand = ______.
> 4. Frequency ______, because ______.

> [!check]- Answer & Why  
> Supply is 800 MW and demand is 750 MW, so supply minus demand is **+50 MW**. Frequency **rises**, because there is now more push than drag. A station was lost, yet frequency went up: judge the **net** change, not the most dramatic event in the story.

#### Boundary conditions

- **Connected means locked by AC.** Some grids are joined by DC (direct current) links, which pass power without passing on the rhythm.
- **Very short times differ a little.** In the first second or so after a sudden event, meters in different places can read slightly differently while machines jostle. They share a common overall movement.
- **Solar panels have no spinning part**, so the shaft-speed table does not describe them. Losing their output is still lost supply, and frequency still falls.
- **Real frequency is never perfectly still.** People switch appliances on and off constantly. One kettle does lower the frequency of a large grid, by far too little to see.

---

### Contrasting Cases

| Case | What happened | Frequency | What it teaches |
| --- | --- | --- | --- |
| Great Britain, 2019 | Large sudden loss of supply | Fell to about 48.8 Hz | One connected grid feels the loss widely |
| A town's feeder line breaks | The town goes dark, so the grid loses demand | Rises elsewhere, probably very slightly | A local blackout can push frequency **up** |
| Europe, 4 November 2006: western piece | The grid split, cutting this piece off from imports | Fell to about 49 Hz | Short of supply |
| Same event: north-eastern piece | Cut off from the customers it had been exporting to | Rose to about 51.4 Hz | Surplus supply |
| **Non-example:** Japan | A station is lost in the 50 Hz east | The 60 Hz west is not pulled down in step | Wired together is not the same as locked together |

The 2006 case is the sharpest contrast. Before the split there was one shared frequency. Afterward there were separate systems, each following its **own** balance.

---

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> A generator loses none of its own fuel or steam, but another station disconnects. Explain in three links why this generator slows down.

> [!check]- Answer & Why  
> (1) Demand is unchanged, so the remaining machines must carry the missing station's share. (2) This generator now feels more drag than its turbine's push. (3) The difference is drawn from its spin, and it slows in step with the others. Its own equipment can be working perfectly.

> [!question] 2. Discrimination  
> For the grid named in each case, does frequency rise or fall at first?
>
> a) A large metal smelter (a heavy electricity user) suddenly disconnects.  
> b) A link that was **importing** power fails.  
> c) A link that was **exporting** power fails.  
> d) A large solar farm disconnects.

> [!check]- Answer & Why  
> a) **Rises:** demand was lost.  
> b) **Falls:** imports counted as supply.  
> c) **Rises:** exports counted as demand.  
> d) **Falls:** supply was lost. Having no spinning part does not change the balance.

> [!question] 3. Novel transfer: review a post-mortem  
> A draft report says: "The failed station was in the north. The southern district is 700 km away on the same AC grid, so its frequency was unaffected. Later, the grid held steady at 59.8 Hz (nominal 60 Hz), which proves supply was still short of demand during that steady period."
>
> Find and correct both errors.

> [!check]- Answer & Why  
> **Error 1:** Distance does not exempt the southern district. On one AC grid its frequency falls with the rest, apart from brief differences at the very start.
>
> **Error 2:** A **steady** 59.8 Hz means supply equals demand during that period. The low level records an earlier shortfall that has not yet been made up.

> [!question] 4. Spiral link  
> How is frequency an example of a **shared signal** rather than central command? Include how a turbine-driven generator connects to it.

> [!check]- Answer & Why  
> Each turbine-driven generator turns in step with the grid, so the imbalance shows up directly in its own shaft speed. Anyone with a meter on the grid can read the same signal without being told what happened. This lets independent parts sense a common problem. It also means one part's failure reaches all the others. Sensing the problem does not by itself fix it: something still has to change supply or demand.

---

### Retention Anchors

**Primitives**

- **Frequency:** AC cycles per second, in Hz.
- **Synchronous machines:** spinning machines locked in step with one shared frequency, even when their shaft speeds differ.
- **Imbalance signal:** the direction of frequency shows whether supply or demand is larger.

**Causal edges**

- Lose supply → more drag than push → machines slow → frequency falls.
- Lose demand → more push than drag → machines speed up → frequency rises.
- Supply equals demand → frequency holds at its present level.
- Grid splits → each piece follows its own balance.

**Refuted misconceptions**

- ~~Each station sets its own frequency.~~ A station changes its push, and the connected system shares one frequency.
- ~~A plant failure disturbs only its neighborhood.~~ The frequency change reaches the whole locked grid.
- ~~The grid can cover a gap from stored electricity in its wires.~~ It has no such warehouse, and the immediate gap comes from the spinning machines.

**Next:** those spinning machines can give up only so much before frequency has moved too far. The next unit asks how much time they buy.
