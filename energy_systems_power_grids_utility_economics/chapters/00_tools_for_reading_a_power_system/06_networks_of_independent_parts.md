## Networks of Independent Parts

### Advance Organizer

On 14 August 2003, about 50 million people in the northeastern United States and Ontario lost power. The trouble began with power lines in Ohio and spread a long way. Yet many neighbouring areas stayed lit.

A blackout report raises three questions, and this unit gives you a tool for each:

| Question | Tool |
| --- | --- |
| What is connected to what? | **Nodes and links** |
| What still works after something breaks? | **Partial failure and redundancy** |
| How did the other parts know what to do? | **Shared signal versus central command** |

**Refresher:** in the bathtub model, a *stock* (water in the tub) changes through *flows* (tap and drain), and a feedback loop either pushes back against a change (*balancing*) or amplifies it (*reinforcing*).

> [!question] Entry Prediction  
> A town draws 150 MW through two identical power lines, 75 MW on each. Each line can carry at most 100 MW. One line breaks. What does the town most likely receive next, if nobody and nothing steps in?  
> **(a)** 150 MW **(b)** 100 MW **(c)** 75 MW **(d)** 0 MW

> [!check]- Answer & Why  
> **(d).** The town's appliances are still switched on, so the surviving line is asked to carry all 150 MW. That is 50 MW over its limit. It overheats and drops out too.
>
> If demand is cut to 100 MW or less quickly enough, the line survives and the town keeps most of its power. The outcome depends on spare capacity and on how fast something responds.

### Intuition to Formalism

#### Concrete: a small grid

A **node** is a point where things connect, such as a power plant, a town, or a *substation* (a fenced yard where power lines meet). A **link** is a connection between two nodes, here a power line. A **network** is a set of nodes and the links between them.

In the diagram, each number on a line is the most that line can carry, in MW. "Junction" means a substation.

```mermaid
graph LR
    PA["Plant A<br/>up to 200 MW"] ---|200| J1(("Junction 1"))
    PB["Plant B<br/>up to 200 MW"] ---|200| J2(("Junction 2"))
    J1 ---|100| J2
    J1 ---|100| X["Town X<br/>needs 60 MW"]
    J2 ---|100| Y["Town Y<br/>needs 80 MW"]
    J1 ---|120| Z["Town Z<br/>needs 100 MW"]
    J2 ---|120| Z
```

Total demand is $60 + 80 + 100 = 240$ MW. The two plants can supply up to 400 MW.

#### Worked Example 1: Junction 1 fails

| Step | Action | Why |
| --- | --- | --- |
| 1 | Cross out Junction 1 **and every line touching it**. | A line that ends at a dead node cannot pass power through it. |
| 2 | Trace a path from each town to a working plant. Y and Z reach Plant B. X reaches nothing. | With no path, no power can arrive. |
| 3 | Check line limits. Y's line carries 80 of 100. Z's remaining line carries 100 of 120. | A path that is too small will not last. |
| 4 | Check the plant. B must supply $80 + 100 = 180$ of its 200 MW. | Lines cannot deliver power that no plant supplies. |
| 5 | Report what survives: $180 / 240 = 75\%$. | "It failed" hides how much still works. |

Plant A is still able to run, but it is cut off from every town.

#### Worked Example 2: Plant A fails

Every town still has a path to Plant B. However, B can supply at most 200 MW and the towns need 240 MW. At least 40 MW cannot be served, even if every line holds. **A path is necessary, but it is not enough.**

#### Faded Example: you finish it

> [!question] Junction 2 fails  
> Steps 1 and 2 are done: cross out Junction 2 and its lines. Towns X and Z still reach Plant A, and Town Y reaches nothing.  
> Complete step 3 (line limits), step 4 (plant supply) and step 5 (percentage served).

> [!check]- Answer & Why  
> **Step 3:** X's line carries 60 of 100. Z's remaining line carries 100 of 120. Both hold.
>
> **Step 4:** Plant A supplies $60 + 100 = 160$ of its 200 MW. Its own line (limit 200) also holds.
>
> **Step 5:** $160 / 240 \approx 66.7\%$. Losing Junction 2 does more damage than losing Junction 1 because Y needs more than X, and each has only one line.

#### Abstract: the rule

**Partial failure** means some parts stop working while others carry on. **Redundancy** means a spare route or spare capacity that can take over.

A demand survives a failure only if all of these hold:

1. A path of working links and nodes still reaches a working source.
2. Every link on that path can carry its new flow.
3. The sources can supply the total being asked of them.

Grid planners apply this as the **"N minus 1" test**: remove any one major part and check that the rest can still cope.

### First-Principles Mechanism & Misconceptions

#### Why a failure can spread

When a line breaks, no one chooses where its power goes. The flow shifts onto the remaining paths almost at once, following the physics of the lines. If those paths have room, the failure stays small. If they do not, you get the reinforcing loop from the last unit:

```mermaid
graph LR
    A["A line drops out"] --> B["Other lines carry more"]
    B --> C["One exceeds its limit"]
    C --> D["It overheats"]
    D --> A
```

A chain of failures like this is called a **cascade**. Overheating takes time, and that *delay* is the window in which a response can still break the loop.

#### Misconception 1: a system works or fails as a whole

> [!question] Predict  
> In the small grid, only the line from Junction 1 to Town X breaks. A friend says, "The grid is down." What share of demand is still served?

> [!check]- Answer & Why  
> **Refute:** $(240 - 60) / 240 = 75\%$ is still served. Only X is dark.
>
> **Repair:** ask *which* demands lost their path or their capacity. Failure can stay local (this case) or cascade (the two-line town). The network's layout and spare capacity help decide which.

**Boundary condition:** two lines are not automatically redundant. If both hang on the same towers, one fallen tower can remove both. A spare helps only against failures that do not take it out too.

#### Misconception 2: coordination needs a central controller

Grid electricity swings back and forth many times each second. This rate is its **frequency**, measured in hertz (Hz), and it is meant to be 60 Hz in North America and 50 Hz in Europe.

Picture the bathtub again. The *stock* is the energy in the heavy spinning machines at power plants. Plants fill it and appliances drain it. When the drain exceeds the fill, the machines slow and frequency falls.

> [!question] Predict  
> A plant suddenly fails on a 60 Hz grid. All phone and data lines to the other plants are also down. Can those plants still help?

> [!check]- Answer & Why  
> **Refute:** yes. A plant set up for this job measures frequency at its own connection and follows a rule fixed in advance: *if frequency drops, add power*.
>
> **Repair:** frequency is a **shared signal**. It is nearly the same everywhere on one connected grid of this kind, so many parts can respond to one condition without talking to each other.

#### Worked Example 3: coordination without orders

These are toy numbers. Plant P adds 20 MW for every 0.1 Hz below 60. Plant Q adds 30 MW. Both have spare capacity. A sudden shortfall of 100 MW appears.

| Step | Calculation | Why |
| --- | --- | --- |
| Combine the rules | $20 + 30 = 50$ MW per 0.1 Hz | Both react to the same drop. |
| Find the drop | $50 \times n = 100$, so $n = 2$ tenths | The fall stops when added power covers the shortfall. |
| Read the frequency | $60 - 0.2 = 59.8$ Hz | The fill and drain match again. |
| Find each share | P: $2 \times 20 = 40$ MW. Q: $2 \times 30 = 60$ MW | Each used only its own rule. |

This is a balancing loop. It **stops** the fall but does not bring frequency back to 60 Hz. For that, a grid operator or its computer system sends orders to selected plants. That is **central command**, and real grids use both.

```mermaid
graph TB
    subgraph S["Shared signal"]
        F(["Frequency"]) -->|read locally| P["Plant P: own rule"]
        F -->|read locally| Q["Plant Q: own rule"]
        P -->|adds power| F
        Q -->|adds power| F
    end
    subgraph C["Central command"]
        N["Readings from the grid"] --> O["Operator"]
        O -->|order| R["Chosen plant"]
    end
```

|  | Shared signal | Central command |
| --- | --- | --- |
| Who decides the response? | Each part, by its own rule | A controller |
| What must a part know? | The signal and its rule | The order sent to it |
| Strength | Fast, needs no messages | Can choose who acts, using a wide view |
| Blind spot | Frequency does not say which line is overloaded | Depends on good readings and working communication |

That last blind spot mattered in 2003. The official US–Canada investigation found that an alarm system at an Ohio utility stopped working, so its operators did not realise in time that lines were failing.

**Limit of the bathtub:** this tub is very small. The spinning machines hold only a few seconds' worth of the grid's power. They buy time for plants to respond, but they are nothing like a fuel tank.

### Contrasting Cases

| Case | What happens after one failure | Lesson |
| --- | --- | --- |
| A town fed by **one** line, which breaks | The whole town is dark, and other towns may be fine | Partial failure for the grid, total failure for that town |
| A town fed by two 100 MW lines on **separate routes**, needing 80 MW | The second line carries all 80 MW | Real redundancy against one broken line |
| **Non-example:** the same two lines, but the town needs 150 MW | The survivor is overloaded | Two paths without enough room are not a full backup |
| **Non-example:** an old string of lights wired in one single loop, where one bulb fails open | Every bulb goes out | A network with no other path for the current |

The first three cases show that "how many lines?" is only half the question. You also need to ask how much must flow, and what could break both lines at once.

### Exit Check

Answer each one before opening it.

> [!question] 1. Mechanism  
> Explain how one broken line can cause a second, healthy line to fail.

> [!check]- Answer & Why  
> The broken line's flow shifts onto other lines while demand stays the same. If one is pushed past its limit, it overheats and drops out, which pushes even more flow onto the rest. The loop is reinforcing. With enough spare capacity, it never starts.

> [!question] 2. Discrimination  
> Classify each as shared signal, central command or neither.  
> **(a)** Water heaters across a grid each pause when their own sensor reads low frequency.  
> **(b)** A utility sends a radio message switching off chosen water heaters.  
> **(c)** Each home's air conditioner switches on when that home gets warm.

> [!check]- Answer & Why  
> **(a) Shared signal:** every device reads the same grid condition and applies its own rule.
>
> **(b) Central command:** a controller chooses who acts and tells them.
>
> **(c) Neither:** each unit responds to its own room. Acting independently is not enough, because a shared signal must be a condition that all the parts observe in common.

> [!question] 3. Novel transfer  
> A proposal says an island resort is "fully backed up" because it has two undersea cables, each able to carry 8 MW. The cables lie in the same trench. The resort's average demand is 7 MW and its peak demand is 12 MW. Evaluate the claim.

> [!check]- Answer & Why  
> The claim does not hold.
>
> - **Capacity:** if one cable fails, the other covers the 7 MW average but not the 12 MW peak. At peak it would be 4 MW over its limit, so demand would have to be cut to 8 MW or less.
> - **Shared weak point:** one ship's anchor could cut both cables, leaving 0 MW from the mainland.
>
> A better proposal would separate the routes and provide enough spare supply for the peak.

> [!question] 4. Spiral link to the bathtub model  
> Use plants P (20 MW per 0.1 Hz) and Q (30 MW per 0.1 Hz). The shortfall is 150 MW and both have enough spare capacity. Where does frequency settle, and what does each add? Then suppose Q cannot respond and P has room to cover everything. What changes?

> [!check]- Answer & Why  
> **Both respond:** $50 \times n = 150$, so $n = 3$. Frequency settles at $59.7$ Hz. P adds 60 MW and Q adds 90 MW.
>
> **Only P responds:** $20 \times n = 150$, so $n = 7.5$. Frequency would settle at $60 - 0.75 = 59.25$ Hz, with P adding all 150 MW.
>
> The loop is still balancing, but the stock drains for longer and the frequency falls further. Having several responders is also a form of redundancy.

### Retention Anchors

**Primitives**

- **Node:** a connection point. **Link:** a connection between nodes.
- **Partial failure:** some parts stop while others work.
- **Redundancy:** a spare path or capacity that can take over.
- **Shared signal:** parts read a common condition and apply their own rules.
- **Central command:** a controller tells parts what to do.

**Causal edges**

- Part fails → its flow or duty shifts to others.
- Enough spare capacity → the failure stays contained.
- Too little spare capacity → overload → possible cascade (reinforcing).
- Frequency falls → responding plants add power → fall stops (balancing).

**Survival test:** is there a path, can the links carry it, and can the sources supply it?

**Refuted**

- "A system works or fails as a whole." Some parts can survive while others fail.
- "Coordination needs a controller instructing every part." A shared signal plus local rules can coordinate, although some jobs still need central command.
- "Two lines mean full backup." Only if the survivor is big enough and the same event does not remove both.
