## Bhopal: The Night the Safeguards Were Down

### Advance Organizer

So far you have studied how things break: overload, cracks, fatigue and corrosion. This chapter asks a wider question. **When something dangerous is held in a tank or pipe, what has to go wrong before people get hurt?**

*From What Is Stored and What Lets It Out:* a failure is stored energy or a harmful substance getting out because something lets it out.

This unit adds three ideas:

| New term | Plain meaning |
| --- | --- |
| **Hazard** | Something that can cause harm if it gets loose, such as stored energy or a toxic substance |
| **Barrier** (safeguard) | Something that, when it works, stops a release from starting, holds or destroys what escapes, or reduces the harm |
| **Several barriers failing together** | Harm gets through because every safeguard in its path was missing, switched off or too weak |

> [!question] Entry Prediction  
> A plant stores a toxic liquid. It has four pieces of safety equipment around the tank. One night, a cloud of the substance reaches the neighbouring homes.
>
> Which do you expect: (a) one piece of equipment failed, (b) one worker made a mistake, or (c) several things were already not working? Commit to one and say why.

> [!check]- Answer & Why  
> At Bhopal the answer was (c). If even one capable safeguard is enough to stop a release, then a release that reaches people means none of them did its job. A worker's mistake can *start* trouble, but it does not explain why nothing stopped it afterwards.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

Shortly after midnight on 3 December 1984, at a Union Carbide India pesticide plant in Bhopal, a storage tank (Tank 610) held roughly 40 tonnes of **methyl isocyanate (MIC)**. MIC is a highly toxic liquid used to make pesticide. It boils at about 39 °C, and it reacts with water, giving off heat.

Water got into the tank. How it got in is still disputed: investigators in India pointed to water used in pipe cleaning, while Union Carbide argued it was deliberate sabotage.

What followed was a runaway reaction. Heat sped up the reaction, which released more heat. The liquid boiled and pressure climbed. A **relief valve** (a valve that opens at high pressure so the tank does not burst) opened and sent gas into a vent pipe. Tens of tonnes escaped.

The plant had equipment meant for trouble like this:

- **Refrigeration**, to keep the MIC cold. It had been shut off months earlier.
- A **scrubber**, a tower that washes gas with caustic soda solution to destroy it. It was on standby, not running as needed.
- A **flare**, a tall pipe with a flame to burn off gas. It was disconnected, because a corroded length of pipe had been removed and not replaced.
- A **water spray**, to knock gas out of the air. It was used, but it reached only about 15 m, while the gas left at about 33 m.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Schematic of a toxic storage tank with refrigeration off, scrubber idle, flare pipe missing a section, and water spray falling well short of the gas leaving a tall stack and drifting toward homes.](Attachments/ch07_it01_v1.jpg)
*One hazard, four safeguards, none able to stop the release. Simplified schematic, not a survey drawing.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

In the picture, start at the **tank holding MIC** and trace outward. At each labelled safeguard, ask: *what should have happened here?*

The spray shows the problem in numbers:

$$
\text{shortfall} = 33\text{ m} - 15\text{ m} = 18\text{ m}
$$

The water reached less than half ($15/33 \approx 45\%$) of the release height. It was switched on and still could not touch the gas where it came out.

#### The same scene as a path

```mermaid
flowchart TD
    W["Water gets in<br/>(route disputed)"] --> T["Tank 610<br/>MIC heats and boils"]
    R["Refrigeration<br/>SHUT OFF"] -. "should slow the heating" .-> T
    T --> V["Relief valve opens<br/>gas enters vent pipe"]
    V --> O["Gas escapes<br/>about 33 m up"]
    S["Scrubber<br/>ON STANDBY"] -. "should destroy gas" .-> V
    F["Flare<br/>DISCONNECTED"] -. "should burn gas" .-> V
    D["Water spray<br/>TOO LOW"] -. "should knock gas down" .-> O
    O --> N["Neighbours breathe it"]
    A["Public warning<br/>BRIEF AND UNCLEAR"] -. "should cut exposure time" .-> N
```

The last box adds a safeguard that is easy to overlook. Warning the neighbours cannot stop any gas, but it can shorten how long people breathe it. Accounts report that the public siren sounded only briefly and that residents had little idea what to do.

MIC vapour is heavier than air, so on that cold night it settled into the streets. Authorities in Madhya Pradesh have confirmed 3,787 deaths linked to the release. Other estimates, counting later deaths, are 15,000 or more, and hundreds of thousands of people were exposed.

#### The abstract rule

> **Trace from the hazard outward. Harm reaches people when every barrier on the path fails to stop it or to limit it enough.**

A barrier counts only if the answer to all three questions is yes:

1. **Is it in service?** Switched on, connected and not broken.
2. **Is it able?** Big enough, strong enough, reaching far enough.
3. **Is it in time?** It acts before the harm is done.

### First-Principles Mechanism & Misconceptions

#### Why equipment has different jobs

| Safeguard | Job | State that night | What a working one could offer |
| --- | --- | --- | --- |
| Keeping water out | **Prevent** | Failed (how is disputed) | No water, no runaway from this cause |
| Refrigeration | **Prevent** or slow | Shut off | A slower reaction and more time to respond `[Inference: how much is debated]` |
| Scrubber | **Contain** (destroy before escape) | On standby, and sized for much smaller flows | Less gas released |
| Flare | **Contain** (burn before escape) | Disconnected | Less gas released |
| Water spray | **Reduce** | Too low | Some gas knocked down, *if it could reach* |
| Public warning | **Reduce** | Brief and unclear | Less time breathing the gas |

The logic is about position. Barriers nearer the start act on a small problem. Once the reaction has run away, later barriers face tonnes of fast-moving gas.

**Boundary condition:** "switched on" is not the same as "enough". The scrubber and flare were not designed for a release this large. Repairing them might have made the disaster smaller without stopping it. Say "prevented" only when the barrier could have handled the whole demand.

The relief valve is a useful puzzle. It **worked**: it protected the tank from bursting. But it did so by sending gas down the vent pipe, where the next safeguards were supposed to deal with it. A device can be a barrier against one kind of release and the route for another.

#### Misconception: "A disaster has one cause, usually the last person who touched something"

> [!question] Predict  
> Suppose the worker blamed for letting water in had stayed home that night, but every piece of equipment stayed as it was. Is the plant now safe?

> [!check]- Answer & Why  
> No. It might have avoided *that* night's starting event. The tank would still hold a large amount of MIC with refrigeration off, the flare disconnected, the scrubber on standby and a spray that cannot reach. Any other way of starting a runaway would meet the same open path.

**Refute:** Run the same test in reverse. Keep the water, but restore capable safeguards. The outcome changes: the release is stopped or made smaller. So the starting event cannot be the whole cause.

**Repair:** Ask two separate questions. *What started it?* and *why did nothing stop it?* The second usually leads to decisions about maintenance, cost, design and staffing that were made long before that night.

#### Misconception: "A completed safety checklist prevents catastrophe"

At Bhopal, the refrigeration unit, scrubber, flare and spray all physically existed. A checklist asking "is it installed?" could tick every one.

A tick does not cool a tank or burn gas. A checklist can help people find a dead safeguard, but only if it asks the three questions (in service, able, in time) **and** someone then fixes what it finds.

### Contrasting Cases

#### Worked example: an ammonia cold store (invented)

A pipe joint leaks ammonia, a toxic gas, at **10 kg per minute**. The design has:

- a gas detector that shuts a supply valve, but the detector has been removed for replacement;
- a fan that draws gas through a water scrubber rated for **2 kg per minute**, running;
- a site alarm and evacuation, working.

**Step 1: name the hazard.** Toxic ammonia under pressure. *Why first:* without knowing what can get loose, you cannot say what a safeguard is for.

**Step 2: walk outward and give each barrier a job.** The detector and valve limit how much leaks. The scrubber contains. The alarm reduces exposure. *Why:* the job tells you what "working" must mean.

**Step 3: apply the three questions.** The detector is not in service. The scrubber is in service but not able: it handles at most $2/10 = 20\%$, so about $10 - 2 = 8$ kg per minute gets past. The alarm works. *Why:* "running" alone would have hidden the 80% shortfall.

**Step 4: judge.** People on site may escape thanks to the alarm, but the release is largely unchecked. Restoring the detector and valve matters most, because it cuts the leak at its source.

#### Faded example: your turn

> [!question] Same ammonia plant, new night  
> The detector and valve now work and stop the leak after 3 minutes, at 10 kg per minute. The scrubber still takes up to 2 kg per minute. Assume it treats that much for all 3 minutes. How much ammonia gets past it, and which barrier made the biggest difference compared with a 30-minute leak?

> [!check]- Answer & Why  
> Leaked: $10 \times 3 = 30$ kg. Treated: $2 \times 3 = 6$ kg. Past the scrubber: **24 kg**.
>
> Over 30 minutes, $(10 - 2) \times 30 = 240$ kg would get past. The detector and valve cut this to a tenth, because they limit how long the source feeds the release. The scrubber still cannot keep up, so the alarm is still needed.

#### Side by side

|  | **Case A: Bhopal** | **Case B: one barrier holds** (invented) | **Non-example: paper only** |
| --- | --- | --- | --- |
| Situation | Runaway in a toxic tank | Same kind of runaway; refrigeration off | A signed sheet reads "scrubber: present" |
| Safeguards | None stops the release | A running, large enough scrubber destroys the gas | The sheet touches no gas |
| Result | Public catastrophe | No public harm, but a serious warning | No protection shown |
| Lesson | Several barriers failed together | One failed barrier need not mean disaster | A record *about* a barrier is not the barrier |

Case B should not be filed as "nothing happened". One safeguard was already gone, and only the next one stood between the reaction and the neighbours.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, define *hazard* and *barrier*. Then trace Bhopal from the tank outward, naming at least four safeguards and what was wrong with each.

> [!check]- Answer & Why  
> A hazard can cause harm if it gets loose. A barrier, when working, prevents the release, contains it or reduces the harm.
>
> Refrigeration was shut off; the scrubber was on standby and undersized for the flow; the flare was disconnected; the water spray could not reach the release height; the public warning was brief and unclear. The order matters because each one is a further chance to stop or shrink what the earlier ones let through.

> [!question] 2. Discrimination  
> A tank holds a flammable solvent. Which of these are barriers against a spill spreading and catching fire?  
> (a) a low wall around the tank that can hold its whole contents  
> (b) a framed safety policy in the office  
> (c) the same kind of wall, with its drain valve left open  
> (d) a rule that bans flames and sparks near the tank, followed and checked on site

> [!check]- Answer & Why  
> **(a)** is a barrier: it physically contains the liquid. **(d)** is one too: it works through people's actions, and it removes the ignition part of the fire triangle. **(b)** acts on nothing at the hazard. **(c)** looks like a barrier but fails "in service", since liquid runs out through the drain.

> [!question] 3. Novel transfer (invented accident report)  
> "A solvent tank overfilled. The high-level alarm had been silenced for weeks. The drain valve in the surrounding wall was open. The foam system for smothering fires had its pump away for repair. A spark from a nearby vehicle lit the vapour. **Cause: the operator failed to watch the level.**"
>
> Judge the stated cause. Identify the hazard, the failed barriers and their jobs. A manager proposes building the tank from a stronger steel. Would that help?

> [!check]- Answer & Why  
> **Hazard:** a large quantity of flammable liquid and its vapour.
>
> **Barriers:** level alarm (prevent overfill), surrounding wall (contain the spill), control of vehicles and other ignition sources (prevent fire), foam (reduce the fire). Each was silenced, open, absent or ineffective.
>
> **Stated cause:** the operator may have missed the level, but that explains only the start. It does not explain the open drain, the missing pump or the spark near vapour. Blaming the operator alone leaves those gaps for the next shift.
>
> **Stronger steel:** no. The tank did not break; it overflowed. Also, stronger is not automatically tougher, and higher strength can raise susceptibility to some cracking, such as hydrogen embrittlement. Match the fix to the gap.

> [!question] 4. Spiral link  
> At Bhopal, what was stored, and what let it out? Where does corrosion, from earlier in the course, appear in the story?

> [!check]- Answer & Why  
> **Stored:** a large amount of toxic liquid that could also release heat by reacting. **Let out by:** water starting a runaway reaction, which boiled the liquid, raised the pressure and opened the relief valve onto a path with no capable safeguard.
>
> **Corrosion** removed a barrier: the damaged flare pipe was taken out and not replaced. So a material failure need not release anything itself to matter. It can disable the thing that should have caught a release.

### Retention Anchors

**Primitives**

- **Hazard:** what can cause harm if it gets loose.
- **Barrier:** what can prevent, contain or reduce, when it works.
- **Barrier test:** in service? able? in time?

**Causal edges**

- Starting event + hazard → release begins.
- Each barrier that fails → the release travels further or stays larger.
- Every barrier on the path fails to stop or limit it → harm reaches people.

**Refuted**

- "One cause, the last person who touched it." → Ask what started it *and* why nothing stopped it.
- "It was on the checklist, so we were protected." → Present is not the same as working.
- "The equipment was on, so it was enough." → A 15 m spray cannot reach gas at 33 m.

**Next:** you will turn this walk outward into a single picture, and sort safeguard failures by when and how they arose.
