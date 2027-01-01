## A switch with no moving parts

### Advance Organizer

Chapter 1 asked how many dies on a wafer work. Chapter 2 asks what you gain by making the parts on a die smaller. Before you can judge that, you need to know what the main part is and what it does.

That part is the **transistor**, a switch operated by a voltage instead of a finger. A processor contains billions of them.

| Layer of the story | Question it answers |
| --- | --- |
| Material | Why silicon? |
| Switch | How can a voltage open or close a path? |
| Decision | How do switches answer yes/no questions? |
| Chip | Why can one defect matter? |

**Refresher, charge and circuits:** voltage is the push on each unit of charge, current is the charge passing per second, and resistance links them through $V = I \times R$.

**Refresher, dead chips:** a killer defect is a flaw that stops a die from working, so a wafer usually carries some dies you cannot sell.

> [!question] Entry Prediction  
> A slab of silicon has two specially treated regions with a gap between them. A battery is connected across the two regions, and no current flows. A metal plate sits just above the gap, separated from the silicon by a thin layer of insulator (a material that does not let charge through). You put a positive voltage on the plate. What happens?
>
> - **A.** Nothing, because the insulator blocks any effect of the plate.
> - **B.** Current flows because charge passes from the plate into the gap.
> - **C.** Current flows although no charge crosses from the plate into the silicon.

> [!check]- Answer & Why  
> **C.** The insulator stops charge from crossing, but it does not stop the plate from pulling on charges on the other side. A balloon rubbed on your hair can pull on scraps of paper without touching them. The plate pulls electrons up into the gap, and those electrons form a path. The rest of this unit builds that picture.

### Intuition to Formalism (Concreteness Fading)

#### Start with a factory press

A press should come down only when the operator holds **both** buttons, one per hand, so that neither hand is under it. Wire the two buttons one after the other in a single path (**in series**) and the current needs both to be closed.

A doorbell with a front button and a back button works differently. Each button gets its own path (**in parallel**), so **either** one rings the bell.

A chip makes decisions the same way. The difference is that its switches are pressed by voltages that come from other switches. To see how, start with the material.

#### A material whose conduction you can set

A silicon atom has four outer electrons, and each one is tied up in a bond with a neighbour. In very pure silicon at room temperature, heat frees only about one electron for every $5 \times 10^{12}$ atoms. It barely conducts.

**Doping** means adding a tiny, controlled amount of another element.

| Added element | Outer electrons | What it creates | Name |
| --- | --- | --- | --- |
| Phosphorus | 5 | One spare electron that is free to move | **n-type** (negative carriers) |
| Boron | 3 | One missing bond electron, called a **hole** | **p-type** (positive carriers) |

A hole moves when a neighbouring electron hops into it, leaving a new gap behind. It behaves like a moving positive charge. Doped silicon is still electrically neutral overall, because each added atom brings matching positive charge in its core.

A **semiconductor** is a material like this: its number of movable charges can be set over an enormous range, both by doping and by a nearby voltage.

**Worked example: how much does a trace of phosphorus do?** Silicon has about $5 \times 10^{22}$ atoms per cm³. Add one phosphorus atom per million silicon atoms.

1. Phosphorus atoms: $5 \times 10^{22} \div 10^6 = 5 \times 10^{16}$ per cm³.
2. Each gives about one free electron, so there are $5 \times 10^{16}$ free electrons per cm³.
3. Pure silicon has about $10^{10}$ per cm³.
4. The ratio is $5 \times 10^{16} \div 10^{10} = 5 \times 10^{6}$.

A one-in-a-million change in ingredients gives **five million times** more free electrons.

#### The transistor: source, gate, drain

Build two n-type regions into a piece of p-type silicon:

- The **source** is the n-type region that supplies electrons.
- The **drain** is the n-type region that collects them.
- The **gate** is a conducting plate above the gap between them, separated by an insulator only a few nanometres thick.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Two transistor cross-sections. With the gate low, p-type silicon separates source from drain. With the gate high, a thin channel of electrons under the insulator connects them.](Attachments/ch02_it01_v1.jpg)
*The gate pulls electrons into a channel from across the insulator.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

|  | Gate at 0 V (**off**) | Gate high (**on**) |
| --- | --- | --- |
| Just under the thin insulator | Practically no free electrons | A thin layer of electrons, the **channel** |
| Source to drain | No path | Continuous path |
| Current when drain has a voltage | None (ideal model) | Flows |

In the off state, the borders between n-type and p-type silicon act as barriers that current does not cross at these voltages. Take that as a given rule here.

The channel appears once the gate voltage (compared with the source) passes a level called the **threshold voltage**, for example 0.4 V.

#### From switches to decisions

Now name the signals. A voltage near 1 V is **high**, written 1. A voltage near 0 V is **low**, written 0. **Ground** is the 0 V reference point. A 1 on a gate turns that transistor on.

Each circuit below has a 1 V supply, a resistor, an output point, and transistors leading to ground.

```mermaid
flowchart TB
    subgraph SER["Series: both needed"]
        S1["Supply 1 V"] --- R1["Resistor"]
        R1 --- O1["Output"]
        O1 --- A1["Transistor, gate = A"]
        A1 --- B1["Transistor, gate = B"]
        B1 --- G1["Ground 0 V"]
    end
    subgraph PAR["Parallel: either is enough"]
        S2["Supply 1 V"] --- R2["Resistor"]
        R2 --- O2["Output"]
        O2 --- A2["Transistor, gate = A"]
        O2 --- B2["Transistor, gate = B"]
        A2 --- G2["Ground 0 V"]
        B2 --- G2
    end
```

**Worked example: the series circuit.** Use a 10 kΩ resistor, and treat an on transistor as a plain wire and an off transistor as a break.

*Case A = 1, B = 0:*

1. A is on and B is off. **Why it matters:** a series path is broken by any one break.
2. No current flows through the resistor. **Why:** there is no route to ground.
3. The voltage lost across the resistor is $0 \times 10{,}000 = 0$ V. **Why:** $V = I \times R$.
4. The output stays at the supply's 1 V, so it reads **1**.

*Case A = 1, B = 1:*

1. Both are on, so the path to ground is complete.
2. The output is wired to ground, so it reads **0**.
3. The resistor now has the full 1 V across it: $I = 1 \div 10{,}000 = 0.0001$ A, or 100 µA. **Why the resistor is there:** it lets the output fall to 0 V without connecting the supply straight to ground.

| A | B | Path to ground? | Output |
| --- | --- | --- | --- |
| 0 | 0 | No | 1 |
| 0 | 1 | No | 1 |
| 1 | 0 | No | 1 |
| 1 | 1 | Yes | 0 |

The output is 0 only when A **and** B are 1. Engineers call this **NAND**, short for "not AND".

> [!question] Faded example: the parallel circuit  
> Take A = 0, B = 1.
>
> 1. Transistor states: A is off, B is on. *(given)*
> 2. Is there a path to ground? Why? **(you)**
> 3. What does the output read? **(you)**
> 4. Which of the four input cases gives an output of 1? **(you)**

> [!check]- Answer & Why  
> 2. **Yes.** In parallel, each transistor is its own route, so one break cannot block the other route.  
> 3. **0**, because the output is connected to ground through B.  
> 4. **Only A = 0, B = 0.** You need every route broken for the output to stay high. This is **NOR**, "not OR".

#### Flipping the answer

One transistor with the resistor gives **NOT**: input 1 pulls the output to 0, and input 0 leaves it at 1. Feed the NAND output into the gate of a NOT circuit and you get **AND**, which is what the press needs.

The press is a teaching model. A real safety control needs more, such as a way to detect a switch that has failed.

#### The abstract rule

- A transistor is a path whose open or closed state is set by the voltage on its gate.
- Series paths conduct only if **all** transistors are on.
- Parallel paths conduct if **any** transistor is on.
- In these resistor circuits, a conducting path gives output 0, so the result comes out inverted.
- One circuit's output voltage can drive the next circuit's gate. This is why simple decisions can be stacked into arithmetic and memory.

Real processors replace the resistor with more transistors of the opposite kind, which turn on when their gate is low. The series and parallel reasoning carries over.

### First-Principles Mechanism & Misconceptions

#### Why the gate works

The gate, the insulator and the silicon beneath form a **capacitor**: two charge-holding sides with a gap that charge does not cross.

1. The driving circuit puts positive charge on the gate.
2. That charge acts across the insulator. It pushes holes away from the surface and attracts electrons.
3. Electrons move in from the n-type source and drain, which have plenty.
4. Above the threshold, there are enough of them to join source to drain.
5. A drain voltage then pushes electrons along the channel, from source to drain.

A thinner insulator puts the two sides closer, which raises the capacitance. The same gate voltage then gathers more channel charge.

#### Misconception 1: "A semiconductor is just a poor conductor"

> [!question] Predict  
> A toaster's heating wire is made of nichrome, a metal alloy that conducts much worse than copper. If you put an insulated gate on a thin film of it, could you switch it off and on?

> [!check]- Answer & Why  
> **Refute:** No. Nichrome resists because its free electrons are badly obstructed, not because it has few of them. A gate adds or removes only a tiny fraction of that crowd.
>
> Compare copper, a film 10 nm thick. It holds about $8.5 \times 10^{16}$ free electrons under each cm² of surface. A strong gate can shift about $10^{13}$, which is roughly **0.01%**. In lightly doped p-type silicon, that same amount of charge creates a channel where there were practically no free electrons.
>
> **Repair:** what defines a useful semiconductor is **control** over the number of carriers, not mediocre conduction.

#### Misconception 2: "Current from the gate flows into the channel to turn it on"

> [!question] Predict  
> Charge the gate of an on transistor, then cut the gate's wire. Assume a perfect insulator. Does the channel stay or vanish?

> [!check]- Answer & Why  
> **It stays.** The charge is trapped on the gate and keeps attracting electrons.
>
> **Refute:** if the channel depended on a flow from the gate, cutting the wire would end it.
>
> **Repair:** a brief current in the gate wire charges the gate, then stops. None of it passes through the insulator in this model. The channel's electrons come from the source and drain. The gate **controls** the current without **supplying** it.

#### Where the simple model stops

- An off transistor is treated here as carrying no current, and an on one as a perfect wire. Real devices are neither. An on transistor has some resistance, so a "0" output sits slightly above 0 V.
- Flips are treated as instant and free. The next unit puts a time and an energy on each one.
- A transistor can be broken. A killer defect might leave one **stuck on** or **stuck off**. In the series circuit, if A is stuck on, B alone controls the output. In the press, one hand could then be enough.

### Contrasting Cases

| Case | What a nearby control voltage does | Verdict |
| --- | --- | --- |
| n-type source and drain in p-type silicon | High gate creates an electron channel | Switch, on when gate is high |
| p-type source and drain in n-type silicon | Low gate (compared with source) creates a hole channel | Switch, on when gate is low |
| Copper strip | Changes carrier number very slightly | **Not** a switch: good conductor |
| Nichrome wire | Changes carrier number very slightly | **Not** a switch: poor conductor, still not a semiconductor |
| Glass between two contacts | Finds no practical supply of carriers to form a path | **Not** a switch: stays off |
| Wall light switch | Nothing, since a finger moves it | A switch, but another circuit's voltage cannot operate it |

The top two rows share the property that matters: a voltage changes the path from blocked to conducting.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A gate goes from 0 V to 1 V. Explain, in order, how current comes to flow from drain to source. State where the channel electrons come from.

> [!check]- Answer & Why  
> The gate charges up, acts across the insulator, pushes holes away and attracts electrons. Electrons arrive **from the source and drain** and form a channel once the threshold is passed. A drain voltage then drives electrons from source to drain, which is conventional current from drain to source. A complete answer never has charge crossing the insulator.

> [!question] 2. Discrimination  
> Materials X and Y carry the same small current at the same voltage. Adding one part per million of a chosen impurity raises X's current about a million times and barely changes Y's. Which behaves like a semiconductor?

> [!check]- Answer & Why  
> **X.** Both started as poor conductors, so that fact cannot separate them. X's carrier number can be changed enormously, which is the property a switch needs.

> [!question] 3. Novel transfer  
> In a warning-lamp circuit, transistors A and B are in series. Transistor C is in parallel with that pair. All sit between the output and ground, with a resistor to the supply.
>
> (a) When is the output 0?  
> (b) What is the output for A = 1, B = 0, C = 0?  
> (c) A defect leaves A stuck on. Which input case now gives a wrong output?

> [!check]- Answer & Why  
> (a) When **(A and B) are both 1, or C is 1**. Either route to ground is enough.  
> (b) **1**. The A–B route is broken at B, and the C route is broken at C.  
> (c) **A = 0, B = 1, C = 0.** It should give 1 but gives 0, because the stuck A lets B complete the path alone. When C = 1 the output is already 0, and when B = 0 the pair is still broken.

> [!question] 4. Audit a claim  
> A pitch says: "Our new material carries 10 times more current than silicon when on, so it makes a better transistor." Name what is missing.

> [!check]- Answer & Why  
> The most basic gap is the **off state**: can a gate actually stop the current? A material that always conducts well is a wire, not a switch. Also ask for the gate and drain voltages used, the silicon device it was compared with (size included), and whether it can be made in huge numbers with a workable defect density. "10 times" means little without a baseline and conditions.

> [!question] 5. Spiral link: charge, voltage, current  
> (a) A circuit has a 1.0 V supply and a 20 kΩ resistor. What current flows when the path to ground is complete?  
> (b) A gate has a capacitance of $1 \times 10^{-16}$ F, an illustrative size. How many electrons' worth of charge does it hold at 1.0 V? One electron carries $1.6 \times 10^{-19}$ C.

> [!check]- Answer & Why  
> (a) $I = V \div R = 1.0 \div 20{,}000 = 5 \times 10^{-5}$ A, or **50 µA**.  
> (b) Charge = capacitance × voltage $= 1 \times 10^{-16}$ C. Dividing by $1.6 \times 10^{-19}$ gives **625 electrons**. On a positive gate, this means about 625 electrons have been drawn *off* the plate. A very small amount of charge can do the controlling.

### Retention Anchors

**Primitives**

- **Semiconductor:** a material whose number of movable charges can be set over a huge range.
- **Doping:** trace additions that give free electrons (n-type) or holes (p-type).
- **Transistor:** source and drain joined or separated according to the gate voltage.
- **Threshold voltage:** the gate level at which the channel forms.
- **Logic from switches:** series means all, parallel means any.

**Causal edges**

- Gate voltage → charge on gate → pull across insulator → channel → current can flow.
- Series or parallel wiring → which inputs complete a path → output 0 or 1.
- One output → next gate → larger decisions.
- Killer defect → stuck transistor → possible wrong answer.

**Refuted**

- ✗ "A semiconductor is just a poor conductor." ✓ Its conduction can be controlled.
- ✗ "Gate current feeds the channel." ✓ The gate acts across an insulator, and the source and drain supply the electrons.
