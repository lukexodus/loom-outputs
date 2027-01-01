## The factory that took robots out

### Advance Organizer

**Where this fits.** You have followed chips from wafer to package and watched machines sense and correct. This chapter moves to the factory floor and asks which jobs a machine should be doing at all.

**Two refreshers:**

- **Break-even (ch00.it08):** an option with a high one-time cost but a low per-unit cost wins only after enough units.
- **Measure, compare, act (ch06.it01):** a controller measures something, compares it with a target and acts to close the gap.

**The problem this solves.** A factory pitch says, "Our robot does this job, so we can remove the person." You need to predict whether the robot will cope with the thousandth awkward part, and what each failure will cost.

**Words you need first:**

- A **station** is one spot on a production line where one job gets done.
- **Rigid automation** is a machine that repeats a planned motion and assumes each part arrives the way the plan expects.
- A **battery pack** is the large box of battery cells in an electric car.
- A **fiberglass mat** is a soft, fluffy sheet of very thin glass threads.

> [!question] Entry Prediction  
> A factory wants robots for three jobs:
>
> - **A:** tighten a bolt that always sits in the same hole of a steel frame.
> - **B:** lift a soft fiberglass mat from a pile and lay it flat on a battery pack.
> - **C:** fit whichever of 30 optional trim pieces this customer ordered.
>
> Which jobs will give a rigid robot trouble? Would a stronger, more precise arm fix them? Write your answer before opening.

> [!check]- Answer & Why  
> **B and C** are the likely trouble. In B, the part's *shape* changes every time it is picked up. In C, *which part* and *which motion* change from car to car.
>
> A stronger or more precise arm helps with neither. Precision means returning to the same point accurately, and the difficulty here is that the right point keeps moving. A is easy because nothing that matters changes.

### Intuition to Formalism

#### Concrete: the fluff robot

In April 2018, during a troubled ramp-up of the Model 3 car, Tesla's chief executive Elon Musk publicly said that too much automation had been a mistake, and that the mistake was his. [Fortune](https://www.fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/)

His clearest example came in May. A robot used a camera system to find and pick up fiberglass, place it on the battery packs and bond it there. It often failed to pick the material up, or set it down in a random place. Musk's view was that human hands are far better at this than machines. [elon musk says a fluff bot showed him the folly of teslas quest for a fully automated car factory +2](https://qz.com/1268647/elon-musk-says-a-fluff-bot-showed-him-the-folly-of-teslas-quest-for-a-fully-automated-car-factory)

The story has a twist. Tesla tested the car with and without the mat, found no difference in cabin noise, and dropped both the part and the robot. [incidentdatabase](https://incidentdatabase.ai/reports/428)

The picture below is an illustration of this kind of failure, not a reconstruction of Tesla's station. On the left, find the slumped edge and the missed grip. On the right, watch what the person's hands do about the same problem.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Left, a stopped robot gripper closes on empty space beside a slumped insulation mat, next to a dashed outline of its expected position. Right, a worker smooths a similar mat flat onto a battery pack with both hands.](Attachments/ch07_it01_v1.webp)
*The robot acts on where the mat should be. The person acts on where it is.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Representational: three ideas with names

**Task variability** is how much the job changes from one unit to the next in ways that change the motion needed.

**Exception handling** is everything that happens when a unit falls outside what the normal routine can deal with: noticing it, deciding what to do, fixing it and restarting.

**Automation reversal** is taking an automated job back out, by handing it to people, simplifying it or deleting it.

```mermaid
flowchart TD
    A[Next part arrives] --> B{Within what the routine expects?}
    B -- Yes --> C[Fixed motion succeeds]
    B -- No --> D{Does the machine notice?}
    D -- Yes --> E[Station stops and calls for help]
    E --> F[Person clears, fixes, restarts]
    D -- No --> G[Bad unit moves on]
    G --> H[Later rework or scrap]
```

Follow the "No" branch. Variability creates exceptions, and each exception costs something. The quiet branch, where nothing notices, can cost the most.

#### Abstract: put exceptions into break-even

| Symbol | Meaning |
| --- | --- |
| $N$ | number of units made |
| $F_r, F_p$ | one-time cost for the robot option and the person option |
| $v_r$ | robot's running cost per unit when all goes well |
| $c_p$ | person's cost per unit, including their own mistakes |
| $e$ | exception rate: fraction of units where the robot needs rescue |
| $R$ | cost of one rescue |

If 3 units in 100 need rescue, $e = 0.03$. Averaged over all units, rescues add $e \times R$ to each one.

$$
\text{Robot total} = F_r + N(v_r + eR)
$$

$$
\text{Person total} = F_p + N c_p
$$

Setting the totals equal gives the break-even volume:

$$
N^* = \frac{F_r - F_p}{c_p - v_r - eR}
$$

**The invariant rule:** when the robot costs more up front, it can win only if $v_r + eR < c_p$. If rescues push its per-unit cost up to the person's or above, **no volume will ever save it**.

The exception rate where the answer changes (the flip point) is:

$$
e^* = \frac{c_p - v_r}{R}
$$

#### Worked example: the mat station

All figures here are invented for teaching. They are not Tesla's.

The robot costs $400,000 to install and $0.50 per pack to run. A person's bench and tools cost $10,000, and the person costs $2.50 per pack. One rescue costs $40 in technician time and waiting.

**Case 1: 1 rescue in 100 packs.**

1. **Price the exceptions first,** because they are part of every unit's real cost: $0.01 \times 40 = 0.40$.
2. **Find the robot's true per-unit cost:** $0.50 + 0.40 = 0.90$.
3. **Find what it saves per pack,** since only this saving can repay the extra installation cost: $2.50 - 0.90 = 1.60$.
4. **Divide the extra one-time cost by the saving:** $390{,}000 / 1.60 = 243{,}750$ packs.

The robot wins beyond 243,750 packs.

**Case 2: 8 rescues in 100 packs.**

1. Exception cost: $0.08 \times 40 = 3.20$.
2. Robot per-unit cost: $0.50 + 3.20 = 3.70$.
3. Saving: $2.50 - 3.70 = -1.20$.

The robot **loses on every pack**, on top of costing more to install. More volume makes things worse. The flip point is $(2.50 - 0.50)/40 = 0.05$, or 5 rescues in 100.

#### Your turn: a faded example

> [!question] Finish the calculation  
> A robot presses a soft rubber seal into a frame. It costs $200,000 to install and $0.20 per unit to run. The person option costs $8,000 to set up and $1.20 per unit. A rescue costs $25, and 2 units in 100 need one.
>
> Given: exception cost per unit is $0.02 \times 25 = 0.50$, so the robot's per-unit cost is $0.70$.
>
> **You produce:** the saving per unit, the break-even volume and the flip-point exception rate.

> [!check]- Answer & Why
>
> - **Saving:** $1.20 - 0.70 = 0.50$ per unit.
> - **Break-even:** $(200{,}000 - 8{,}000)/0.50 = 384{,}000$ units.
> - **Flip point:** $(1.20 - 0.20)/25 = 0.04$, or 4 in 100.
>
> The robot currently has only 2 rescues per 100 of spare room. A softer batch of rubber that doubled the exception rate would erase the whole saving.

### First-Principles Mechanism & Misconceptions

#### Why variability defeats a fixed motion

A rigid robot's routine contains decisions made **in advance**: grip here, move there, press this hard. Each decision rests on an assumption about the part. A steel bracket keeps its shape, so the assumptions stay true. A soft mat folds differently every time it is lifted, so the list of possible shapes has no practical end. The Tesla robot's grip could not adapt the way human fingers can. [livescience](https://www.livescience.com/62492-elon-musk-flufferbot-fails.html)

A person decides **at the moment of contact**. They see the fold, feel the slip and shift their grip, without anyone having listed that fold beforehand. That is why the extra cost of one more odd shape is often only a second or two of attention.

There are four ways to attack a variability problem:

| Move | What it does | Mat example |
| --- | --- | --- |
| Remove the variation | Make each unit arrive the same way | Stiffen the mat with a backing |
| Cope with it | Better sensing, gripping and rules | Camera and gripper that handle folds |
| Give it to a person | Buy adaptability per unit | Worker lays the mat |
| Delete the task | No part, no variation | Drop the unneeded mat |

Ask about deletion **first**. Automating or staffing a useless job still wastes money.

**Where the person stops being cheap:** when volume is huge and exceptions are rare, when the job needs precision beyond human hands, when it is dangerous, or when the person's presence damages the product.

#### Misconception 1: full automation always wins

> [!question] Predict  
> A manager says, "The robot's running cost is one fifth of a worker's. At high enough volume it must win." Using the mat station numbers ($0.50 against $2.50), is this right?

> [!check]- Answer & Why  
> **Refute:** no. The manager compared running costs on a good day. At 8 rescues per 100, the real robot cost is $3.70, so each added pack loses $1.20.
>
> **Repair:** compare $v_r + eR$ with $c_p$, then ask about volume. Volume multiplies a saving, and it multiplies a loss just as faithfully.

#### Misconception 2: robots only fail because they are not advanced enough

> [!question] Predict  
> "Wait for a better robot and the mat problem is solved." What does this miss?

> [!check]- Answer & Why  
> **Refute:** a better robot might lower $e$, but it may also raise $F_r$. In Tesla's case, even a perfect robot would have been perfectly installing a part that did nothing. The failure also lay in the choice of what to automate and how the part was designed.
>
> **Repair:** a robot's success depends on the **robot, the part, the task and the economics together**. You can change any of the four.

A related trap: a digital twin (a model updated with live data) does not rescue a poor physical model. If the model leaves out how a soft mat folds, live data cannot supply that missing mechanism, and the simulated robot may succeed where the real one fails.

**A limit on the lesson.** One reversal does not show that automation is bad. Tesla's delays also had other causes, including battery module production, which Musk had named as the limit on output. [Engadget](https://www.engadget.com/2018/04/14/tesla-model-3-too-many-robots/)

### Contrasting Cases

**Case 1: soft part (Tesla's mat).** The variation is in the part's shape.

**Case 2: many options (Mercedes, 2016).** At its Sindelfingen plant, Mercedes moved some work on its top-end cars back toward people. Its production head said robots could not cope with the amount of customisation and the many versions being built. Options included carbon-fibre trim, heated and cooled cup holders and several kinds of tyre valve caps. Robots did not disappear from the plant. [mercedes sees fewer robots in its future +2](https://www.technologyreview.com/s/600913/mercedes-sees-fewer-robots-in-its-future/)

**Non-example: moving wafers in a modern chip factory.** Large wafers travel in standard sealed boxes, carried by overhead vehicles to machines with matching docks. The handling is heavily automated because the variation has been **designed out**: one box shape, one docking point. People also shed particles, which can cause killer defects.

|  | Tesla mat | Mercedes options | Wafer boxes |
| --- | --- | --- | --- |
| What varies? | Shape of one part | Which part is needed | Very little at the handover |
| Exceptions | Frequent | Many possible kinds | Designed to be rare |
| Is a person cheap here? | Yes, hands adapt | Yes, people can follow the order | No, people add contamination |
| Lesson | Soft things resist fixed grips | Rigid parts can still vary as a set | Standardise, then automate |

The wafers may carry very different chip designs, yet the **box** is the same. Variability matters only when it changes what the machine must do.

### Exit Check (Unassisted Production)

Answer each one in writing before opening it.

> [!question] 1. Mechanism recall  
> From memory, write the robot's per-unit cost including exceptions. Then explain in two sentences why a robot might never break even.

> [!check]- Answer & Why  
> Per-unit cost is $v_r + eR$. Break-even needs a saving on each unit to repay the extra one-time cost. If $v_r + eR \ge c_p$, there is no saving, so no number of units repays it.

> [!question] 2. Discrimination  
> Which problem is mainly task variability?
>
> - **(a)** A scale reading jitters while identical rigid blocks sit on it.
> - **(b)** Bags of loose cables arrive tangled differently each time.
> - **(c)** A robot's position reading is always 2 mm to the left.
>
> Name what the other two are.

> [!check]- Answer & Why  
> **(b)** is task variability, because the motion needed changes with each tangle.
>
> **(a)** is noise: random scatter in a measurement, which filtering can reduce. **(c)** is bias: a constant offset, which calibration can correct. In (a) and (c), the job itself stays the same.

> [!question] 3. Novel transfer: judge the pitch  
> A vendor offers a robot that plugs a floppy ribbon cable into a circuit board. Installation is $120,000, running cost is $0.10 per unit and a rescue costs $8. The person option is $5,000 to set up and $0.60 per unit. You will build 500,000 units.
>
> The vendor's lab demo, using hand-flattened cables, needed 1 rescue in 100. A trial on the factory floor needed 9 in 100.
>
> Write your verdict with numbers, then name one change that could reverse it.

> [!check]- Answer & Why
>
| Exception rate | Robot per unit | Robot total | Person total |
| --- | --- | --- | --- |
| 1 in 100 (demo) | $0.18 | $210,000 | $305,000 |
| 9 in 100 (trial) | $0.82 | $530,000 | $305,000 |
>
> **Verdict:** reject as offered. The trial is stronger evidence than the demo, and someone flattening the cables by hand had removed much of the variability.
>
> **Flip point:** $(0.60 - 0.10)/8 = 0.0625$, about 6 in 100. At exactly this rate the per-unit costs tie, so the robot must be **well below** it to repay installation. At 500,000 units, the per-unit saving must exceed $115{,}000/500{,}000 = 0.23$, which requires $e$ below about 3.4 in 100.
>
> **Possible changes:** deliver cables held flat in a tray, redesign the connector to be rigid, or remove the cable altogether. Include the cost of the change and test it on the floor.

> [!question] 4. Spiral link: the heater that chased static  
> In that unit (ch05.it01), the concern was a controller reacting to noise. An engineer now proposes averaging 20 camera images so the mat robot stops failing. Will it work?

> [!check]- Answer & Why  
> Only if random image noise is the cause. Averaging can give a steadier estimate of where the mat is, much as filtering steadies a temperature reading, at the price of some delay.
>
> It cannot make the mat flat. If the routine grips a fixed point, a better picture changes nothing. Even if the robot uses the picture to steer, it still needs a grip that works for that shape. **Noise is variation in the reading. Task variability is variation in the thing being handled.**

### Retention Anchors

**Primitives**

- **Task variability:** differences between units that change the motion needed.
- **Exception handling:** noticing, fixing and restarting when the routine cannot cope.
- **Automation reversal:** returning a job to people, simplifying it or deleting it.

**Causal edges**

- More variability that the machine cannot cope with → higher $e$.
- Higher $e$ or higher $R$ → higher robot cost per unit.
- $v_r + eR \ge c_p$ → the costlier robot never breaks even.
- Standardised parts and handovers → fewer exceptions → a stronger case for rigid automation.

**Refuted misconceptions**

- "Full automation always beats a person": not when rescues eat the saving.
- "Only weak robots fail": the part, the task and the economics matter too.
- "A better simulation will fix it": not if the model omits the physics that causes the failure.

**One line to keep:** first ask whether the job is needed, then what changes from unit to unit, then who pays when it goes wrong.
