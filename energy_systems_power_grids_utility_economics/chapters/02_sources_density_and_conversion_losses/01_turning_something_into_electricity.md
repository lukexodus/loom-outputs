## Turning Something Into Electricity

### Advance Organizer

Three documents land on your desk. All three are invented for this unit.

| Document | What it says | What you still can't tell |
| --- | --- | --- |
| Blackout post-mortem | "A generating unit disconnected to protect itself." | What kind of machine was it? |
| Net-load chart (demand minus wind and solar), with a deep midday dip often called a "duck curve" | "Solar was curtailed at noon; other plants ramped up in the evening." | What physically differs between these sources? |
| Utility rate-case filing | "We request revenue to cover a new generating plant." | What equipment would customers be paying for? |

In *From Power Plant to Wall Socket* you followed electricity through **generation → transmission and distribution → load**. This unit opens the first box, **generation**, and asks what goes in, what happens inside, and what comes out.

One refresher: **power** (megawatts, MW) is how fast energy flows, **energy** (megawatt-hours, MWh) is how much, and energy equals power times time.

> [!question] Entry Prediction  
> Consider six kinds of plant: coal, natural gas, nuclear, hydro (water), wind and solar panels.
>
> 1. In which ones does something have to **spin** to make the electricity?
> 2. Which one **creates** the most energy?
>
> Write both answers down before reading on.

> [!check]- Answer & Why
>
> 1. Five of them: coal, gas, nuclear, hydro and wind. Solar panels make electricity with no rotation.
> 2. None. This is a trick question. Every plant **changes** energy that already exists into electricity. The rest of the unit shows how.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a bicycle light and a pocket calculator

Some bicycles have a small wheel that presses against the tyre and powers a lamp. You pedal, the tyre turns the small wheel, a magnet spins near a coil of wire inside it, and the lamp lights. Switch the lamp on and pedalling gets slightly harder. The light is paid for by your legs.

A solar calculator also runs on electricity, but nothing in it turns. Light falls on a dark strip, and current flows.

Those are the two routes this unit is about. Three terms will carry you through them:

- **Primary energy source:** the energy as we find it in nature, where a plant's chain begins. Examples are the energy stored in coal, or in moving wind.
- **Energy conversion:** changing energy from one form to another, such as from motion to electricity.
- **Turbine and generator:** a *turbine* is a wheel of blades that moving steam, gas, water or air pushes around. It turns a rod, called a *shaft*, which drives a *generator*, the machine that turns rotation into electricity.

#### Worked Example 1: coal, step by step

| Step | What happens | Why this step is needed |
| --- | --- | --- |
| 1. Source | Coal holds **chemical energy** | This is the energy we start with |
| 2. Burn | Chemical energy becomes **heat** | Burning releases the stored energy |
| 3. Boil | Heat turns water into high-pressure **steam** | Expanding steam can push things |
| 4. Turbine | Steam pushes blades, giving **rotation** | A generator needs a turning shaft |
| 5. Generator | Rotation becomes **electricity** | The grid can carry it to loads |

Written as a chain: chemical energy → heat → moving steam → rotation → electricity.

#### Worked Example 2: solar panels

| Step | What happens | Why this step is needed |
| --- | --- | --- |
| 1. Source | **Sunlight** arrives | This is the energy we start with |
| 2. Panel | Light becomes **direct current** (current flowing one way) | The panel's material pushes charge in one direction |
| 3. Inverter | An electronic box turns it into **alternating current** (current that rapidly reverses) | The grid runs on alternating current |

There is no burning, steam, turbine or generator.

#### Representational: all six chains on one map

```mermaid
flowchart LR
    C["Coal: chemical energy"] -->|burn| H["Heat"]
    N["Uranium: nuclear energy"] -->|split atoms| H
    H -->|boil water| S["Moving steam"]
    G["Natural gas: chemical energy"] -->|burn| HG["Moving hot gas"]
    S --> T["Turbine spins"]
    HG --> T
    W["Moving water"] --> T
    A["Moving air"] --> T
    T -->|shaft| GEN["Generator"]
    GEN --> E["Electricity to the grid"]
    SUN["Sunlight"] --> P["Solar panel: nothing spins"]
    P -->|direct current| INV["Inverter"]
    INV --> E
```

The map is simplified. Many gas plants also use their hot exhaust to make steam for a second turbine, and most modern wind turbines pass their output through electronics before it reaches the grid.

Now you complete a chain.

> [!question] Faded Example A: nuclear  
> Uranium holds ______ energy → splitting its atoms releases ______ → water becomes ______ → a ______ spins → a ______ produces electricity.

> [!check]- Answer & Why  
> Nuclear → heat → steam → turbine → generator. From the heat onward it follows the same path as coal. The main difference is **where the heat comes from**: splitting atoms (called *fission*) instead of burning.

> [!question] Faded Example B: hydro  
> Water released from behind a dam rushes through a pipe. Write the whole chain yourself, and say whether anything is burned or boiled.

> [!check]- Answer & Why  
> Moving water → turbine rotation → generator → electricity. Nothing is burned or boiled, because the water is already moving and can push the blades directly. The heat and steam steps exist in coal and nuclear plants only to **get something moving**.

#### Abstract: two invariant rules

**Rule 1: a plant converts energy and does not create it.** Over a period in which the plant's own stored energy ends where it began:

$$
\text{energy taken from the source} = \text{electricity sent out} + \text{energy leaving in other forms}
$$

**Rule 2: to find the rotating machine, trace the chain.** Ask whether a shaft turns a generator.

**Worked count.** A gas plant sends out 500 MW for 2 hours. Suppose the gas it burned released 2,500 MWh (an illustrative figure).

1. Electricity is an amount here, so multiply: $500 \text{ MW} \times 2 \text{ h} = 1{,}000 \text{ MWh}$.
2. Rearrange Rule 1: $\text{other forms} = 2{,}500 - 1{,}000 = 1{,}500 \text{ MWh}$.
3. Interpret it: the 1,500 MWh did not vanish. It left the plant in forms other than electricity, mostly as warmth.

### First-Principles Mechanism & Misconceptions

#### Why the two routes work

**Spinning generator.** A magnet moving past a coil of wire pushes the electric charges in the wire. The shaft from the turbine keeps a magnet rotating inside stationary coils (large plants use an electrically powered magnet). As opposite ends of the magnet pass each coil, the push reverses, which gives alternating current.

When the generator supplies a load, the current in the coils pushes back against the spinning magnet. This is why your bicycle pedals got harder to turn. To keep sending out electricity, something must keep pushing the shaft.

**Solar panel.** Light arrives in tiny packets. A packet can knock loose an *electron* (a tiny charged particle) inside the panel's silicon. Two differently treated layers of silicon push the loose electrons one way, giving direct current. Some solar farms tilt their panels to follow the sun, but that motor uses electricity and plays no part in making it.

In the picture below, compare the **shaft**, **spinning magnet** and **wire coils** on one side with the **sunlight**, **solar panel** and **inverter** on the other.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Left, a shaft spins a magnet inside wire coils. Right, sunlight hits a motionless solar panel connected to an inverter.](Attachments/ch02_it01_v1.jpg)
*Two routes to electricity: rotate a magnet near coils, or let light move charges in a panel.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

#### Misconception 1: "Power plants create energy"

**Predict:** A coal plant's deliveries stop. Its stockpile (the *stock*) shrinks to zero. The turbine and generator are in perfect condition. What happens to its output?

**Refute:** Output stops. If the machinery created energy, it would not need the coal.

**Repair:** A power plant is a **converter**. "Generation" means producing *electricity*, never producing energy from nothing. This holds for nuclear plants too: the energy released was already held inside the uranium atoms.

#### Misconception 2: "Every source of grid power spins a turbine"

**Predict:** A post-mortem says a solar panel farm's output suddenly fell. Should engineers look for the turbine that slowed down?

**Refute:** There is no turbine to find. Candidates include clouds, the panels, the wiring, the inverters or a protective disconnection.

**Repair:** **Most** of the six routes rotate, but solar panels do not.

This matters for grid stability. A heavy spinning machine connected directly to the grid cannot change speed instantly, so its motion provides a brief cushion during a disturbance. Panels have no such motion, and any similar support has to be built into their electronics, with spare energy to draw on. Wind turbines do spin, but the electronics between them and the grid mean they do not automatically provide the same cushion.

#### Misconception 3: "Electricity can be stored like fuel"

**Predict:** A storage proposal says, "We will pile up curtailed noon solar for the evening, like coal in a yard." Is the comparison sound?

**Refute:** A coal pile holds a primary energy source that has not yet been converted. A battery takes in electricity, **converts** it into chemical energy, and later converts it back.

**Repair:** Storage adds conversions and creates no energy. A battery gives back less than was put in, so ask of any storage claim: *what form is the energy held in, and what converts it back?*

#### Where this model stops

- **"Solar" can mean two things.** Panels do not spin. Mirror-based solar plants concentrate sunlight to make heat, then steam, and *do* drive a turbine.
- **"Primary" marks where our chain starts.** Coal's energy originally came from ancient sunlight, but the coal plant starts from coal.
- **A conversion chain is not a cost study.** One plant's own cost per unit of electricity can leave out costs elsewhere on the grid, such as backup or new lines.
- **It does not reveal incentives either.** Traditional utility rate rules do not automatically reward spending less. A utility typically earns an allowed return on approved investment, so a costlier build can raise its earnings, subject to commission review. Later units examine both problems.

### Contrasting Cases

| Case | Primary source | What happens | Rotating machine? | What the contrast shows |
| --- | --- | --- | --- | --- |
| Coal plant | Chemical energy in coal | Heat makes steam | Yes | Burning is one way to get motion |
| Simple gas turbine plant | Chemical energy in gas | Hot gas pushes the turbine | Yes | Spinning does not require steam |
| Wind farm | Moving air | Air pushes blades | Yes | Spinning does not require burning |
| Solar panel farm | Sunlight | Panel, then inverter | **No** | Electricity does not require spinning |
| Mirror solar plant | Sunlight | Heat makes steam | Yes | Same source, different chain |
| **Non-example:** battery | Not a primary source | Returns energy from earlier electricity | No | Supplying power does not make something a primary source |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why a generator that is lighting homes cannot keep running on one initial spin.

> [!check]- Answer & Why  
> Supplying the load makes current flow in the coils, and that current pushes back against the spinning magnet. The turbine must keep pushing, using energy from the primary source. Without it, the rotor slows as its energy of motion is drawn off.

> [!question] 2. Discrimination  
> A rate-case filing lists equipment for two proposed plants. Plant X: boiler, steam turbine, generator. Plant Y: silicon panels, inverters. For each, say whether it has a rotating generator, and whether the list tells you the primary source.

> [!check]- Answer & Why  
> X has a rotating generator. Its list does **not** fully identify the source, because a boiler could be heated by coal, gas or another fuel. Y has no rotating generator, and its source is sunlight. The second half of a chain can be shared by several sources, so you must trace back to the start.

> [!question] 3. Novel transfer  
> A proposal describes a geothermal plant: hot water from deep underground turns to steam at the surface and is piped into the plant. Write the chain. Does it involve a rotating machine?

> [!check]- Answer & Why  
> Heat held underground → moving steam → turbine rotation → generator → electricity. It does rotate. Nothing is burned, because the heat already exists. You can work out an unfamiliar plant by asking where the energy starts and what turns it into electricity.

> [!question] 4. Storage or generation claim  
> A brochure says: "Our unit burns gas releasing 10 MWh and delivers 12 MWh of electricity. It stores nothing and uses no other input." Evaluate it.

> [!check]- Answer & Why  
> Reject it. Rule 1 says electricity out plus other outputs equals energy in. With 10 MWh in, it cannot send out 12 MWh without another 2 MWh or more coming from somewhere, and the brochure rules that out. A conversion cannot create energy.

> [!question] 5. Spiral link to power, energy and the grid chain  
> An invented post-mortem reads: "16:05, inverter fault disconnects 200 MW of solar panels for 30 minutes." How much electrical energy was not sent out, assuming the panels would otherwise have held 200 MW? Which box of **generation → transmission and distribution → load** did the fault occur in? Did a turbine trip?

> [!check]- Answer & Why  
> $200 \text{ MW} \times 0.5 \text{ h} = 100 \text{ MWh}$. The fault is in **generation**, because the inverters are part of the solar plant's conversion chain. No turbine tripped, since the panels have none. MW tells you the size of the sudden gap, and MWh tells you how much energy was missing over the half hour.

### Retention Anchors

**Primitives**

- **Primary energy source:** where a plant's conversion chain starts.
- **Energy conversion:** a change of form, with no creation of energy.
- **Spinning generator:** rotation moves a magnet relative to wire coils.
- **Solar panel:** light moves charges directly, with no rotation.

**Causal edges**

- Coal or uranium → heat → steam → turbine → generator
- Gas → burning → moving hot gas → turbine → generator
- Moving water or air → turbine → generator
- Sunlight → panel → inverter → grid
- Load draws power → generator resists turning → source must keep supplying energy

**Refuted misconceptions**

- ~~Power plants create energy.~~ They convert it.
- ~~Every source of grid power spins a turbine.~~ Solar panels do not.
- ~~Electricity can be stored like fuel.~~ A battery converts it to another form and back.

**Next:** *Energy Density: A Fuel Pellet Against a Tonne of Coal* asks how much source material these chains need.
