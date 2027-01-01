## The Bow-Tie: Before and After Loss of Control

### Advance Organizer

**Goal.** Given a system you have never seen, you will draw a one-page picture of how things go wrong, put each safeguard on the correct side, and spot where there is no safeguard at all.

**You need two earlier ideas.**

- **Swiss cheese (ch07.it02):** each barrier has holes, from active errors or latent conditions, and harm gets through when the holes line up.
- **Safeguard strength (ch08.it01):** removing or shrinking a hazard, or using a passive barrier, is generally more dependable than relying on someone following a procedure.

**When to use this.** Use it when a system holds something that can hurt people (pressure, toxic material, flammable material, a heavy load) and you need to ask what stands between it and them.

**Start with a concrete failure.** A depot pumps liquid propane through a steel pipe. The pump shakes the pipe thousands of times an hour. At the toe of one weld (the edge where weld metal meets the pipe), a fatigue crack starts and grows a little with each cycle. One afternoon it breaks through the wall, and propane sprays out.

That breakthrough splits time in two. Before it, the propane was contained. After it, you are dealing with propane that is loose.

> [!question] Entry Prediction  
> The depot lists five safeguards:  
> (a) a scheduled dye-penetrant test of welds (a coloured liquid seeps into surface cracks and reveals them)  
> (b) a gas detector with an alarm  
> (c) a valve that closes automatically when gas is detected  
> (d) pipe supports that damp the vibration  
> (e) a deluge (a heavy water spray) over the storage tank
>
> Which of these can stop the crack from ever becoming a leak?

> [!check]- Answer & Why  
> Only **(a)** and **(d)**. Supports reduce the cyclic load that drives the crack, and testing can find the crack so it is repaired before it breaks through.
>
> (b), (c) and (e) do their work only once propane is already out. A closing valve reduces *how much* escapes, but it does nothing to the crack. All three are valuable, but none of them prevents the leak.

---

### Conceptual Why + Worked Example

#### The top event

The **top event** is the moment you lose control of the hazard. At the depot, the hazard is pressurised propane and the top event is "propane escapes the pipework."

It is neither the cause nor the harm:

| Item | Depot example | Role |
| --- | --- | --- |
| **Threat** (something that can cause the top event) | Fatigue crack growing | Comes before |
| **Top event** | Propane escapes | Control is lost |
| **Consequence** (harm that can follow) | Fire burns workers | Comes after |

A **bow-tie diagram** puts the top event in the middle, threats fanning in from the left and consequences fanning out to the right.

- **Preventive barriers** sit on a path between a threat and the top event. They make the loss of control less likely.
- **Mitigating barriers** sit on a path between the top event and a consequence. They make the harm less likely or less severe.

Each path is its own row of Swiss cheese slices. The bow-tie shows which holes must line up, and on which side of the loss of control.

#### The procedure, and why each step is there

| Step | Do this | Why |
| --- | --- | --- |
| 1 | Name the hazard | You cannot lose control of something you have not named |
| 2 | Name the top event | It fixes the dividing line between left and right |
| 3 | List threats, one path each | Different causes need different barriers |
| 4 | List consequences, one path each | Stopping one harm may not stop another |
| 5 | Place each safeguard on a specific path | A safeguard that fits no path is not protecting this event |
| 6 | Hunt for empty, thin and shared paths | This is where the diagram pays off |

**The placement test:** *Assume the safeguard works perfectly. Is the top event stopped on that path?*

- **Yes:** it is preventive (left).
- **No, but the harm afterwards is reduced:** it is mitigating (right).
- **Neither:** it is not a barrier for this top event.

#### Worked example: the propane depot

**Steps 1 to 4.** The hazard is pressurised, flammable propane. The top event is "propane escapes the pipework."

- **Threats:** (T1) vibration fatigue at a weld; (T2) corrosion under a pipe clamp that traps water; (T3) a truck drives off with the hose still connected.
- **Consequences:** (C1) a fire burns workers; (C2) a fire heats the storage tank until it bursts; (C3) vapor drifts to houses beyond the fence.

**Step 5: place each safeguard.**

| Safeguard | Placement | Rationale |
| --- | --- | --- |
| Damped pipe supports | Preventive, T1 | Smaller stress cycles mean slower crack initiation and growth |
| Dye-penetrant weld test, with repair | Preventive, T2 excluded, **T1 only** | Finds surface cracks at the weld; it does not look under the clamp |
| Lifting clamps to check and repaint | Preventive, T2 | Catches section loss before the wall is breached |
| Gas detector **plus** automatic valve | Mitigating, C1, C2, C3 | Limits the amount released |
| Ignition control (no flames, spark-proof equipment) | Mitigating, C1, C2 | The propane is already out; this removes a side of the fire triangle |
| Flame-resistant clothing | Mitigating, C1 | Reduces burn injury if a fire occurs |
| Tank deluge | Mitigating, C2 | Keeps the tank cool while a fire burns |
| "Days without injury" board | **Not a barrier** | It records past injuries and stops nothing |

Three placements deserve a closer look.

- **Ignition control feels preventive** because it "prevents fire." But the top event here is the escape, not the fire, so it belongs on the right.
- **Detector and valve are one barrier.** Detecting, deciding and acting must all happen. A siren that nobody responds to limits nothing.
- **A test is only a barrier if it is timely.** Suppose a crack takes about 6 months to grow from detectable to through the wall. A yearly test can miss its whole life. A 3-month interval gives about two chances to catch it, if the crack is above the method's detection limit.

To see why mitigation matters, suppose the leak runs at 2 kg/s. Closing the valve in 30 s releases about $2 \times 30 = 60$ kg. Closing it by hand after 10 minutes releases about $2 \times 600 = 1200$ kg. Neither prevents the leak, but the first releases 20 times less.

#### The picture

```mermaid
flowchart LR
  T1["T1: vibration fatigue"] --> P1["Damped supports"] --> P2["Weld crack test + repair"] --> TE{{"TOP EVENT: propane escapes"}}
  T2["T2: corrosion under clamp"] --> P3["Clamp checks + repaint"] --> TE
  T3["T3: truck drives off"] -. "NO BARRIER" .-> TE
  TE --> M1["Detect + auto-close valve"]
  M1 --> M2["Ignition control"]
  M2 --> M3["Flame-resistant clothing"] --> C1["C1: workers burned"]
  M2 --> M4["Tank deluge"] --> C2["C2: tank bursts"]
  M1 --> C3["C3: vapor reaches houses"]
```

**Step 6: expose the gaps.**

- **Empty path:** T3 has nothing. Wheel chocks plus an interlock (a device that keeps the truck's brakes locked while the hose is attached) would fill it.
- **Thin path:** C3 relies on the detector and valve alone.
- **Shared barrier:** that same detector and valve sits on all three consequence paths. One dead sensor removes it from all of them, so it needs proof testing.

**A tempting "fix" for T1:** "Use a higher-strength steel pipe." Stronger does not mean tougher. Higher strength often brings lower toughness and greater susceptibility to hydrogen embrittlement. At a welded joint it may also gain little fatigue life, because the weld-toe shape, small flaws and residual stress dominate. Reducing vibration and improving the weld detail attack the actual mechanism.

#### Two real disasters on the same frame

|  | Bhopal, 1984 (ch07.it01) | Piper Alpha, 1988 (ch07.it03) |
| --- | --- | --- |
| **Top event** | Toxic methyl isocyanate vapor escapes | Flammable condensate (liquid hydrocarbon) escapes |
| **Left-side failure** | Water reached the tank (the route is disputed); cooling that would have slowed the reaction was off | A relief valve had been removed, and the night shift did not know when they started that pump |
| **Right-side failure** | Gas-neutralising scrubber ineffective, burn-off flare out of service, water spray could not reach high enough | Fire walls not built to resist blast; fire-water pumps set to manual start |

In both, barriers were weak or absent on **both** sides. A drawn barrier shows intended protection, not protection that exists today.

---

### Faded Example

An ice plant uses pressurised ammonia, which is toxic, as its refrigerant.

**Threats**

- T1: a forklift strikes a low pipe.
- T2: corrosion under wet insulation.
- T3: a fitter opens a joint on a line that is still pressurised.

**Consequences**

- C1: workers inhale ammonia.
- C2: neighbours inhale ammonia.

**Safeguards on the plant's list**

- S1: steel crash posts around the low pipe
- S2: ammonia detector wired to a siren, with a practised evacuation
- S3: scheduled insulation removal and wall-thickness measurement, with repair
- S4: windsock and an upwind assembly point
- S5: a "safety first" poster beside the compressor

> [!question] Fill the blanks
>
> 1. Top event: ______
> 2. For each of S1 to S5: preventive, mitigating, or not a barrier, and on which path?
> 3. Which threat or consequence has no barrier? Propose one for each.

> [!check]- Answer & Why  
> **1.** "Ammonia escapes the refrigeration system." A choice such as "workers are poisoned" is a consequence and comes too late.
>
> **2.**
>
> - S1: **preventive, T1.** If the post stops the forklift, the pipe is never breached.
> - S2: **mitigating, C1.** The ammonia is already out; leaving shortens exposure time.
> - S3: **preventive, T2.** It finds section loss before the wall fails.
> - S4: **mitigating, C1.** It helps people move away from the higher concentration.
> - S5: **not a barrier.** A poster cannot by itself stop a path or reduce the harm.
>
> **3.** **T3 is empty.** Add a permit to work with energy isolation and lockout, including confirming the line is depressurised. **C2 is empty**, because an on-site siren and assembly point protect workers only. Options include an automatic shutoff valve to limit the release, and an off-site alarm with a neighbour response plan. A smaller ammonia inventory would also shrink the hazard itself.

---

### Boundary Conditions & Failure Modes

**1. A badly chosen top event wrecks the sorting.**

| Choice for the depot | Problem |
| --- | --- |
| "A crack starts" | Too early: it is one threat developing, and the other threats no longer fit |
| "Tank explodes" | Too late: the leak and fire barriers all appear "preventive" |
| "Propane escapes" | Useful: several threats lead in and several consequences lead out |

**2. Placement depends on the top event.** A pressure relief valve deliberately vents gas when pressure gets too high. If the top event is "vessel bursts," the valve is preventive. If it is "flammable gas is released," the valve opening *is* a release. Always read placement relative to the centre.

**3. Counting barriers misleads.** Five procedures that all depend on one tired operator are not five independent layers. Judge strength and independence as well as number.

**4. Some improvements sit on no single path.** Storing less propane is inherently safer design: it shrinks the hazard and reduces what every consequence path can do.

**5. The diagram has limits.** It does not tell you how likely each path is, and it can hide threats that only matter in combination. A threat you failed to list looks exactly like a threat that does not exist.

**The two misconceptions**

- **"Every safeguard prevents the event."** Deluges, evacuation and protective clothing do not. A site with only these will keep leaking.
- **"No safeguard merely limits the harm."** Many do only that, and it is a real job. When prevention fails, they decide whether you have a small release or a catastrophe.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A workshop has a compressed-air receiver (a steel pressure tank). Take the top event as "the receiver shell ruptures."
>
> **Threats:** internal corrosion from condensed water; a failed pressure switch leaving the compressor running; fatigue at a welded fitting from repeated filling and emptying.
>
> **Safeguards:** daily water draining; a pressure relief valve; a yearly ultrasonic **wall-thickness** check (sound echoes measure how much metal remains); a block wall between the receiver and the workbenches.
>
> Place each safeguard and name the gap.

> [!check]- Answer & Why
>
> - **Water draining:** preventive, corrosion. It removes the electrolyte the corrosion cell needs.
> - **Relief valve:** preventive, overpressure. It acts before the shell ruptures. It sits dormant, so it needs proof testing.
> - **Thickness check:** preventive, corrosion, provided it reaches the thin spots and leads to repair or removal from service.
> - **Block wall:** mitigating. The shell still ruptures, but fewer fragments and less blast may reach people. Its value depends on it being strong and tall enough, and it does not protect anyone on the tank side.
>
> **Gap: fatigue.** A thickness measurement is not a crack search, because a cracked wall can still read full thickness. Add a suitable non-destructive crack test at the weld, at an interval shorter than the time a detectable crack takes to become critical.

> [!question] Transfer: a new kind of hazard  
> A crane lifts 1000 kg steel bundles 3 m above a shop floor. A manager proposes three safeguards: (1) a higher-strength hook, (2) a rule that nobody walks under a load, enforced by a barrier chain, (3) hard hats.
>
> Choose a top event, place each proposal, and judge it.

> [!check]- Answer & Why  
> **Top event:** "the suspended load is no longer held."
>
> 1. **Stronger hook: possibly preventive, not automatically better.** It helps only if overload of the hook is a real threat. A harder, stronger hook may be less tough and could snap without warning from a notch or an impact. It also does nothing for a frayed sling. Specify load rating *and* toughness, and inspect for cracks and wear.
> 2. **Exclusion zone: mitigating.** This is the trap. It feels like prevention, but the load still falls. It prevents the *injury* by keeping people away. It is a potentially strong idea that still depends on people respecting the chain.
> 3. **Hard hats: negligible for this consequence.** The falling load carries about $1000 \times 9.8 \times 3 \approx 29{,}400$ J. A common helmet impact test (EN 397) is roughly 50 J, several hundred times less. Hats remain useful for small dropped objects, but that is a different path.
>
> **Still missing on the left:** sling inspection, a check of load weight against the rated capacity, and secure rigging.

---

### Retention Anchors

**Decision triggers**

- "What could hurt people here?" Name the hazard, then the moment control is lost.
- "If this safeguard works perfectly, does the top event still happen?" If yes, it is not preventive.

**Invariants**

- Threats and preventive barriers go on the left; mitigating barriers and consequences go on the right.
- Placement is always relative to the chosen top event.
- Every path needs its own answer. A barrier on one path protects nothing on another unless it truly acts there.

**Common error traps**

- Calling ignition control, alarms or exclusion zones "preventive" because they prevent *something*.
- Counting a poster or an injury record as a barrier.
- Assigning an inspection to a damage type it cannot detect.
- Treating a stronger material as a tougher or safer one.
- Treating a barrier on paper as a barrier in working order.
