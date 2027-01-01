## Piper Alpha: The Valve No One on Shift Knew Was Gone

### Advance Organizer

**Where you are.** Chapter 7 asks how process disasters happen. This unit takes one disaster and traces a single piece of information: *what state was this equipment in?*

**What you bring.**

- A hazard is something stored (pressure, fuel, heat) plus something that lets it out.
- In the Swiss cheese model, each safeguard is a slice with holes, and an accident passes through when holes line up. An **active failure** is an action close to the moment of harm. A **latent condition** is a weakness already sitting in the system.

**Problem you will be able to solve.** Given a restart that went wrong, find where the equipment's status was lost between the maintenance workers and the operators, and name the steps that would have blocked the restart.

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Platform | A steel structure at sea that produces oil and gas, where crews also live |
| Condensate | A very light liquid fuel separated from gas; it readily forms flammable vapor if it escapes |
| Pumps A and B | Two pumps doing the same job: pushing condensate onward at high pressure |
| Relief valve | A valve that opens by itself to let pressure out before something bursts |
| Blank (blind flange) | A solid steel disc bolted over an open pipe end |
| Trip | A machine shutting itself down |

> [!question] Entry Prediction  
> A day crew removes the relief valve from pump A and bolts a blank over the opening. The job is not finished. That night pump B trips, and operators check the paperwork before starting pump A. What is the most likely way they miss the missing valve?
>
> A. Nobody wrote anything down about the valve.  
> B. They did not look at any paperwork.  
> C. They found a genuine document about pump A, but it described a different job.  
> D. The paperwork said the valve had been refitted.

> [!check]- Answer & Why  
> **C.** The valve work *was* written down, but separately from the planned overhaul of the same pump. The night crew found the overhaul document, which correctly said that job had not started. A true statement about one job was read as a statement about the whole pump.

### Concrete-to-Abstract Model

#### The case

Piper Alpha stood in the North Sea off Scotland. On 6 July 1988 it was destroyed by explosion and fire, and 167 people died. The public inquiry led by Lord Cullen reconstructed the start of the disaster. Much physical evidence was lost, so this is the **most probable** explanation rather than a directly observed one.

1. Pump A was shut down for a planned overhaul. The overhaul had not yet started.
2. The same day, contractors removed pump A's relief valve for testing and fitted a blank.
3. Around 18:00 the valve job was unfinished. Its paperwork was marked *suspended*.
4. At shift change, the missing valve was not passed on to the night operators.
5. Around 21:45 pump B tripped and would not restart. A long stoppage threatened production and power.
6. The night crew found the overhaul paperwork, but not the valve paperwork. They restarted pump A.
7. Condensate escaped at the blank, which was not leak-tight. The gas ignited at about 22:00.

The relief valve was mounted away from the pump, so someone standing at pump A would not naturally see that it was gone.

<!-- tapestry-visual:start id=ch07.it03.v1 -->
![Two pumps on a lower level. A pipe from pump A leads up to a spot where a relief valve has been replaced by a blank, hidden from a worker beside the pump.](Attachments/ch07_it03_v1.webp)
*Schematic, not to scale: the change to pump A's pipework was away from pump A itself.*
<!-- tapestry-visual:end id=ch07.it03.v1 -->

**Why a loose blank matters.** A blank is not a dust cover. It has to hold back the full pressure. Using illustrative figures (not Piper's measured ones), take 7 N/mm² acting on a 100 mm round opening:

$$
F = \text{pressure} \times \text{area} = 7 \times \pi \times 50^2 \approx 55{,}000\ \text{N}
$$

That is roughly the weight of 5.6 tonnes pushing on one disc. If the bolts are not properly tightened, the joint can open enough to leak.

#### Three safeguards that carry equipment status

**Permit to work.** A written, signed authorization for a specific job on specific equipment. It states the hazards, the precautions and who is doing the work. It has a status:

- **Open:** work is under way.
- **Suspended:** work has paused and the equipment may still be taken apart.
- **Closed:** work has ended and the equipment has been handed back in a stated condition.

**Energy isolation and lockout.** *Isolation* means physically cutting equipment off from everything that could power or pressurize it, then releasing what is still trapped. *Lockout* means fixing each isolation point in the safe position with a padlock, whose key stays with the person doing the job, plus a tag saying why. Then you **prove** it: for example, check the pressure reads zero and confirm the machine will not start.

**Shift handover.** The deliberate transfer of the plant's current state from the outgoing team to the incoming one: a written record and a face-to-face walk through every unfinished job.

#### The structure

```mermaid
flowchart TD
    A["Pump A stopped for overhaul<br/>Permit 1: work not started"]
    B["Relief valve removed, blank fitted<br/>Permit 2"]
    C["About 18:00<br/>Permit 2 suspended"]
    D["Shift handover<br/>Missing valve not passed on"]
    E["About 21:45<br/>Pump B trips"]
    F["Night crew finds Permit 1,<br/>not Permit 2"]
    G["Pump A restarted"]
    H["Leak at blank, ignition,<br/>explosion"]
    B --> C --> D
    D -. "status lost" .-> F
    A --> F
    E --> F
    F --> G --> H
```

**The invariant (the rule that holds beyond this case):**

> Equipment is fit to restart only when **every** job on it is closed, every removed part is restored and proven, and the person pressing start can know this.

#### The slices and their holes

| Safeguard | Hole | Type |
| --- | --- | --- |
| Permit system | Two jobs on one pump were not linked or seen together | Latent condition |
| Handback of the suspended job | The unfinished state did not reach the lead operator effectively | Latent condition for the night crew |
| Shift handover | The missing valve was not mentioned | Latent condition |
| Blank | Not leak-tight | Latent condition |
| Restart decision | Pump A was started | Active failure |

"Active" describes *timing*, not blame. On the information the night crew had, restarting pump A looked reasonable.

Further holes let one explosion become the loss of the platform. The diesel fire pumps had been set to manual start, a practice used while divers were in the water, so they did not start automatically. The walls between areas were built to resist fire, not blast. Other platforms also continued for a time to send fuel toward Piper through connecting pipelines.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the status trace on Piper Alpha

| Step | Apply it | Why this step |
| --- | --- | --- |
| 1. What is stored, and what lets it out? | High-pressure condensate; a joint that is not leak-tight | Tells you what isolation must contain |
| 2. List **every** job on the equipment and its connected pipework | Overhaul; relief valve test | A status is incomplete if one job is missing |
| 3. Follow each job's status across each handoff | Overhaul status reached night shift. Valve status did not | Information is usually lost when it changes hands |
| 4. Mark the loss | Suspension of the valve permit, then shift handover | Locates the gap precisely |
| 5. Name a blocking step for each loss | See below | A finding should end in something that stops the restart |

For step 5, ask: **would this still work if the night crew knew nothing about the valve?**

| Blocking step | How it blocks the restart | Depends on someone remembering or searching? |
| --- | --- | --- |
| Lock out pump A's power and its inlet and outlet valves under the valve permit, locks staying on while suspended | The pump cannot be started or pressurized | Much less: the lock is physically in the way |
| File and display all permits by equipment | Looking up pump A shows both jobs | Yes, someone must look |
| Hand back a suspended permit face to face, stating "valve off, do not start" | The operator learns the state directly | Yes |
| Handover reviews every open and suspended permit | The night team receives the state | Yes |

[Inference] Any of these might have broken the chain. A lock is the hardest to pass by accident, but it works only if it is on the right points and nobody removes it without its owner. The paper and speech steps tell people *why* the lock is there.

#### Faded practice: your turn

An invented case. A day technician removes a pressure gauge from the outlet pipe of a refrigeration compressor, which holds ammonia, a toxic gas. She screws a cap on by hand. At 17:00 the job is unfinished, so she marks her permit suspended and leaves it in the maintenance office. An electrician's separate permit for the compressor motor is completed, closed and left in the control room. At 22:00 an operator reads the closed electrical permit and prepares to start the compressor.

Steps 1 and 2 are done: ammonia under pressure with a hand-tight cap; two jobs (gauge and motor).

> [!question] Complete steps 3 to 5  
> Where was the status lost? Name one step that physically blocks the start and one that passes on the information.

> [!check]- Answer & Why  
> **Step 3:** The motor job's status reached the operator. The gauge job's status stayed in the maintenance office.
>
> **Step 4:** It was lost when the permit was suspended without being handed to operations. A handover could not pass on what the outgoing operators may never have been told.
>
> **Step 5, physical:** Before the gauge comes off, close and lock the valves that separate that pipe from pressure, lock off the motor's power, release the trapped gas and prove zero pressure. The technician's locks stay on while the job is suspended.
>
> **Step 5, information:** Suspended permits go to the control room, are explained face to face and are listed at every handover.
>
> **Why:** "Motor job closed" is true and says nothing about the open pipe.

#### Misconception repair: "A signed permit means the equipment is safe"

A signature records that a person authorized, accepted, paused or closed a job under stated conditions. It does not tighten a bolt, hold a valve shut or observe the pipe.

At Piper Alpha, paperwork **existed**. The overhaul permit was about pump A and was accurate, yet it could not tell anyone about the valve. A suspended permit signals the opposite of "finished": the equipment may still be in a dangerous half-state.

| Instead of asking | Ask |
| --- | --- |
| Is there a signed permit? | Are there **other** permits on this equipment or its pipework? |
| Was the form completed? | What physical state is the equipment in **now**? |
| Did we follow the checklist? | What would stop a start if someone did not know? |

A completed checklist shows that boxes were ticked. Preventing the accident requires the physical state to match what people believe.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says: "Piper Alpha happened because a night operator started the wrong pump." Correct this in three or four sentences.

> [!check]- Answer & Why  
> A strong answer says: pump A was the intended pump, and starting it was the active failure. The crew did not know its relief valve had been removed, because the valve job was recorded separately, suspended and not passed on at handover. The blank in its place was not leak-tight. These latent conditions turned a reasonable-looking restart into a release of fuel.
>
> **Why it matters:** blaming only the operator leaves the same holes waiting for the next person.

> [!question] 2. Transfer to a new machine  
> A factory press has a heavy upper plate held up by pressurized oil. A day fitter disconnects the plate's holding valve for repair, leaves the plate raised and suspends his permit. An electrician's permit on the same press is closed. At shift change the outgoing supervisor says, "Electrical work is done." The night lead plans to switch on.
>
> (a) Where was status lost? (b) Is locking off the electricity enough to protect someone working on the press? (c) Name the steps that should have come before and after the handover.

> [!check]- Answer & Why  
> **(a)** At the suspended fitter's permit and at handover. "Electrical work is done" reported one job as if it described the whole press.
>
> **(b)** No. The raised plate can fall under its own weight, and oil may still be trapped under pressure. Both are stored energy that a power lock does not remove. Lower the plate or support it with a solid block that can carry it, release the oil pressure, then lock and prove.
>
> **(c)** *Before:* isolate every energy source and apply the fitter's own lock, which stays on during suspension. Hand the suspended permit to operations face to face. *At and after handover:* review all permits for the press, walk to it with the incoming lead, and do not switch on until the fitter's job is closed, parts are restored and proven, and he has removed his lock.

### Retention Anchors

**Core primitives**

- **Permit to work:** records a job, its precautions and its status.
- **Isolation and lockout:** cut off every energy source, release what is trapped, lock, tag, prove.
- **Shift handover:** transfers every unfinished state, in writing and face to face.

**Causal edges**

- Two jobs recorded apart → one can be mistaken for the whole picture.
- Suspended job not communicated → operators believe the equipment is intact.
- False belief + no physical lock → restart is possible.
- Restart + joint that is not tight → stored fuel escapes.

**Boundary conditions**

- A closed permit for one job says nothing about another.
- Locking off electricity does not remove pressure or raised weight.
- A lock helps only on the right isolation points.
- Status tracing explains how the release started. Explaining how large the disaster became requires examining the later slices too.

**One sentence to keep:** before starting anything, account for every job on it, not just the one whose paperwork you found.
