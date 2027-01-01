## Which Safeguard Is Stronger?

### Advance Organizer

You already know how to find **why** something failed. Parts crack by fatigue or snap in a brittle way, metals corrode, and plant accidents happen when holes in several barriers line up (the Swiss cheese model). This unit asks the next question: **of all the fixes people propose, which would you trust most?**

Two refreshers:

- **Flixborough (1974):** a temporary bypass pipe, installed without proper engineering review, failed and released a very large amount of hot flammable liquid.
- **Texas City (2005):** a refinery with improving personal-injury numbers still had serious weaknesses in how it controlled its process, and an explosion killed 15 people.

A list of fixes after accidents like these can be long. A long list is not necessarily a strong one.

### Entry Prediction

*This scenario is invented for teaching.* A pump moves flammable liquid. A small side pipe, welded to the main line, once fed a sampling tap that nobody has used for years. The pump vibrates, a fatigue crack grew from the edge of the weld (the weld toe), and liquid sprayed out. It did not catch fire this time.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![A pump with a cracked unused side pipe, surrounded by a low wall, a gas detector linked to an automatic valve, and an operator beside a hand valve.](Attachments/ch08_it01_v1.jpg)
*Each fix acts at a different place and needs different things to go right.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

> [!question] Commit before reading on  
> Rank these five fixes from strongest to weakest, and write one reason for your top and bottom choices.
>
> - **A.** Retrain operators to spot leaks and close the hand valve.
> - **B.** Issue flame-resistant clothing.
> - **C.** Fit a gas detector that automatically closes a valve.
> - **D.** Build a low wall around the pump to hold spilled liquid.
> - **E.** Remove the unused side pipe and seal the main line properly.

> [!check]- Answer & Why  
> A sound default ranking is **E, D, C, A, B**.
>
> E deletes the thing that cracked, so nothing has to happen on the day for it to work. B does nothing until there is already a fire, and then only helps a person who is wearing the clothing. The middle three differ in **how many things must go right at the moment of need**. The rest of the unit builds that test.

### Intuition to Formalism

#### Concrete: follow each fix through the bad moment

Picture the instant the liquid starts spraying, and ask what each fix needs.

| Fix | What must go right at that moment? |
| --- | --- |
| E. Remove side pipe | Nothing. That leak cannot start. |
| D. Low wall | The wall is intact and any drain through it is closed. |
| C. Detector and valve | The detector senses the leak, the signal arrives, power is available, and the valve moves. |
| A. Retraining | A person is nearby, notices, understands, decides correctly, reaches the valve, and closes it in time. |
| B. Clothing | The person wore it. It protects that person only, and the leak and fire carry on. |

The lists get longer and more dependent on people as you move down.

#### Representational: the ladder

The **hierarchy of controls** is a standard ranking of fixes, from most to least dependable. "Control" here means anything that keeps a hazard from hurting people.

| Rung (strongest first) | Plain meaning | Pump example |
| --- | --- | --- |
| 1. **Elimination** | Remove the danger or the source of the problem | Remove the unused side pipe |
| 2. **Substitution** | Swap in something less dangerous | Use a liquid that does not burn easily, if the process allows |
| 3. **Engineering controls** | Physical equipment that contains, separates or stops | Low wall; detector and valve |
| 4. **Administrative controls** | Rules, training, permits, checklists, signs | Retraining |
| 5. **Personal protective equipment (PPE)** | Items a person wears | Flame-resistant clothing |

#### Representational: designing the danger out

**Inherently safer design** means changing the process or product so there is less danger to control in the first place. It has four common moves.

| Move | Meaning | Example |
| --- | --- | --- |
| **Minimize** | Keep less of the dangerous thing | Store one day's supply, not one month's |
| **Substitute** | Use something less dangerous | Water-based cleaner instead of flammable solvent |
| **Moderate** | Handle it under milder conditions | Ship it diluted, or run at lower pressure |
| **Simplify** | Remove things that can fail or be done wrong | Delete an unused pipe connection |

Flixborough shows why *minimize* matters. Only a small fraction of the liquid reacted on each pass through the reactors, so a great deal had to keep circulating. The broken pipe had a huge supply behind it.

#### Representational: three kinds of barrier

When a danger remains, barriers are sorted by **how they work**:

- A **passive barrier** works just by being there. Nothing senses, switches or moves. Examples: a spill wall, fire-resistant coating, a thicker pipe.
- An **active barrier** must detect a condition and then do something. Examples: sprinklers, an automatic shut-off, a relief valve (a valve that pops open by itself when pressure gets too high).
- A **procedural barrier** needs a person to do the right thing. Examples: following a checklist, answering an alarm, isolating energy before maintenance.

PPE sits with the procedural group for this test: the clothing needs no moving parts, but it works only if someone chose it correctly and put it on.

#### Abstract: the invariant rule

```mermaid
flowchart TD
    A["Proposed fix"] --> B{"Does it remove or shrink the danger,<br/>or delete the way it gets out?"}
    B -- Yes --> C["1st choice:<br/>Inherently safer design"]
    B -- No --> D{"Must a person do something<br/>right for it to work?"}
    D -- Yes --> E["4th choice:<br/>Procedural or PPE"]
    D -- No --> F{"Must something sense,<br/>switch or move?"}
    F -- Yes --> G["3rd choice:<br/>Active"]
    F -- No --> H["2nd choice:<br/>Passive"]
```

> **Rule:** Prefer fixes that remove the hazard. Failing that, prefer fixes that need the fewest things, especially the fewest human actions, to go right at the moment of need.

### First-Principles Mechanism & Misconceptions

#### Why the ranking works

Every requirement is a **possible hole in the cheese slice**. A detector can be disconnected. A valve can stick. A person can be elsewhere, tired, rushed or given a misleading reading. A removed pipe has none of these ways to fail, because there is no pipe.

People are not careless by nature. A procedure asks them to be right **every time**, including at 3 a.m., during a shift handover, or in the confusion of a startup.

#### Misconception 1: "Training and PPE are as good as removing the hazard"

> [!question] Predict  
> A manager says: "Every operator is now trained and wears flame-resistant clothing. The side pipe can stay." What is still true about the pipe?

> [!check]- Answer & Why  
> **Everything that made it crack is still true.** The pump still vibrates, the weld toe still concentrates stress, and a new crack can still start and grow.
>
> **Refute:** training changes what a person knows, and clothing changes what reaches their skin. Neither changes the load cycles on the weld or the amount of liquid that can escape.
>
> **Repair:** remove the pipe. Keep training and clothing as backup for the dangers that remain, since the main line still carries flammable liquid.

#### Misconception 2: "The checklist is complete, so the plant is protected"

A line reading "side pipe inspected" is a procedural barrier. The tick records that someone reports having looked. It does not hold the liquid in. An inspection helps only if the method can detect the crack while it is still smaller than the critical size, the checks come often enough to catch it in that window, and someone acts on what they find.

#### Boundary conditions: where the ladder can mislead you

- **The fix must match the failure.** "Make the side pipe from stronger steel" sounds like a solid physical fix. But the fatigue life of an as-welded joint depends very little on the strength of the steel, and stronger steel is often *less* tough. Stronger does not mean tougher or longer-lasting here.
- **A high rung can be badly built.** A wall that is too low, cracked or left with an open drain is weak, even though it is passive.
- **A substitute can move the danger.** At Bhopal the leaked chemical was methyl isocyanate (MIC). Another route to the same pesticide avoids making MIC, but it still uses phosgene, which is also highly toxic.
- **A ranking is not a full plan.** The wall ranks above the automatic valve for dependability, yet only the valve stops the flow. Real designs often need both.
- **Timing changes cost.** Designing a danger out is usually easiest before anything is built. Changing a running plant may take new parts, long lead times and its own safety review (management of change).

### Contrasting Cases

The first hazard is a new pressure vessel that must be tested for leaks and strength. The second is a steel lifting bracket used outdoors in cold weather, where the steel may pass below its ductile-to-brittle transition temperature.

| Proposed fix | Type | Why |
| --- | --- | --- |
| Test the vessel with water instead of compressed air | **Inherently safer** (substitute) | Water barely compresses, so far less energy is stored if the vessel bursts. |
| Keep the air test and add a blast wall | **Passive**, and a **non-example** of inherently safer design | The wall may protect people well, but the stored energy is unchanged. |
| Make the bracket from a steel that stays tough below the coldest expected day | **Passive** (built into the part) | The protection is present on every lift, with no decision needed. The load is still there. |
| Rule: "Do not lift when it is colder than −10 °C" | **Procedural** | Someone must check the temperature, remember the rule and be willing to stop. |

The non-example matters: **adding safety equipment is not the same as reducing the danger.**

### Faded Example

A steel bolt holds a copper bracket in salty spray. The steel is the anode in a galvanic couple, so it corrodes. Its cross-section shrinks, and the stress on what remains rises.

Proposed fixes:

- **P.** Inspect every three months and replace thinned bolts.
- **Q.** Fit an insulating sleeve and washer between the bolt and bracket.
- **R.** Redesign with a suitably strong fastener whose metal closely matches the bracket.
- **S.** Install a timed pump that rinses the joint with fresh water.

**First step, worked for you:** R removes the strong mismatch between the two metals, which is what drives the fast attack. It changes the design so there is much less danger to control. R is the **inherently safer** choice.

> [!question] Finish the job  
> Classify Q, S and P as passive, active or procedural. Then rank all four fixes and name one thing you would still check about R.

> [!check]- Answer & Why
>
> - **Q is passive.** The sleeve breaks the metal-to-metal path just by being there. It can still be damaged or left out during reassembly.
> - **S is active.** A timer must switch on, the pump must run and water must be available. It also wets the joint, so salt-free water and good drainage matter.
> - **P is procedural.** A person must come on time, find the thinning and act.
>
> **Ranking: R, Q, S, P.** For R, check that the new fastener carries the design load and resists cracking in salty conditions. Removing one failure route must not introduce another.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why does a passive barrier usually rank above a procedural one? Explain without using the words "better" or "reliable."

> [!check]- Answer & Why  
> A passive barrier works by its presence, so few things have to happen at the moment of need. A procedural barrier needs a person to notice, decide and act correctly, and each of those steps can fail. Passive barriers can still fail through damage or poor design.

> [!question] 2. Discrimination  
> Sort each one: inherently safer, passive, active or procedural.
>
> - (i) A relief valve.
> - (ii) An electronic alarm that tells an operator to close a valve.
> - (iii) Fire-resistant coating on a steel column.
> - (iv) Cutting stored solvent from a month's supply to a day's.

> [!check]- Answer & Why
>
> - (i) **Active:** a part must move when pressure rises.
> - (ii) **Procedural:** the alarm is electronic, but protection happens only if a person acts.
> - (iii) **Passive:** it slows heating of the steel just by being there.
> - (iv) **Inherently safer** (minimize): there is less fuel to burn. Check that more frequent deliveries do not add a serious new hazard.

> [!question] 3. Spiral link: Bhopal  
> On the night of the release, refrigeration was off, the gas scrubber (a unit that washes toxic gas out with chemicals) was not working effectively, and the flare (a burner for released gas) was disconnected. Which kind of change would have limited the harm even with all three out of service? Why?

> [!check]- Answer & Why  
> **Minimizing the stored MIC**, ideally by making it only as it is used. Gas that is not there cannot be released, whatever state the equipment is in.
>
> The three safeguards needed to be connected, running and adequate for the size of the release. Restoring them matters, but it leaves the large stored quantity in place.

> [!question] 4. Novel transfer: design, process and safety  
> A bracket welded from three pieces keeps cracking by fatigue at the welds. An engineer proposes making it as **one piece**. You need 40,000.
>
| Process | Fixed cost | Cost per part |
| --- | --- | --- |
| Additive (3D printing) | $200 | $60 |
| Casting | $12,000 | $8 |
>
> A colleague says, "Print them all. At 40,000, the cost per printed part will collapse, as it does with molding."
>
> (a) What kind of safety improvement is the one-piece design? (b) Which process is cheaper? (c) What must still be checked?

> [!check]- Answer & Why  
> **(a)** It is **simplification**: the welds, with their toe flaws and locked-in stress, are gone. The load and vibration remain, so it does not eliminate every route to fatigue.
>
> **(b)** The crossover quantity is
>
> $$
> Q = \frac{12{,}000 - 200}{60 - 8} \approx 227
> $$
>
> At 40,000 parts, printing costs about $60.01 each and casting $8.30 each. The totals are about $2,400,200 and $332,000. The colleague is wrong because spreading the fixed cost cannot push unit cost below the $60 variable cost. More printers add capacity, not savings.
>
> **(c)** Casting can leave porosity, especially at thick hot spots. Check section thickness and feeding by risers, inspect with a non-destructive method that can find flaws smaller than the critical size, and test the new shape under cyclic loading.

> [!question] 5. Judge the report  
> An accident report recommends: "Remind staff to be careful, add a line to the daily checklist, and issue thicker gloves." The injury was a hand crushed while clearing a jam in a powered press. What is the gap, and what two stronger fixes would you propose?

> [!check]- Answer & Why  
> **The gap:** all three depend on a person, and none stops the press from moving while a hand is inside.
>
> **Stronger options:** redesign the feed so parts do not jam, or so clearing never requires reaching in (elimination). Add a fixed guard that blocks access (passive), or a guard door that cuts power and stops the motion before anyone can reach it (active). For jam clearing, also require energy isolation and lockout (procedural), as backup to the physical changes.

### Retention Anchors

**Primitives**

- **Hierarchy of controls:** elimination, substitution, engineering, administrative, PPE.
- **Inherently safer design:** minimize, substitute, moderate, simplify.
- **Passive** works by being there, **active** must sense and move, **procedural** needs a person.

**Causal edges**

- Less dangerous material present → less that can be released.
- More requirements at the moment of need → more ways for a fix to fail.
- Fix that does not address the failure mechanism → the failure can recur, whatever its rung.

**Refuted**

- "Training and PPE equal removing the hazard." They leave the hazard in place.
- "A completed checklist means protection." A tick contains nothing.
- "Stronger steel is a safer fix." Strength is not toughness or weld fatigue life.
- "Printing gets cheap at volume like molding." Its variable cost sets a floor.

**One question to carry forward:** *What has to go right, and who has to do it, for this fix to work?*
