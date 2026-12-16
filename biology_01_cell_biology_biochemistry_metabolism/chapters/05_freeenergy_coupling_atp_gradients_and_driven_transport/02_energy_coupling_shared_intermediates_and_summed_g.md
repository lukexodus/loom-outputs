## Energy Coupling: Shared Intermediates and Summed ΔG

### Advance Organizer

**Where this sits.** You now know three things this unit builds on:

- **ATP pool (ch05.it01):** a cell keeps ATP far from equilibrium, so ATP hydrolysis is strongly downhill (about −30 kJ/mol standard, about −50 to −60 kJ/mol in a real cell).
- **Enzymes (ch04.it01):** an enzyme speeds a reaction by stabilizing the transition state. It never changes ΔG or the direction of the reaction.
- **Functional groups (ch00.it08):** a phosphate group carries charge at pH 7, and a hydroxyl (–OH) or carboxyl (–COOH) can serve as a place where a phosphate attaches.

**The problem this unit solves.** Building things in a cell is mostly uphill. Attaching a phosphate to glucose, joining an amino acid to a growing chain, and making glutamine all have **ΔG > 0**, and ΔG sign sets direction, so on their own these reactions run backward. Meanwhile ATP hydrolysis is strongly downhill. The question is how a cell connects the downhill reaction to the uphill one so the uphill one actually proceeds. This unit gives two answers:

- **Arithmetic:** add the ΔG values and ask whether the total is negative.
- **Mechanism:** the two reactions must share something physical, and that sharing is what makes the arithmetic mean anything.

**A note on numbers.** The ΔG values below are rounded standard-textbook values, and exact figures vary a little by source and conditions. The reasoning does not depend on the last digit.

> [!question] Entry Prediction  
> You dissolve glucose and ATP together in a beaker of water at body temperature, with no enzyme. Forming glucose-6-phosphate (G6P, glucose with a phosphate on carbon 6) from glucose and phosphate (Pi) has ΔG°' = **+13.8 kJ/mol**, and ATP hydrolysis has ΔG°' = **−30.5 kJ/mol**. Because the hydrolysis is so much more downhill than the phosphorylation is uphill, does G6P form? Commit to yes or no, and say why.

> [!check]- Answer & Why  
> **Essentially no.** There are two separate reasons.
>
> 1. **Speed:** ΔG sets direction, never speed. ATP is thermodynamically unstable but *kinetically stable*, because its hydrolysis has a high activation barrier. Without a catalyst it barely proceeds.
> 2. **Mechanism:** even if the ATP did hydrolyze, the −30.5 kJ/mol would leave as heat in the water. Nothing in that process delivers a phosphate to glucose. The glucose + Pi → G6P reaction still has its own ΔG of +13.8, so it still wants to run backward.
>
> "A lot of downhill energy is nearby" is not the same as "the uphill step is connected to it." The rest of this unit is about what the connection is.

---

### Concrete-to-Abstract Model

#### Concrete: two weights and a rope

Picture a heavy weight that can drop 30 m, and a lighter weight sitting 14 m *below* where you want it. Letting the heavy weight fall in an empty room lifts nothing. All that energy ends up as heat and sound.

Now tie them together over a pulley. The falling weight raises the other one, and the **rope** is what makes the two motions a single process. Only the *net* height change of the whole system matters. If the total drop outweighs the total rise, the system moves.

In a cell, ATP hydrolysis is the falling weight, the uphill reaction is the lifted weight, and the rope is a **shared intermediate**.

#### Representational: the ledger and the diagram

**Reaction A (uphill):** glucose + Pi → G6P + H₂O, ΔG°' = +13.8 kJ/mol  
**Reaction B (downhill):** ATP + H₂O → ADP + Pi, ΔG°' = −30.5 kJ/mol

Free energy is a state function. It depends only on the starting and ending states, not on the route. So when two reactions are added, their ΔG values add. Species that appear on both sides, here Pi and H₂O, cancel:

| Step | Reaction | ΔG°' (kJ/mol) |
| --- | --- | --- |
| A | glucose + Pi → G6P + H₂O | +13.8 |
| B | ATP + H₂O → ADP + Pi | −30.5 |
| **A + B** | **glucose + ATP → G6P + ADP** | **−16.7** |

The total is negative, so the *pair* is favorable. That is what "coupled reaction" means: the overall process, with its shared pieces cancelled, has a negative summed ΔG.

```mermaid
flowchart TB
  subgraph N["No shared intermediate: ATP just sits beside the uphill step"]
    N1["ATP + H2O"] -->|"dG = -30.5, released as heat"| N2["ADP + Pi"]
    N3["Glucose + Pi"] -.->|"dG = +13.8, still uphill, nothing links it to N1"| N4["G6P"]
  end
  subgraph Y["Shared intermediate: the phosphoryl group itself links them"]
    Y1["ATP + Glucose bound in one active site"] -->|"enzyme moves the phosphoryl group from ATP to glucose O-6"| Y2["ADP + G6P"]
    Y2 --- Y3["Overall dG = -16.7: summed, one process"]
  end
```

#### Abstract: the invariant

> **Coupling rule.** An uphill reaction proceeds when it is paired with a downhill one *through a shared intermediate*, and the overall ΔG, which is the sum of both, is negative.

The two halves of this rule do different jobs:

- **The sum tells you whether coupling is energetically possible.** If the total is positive, no mechanism can make the pair run forward.
- **The shared intermediate tells you how the free energy gets delivered.** Without it, the downhill reaction just warms the water.

#### What "shared intermediate" means chemically

A **phosphoryl group** is the –PO₃²⁻ unit that moves when ATP loses its end phosphate. Splitting ATP with *water* (hydrolysis) hands that group to water, which gives Pi and heat. Coupling hands the group to something *useful* instead. There are two common versions:

1. **Phosphoryl transfer to the substrate.** In glucose + ATP → G6P + ADP, the enzyme (hexokinase) holds both molecules in one active site, and the terminal phosphoryl group moves from ATP onto glucose's C6 –OH. The substrate itself now carries the phosphate.
2. **Phosphoryl transfer to the enzyme, then onward.** The enzyme's own side chain, such as a hydroxyl on serine or a carboxyl on aspartate (the side-chain classes from ch02.it01), takes the phosphate first. The enzyme-bound phosphate then moves on to the substrate. A third variant forms a phosphate-bearing intermediate on the *substrate* before the second step. In glutamine synthesis, glutamate is first phosphorylated into γ-glutamyl phosphate, and ammonia then displaces the phosphate.

In every version the phosphate sits on one species and is then handed to the next, so there is a physical chain linking the downhill step to the uphill step. The enzyme's job is to make that chain fast and to keep water away from the phosphoryl group while it is in transit. If water reaches it, the result is plain hydrolysis and heat.

**Spiral link (ch02.it01).** Building a polypeptide by condensation (joining amino acids and removing water) is uphill in water. Cells solve this by first loading energy onto the amino acid through an activated, phosphate-bearing intermediate, which is the same pattern. We will not trace that pathway here.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: should the pair run?

**Task.** Reaction X has ΔG°' = +20 kJ/mol. Using ΔG°' = −30.5 for ATP hydrolysis, does coupling make the pair favorable, and what must the mechanism provide?

| Step | Work | Why |
| --- | --- | --- |
| 1. Write the sum | ΔG°'(total) = +20 + (−30.5) | ΔG is a state function, so the values of the two steps add. |
| 2. Evaluate | = **−10.5 kJ/mol** | A negative total means that if the two steps are linked, the pair has a favorable direction. |
| 3. Check the ceiling | One ATP budget ≈ 30.5 kJ/mol. The reaction costs +20, which is less than 30.5. | The cost must fit under one ATP's budget (details below). |
| 4. State what is *not* established | The sum does **not** show that an enzyme exists to link them. | A negative sum is permission, not a mechanism. |
| 5. Name the needed mechanism | A shared intermediate, such as a phosphorylated substrate or enzyme. | This is how the −30.5 reaches the +20 reaction instead of becoming heat. |

#### The ceiling: how much can n ATP drive?

Each ATP hydrolyzed supplies at most about |ΔG of ATP| of downhill free energy. So:

> **n ATP can drive an uphill reaction only up to about n × |ΔG of ATP|.**

Beyond that ceiling the summed ΔG is positive and the pair cannot run forward, whatever the enzyme does. Two cautions:

- **Which ΔG to use.** The ΔG°' of −30.5 is for 1 M standard conditions. A real cell holds ATP far from equilibrium, so its actual ΔG is about **−50 to −60 kJ/mol**. The ceiling for one ATP in a cell is therefore larger than the standard-conditions number suggests.
- **Scale.** At body temperature, every 5.9 kJ/mol of ΔG corresponds to roughly a factor of 10 in the reaction quotient (RT ln 10 ≈ 5.9 kJ/mol, using the ΔG = ΔG°' + RT ln Q rule you know). With about −50 kJ/mol available, a coupled reaction can push its product-to-reactant ratio roughly $10^{8}$ times beyond where the uphill reaction would settle by itself. This is an estimate to illustrate scale, since real enzymes seldom run all the way to the ceiling.

#### Faded example 1 (you fill the steps)

**Task.** Glutamine synthetase makes glutamine from glutamate and ammonium. Take the uphill reaction as ΔG°' = **+14 kJ/mol** and ATP hydrolysis as **−30.5 kJ/mol**. (a) Compute the summed ΔG°'. (b) Is the pair favorable? (c) The enzyme first makes γ-glutamyl phosphate, then ammonia displaces the phosphate. What plays the role of the shared intermediate, and why does this prevent heat loss?

> [!question] Faded Step  
> Give (a), (b), and (c) before opening the answer.

> [!check]- Answer & Why  
> **(a)** +14 + (−30.5) = **−16.5 kJ/mol**.  
> **(b)** Yes, the sum is negative, so the pair is thermodynamically favorable. This shows it *could* run, and the enzyme and its intermediate are what make it run.  
> **(c)** The shared intermediate is **γ-glutamyl phosphate**. The phosphoryl group moves from ATP onto glutamate, which makes glutamate more reactive, and ammonia then displaces the phosphate to form glutamine. This prevents heat loss because the phosphate is never released into open water in between. It goes from ATP to glutamate to being displaced by ammonia, so the free energy is spent doing the uphill chemistry. If water attacked γ-glutamyl phosphate instead, you would get glutamate + Pi: plain ATP hydrolysis, with the energy lost as heat.

#### Faded example 2 (ceiling check)

> [!question] Faded Step  
> A reaction in a cell has actual ΔG = **+45 kJ/mol**, and ATP hydrolysis in that cell is **−55 kJ/mol**. (a) Can one ATP drive it in principle? (b) Would one ATP be enough if you used the standard −30.5 instead? (c) Which of those two numbers should you use to decide what the cell can actually do?

> [!check]- Answer & Why  
> **(a)** Yes. +45 + (−55) = **−10 kJ/mol**, which is negative.  
> **(b)** No. +45 + (−30.5) = **+14.5 kJ/mol**, which is positive, so on standard-state numbers alone one ATP falls short.  
> **(c)** Use the **actual cell** value. ΔG°' describes 1 M standard conditions, while the cell holds ATP, ADP, and Pi at concentrations that keep ATP hydrolysis much more downhill. This is the same reason ATP's cell ΔG (−50 to −60) differs from its ΔG°' (about −30). Standard numbers are good for quick ledgers, but the cell's real concentrations decide what actually happens.

#### Misconception repair

**Misconception 1: "Hydrolyzing ATP near an uphill reaction drives it automatically."**  
*Refutation:* Hydrolysis alone hands the phosphoryl group to water, and the released free energy leaves as heat. The uphill reaction keeps its own ΔG, and its direction is still set by that ΔG. Coupling requires a *shared intermediate*. It is the physical link, not proximity, that moves free energy into the uphill step. The test: could the energy still reach the target if the two reactions were in separate beakers connected only by the word "coupled"? If so, it is not coupling.

**Misconception 2: "Coupling transfers energy as a discrete packet, as if ATP carries a lump of 30 kJ that gets dropped into the reaction."**  
*Refutation:* Only the **summed ΔG of the overall process** matters, because ΔG is a state function. There is no parcel of energy traveling from one molecule to another. The conserved thing that moves is the phosphoryl group, and the ledger of free energy is bookkeeping on the *whole* start-to-finish change. This is why the same arithmetic works whether the route goes through one step or three. It is also why the ΔG of ATP depends on the cell's concentration ratio and not on a fixed "energy in the bond."

**Boundary conditions.**

- The sum shows coupling is *possible*, not that an enzyme to carry it out exists.
- The sum says nothing about *speed*. A favorable total can still be slow.
- ΔG°' values give a first-pass answer. Decisions about a real cell need actual concentrations.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation (no notes)  
> In 3–5 sentences, explain why a beaker containing an uphill reaction plus a large amount of ATP does not make the uphill reaction run, and what a cell does differently. Your answer must use the terms *shared intermediate*, *summed ΔG*, and *heat*.

> [!check]- Answer & Why  
> A strong answer covers four points:
>
> 1. In the beaker, ATP hydrolysis (ΔG ≈ −30 or lower) is a separate reaction from the uphill one, so the free energy is released as **heat**.
> 2. The uphill reaction still has its own positive ΔG, so it is still biased backward.
> 3. A cell uses an enzyme to create a **shared intermediate**, usually a phosphoryl group moved from ATP onto the substrate or onto the enzyme and then onward. The downhill step and the uphill step are then one linked chemical process.
> 4. For that process, the **summed ΔG** is negative, so the pair has a favorable direction.
>
> *Why it matters:* the sum answers "can this go?" and the shared intermediate answers "how does the free energy get there?" Giving only the sum treats coupling as arithmetic and misses the mechanism. Giving only proximity misses that the linkage must be physical.

> [!question] Exit Check 2: Novel application  
> A cell needs to run a reaction with actual ΔG = **+70 kJ/mol**. ATP hydrolysis in that cell is **−55 kJ/mol**. (a) Can one ATP drive it in principle? (b) Can two? (c) If your answer to (b) is yes, what must still be true before you can say the cell actually does this?

> [!check]- Answer & Why  
> **(a)** No. +70 + (−55) = **+15 kJ/mol**, which is positive. One ATP's ceiling (about 55 kJ/mol) is below the 70 kJ/mol cost.  
> **(b)** Yes, in principle. Two ATP gives n × |ΔG| = 110 kJ/mol available, and +70 + (−110) = **−40 kJ/mol**, which is negative.  
> **(c)** The sum only shows it is *thermodynamically allowed*. An **enzyme must exist** that links both ATP hydrolyses to this reaction through shared intermediates, and it has to do so fast enough to matter. A negative summed ΔG is permission, not a mechanism. If no enzyme provides the linkage, the reaction simply does not run, however favorable the arithmetic.

---

### Retention Anchors

**Core primitives**

- **ΔG is a state function.** The ΔG values of linked reactions add, and species on both sides (Pi, H₂O) cancel.
- **Coupled reaction:** an uphill step (ΔG > 0) proceeds when the summed ΔG with ATP hydrolysis is negative.
- **Worked ledger:** glucose + Pi → G6P (+13.8) with ATP + H₂O → ADP + Pi (−30.5) sums to glucose + ATP → G6P + ADP (−16.7 kJ/mol).

**Causal edges**

- A shared intermediate (a phosphoryl group moved from ATP to the substrate or to an enzyme side chain) is what turns "downhill nearby" into "downhill connected."
- Without that link, water takes the phosphoryl group and the free energy leaves as **heat**.
- ΔG tells you whether coupling is possible. The enzyme and the intermediate tell you how it happens.
- n ATP can drive a reaction only up to about **n × |ΔG of ATP|**. Use the cell's actual ΔG (about −50 to −60 kJ/mol) for real decisions and ΔG°' (about −30) for quick standard-state checks.

**Boundary conditions**

- A negative sum does not prove an enzyme exists to do the coupling.
- ΔG sets direction, never speed.
- "Energy packet" and "high-energy bond" language misleads, because the whole-process ΔG is what counts.
- ΔG°' values are standard-state numbers (1 M, pH 7), not the cell.

**Next unit (ch05.it03).** You have now used ATP's free energy to drive a chemical reaction. The next unit asks what happens when the uphill step is *moving a charged particle across a membrane*, where both concentration and voltage contribute to the ΔG ledger.
