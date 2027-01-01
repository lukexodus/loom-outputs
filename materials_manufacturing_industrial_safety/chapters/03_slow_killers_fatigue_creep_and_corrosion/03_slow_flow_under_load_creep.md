## Slow Flow Under Load: Creep

### Advance Organizer

This chapter covers **slow killers**, which are failures that take time to appear. You have seen fatigue: a load that repeats can grow a crack until the part suddenly breaks. This unit asks what happens when the load **never changes**.

The answer is **creep**: slow, gradually accumulating stretch or sag in a material held under a steady load, even a load well below its yield strength.

Three refreshers:

- **Atoms on springs:** atoms are held together by springy bonds, and a higher temperature means they jiggle harder.
- **Yield strength:** the stress (load per area) at which a material starts to keep a noticeable permanent change in shape.
- **Polymers:** plastics are tangles of long chain molecules, and near the **glass transition temperature** (the point where a stiff, glassy plastic turns soft and rubbery) those chains move much more freely.

> [!question] Entry Prediction  
> A plastic hook holds a bag of constant weight. On day one it shows no visible bend. The room is warm, and nobody touches the bag. After six months, which is most likely?
>
> 1. The hook looks exactly the same, because it already proved it can carry the bag.
> 2. The hook has slowly opened.
> 3. The hook changes only if the bag is repeatedly taken off and put back.

> [!check]- Answer & Why  
> **Option 2** is the most likely. Plastic chains can keep sliding slowly past one another while the pull stays on. How far the hook opens depends on the plastic, the stress and the temperature. Option 3 describes fatigue, which needs a changing load. Creep needs only a steady load and time.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the sagging shelf

Load a plastic shelf with books and measure the sag at its middle. The books never change. These numbers are illustrative.

| Time under load | Sag at middle |
| --- | --- |
| Just loaded | 2.0 mm |
| 1 hour | 2.6 mm |
| 10 hours | 3.2 mm |
| 100 hours | 3.9 mm |
| 1,000 hours | 4.7 mm |
| 10,000 hours (about 14 months) | 5.6 mm |

The first 2.0 mm appears at once. This is mostly **elastic** (spring-like) bending. Everything after that is creep. A check made on the day of loading would see only the 2.0 mm.

#### Representational: the creep curve

Hold a test bar at a fixed load and temperature, then plot its strain (stretch divided by original length) against time. Metals that creep typically give this shape.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" style="max-width:100%;height:auto;color:`#6b7280`" font-family="sans-serif" font-size="13">  
<title>Creep curve: stretch against time at constant load (svg_diagram)</title>  
<path d="M70 20 L70 290 L610 290" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M200 290 L200 180 M420 290 L420 125" fill="none" stroke="currentColor" stroke-dasharray="3 4" />  
<path d="M74 290 L74 245 C100 205 140 195 200 180 L420 125 C470 112 510 90 535 45" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<path d="M74 290 L74 230 C95 185 115 170 140 155 L210 110 C240 90 265 70 280 35" fill="none" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="7 5" />  
<path d="M529 39 L541 51 M541 39 L529 51" stroke="`#2563eb`" stroke-width="3" />  
<path d="M274 29 L286 41 M286 29 L274 41" stroke="`#dc2626`" stroke-width="3" />  
<text x="546" y="50" fill="currentColor">breaks</text>  
<text x="294" y="34" fill="currentColor">hotter or more stress: breaks sooner</text>  
<text x="84" y="272" fill="currentColor">instant elastic stretch</text>  
<text x="137" y="308" text-anchor="middle" fill="currentColor">1: slowing</text>  
<text x="310" y="308" text-anchor="middle" fill="currentColor">2: steady</text>  
<text x="480" y="308" text-anchor="middle" fill="currentColor">3: speeding up</text>  
<text x="340" y="332" text-anchor="middle" fill="currentColor">time under constant load</text>  
<text x="28" y="160" text-anchor="middle" transform="rotate(-90 28 160)" fill="currentColor">strain (stretch)</text>  
</svg>

*Schematic creep curve (svg_diagram). The slope is the **creep rate**: how much strain is added per hour.*

- **Stage 1, slowing:** the material resists more as it deforms, much like work hardening.
- **Stage 2, steady:** hardening and heat-driven loosening roughly balance, so the rate stays nearly constant.
- **Stage 3, speeding up:** internal damage, such as tiny holes between grains, builds up until the part breaks. This final break is called **creep rupture**.

#### Abstract: the invariant rule

> **Under a held load, strain can keep growing with time. It grows faster with more stress, and much faster as the temperature approaches the material's own softening or melting landmark.**

### First-Principles Mechanism & Misconceptions

#### Why heat matters

At any temperature above absolute zero, atoms jiggle. Now and then one gets a big enough kick to jump into a neighboring empty spot. Heating makes these jumps far more frequent.

With no load, the jumps go in no preferred direction. With a steady pull, they are slightly biased, and the small changes add up.

```mermaid
flowchart TD
    T["Higher temperature"] --> J["Atoms or chain segments move more often"]
    S["Steady stress"] --> B["Movement gets a preferred direction"]
    J --> B
    B --> M["Metals: dislocations get past obstacles, grains slide"]
    B --> P["Plastics: chains uncoil and slip"]
    M --> C["Strain accumulates with time"]
    P --> C
    C --> R["Excessive sag, or eventual rupture"]
```

#### "Hot" depends on the material

For metals, compare the service temperature with the melting temperature, **both in kelvin** ($K = °C + 273$):

$$
\text{temperature ratio} = \frac{T_{\text{service}}}{T_{\text{melting}}}
$$

This is often called the **homologous temperature**. As a rough guide, creep becomes a serious design concern in metals above a ratio of about **0.4**. It is not an on/off switch: stress and required lifetime matter too.

**Worked Example: is it "hot" for this metal?**

1. An aluminum part runs at 150 °C. Aluminum melts near 660 °C.
2. Convert both, because a ratio only makes sense when zero means absolute zero: 423 K and 933 K.
3. Divide: $423 / 933 \approx 0.45$.
4. The ratio is above 0.4, so check this part for creep, even though 150 °C is far below melting.

| Part | Service / melting (K) | Ratio | Creep concern? |
| --- | --- | --- | --- |
| Lead pipe at 20 °C | 293 / 600 | 0.49 | Yes, at room temperature |
| Steel beam at 20 °C | 293 / 1773 | 0.17 | Negligible in ordinary design |
| Steel steam pipe at 550 °C | 823 / 1773 | 0.46 | Yes |
| Tungsten lamp filament at 2500 °C | 2773 / 3695 | 0.75 | Yes, it can sag |

**Plastics** use a different landmark. For a glassy plastic, look at the gap below its glass transition temperature: the smaller the gap, the faster the creep tends to be. Some plastics, such as polyethylene, have a glass transition far below room temperature. Small ordered (crystal) regions keep them solid, but the loose chains between those regions can still move, so they creep noticeably in an ordinary room.

#### Predicting when a limit is reached

**Worked Example.** A hot rod may stretch at most 1.0%. It reads 0.40% strain at 200 hours and 0.60% at 1,200 hours, and it is in stage 2.

1. Find the slope, because stage 2 has a nearly constant rate: $(0.60 - 0.40) / (1200 - 200) = 0.0002\%$ per hour.
2. Find the strain still available: $1.0 - 0.60 = 0.40\%$.
3. Divide by the rate: $0.40 / 0.0002 = 2000$ more hours.
4. Add the time already served: about **3,200 hours** in total.

This assumes stage 3 does not begin first. If it does, the limit arrives **sooner**, so treat 3,200 hours as optimistic and keep measuring.

> [!question] Faded Example  
> Same kind of rod, in stage 2: 0.30% at 500 hours and 0.55% at 1,500 hours. The limit is 1.30%. Estimate the total time to the limit, and state your assumption.

> [!check]- Answer & Why  
> Rate: $0.25 / 1000 = 0.00025\%$ per hour. Remaining strain: $1.30 - 0.55 = 0.75\%$. Extra time: $0.75 / 0.00025 = 3000$ hours. Total: **about 4,500 hours**, assuming temperature and load stay fixed and stage 3 has not started. A straight line cannot foresee the upturn.

#### Misconception: "It holds today, so it will hold indefinitely"

> [!question] Predict  
> Heavy ceiling panels in a road tunnel hang from bolts glued into holes with epoxy, a polymer glue. The anchors are checked with short pull tests. Does passing show that they will hold the ceiling for years?

> [!check]- Answer & Why  
> **No.** A short test shows strength over a short time. It says little about how the glue behaves under a pull that lasts for years.

**Refute.** In Boston in July 2006, about 26 tons of ceiling concrete and hardware fell in an Interstate 90 connector tunnel, killing a car passenger. The US National Transportation Safety Board found the probable cause was the use of an epoxy with **poor creep resistance**. The anchors slowly pulled out. Some had been seen to move as early as 1999, during construction, but creep was not recognized as the reason.

**Repair.** Replace "Can it carry this load?" with "Can it carry this load **at this temperature for this long**, without stretching too far or breaking?" An ordinary strength test has no long clock in it. Creep has to be measured with long-duration tests, and unexplained slow movement is a warning to investigate.

#### Boundary conditions and fixes

Creep is not significant in every loaded part. The 0.4 guide is for metals; materials such as concrete and wood can creep at room temperature for other reasons.

| Fix | Why it helps |
| --- | --- |
| Lower the temperature (shielding, cooling) | Fewer atom or chain movements |
| Lower the stress (more area, more supports) | Weaker directional bias |
| Choose a higher melting or glass transition temperature | Moves service further from the landmark |
| Metals: use larger grains or a single crystal | Fewer boundaries to slide along |
| Measure stretch at planned intervals | Catches movement before the limit |

The grain row reverses a room-temperature habit. Grain refinement strengthens cold metal, but in the creep range, extra boundaries can speed up sliding. This is why some jet-engine turbine blades are made as single crystals.

### Contrasting Cases

| Case | What you observe | Verdict |
| --- | --- | --- |
| Lead pipe between wall clips, unchanged for years | Slowly droops between the clips | **Creep:** room temperature is "hot" for lead |
| Plastic bracket (glass transition near 60 °C) in a parked car at 55 °C | Sags under a light, steady weight | **Creep:** very close to the softening range |
| Steel shelf bracket in a cool room, normal load | Deflects once, then stays put | **Non-example:** elastic deflection, negligible creep |
| Hook bends as soon as an oversized load is hung | Immediate permanent bend | **Non-example:** yielding, with no waiting needed |
| Rotating axle cracks after millions of turns | Crack grows step by step, then snaps | **Non-example:** fatigue, driven by cycling |

The lead pipe and the steel bracket are both "at room temperature." The difference is **where that temperature sits for each material**.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why the same steel under the same stress creeps at 550 °C but hardly at all at 20 °C.

> [!check]- Answer & Why  
> At 550 °C, atoms jump far more often. This lets dislocations get past obstacles and grains slide, and the steady stress biases these movements so strain adds up. At 20 °C the movements are too rare to matter in ordinary design. The bonds do not need to melt for this to happen.

> [!question] 2. Discrimination  
> Which is creep?
>
> - A: A bolt breaks after months of engine vibration.
> - B: A plastic pipe support in a warm plant room has sunk a little further at each monthly check, with the same pipe on it.
> - C: A beam bends under a truck and springs back when the truck leaves.

> [!check]- Answer & Why  
> **B.** The load is steady and the deformation grows with time. A points to fatigue because the load cycles, although a broken surface would need to be examined to confirm it. C is elastic: the shape returns and nothing accumulates.

> [!question] 3. Novel transfer  
> A heavy component on a circuit board is held only by its solder joints. The solder melts near 220 °C and the equipment runs at 60 °C. It passed a one-hour test. Judge the design and propose a fix.

> [!check]- Answer & Why  
> The ratio is $333 / 493 \approx 0.68$, well into the creep range. The joints can slowly deform and eventually part, and a one-hour test does not cover years of service. Let a clip or screws carry the weight and leave the solder to make the electrical connection. Cooling would help, but it does not remove the steady load.

> [!question] 4. Spiral link  
> Why might adding glass fibers reduce the sag of a plastic bracket, and what is the catch?

> [!check]- Answer & Why  
> Glass fibers are stiff and creep very little at these temperatures, so they carry part of the load and restrain the polymer chains' slow movement. The catch is **anisotropy**: the benefit is greatest along the fibers. A load across them relies more on the polymer, which can still creep.

### Retention Anchors

**Primitives**

- **Creep:** strain that accumulates over time under a held load, possibly below yield strength.
- **Temperature ratio:** service temperature ÷ melting temperature, in kelvin, with about 0.4 as a rough warning level for metals.
- **Plastic landmark:** how service temperature compares with the glass transition.

**Causal edges**

- More heat → more atom or chain movement → faster creep.
- More stress → stronger directional bias → faster creep.
- Slowing → steady → speeding up → rupture.

**Refuted misconception**

- "It survived today, so it will survive indefinitely." Strength now does not tell you life under load.

**Next Steps**

- For any loaded part, ask four things: how much stress, how hot for *this* material, for how long, and how much movement is allowed.
- Next unit: **Metal Going Back to Ore: Corrosion**, a slow killer in which the surroundings attack the material.
