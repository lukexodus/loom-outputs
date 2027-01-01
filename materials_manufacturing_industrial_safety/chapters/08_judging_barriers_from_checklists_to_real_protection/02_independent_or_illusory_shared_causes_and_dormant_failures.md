## Independent or Illusory? Shared Causes and Dormant Failures

### Advance Organizer

You can already rank safeguards by strength: removing a hazard usually beats a passive barrier (one that needs no action to work), which beats an active one (something must move or switch), which beats a procedure (someone must act correctly). This unit asks a second question: **when you count two safeguards, do you really have two?**

In the Swiss cheese picture, each safeguard is a slice with holes, and an accident needs the holes to line up. It is tempting to assume each slice gets its holes separately. Two things break that assumption:

- **One cause punches holes in several slices at once.**
- **A hole opens silently** and stays open until the day the slice is needed.

> [!question] Entry Prediction  
> A steel vessel holds gas under pressure. If the pressure climbs too high, the shell can tear open. Two safeguards stand in the way: a high-pressure alarm (A) and an automatic shutoff (B). Each one fails 1 time in 10 when it is really needed.
>
> How often will **both** fail? Choose and give a reason: (a) 1 in 5, (b) 1 in 20, (c) 1 in 100, (d) cannot tell yet.

> [!check]- Answer & Why  
> **(d), cannot tell yet.** The answer is 1 in 100 only if A's failure has nothing to do with B's failure. If both read the same pressure sensor and that sensor is dead, they fail together. The two "1 in 10" figures alone do not say how often the failures coincide.

### Intuition to Formalism

A **demand** is a moment when a safeguard is really needed. Here, it is each time the pressure climbs too high.

#### Concrete: count 100 demands

**Worked example, with A and B fully separate.**

1. Imagine 100 demands. Counting cases is easier than juggling percentages.
2. A fails 1 time in 10, so it fails on **10** of them.
3. Look only at those 10. B has no connection to A, so it still fails at its usual 1 in 10. That gives **1** demand.
4. Both fail on **1 demand in 100**.

Step 3 carries the whole argument. It is allowed only because A failing tells you nothing about B.

#### Representational: the same count as boxes

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 310" width="100%" role="img" aria-label="(svg_diagram) Two grids of 100 demands comparing separate failures with shared failures">  
<title>(svg_diagram) 100 demands: separate failures versus a shared cause</title>  
<rect x="0" y="0" width="600" height="310" fill="`#ffffff`" />  
<rect x="40" y="230" width="200" height="20" fill="`#f4b266`" />  
<rect x="220" y="50" width="20" height="200" fill="`#8ec5f0`" />  
<rect x="220" y="230" width="20" height="20" fill="`#b3261e`" />  
<rect x="360" y="230" width="100" height="20" fill="`#f4b266`" />  
<rect x="460" y="230" width="100" height="20" fill="`#b3261e`" />  
<rect x="460" y="210" width="100" height="20" fill="`#8ec5f0`" />  
<path d="M40 50H240V250H40Z M40 70H240 M40 90H240 M40 110H240 M40 130H240 M40 150H240 M40 170H240 M40 190H240 M40 210H240 M40 230H240 M60 50V250 M80 50V250 M100 50V250 M120 50V250 M140 50V250 M160 50V250 M180 50V250 M200 50V250 M220 50V250" fill="none" stroke="`#555555`" stroke-width="1" />  
<path d="M360 50H560V250H360Z M360 70H560 M360 90H560 M360 110H560 M360 130H560 M360 150H560 M360 170H560 M360 190H560 M360 210H560 M360 230H560 M380 50V250 M400 50V250 M420 50V250 M440 50V250 M460 50V250 M480 50V250 M500 50V250 M520 50V250 M540 50V250" fill="none" stroke="`#555555`" stroke-width="1" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="140" y="34">Separate causes</text>  
<text x="460" y="34">Half of failures shared</text>  
<text x="140" y="270">Both fail: 1 box</text>  
<text x="460" y="270">Both fail: about 5 boxes</text>  
<text x="300" y="298">Orange: only A fails. Blue: only B fails. Red: both fail.</text>  
</g>  
</svg>

In both grids, A fails on 10 boxes and B fails on 10 boxes. **Each device is exactly as reliable as before.** Only the overlap changed.

#### Abstract: the rule

**Barrier independence** means that knowing one safeguard has failed does not change the chance that another has failed. It must also not be disabled by whatever started the trouble. Only then may you multiply:

$$
P(\text{both fail}) = P_A \times P_B
$$

Here $P$ means the chance of failing on a demand, written as a fraction.

A **common-cause failure** is one cause that disables two or more safeguards together. If that cause has chance $c$, and $a$ and $b$ are the chances of each device's own separate fault when the shared cause is absent:

$$
P(\text{both fail}) = c + (1-c)\,a\,b
$$

The result can never be smaller than $c$. **The shared cause sets a floor.**

### First-Principles Mechanism & Misconceptions

#### Why the floor appears

Suppose half of each device's failures come from one shared cause. Now count 1000 demands.

| Out of 1000 demands | Fully separate | Half of failures shared |
| --- | --- | --- |
| A fails | 100 | 100 |
| B fails | 100 | 100 |
| Both fail from the shared cause | 0 | 50 |
| Both fail by coincidence | 10 | about 3 |
| **Both fail, total** | **10** | **about 53** |
| Add a third identical device: all fail | 1 | about 50 |

**Misconception: "Every added safeguard multiplies protection."**

- **Predict:** A third identical device should cut the failures tenfold.
- **Refute:** With the shared cause, it moves them only from about 53 to about 50. The third device is knocked out by the same thing as the first two.
- **Repair:** Attack the shared part. Use a different working principle, a separate connection, a separate power supply or different people. Better still, reduce the hazard itself, for example by holding less gas or running at lower pressure.

#### Where to hunt for shared causes

```mermaid
flowchart LR
  S["Same sensor or connection"] --> A["Safeguard A fails"]
  S --> B["Safeguard B fails"]
  P["Same power or air supply"] --> A
  P --> B
  H["Same people or maintenance job"] --> A
  H --> B
  L["Same fire, flood or blast area"] --> A
  L --> B
  OA["A's own faults"] --> A
  OB["B's own faults"] --> B
  A --> X["No protection left"]
  B --> X
```

Materials add a quieter version. Two identical bolts see the same load cycles, the same moisture and the same manufacturing batch, so they can weaken at similar times. When one breaks, the other carries its share, and its stress rises.

#### Dormant failures: the hole nobody can see

A running pump that breaks is noticed quickly. A **dormant** safeguard sits idle until a demand: a relief valve (a spring-loaded valve that opens on high pressure), a fire pump, a backup generator. It can be broken for months while looking normal.

A **proof test** deliberately makes the safeguard do its job, or safely imitates a demand, to find hidden faults so they can be repaired.

Suppose a shutoff valve develops a hidden fault at a rate $\lambda = 0.1$ per year. In plain words, of 100 such valves that work today, about 10 will be stuck a year from now. Just after a good test, the chance that yours is dead is near zero. It then climbs steadily until the next test.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 290" width="100%" role="img" aria-label="(svg_diagram) Sawtooth graph of the chance a safeguard is dead, for yearly and three-monthly proof tests">  
<title>(svg_diagram) Chance of a hidden fault rises between proof tests and resets at each test</title>  
<rect x="0" y="0" width="620" height="290" fill="`#ffffff`" />  
<path d="M60 40V220H570" fill="none" stroke="`#111111`" stroke-width="1.5" />  
<path d="M60 220L310 60V220L560 60V220" fill="none" stroke="`#b3261e`" stroke-width="2.5" />  
<path d="M60 220L122.5 180V220L185 180V220L247.5 180V220L310 180V220L372.5 180V220L435 180V220L497.5 180V220L560 180V220" fill="none" stroke="`#1565c0`" stroke-width="2" />  
<path d="M60 140H560" fill="none" stroke="`#b3261e`" stroke-dasharray="6 5" />  
<path d="M60 200H560" fill="none" stroke="`#1565c0`" stroke-dasharray="3 4" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="20" y="64">10%</text>  
<text x="28" y="144">5%</text>  
<text x="34" y="224">0</text>  
<text x="70" y="30">Chance the valve is dead</text>  
<text x="300" y="240">1 year</text>  
<text x="535" y="240">2 years</text>  
<text x="70" y="133" fill="`#b3261e`">Yearly test: average 5%</text>  
<text x="330" y="270" fill="`#1565c0`">Test every 3 months: average 1.25%</text>  
<text x="60" y="270" fill="`#b3261e`">Red: test yearly</text>  
</g>  
</svg>

Each tooth is a triangle. The average height of a straight climb from zero is half its peak. So, for a test interval $T$:

$$
P_{\text{average}} \approx \frac{\lambda T}{2}
$$

**Worked example.**

1. Yearly testing: the peak is $0.1 \times 1 = 10\%$, so the average is **5%**.
2. Testing every 3 months ($T = 0.25$ year): the peak is $2.5\%$, so the average is **1.25%**.
3. The valve itself is no better. Faults are simply **found sooner**.

**Boundary conditions.** The shortcut assumes faults strike at a steady random rate, $\lambda T$ is small (about 0.1 or less), and each test finds every fault and leaves the device as good as new.

- **Incomplete tests matter.** Pressing an alarm's test button may check the horn but not the sensor. Suppose the yearly test catches only 80% of faults, and the rest stay hidden until replacement at 10 years. The average is then roughly 4% from the tested part plus 10% from the untested part, about 14% instead of 5%.
- **Testing has its own risk.** The device may be unavailable during the test, or be left switched off afterwards. Plan temporary cover and confirm it is back in service. One person making the same mistake on both devices is a common cause.
- **Multiplying averages is slightly optimistic.** Two separate devices tested at the same moment are both most likely to be dead just before that test. The true average overlap is about a third higher than the product of their averages.

**Misconception: "It is fitted and ticked on the checklist, so it protects us."**

- **Predict:** A complete list of installed safeguards means the vessel is covered.
- **Refute:** A tick showing a valve is *present* cannot reveal that it is seized, or that its alarm and shutoff share one sensor.
- **Repair:** For each safeguard, ask two questions. When did it last actually do its job, and what was found? What does it share with the others?

#### Your turn: faded examples

> [!question] Faded Example 1: shared cause  
> Two gas detectors each fail on 50 of 1000 demands. A shared cause produces 20 of those failures. So each has 30 separate failures among the remaining 980 demands. About how many demands find both dead? Compare this with fully separate detectors.

> [!check]- Answer & Why  
> Shared: **20**. Coincidence: $30 \times 30 / 980 \approx 1$. Total: **about 21 in 1000**.  
> Fully separate: $0.05 \times 0.05 = 0.0025$, or **2.5 in 1000**. The shared cause makes the pair about 8 times worse and supplies almost all the remaining risk.

> [!question] Faded Example 2: proof test  
> A fire pump develops hidden faults at 0.2 per year. Find its average chance of being dead with yearly testing and with monthly testing.

> [!check]- Answer & Why  
> Yearly: $0.2 \times 1 / 2 = 10\%$. Monthly: $0.2 \times \tfrac{1}{12} / 2 \approx 0.83\%$. A shorter interval gives a fault less time to hide. This assumes a complete test. The yearly value is at the rough edge of the shortcut, since $\lambda T = 0.2$.

### Contrasting Cases

| Case | Looks like | Actually | Why |
| --- | --- | --- | --- |
| Alarm and automatic shutoff fed by one pressure sensor | Two safeguards | **One** at the sensor | A dead sensor blinds both |
| Fukushima Daiichi, 2011: many backup diesel generators | Plenty of spares | **Shared place** | The tsunami flooded most generators or their electrical equipment. An air-cooled one at Unit 6, on higher ground, survived |
| Buncefield, England, 2005: fuel tank level gauge plus separate high-level shutoff switch | Two safeguards | **One already stuck, one dormant** | The gauge stuck. The switch could not work because a padlock needed to hold its lever in position was missing. The tank overflowed and the vapor exploded |
| **Non-example** of a shared-sensor pair: electronic shutoff plus spring relief valve on its own connection | Two safeguards | **Close to two** | The relief valve needs no sensor signal or electricity. They could still share a cause, such as sticky material plugging both connections |

#### Rereading two disasters you know

**Bhopal, 1984.** Water entered a tank of methyl isocyanate, a highly toxic and reactive liquid, and a runaway reaction followed. The cooling system was shut down, the flare (which burns escaping gas) was out of service, the scrubber (which neutralizes gas) was not working adequately, and the water spray could not reach high enough. These were different devices, so a list would count several safeguards. [Inference] Cost pressure and weakened maintenance acted as a shared cause across several of them.

**Piper Alpha, 1988.** A relief valve had been removed for testing, leaving a temporary cover on the pipe. The night shift did not know and started the pump, fuel leaked, and it ignited. The explosion cut the main power, disabling the electric fire pumps. The backup diesel pumps had been set to manual start to protect divers, and fire prevented anyone from starting them. Two kinds of pump looked independent, but **one explosion defeated both routes to water**.

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Why can you multiply two failure chances for independent safeguards, and why does a shared cause spoil the result?

> [!check]- Answer & Why  
> With independence, among the demands where A fails, B still fails only at its usual rate, so you take a fraction of a fraction. A shared cause means that A having failed raises the chance that B has failed too. The overlap can then never drop below the chance of the shared cause.

> [!question] 2. Discrimination  
> Which pair is closest to independent for stopping a tank overfilling?  
> (a) Two identical level sensors on one connecting pipe.  
> (b) An operator reads the level gauge, then a supervisor signs after reading the same gauge.  
> (c) An electronic level shutoff, plus a float switch of a different design with its own connection, power and shutoff valve.

> [!check]- Answer & Why  
> **(c).** It separates the working principle, connection, power and final valve. In (a), one blockage can fool both sensors. In (b), two people share one gauge, so a stuck reading fools both. (c) still needs checks for shared maintenance and location, and both switches need proof testing.

> [!question] 3. Novel transfer: structural failure  
> A walkway hangs from two high-strength steel rods, plated in the same batch and exposed to salty, wet air. Together they carry 40 kN (40,000 newtons), shared equally. Each has a cross-sectional area of 200 mm². A report says: "Each rod has a 1 in 1000 yearly chance of failure, so losing both is 1 in a million." Judge this claim.

> [!check]- Answer & Why  
> **The multiplication is not justified.**
>
> - The rods share a batch (a plating process can let in hydrogen and make high-strength steel brittle), a corrosive environment and the same load cycles.
> - One failure changes the other's risk. Stress starts at $20{,}000 / 200 = 100$ MPa. If one rod breaks, the survivor carries $40{,}000 / 200 = 200$ MPa, plus a brief jolt.
> - A cracked or broken rod that goes unnoticed leaves no real backup, so inspection matters.
>
> Check whether one rod can hold the jolt and ongoing load, including with cracks or corrosion. Inspect both, and reduce what they share. A stronger grade is not automatically safer, since it can be less tough and more prone to hydrogen damage.

> [!question] 4. Novel transfer: test interval  
> A gas detector develops hidden faults at 0.05 per year. You need an average chance of being dead of no more than 1%. What is the longest test interval? What could defeat your answer if there are two such detectors?

> [!check]- Answer & Why  
> Rearrange $P = \lambda T / 2$ to get $T = 2P/\lambda = 2 \times 0.01 / 0.05 = 0.4$ year, about **4.8 months**. Testing every 4 months meets it, if the test is complete.  
> A shared cause can defeat it, for example one technician setting both detectors against the wrong reference gas. Testing more often with the same wrong gas would repeat the error.

> [!question] 5. Spiral link: Piper Alpha  
> The relief valve was removed so that it could be checked. What does this teach about proof testing?

> [!check]- Answer & Why  
> Testing keeps dormant safeguards honest, but it can also **remove protection while the work is under way**. The missing valve must be made visible through the permit to work and shift handover, and the equipment must be locked so it cannot be started. Otherwise a task meant to restore a barrier leaves a hidden hole.

### Retention Anchors

**Primitives**

- **Independent:** one failure tells you nothing about the other, and the initiating trouble does not disable the safeguard.
- **Common cause:** one thing defeats several safeguards.
- **Dormant fault:** broken but unnoticed until a test or a demand.
- **Proof test:** make it do its job, completely, then restore it.

**Causal edges**

- Separate causes → failure chances multiply.
- Shared cause → a floor that identical copies cannot get below.
- Longer test interval → more time hidden → higher average chance of being dead, about $\lambda T/2$.
- Shared load, batch or environment → "spare" structural parts weaken together.

**Refuted**

- "More safeguards always multiply protection." Only independent ones do.
- "Fitted and ticked means working." A dormant fault can pass a visual check.

**Hunt before you multiply:** sensor, supply, people, maintenance, place and load.
