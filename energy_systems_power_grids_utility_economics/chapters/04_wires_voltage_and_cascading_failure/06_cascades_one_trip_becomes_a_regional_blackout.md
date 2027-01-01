## Cascades: One Trip Becomes a Regional Blackout

### Advance Organizer

In the N−1 unit, a secure grid survived the loss of any one part. This unit asks what happens **after** that part is gone, if nobody rebuilds the safety margin and another part fails.

The problem it solves is explaining how a few local faults can black out a whole region. You will use three new ideas: the **overload redistribution cascade**, the **reinforcing failure loop** and **loss of situational awareness**. The test case is 14 August 2003, which you have already seen as a timeline. Now you will run it as a machine.

A few words first:

| Term | Plain meaning |
| --- | --- |
| Breaker | A heavy-duty switch on a power line |
| Relay | An automatic device that watches a line and orders its breaker open |
| Trip | The breaker opens and the line stops carrying power |
| Reclose / lock out | The breaker tries closing again / stays open |
| Line rating | The most a line should carry: *normal* for routine use, *emergency* for a limited time |
| 345 kV and 138 kV | Big high-voltage "highways" and the smaller "roads" beneath them |

> [!question] Entry Prediction  
> At 3:05 pm a 345 kV line in Ohio touches a tree and trips while carrying less than half its rating. No city goes dark. About an hour later a regional blackout begins.
>
> Commit to two answers. (1) Were the failures in between mostly separate accidents, problems contained by relays, or losses that each made the next more likely? (2) What was the last moment operators could have stopped it: before the first trip, some time during that hour, or during the final blackout?

> [!check]- Answer & Why  
> (1) Each loss made the next more likely. The power a line was carrying does not vanish when the line trips. It moves onto other lines.
>
> (2) Some time during that hour. The first phase ran slowly enough for people to act. The final phase ran at the speed of automatic devices. If you chose "before the first trip", note that the grid survived that trip. What it lost was its margin.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the scene

<!-- tapestry-visual:start id=ch04.it06.v1 -->
![Three transmission lines cross wooded land toward a city. The nearest sags and arcs into a tall tree, and an arrow shows its load moving to the other two lines.](Attachments/ch04_it06_v1.webp)
*The arc comes first, then a breaker opens the damaged line and its flow shifts to the neighbors. Illustrative scene, not a map of Ohio: the 2003 lines followed separate routes.*
<!-- tapestry-visual:end id=ch04.it06.v1 -->

In the scene, a **sagging conductor** meets an **overgrown tree**, and an **arc to ground** creates a short circuit. The breaker opens. The **city demand is unchanged**, so the **neighbors take the extra load**.

#### Concrete: replay the afternoon

All times are Eastern Daylight Time. The details come from chapter 5 of the U.S.-Canada Task Force's final report (2004).

**Before any 345 kV line fell.** A large generator near Cleveland, Eastlake 5, tripped at 1:31 pm. The alarm software of the local utility, FirstEnergy (FE), failed shortly after 2:14 pm and stayed broken until after the blackout. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**3:05 pm, line 1.** Harding–Chamberlin hit a tree and locked out at only 44% of its rating. The remaining 345 kV lines into Cleveland picked up its flow, Hanna–Juniper most of all, and some moved down to the 138 kV lines. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**3:32 pm, line 2.** Hanna–Juniper hit a tree at 88% of its rating. More than 1,200 MVA now needed a new path. (MVA measures a line's total loading, including the reactive share; read it as roughly like MW here.) [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**3:41 pm, line 3.** Star–South Canton, after two earlier tree contacts with reclosing, locked out at 93% of its emergency rating. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**3:39 to about 4:05 pm, the smaller roads.** The 138 kV lines, now overloaded, began failing one after another, eventually sixteen of them. Relay data show they sagged low enough to touch things beneath them. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**4:05:57 pm, the tipping point.** The 345 kV Sammis–Star line, loaded above 120% of rating, was disconnected by its relay. No tree was involved. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**After that.** The fast, uncontrollable cascade spread as lines and generators were tripped automatically to avoid damage. In the end about 50 million people and 61,800 MW of load were affected. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

```mermaid
flowchart TD
  A["13:31 Eastlake 5 generator trips"] --> B["After 14:14 FE alarms fail unnoticed"]
  B --> C["15:05 Harding-Chamberlin trips<br/>tree, 44% of rating"]
  C --> D["15:32 Hanna-Juniper trips<br/>tree, 88% of rating"]
  D --> E["15:41 Star-South Canton locks out<br/>tree, 93% of emergency rating"]
  E --> F["15:39 to 16:05 many 138 kV lines fail<br/>overlaps the step above"]
  F --> G["16:05:57 Sammis-Star trips<br/>relay, over 120% of rating"]
  G --> H["Fast regional cascade"]
```

The arrows show order in time. The first two boxes did not push power onto a line in the way the later trips did. They reduced support and sight.

#### Representational: a corridor you can compute

This is a toy model, not Ohio data. Its rules are:

- Lines share a city's demand.
- A line pushed above its emergency rating will be disconnected.
- Voltage is ignored for now.

**Worked example A: three identical lines.** A city draws 1,800 MW over lines A, B and C. Each has an emergency rating of 1,000 MW.

| Moment | A | B | C | Worst loading |
| --- | --- | --- | --- | --- |
| Start | 600 | 600 | 600 | 60% |
| A trips | 0 | 900 | 900 | 90% |
| B trips | 0 | 0 | 1,800 | 180% |
| C trips | 0 | 0 | 0 | City dark |

1. **Start.** Identical paths split the flow equally: 1,800 ÷ 3 = 600 MW each.
2. **Is it N−1 secure?** Losing any one line leaves 900 MW on each survivor. That is within 1,000, so yes.
3. **A trips.** Nothing goes dark. But current in B and C rose by half, and heating follows current squared: $(900/600)^2 = 2.25$ times as much.
4. **Check N−1 again.** Losing B would now put 1,800 MW on C. The grid is working but **no longer secure**.
5. **Restore security.** After a further loss, one line must cope alone, so imports must fall to 1,000 MW. Operators need to shed 800 MW, or raise generation inside the city by that much.

The reason to act at step 5 is that a painful 800 MW cut is far smaller than losing all 1,800 MW.

**Worked example B: which line goes next?** Real lines differ, so the lost flow does not split equally. The network's physical layout sets each survivor's **share**, and here the shares are given. Line Q trips, and its 600 MW divides 0.5 to P, 0.3 to R and 0.2 to S.

| Line | Before | Added | After | Rating | Loading |
| --- | --- | --- | --- | --- | --- |
| P | 500 | 0.5 × 600 = 300 | 800 | 1,000 | 80% |
| R | 300 | 0.3 × 600 = 180 | 480 | 450 | **107%** |
| S | 400 | 0.2 × 600 = 120 | 520 | 1,000 | 52% |

1. **Predict.** R goes next. P carries the most power, but R is furthest past its own limit.
2. **R trips.** Its 480 MW splits 0.6 to P and 0.4 to S (new shares, because the network changed). P reaches 1,088 MW (109%) and S reaches 712 MW (71%).
3. **P trips.** S must carry all 1,800 MW, which is 180%. The town goes dark.
4. **Where to stop it.** Act after Q trips and before R does. Assume shedding a fraction $x$ of load lowers every line by that fraction: $480(1-x) = 450$, so $x = 0.0625$, or about 113 MW of 1,800.
5. **Is that enough?** It ends the present overload. But if R were lost anyway, P would reach $1{,}088 \times 0.9375 = 1{,}020$ MW, or 102%. The town is still not N−1 secure.

> [!question] Faded example: finish the chain  
> Three lines serve a town: X carries 600 MW (rating 900), Y 500 MW (rating 700), Z 400 MW (rating 1,000). X trips, and its flow splits equally between Y and Z. Y rises to 800 MW, or 114%.
>
> Find (a) Z's new loading, (b) what happens next and after that, (c) the smallest load shed that brings Y back within rating, and (d) whether the town is then N−1 secure for the loss of Y.

> [!check]- Answer & Why  
> (a) Z carries 400 + 300 = 700 MW, or 70%.
>
> (b) Y trips because it is over its rating. All 1,500 MW then falls on Z, which reaches 150% and trips. A line that looked comfortable at 70% becomes the last to fall.
>
> (c) $800(1-x) = 700$ gives $x = 0.125$, so shed 187.5 MW.
>
> (d) No. Total demand is now 1,312.5 MW, and Z alone would be at 131%. Security needs demand of 1,000 MW or less, a shed of 500 MW. Removing an overload and restoring the margin are different targets.

#### Abstract: the invariant

After each loss, for every surviving line $i$:

$$
F_i^{\text{new}} = F_i + s_i \times F_{\text{lost}}
$$

Here $F$ is flow, $R$ is rating and $s_i$ is line $i$'s share of the lost flow. If $F_i^{\text{new}} / R_i$ is above 1, that line is a candidate to go next.

An **overload redistribution cascade** is a chain in which losing one element moves its flow onto others, pushing at least one past a limit, so that it is lost too.

It is a **reinforcing failure loop**: the result of one failure feeds the cause of the next. It stops when every survivor is within its limits, when someone or something reduces the flows enough, or when nothing is left to disconnect.

### First-Principles Mechanism & Misconceptions

#### Why the loop feeds itself

No operator orders the flow to move. As you saw in "Power Takes Every Path", it redistributes at once according to physics, whatever route the contracts name.

```mermaid
flowchart TD
  T["A line disconnects"] --> M["Survivors carry more current"]
  M --> S["Hotter wires sag lower"]
  S -->|"R1 heat loop"| T
  M --> V["Voltage falls"]
  V -->|"R2 voltage loop: same power needs more current"| M
  M -->|"relay sees high current and low voltage"| T
  M --> I["Operators see the change"]
  I --> A["Shed load or shift generation"]
  A -->|"B1 balancing loop: flow falls"| M
  X["Loss of situational awareness"] -.->|"blocks"| I
```

- **R1, heat.** More current means more heating, more sag and less clearance. Heating takes minutes, which creates a delay.
- **R2, voltage.** Loaded lines consume more reactive power, so voltage falls. Equipment still drawing the same power then needs more current. At 90% voltage that is $1/0.9$, about 111% of the original current.
- **B1, the brake.** Operators cut the flow. This loop only works if they know what has happened.

#### Why the brake failed: losing sight

**Loss of situational awareness** means the people who can act hold a picture of the grid that no longer matches the grid. The most dangerous form is not knowing that the picture is stale.

In the bathtub model, this is a controller reading a stuck water gauge. In 2003:

- FE's system was still collecting correct data and sending it to neighbouring organisations. Only the alarms had stopped, and the operators did not know. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)
- The wider-area coordinator, MISO, had tools for modelling the grid and testing the next loss that were largely out of action from 12:15 to 4:04 pm. One cause was that an analyst had switched off an automatic five-minute run while troubleshooting and forgot to switch it back on. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)
- Neighbours and FE's own callers reported trouble, but FE did not piece the clues together until critical lines were already gone. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

#### Where it could have been stopped

- **Years earlier:** keep trees clear. All three 345 kV tree faults happened with flows at or below emergency rating. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)
- **After 3:05 pm:** notice the loss and restore N−1 security. The rule then allowed FE 30 minutes to reduce loading on the exposed lines. Line 2 tripped 26 minutes after line 1, so even a prompt response had little time. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)
- **Before 3:41 pm:** shed load. The investigators modelled shedding 500 MW, then a further 500 MW. It might not have saved Star–South Canton from its tree, but modelling indicated it would have prevented the later Sammis–Star trip. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)
- **Before 4:05:57 pm:** shedding 1,500 MW around Cleveland and Akron could have averted the blackout, according to the modelling. The same chapter cautions that by 3:46 pm it may already have been too late. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)
- **After 4:05:57 pm:** the chance to avert the cascade by shedding load was gone. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

For scale, 1,500 MW is about 2% of the 61,800 MW eventually affected.

#### Misconception 1: "Protective relays always stop a cascade"

> [!question] Predict  
> Sammis–Star has no short circuit. It is badly overloaded and voltage is low. Will its relay keep it in service to help the grid, or trip it?

> [!check]- Answer & Why  
> It tripped. The relay compared depressed voltage with abnormally high current and reacted as if there were a short circuit. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**Refute.** A short circuit produces low voltage and high current, so some relays watch the ratio $V/I$. In illustrative relative units, a healthy line might read $1.00/0.80 = 1.25$. An overloaded line in a sagging grid might read $0.90/1.50 = 0.60$. If the trip setting is 0.70, the relay opens a line that has no fault.

**Repair.** A line relay protects its line, using local measurements. Saving the region is not something it can see or decide. Clearing a real fault is essential, and in a secure grid the survivors absorb the flow. In an insecure grid, the same correct-by-its-settings action can spread the failure. Some other automatic schemes *do* shed load to halt a collapse, but FE had no automatic load shedding in place for this situation. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

#### Misconception 2: "A cascade is a run of unrelated bad luck"

> [!question] Predict  
> Three 345 kV lines hit three separate trees within 36 minutes. Is that coincidence?

> [!check]- Answer & Why  
> No. The report states that these trips were not random. The trees had a shared cause, and each loss worsened conditions for what remained. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**Refute.** There were shared conditions: trees allowed to grow over years into the clearance zone, and nearly still air that reduced cooling. There was also a direct link: each loss raised loading on the remaining lines and lowered voltage. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

**Repair.** The exact second of each tree contact involved chance. The exposure did not. Be precise here: the first three lines were not simply "overloaded until they melted into trees". The trees were too tall, and the lines faulted within their operating limits, though extra sag may have contributed. So "highest percentage of rating" is a good first prediction of what goes next, but it cannot reveal a clearance problem. [ferc](https://www.ferc.gov/sites/default/files/2020-05/ch5.pdf)

### Contrasting Cases

| Feature | Ohio, 2003 (real) | Falling frequency (hypothetical) | Storm on local lines (non-example) |
| --- | --- | --- | --- |
| First event | A line hits a tree | A large generator trips | Wind drops trees on many streets |
| What shifts to survivors | Line flow | The job of covering the power shortfall | Nothing |
| Loop | Overload causes more trips | Frequency falls, more generators protect themselves and trip | None |
| What stops it | Load shed before the fast phase | Reserves or automatic load shedding | The storm passes; damage is repaired |
| Cascade? | Yes | Yes, if generator trips deepen the fall | No |

The frequency case shows the same structure without any overloaded line. Each generator that drops off enlarges the shortfall for the rest. Automatic load shedding can act within this loop quickly enough to stop it, so automation is not the enemy. What matters is what each device is designed to measure and do.

The storm case can darken many homes, but those streets are mostly fed by a single path each, like twigs on a branch. Losing one twig does not load the next. Many failures with one **common cause** are not the same as failures that **cause each other**.

A second non-example is worked example A with 900 MW of total demand. Line A trips, and B and C carry 450 MW each. Even losing B leaves C at 90%. There is a trip, but no cascade.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain two ways in which losing one line can make losing another more likely. Then name what can break the chain and what that action depends on.

> [!check]- Answer & Why  
> Heat: flow shifts, current rises, wires heat and sag, and another trips. Voltage: heavier loading lowers voltage, which raises the current needed for the same power, and a line may trip on a relay setting. Load shedding or shifting generation can break the chain, but it depends on someone or something detecting the problem in time.

> [!question] 2. Discrimination  
> Case J: an ice storm snaps five separate single-path neighbourhood lines. Case K: one line into a city trips, a second reaches 115% and trips, then a third reaches 170%. Which is a cascade, and what test did you use?

> [!check]- Answer & Why  
> K. The test is whether one failure changed the conditions that caused the next. In J, the storm caused all five failures directly. Counting broken lines does not answer the question.

> [!question] 3. Novel transfer  
> Lines D, E, F and G carry 450, 700, 420 and 230 MW, with ratings of 900, 1,000, 600 and 800 MW. The control screen freezes. Then E trips, splitting its flow 0.4 to D, 0.4 to F and 0.2 to G. If F is lost, its flow splits 0.7 to D and 0.3 to G. Lines above rating trip.
>
> (a) What does the frozen screen suggest? (b) What is really happening, and in what order? (c) What is the smallest shed that ends the first overload? (d) Is the system then secure against losing F?

> [!check]- Answer & Why  
> (a) Nothing above 70% loading, so all looks calm. The screen is showing a grid that no longer exists.
>
> (b) After E: D 730 MW (81%), F 700 MW (117%), G 370 MW (46%). F trips next. D then reaches 1,220 MW (136%) and trips. G is left with 1,800 MW (225%) and trips.
>
> (c) $700(1-x) = 600$ gives $x = 1/7$, about 257 MW of 1,800, assuming all flows fall in proportion.
>
> (d) No. Losing F would leave D at about $1{,}220 \times 6/7 = 1{,}046$ MW, or 116%. More action is needed.

> [!question] 4. Post-mortem reading  
> "A breaker opened at 2:10. The display logged it, but the sound alert was disabled. At 2:40 a neighbouring operator phoned about odd flows. The operator replied that nothing showed on the screen. At 2:55 two more lines tripped." What failed besides equipment, and what should have happened at 2:40?

> [!check]- Answer & Why  
> Situational awareness failed. The data existed, but it did not reach the operator's attention. The phone call was evidence that the operator's picture and the grid disagreed. The right response was to check breaker status independently, alert the wider-area coordinator, run a next-loss check and be ready to shed load. Silence from an alarm is only reassuring if you know the alarm works.

> [!question] 5. Spiral link: stocks, flows and feedback  
> Treat heat in a conductor as water in a bathtub. What are the inflow, outflow and stock? Why does this matter for stopping a cascade?

> [!check]- Answer & Why  
> The stock is heat stored in the wire. The inflow is heating from current, which grows with current squared. The outflow is cooling to the air, which is weak on a still day. Because a stock takes time to fill, temperature and sag lag behind a jump in current. That delay is a window for action, but only if operators know the inflow has risen. The window does not protect against a tree already too close or a relay that reacts to voltage and current at once.

### Retention Anchors

**Primitives**

- Lost flow moves to other paths: $F_i^{\text{new}} = F_i + s_i F_{\text{lost}}$.
- Compare each line with its **own** rating.
- Surviving a loss is different from being secure against the next one.

**Causal edges**

- Trip → redistribution → heat, sag and voltage drop → another trip.
- Lost sight → no timely action → the reinforcing loop runs without its brake.
- Slow phase → people can intervene. Fast phase → they cannot keep up.

**Refuted**

- "Relays always stop cascades." A line relay protects its line, and its trip can push the burden onto others.
- "It was a string of bad luck." Shared conditions set up the exposure, and each loss worsened the next.
- "A tree trip means the line was overloaded." The first three 2003 lines that fell were within their limits.
