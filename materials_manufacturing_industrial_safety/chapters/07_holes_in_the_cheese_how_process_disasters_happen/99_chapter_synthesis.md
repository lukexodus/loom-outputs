## Chapter 7 Synthesis: Holes in the Cheese: How Process Disasters Happen

**[Unverified] This label covers the whole sheet.** It is built from your unit anchors, and I have not rechecked the incident details against sources, so I cannot verify them here. The cross-unit links are my inferences, and all practice scenarios are invented.

### Cross-Unit Mental Model Map

**Your learning arc:** you needed *hazard* and *barrier* first, because the "holes" in Swiss cheese are weaknesses in barriers. Work status, design changes and injury counts then show different ways holes appear or stay hidden.

**Start with a concrete case.** A pipe joint is loosened for repair. The next shift is not told (a hole). Nothing physically stops a restart (another hole). Someone starts the pump (the starting event), and liquid escapes. If people are standing nearby, they can be hurt.

**Words to hold on to:**

- A **latent condition** is a weakness created earlier that waits to be exposed.
- An **active failure** is a front-line unsafe act whose effect is felt almost at once.

**[Inference] The general pattern:**

```mermaid
flowchart TD
    D["Earlier decisions: design, upkeep, staffing, siting"] --> L["Latent conditions: holes waiting"]
    C["Change without proper review (Flixborough)"] --> L
    W["Job status not passed on (Piper Alpha)"] --> L
    Q["Low injury count read as 'safe' (Texas City)"] --> F["False confidence: barriers go unchecked"]
    F --> L
    L -->|"can push a person toward"| A["Active failure (not always present)"]
    A --> S["Starting event"]
    L --> S
    H["Hazard: what can cause harm"] --> R["Release begins"]
    S --> R
    R --> B{"Does a barrier stop it? In service, able, in time?"}
    L -.->|"weakens"| B
    B -->|"Yes"| OK["Stopped or limited"]
    B -->|"No"| P{"People within reach or poorly sheltered?"}
    D -->|"siting sets"| P
    P -->|"Yes"| X["Harm to people"]
    P -->|"No"| Y["Damage, with less harm to people"]
```

### Side-by-Side Discrimination Table

**[Inference]**

| Confusable pair | Use A when you ask... | Use B when you ask... | How it goes wrong |
| --- | --- | --- | --- |
| **A:** Hazard **B:** Barrier | What could cause harm? | What prevents, contains or reduces it? | You list equipment but never name what could get out |
| **A:** Active failure **B:** Latent condition | What front-line act had an immediate effect? | What weakness was already there? | Blame stops at the last person |
| **A:** Barrier present **B:** Barrier working | Does it exist? | Is it in service, able and in time? | A tick on a list is taken as protection |
| **A:** Permit to work **B:** Isolation and lockout | What job is this, with what precautions and status? | Is the energy physically cut off, released, locked, tagged and proven? | Paper is treated as a physical stop, or one lock as covering every energy source |
| **A:** Like-for-like replacement **B:** Change needing review | Is it the same in every way that matters? | Does anything that matters differ? | "Same shape" or "stronger" is taken as "same" |
| **A:** Personal safety **B:** Process safety | Are people protected from the hazards of their tasks? | Are hazardous material and energy staying contained? | Few recorded injuries are read as proof of containment |
| **A:** How it started **B:** Why it got so big | What began the release? | Which later barriers failed, and who was in the way? | Fixing the trigger leaves the escalation path open |

### Interleaved Practice Set

Try each answer aloud before opening it.

> [!question] 1. The night restart  
> Pump B had two jobs: a motor repair and removal of a small drain valve. The motor permit is closed. The valve permit is suspended and filed elsewhere, and handover does not mention it. At night, pump A fails. The operator sees the closed motor permit, starts pump B, and solvent sprays out.
>
> Name the active failure and two latent conditions. What was needed before the start?

> [!check]- Answer & Why  
> **[Inference]**
>
> - **Active failure:** starting pump B. It had an immediate effect, although it may have looked reasonable from what the operator knew.
> - **Latent conditions:** permits for the same pump kept apart, and a handover that left out unfinished work. The lack of a physical lock preventing restart is a third.
> - **Before starting:** account for every job on the pump, confirm the drain valve is back and the joint is tight, and only then remove isolations through the site's procedure.
>
> A closed motor permit says nothing about the valve job.

> [!question] 2. "It's only for a week"  
> A rigid pipe on a hot, pressurised line is swapped for a flexible hose. The hose label shows a high enough pressure limit, and the shift lead signs. A water spray meant to absorb leaking vapour reaches 10 m high. The hose connection is 18 m up.
>
> Is the change acceptable? Does the spray count as protection here?

> [!check]- Answer & Why  
> **[Inference]**
>
> - **Do not start on this evidence.** A hose differs from a rigid pipe in ways that may matter: movement, support, heat resistance and chemical compatibility. A pressure limit answers only one question.
> - It needs review by someone with the right knowledge who is not pushing the change, plus an owner and an end date.
> - **The spray fails the "able?" test** for this leak point, because 10 m does not reach 18 m.

> [!question] 3. The proud poster  
> A site has gone 900 days without an injury serious enough to keep someone off work. Its checklist says "gas detection: installed." Four of its 12 detectors are switched off because of false alarms. A contractor office sits beside a tank of flammable liquid.
>
> What does the 900-day figure show? Identify one hole and one siting concern.

> [!check]- Answer & Why  
> **[Inference]**
>
> - The figure is a **lagging injury metric**: it counts harm that has already happened. It does not show that the tank's contents will stay contained.
> - **Hole:** the switched-off detectors fail "in service?". This is a latent condition. The other eight still need their coverage and function checked.
> - **Siting concern:** people in the office may be within reach of a fire or explosion. Check whether the office needs to be there and what protection it gives.

> [!question] 4. Which idea do you reach for?
>
> - **a.** A new seal has the same shape but is made of a different material.
> - **b.** A worker will reach into a mixer. Power is off, but a heavy blade is still raised.
> - **c.** A repair is half finished when the shift ends.
> - **d.** A small leak became a disaster, and someone says, "We found the loose bolt, so we're done."

> [!check]- Answer & Why  
> **[Inference]**
>
> - **a. Management of change** (catch, review, approve, then start). Matching shape does not establish like-for-like.
> - **b. Isolation and lockout.** Make the raised blade safe by lowering or blocking it, then lock, tag and prove. Switching off power does not remove gravity.
> - **c. Permit status and shift handover.** Record the unfinished state and explain it face to face.
> - **d. Later barriers.** The bolt may explain the start. Ask why the release was not stopped or limited, and why people were in its path.

### Novel Transfer Challenge

This setting is new. **Ammonia** is a toxic gas that some plants use for refrigeration.

> [!question] The frozen-food plant
>
> - The plant praises three years without a serious worker injury.
> - A section of ammonia pipe was recently replaced with the same size in a different metal. Purchasing approved it.
> - The leak siren was silenced after repeated false alarms.
> - A valve repair was suspended. The handover note says only "compressor work done," referring to a separate electrical job.
> - The night break room shares a wall with the compressor room.
> - At 2 a.m. an operator restarts the system. Ammonia leaks and reaches the break room.
>
> 1. What could get out, what should stop it, and who is in its way?
> 2. Which facts are possible holes? Where is the active failure?
> 3. A manager says the new pipe caused the leak. Do you agree?
> 4. What must happen before another restart?

> [!check]- Answer & Why  
> **[Inference]**
>
> 1. **Hazard:** ammonia. **Barriers:** sound pipe and valves, work controls that prevent an early restart, leak detection and warning, and separation or shelter. **In the way:** people in the break room, and anyone else the gas can reach.
> 2. **Possible holes:** an unreviewed material change, a silenced siren, incomplete handover and a break room close to the hazard. The injury record may encourage false confidence, but the facts do not show that it did. The **restart** is the front-line action with an immediate effect. That alone does not make the operator the whole cause.
> 3. **Not yet.** Purchasing approval does not show that a competent person reviewed the metal, so the change is a concern. The unfinished valve is another possible leak path. Inspection has to establish where the gas escaped.
> 4. Keep the system stopped and made safe by qualified people. Find the leak point. Account for every job, review the pipe change, restore a working alarm and deal with the cause of the false alarms. Reassess who needs to be next to the compressor room. Then show evidence that each fix works.

**Final checkpoint:** without looking, explain to someone why "the operator restarted it" and "nothing was in place to stop the restart" are different findings. Then apply that difference to an example of your own. If that is hard, go back to the Swiss cheese unit's active and latent distinction first.
