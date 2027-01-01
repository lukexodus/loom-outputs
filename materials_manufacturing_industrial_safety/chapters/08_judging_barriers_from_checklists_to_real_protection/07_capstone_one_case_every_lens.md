## Capstone: One Case, Every Lens

### Advance Organizer

**Goal.** You are handed an unfamiliar case: a broken part, a proposed way of making it, a tolerance (the allowed variation in a dimension), or an accident report. You give a verdict, say **how sure** you are, and say **what you still don't know**.

**What you bring:**

- **Failure Detective:** read the broken surface and match each piece of evidence to a mechanism.
- **Process Verdicts:** first reject the processes that cannot do the job, then cost the survivors, then stress-test the winner.
- **Accident Audit:** find the barriers (safeguards) that should have stopped the event, and ask why each one did not.

**When to use this procedure.** Use it when a problem refuses to stay in one subject, which is common. A crack is a materials fact. The sharp corner that started it is a manufacturing fact. The unreviewed drawing that allowed the corner is an organizational fact.

This unit adds two ideas:

- **Cross-domain causal chain:** one sequence of cause and effect whose links may come from different subjects, with each link backed by its own evidence.
- **Stated confidence and evidence gaps:** a label on each link saying how well it is supported, plus the specific test or record that would change the label.

---

> [!question] Entry Prediction  
> A steel hanger holding an ammonia pipe in a cold store (−25 °C) snapped, and ammonia (a toxic gas) leaked. The hanger was a recent replacement made from a much **stronger** steel, with a yield strength (the stress where permanent stretching starts) of 900 MPa. The highest average stress on it was only 140 MPa.
>
> A draft report says: *"Faulty material. Use an even stronger steel and add 'check hangers' to the monthly checklist."*
>
> Before reading on, name at least two things that could be wrong with this.

> [!check]- Answer & Why
>
> - **The average stress hides the peak.** A sharp corner crowds the force flow, so the local stress can be several times the average.
> - **Yield strength is the wrong limit for a vibrating part.** Repeated loading can grow a crack at stresses far below yield.
> - **Stronger is not tougher.** Toughness is resistance to breaking by absorbing energy, and many hard, strong steels have less of it, especially in the cold.
> - **A checklist line is not a working barrier.** It helps only if the person can actually detect the crack before the part breaks.

---

### Conceptual Why + Worked Example

#### Why five passes, then a weave

Each subject asks a question the others miss. If you stop at the first answer that sounds complete, you fix one link and leave the rest ready to act again.

| Pass | Question | Why it is separate |
| --- | --- | --- |
| 1. Event | What was actually observed? | Keeps guesses out of the starting facts |
| 2. Limit | Which material limit was crossed? | Strength, fatigue, toughness and creep are different limits |
| 3. Make | What did the process leave behind, and what does it cost at this quantity? | Flaws and economics both come from the route |
| 4. Fit | Can the process hold the dimensions that matter? | A good drawing can still yield bad parts |
| 5. Barriers | What should have stopped it? | Parts fail; safety systems decide the consequences |
| Weave | How do the links connect, and how sure am I? | Turns five findings into one verdict |

#### The case: the cold-store hanger

**Pass 1: Event.** A hanger strap 30 mm wide and 5 mm thick broke at an inside corner. The pipe sagged, a bolted joint opened, and ammonia escaped. The gas alarm did not sound. A worker smelled the gas and people evacuated.

The broken surface shows two regions:

<!-- tapestry-visual:start id=ch08.it07.v1 -->
![Broken face of a steel strap with curved bands radiating from one corner and a rough granular area over the remainder.](Attachments/ch08_it07_v1.jpg)
*The surface is a diary: a slow crack from one corner, then one fast break.*
<!-- tapestry-visual:end id=ch08.it07.v1 -->

The **crack origin** sits at the inside corner. The **stepwise growth bands** are the signature of fatigue (a crack creeping forward under repeated loading). Where **growth stops**, the remaining metal could no longer hold, giving the **sudden final fracture**.

**Pass 2: Limit.** The load is 12,000 N of steady weight, swinging ±9,000 N with compressor vibration. The cross-section is $30 \times 5 = 150 \text{ mm}^2$.

$$
\text{highest average stress} = \frac{21{,}000}{150} = 140 \text{ MPa} \qquad \text{average swing (half the range)} = \frac{9{,}000}{150} = 60 \text{ MPa}
$$

A naive check says $900 / 140 \approx 6.4$ times margin. Now include the corner. The stress concentration factor (peak ÷ average) is about 3.5 for this sharp corner and about 1.5 for the original rounded one.

| At the corner | Sharp (replacement) | Rounded (original) |
| --- | --- | --- |
| Peak stress | $3.5 \times 140 = 490$ MPa | $1.5 \times 140 = 210$ MPa |
| Peak swing | $3.5 \times 60 = 210$ MPa | $1.5 \times 60 = 90$ MPa |
| Endurance limit of that steel* | 180 MPa | 130 MPa |
| Swing below the limit? | **No: a crack can start** | Yes |

*The endurance limit is the stress swing below which test pieces of a steel survive essentially any number of cycles. The values given here already allow for this surface finish and steady load.

*Rationale:* the "weaker" original hanger was safer for this duty because its shape kept the swing under its limit.

#### Stronger was not tougher

Later tests on the broken steel at −25 °C give a fracture toughness (resistance to a crack running) of 35 MPa·√m. The original cold-rated steel gives 70.

The critical crack size (the length at which a crack runs on its own) scales with the **square** of toughness at the same stress:

$$
\left(\frac{35}{70}\right)^2 = \frac14
$$

If the original hanger could tolerate a 12 mm crack, the replacement tolerated only about **3 mm**.

The monthly visual check reliably finds cracks of **5 mm** or more. This is the margin question from *Finding Flaws Before They Find You*:

- Original steel: $12 - 5 = +7$ mm. There is a chance to catch the crack.
- Replacement: $3 - 5 = -2$ mm. The part can break before the crack is reliably visible.

*Rationale:* doing the inspection more carefully or more often cannot be relied on when the flaw that matters is smaller than the method's detection limit.

#### Pass 3: Make

Forty hangers are needed to replace every suspect one. **Screen first**, then cost.

| Route | Screen | Fixed cost | Per part | Unit cost at 40 |
| --- | --- | --- | --- | --- |
| Machine from certified cold-rated plate | Passes | $300 | $45 | $300/40 + 45 = \$52.50$ |
| Cast | Not yet: alloy and porosity (trapped holes) unproven | $2,400 | $15 | $2400/40 + 15 = \$75$ |
| Metal 3D print | Not yet: no cold fatigue data | $200 | $90 | $200/40 + 90 = \$95$ |

**Flip condition:** casting and machining cost the same at $(2400-300)/(45-15) = 70$ parts. Above 70, casting would be cheaper, **but only if it first passes the screen**.

#### Pass 4: Fit

The new drawing requires a corner radius of 4.0 to 6.0 mm. A trial batch measures from 3.8 to 5.0 mm, centred at 4.4 mm.

- Capability (tolerance width ÷ process spread) is $2.0 / 1.2 \approx 1.7$. The process is narrow enough.
- Centering fails. The centre is only 0.4 mm above the lower limit, but half the spread is 0.6 mm, so some corners are too sharp.

The fix is to **re-centre** at 5.0 mm, giving 4.4 to 5.6 mm. Buying a more precise machine is unnecessary. The broken hanger's drawing had **no radius requirement at all**, and its corner measured 0.5 mm.

#### Pass 5: Barriers

The hazard is ammonia under pressure. The top event (the moment control is lost) is its escape.

| Barrier | Side of top event | State | Systemic cause to probe |
| --- | --- | --- | --- |
| Change review before substituting material | Preventive | Missing | Swap treated as "like for like" |
| Drawing with radius specified | Preventive | Missing | No check of replacement drawings |
| Hanger inspection | Preventive | Present but ineffective | Checklist asked "hanger in place?" |
| Vibration control | Preventive | Missing | Vibration accepted as normal |
| Gas alarm | Mitigating | Failed | Dormant safeguard never proof-tested (deliberately triggered to see that it works) |
| Evacuation | Mitigating | Worked | Relied on someone smelling gas |

The checklist was 100% complete. That shows **compliance**, not **barrier health**.

This echoes *Flixborough: The Temporary Pipe*. In 1974 a temporary bypass pipe was installed without proper engineering design review, it failed, and the explosion killed 28 people. The shared pattern is a hurried change that nobody competent was asked to judge.

#### The weave: chain, confidence, gaps

```mermaid
flowchart TD
    A["Unreviewed steel swap<br/>ESTABLISHED"] --> B["Sharp 0.5 mm corner<br/>ESTABLISHED"]
    A --> C["Low toughness in cold<br/>ESTABLISHED by test"]
    V["Compressor vibration<br/>size of load PROBABLE"] --> D["Fatigue crack from corner<br/>ESTABLISHED"]
    B --> D
    D --> E["Fast fracture at short crack<br/>PROBABLE"]
    C --> E
    I["Visual check cannot catch it<br/>PROBABLE"] --> E
    E --> F["Pipe sags, joint leaks<br/>ESTABLISHED"]
    F --> G["Ammonia release"]
    H["Alarm dormant and dead<br/>ESTABLISHED"] --> J["Late warning to people"]
    G --> J
```

Use these labels consistently:

| Label | Meaning |
| --- | --- |
| **Established** | Direct evidence: a measurement, record or surface feature |
| **Probable** | Fits the evidence, but an alternative is not yet excluded |
| **Possible** | Plausible, with no direct evidence yet |
| **Unknown** | You cannot judge; say so |

**A conclusion can be no more certain than the weakest link it depends on.**

**Verdict.** *Established:* a fatigue crack started at a sharp corner on an unreviewed replacement hanger. *Probable:* low toughness let it break while the crack was still too short to be reliably seen.

**Gaps and what would close them:**

- Actual vibration load: measure strain on a neighbouring hanger while the compressor runs.
- Critical crack size: measure the length of the banded region on the broken face.
- Spread of the problem: check every other substituted hanger now.

**Actions, strongest first:** reduce the vibration at its source; restore cold-rated steel and a rounded corner; require review for any substitution; proof-test the alarm on a schedule.

Remove any one of the material, shape, inspection or review links and the story changes. **This failure does not belong to one discipline.** The wartime welded ships showed the same thing: cold-brittle steel, sharp hatch corners and continuous welded crack paths acted together.

---

### Faded Example

**The printed latch.** A maker of hot-wash cabinets 3D prints the door latch. The wash liquid is caustic (it burns skin) and runs at 70 °C. The printing polymer softens at about 60 °C (its glass transition temperature). Latches are printed so that their layers lie **across** the pulling force.

After three weeks one latch stretched and broke, the door opened, and an operator was sprayed. A magnet was found taped over the door switch that should stop the pump when the door opens.

Passes 1 and 2 are done for you:

- **Event:** latch deformed and broke; door opened with the pump running; operator sprayed.
- **Limit:** service temperature is above the softening point, so the latch can creep (slowly stretch under steady load). Layer joints across the load are a likely weak plane.

> [!question] Complete passes 3 to 5 and the weave  
> **3. Make.** The firm needs 3,000 latches. Printing: $100 fixed, $6.00 each. Injection molding in a heat-resistant polymer: $9,000 fixed, $0.40 each. A manager says, "Buy more printers and our unit cost will fall like molding's." Find the crossover, both unit costs at 3,000, and judge the claim.
>
> **4. Fit.** The latch should overlap its catch by 4.0 mm. Position tolerances that add up along the chain: door ±2.0, latch ±1.0, catch ±1.5 mm. Find the worst-case overlap.
>
> **5. Barriers.** Name the two barriers that failed and one thing to do for each.
>
> **Weave.** Which links are established, which are not, and what evidence would settle them?

> [!check]- Answer & Why  
> **3. Make.** Crossover: $(9000-100)/(6.00-0.40) \approx 1{,}589$, so molding is cheaper from about 1,590 parts. At 3,000, molding costs $9000/3000 + 0.40 = \$3.40$ and printing costs $100/3000 + 6.00 \approx \$6.03$.
>
> The claim is false. More printers add **capacity**, but each part still needs its own machine time and material. Molding gets cheaper with quantity because one large tooling cost is spread across many fast cycles. The molded material must still pass the screen for heat, chemicals and creep.
>
> **4. Fit.** The worst-case variation is $2.0 + 1.0 + 1.5 = 4.5$ mm. The overlap can be $4.0 - 4.5 = -0.5$ mm, meaning the hook misses the catch. Tighten or remove links in the chain, or redesign for more overlap or adjustment. A better polymer alone will not fix this.
>
> **5. Barriers.** The latch failed: change the material or design and verify it hot and under load. The door switch was defeated: find out **why** people taped it (nuisance stops? a misaligned door?), fix that, fit a switch that is harder to defeat, and proof-test it. A face shield would reduce injury but sits low in the hierarchy of controls (the ranking from removing a hazard down to relying on protective gear).
>
> **Weave.** *Established:* service temperature exceeds the softening point; the magnet was present at inspection. *Probable:* softening and creep caused the stretching. *Possible:* weak layer joints set the break location, and poor overlap added to the door opening. *Unknown:* when the magnet was fitted and how many other cabinets have one.
>
> To close the gaps, check whether the break follows a layer plane, measure the overlap on that cabinet, and inspect the other cabinets. Stop using suspect cabinets while you do.

---

### Boundary Conditions & Failure Modes

The five passes organize judgment but cannot supply missing facts. Watch for these breakdowns.

| Where it breaks | What to do |
| --- | --- |
| The broken surface is rubbed, rusted or lost | Downgrade the mechanism to *possible*; look for matching unbroken parts |
| Causes feed each other (corrosion pits start fatigue cracks) | Draw branches and loops; do not force one straight line |
| No material data for the real temperature or environment | Say *unknown* and name the test; do not borrow room-temperature values |
| Cost inputs are guesses | Give the crossover and say which quantity or price would flip the choice |
| Worst-case stack-up looks alarming | Check how likely it is; random errors partly cancel, but a one-sided drift does not |
| The story ends at "the worker did it" | Ask what latent conditions (weaknesses already in place) made that act likely or harmful |
| Knowing the ending makes warnings look obvious | Ask what people could actually see and know at the time |

Two traps deserve special care.

**Precise is not certain.** "Margin = −2 mm" looks exact, but it rests on a toughness value, a detection limit and an assumed load. Name those inputs.

**Uncertain is not safe.** You may be unsure *why* something broke and still be sure that similar parts must be supported or shut down now. The burden of proof is on showing it is safe to continue.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the folding scooter hinge  
> Cast aluminium scooter hinges are breaking. Broken faces show curved bands spreading from a small cavity inside a thick lump of the casting, then a rough zone.
>
> - **Test claim:** "Survived 100,000 folds, so it will last indefinitely." The hinge is also loaded by every road bump.
> - **Quantity:** 5,000. Casting: $14,000 fixed, $4 each. Machining from solid: $500 fixed, $22 each.
> - **Pin fit:** pin 10.00 ± 0.02 mm; hole 10.05 ± 0.06 mm. Required clearance (gap on diameter) is 0.01 to 0.08 mm.
> - **Inspection:** X-ray on a few parts per batch reliably finds cavities of 1.0 mm or more. Analysis suggests 0.6 mm can start a crack here.
>
> Give your verdict on the material limit, process economics, tolerance and barriers. State your confidence and gaps.

> [!check]- Answer & Why  
> **Material limit.** Fatigue from a casting cavity: **established** by the bands and origin. The thick lump is a likely hot spot that freezes last and shrinks with nothing to feed it (**probable**).
>
> The test claim fails twice. Bumps add far more load cycles than folding, and they were not what was tested. Aluminium alloys also generally have **no true endurance limit**, so a design life in cycles must be stated.
>
> **Economics.** Crossover: $(14000-500)/(22-4) = 750$. At 5,000, casting costs $6.80 and machining $22.10. Casting is cheaper, but the current casting fails the screen. First even out the section or add a riser (a reservoir of molten metal that feeds shrinkage), then retest. Hot isostatic pressing (heat plus gas pressure to close internal holes) or forging are alternatives to evaluate and cost.
>
> **Tolerance.** Tightest: $9.99 - 10.02 = -0.03$ mm, so the pin interferes. Loosest: $10.11 - 9.98 = 0.13$ mm, so it is too slack. It fails at **both** ends. A finishing cut giving a hole of 10.03 to 10.06 mm yields 0.01 to 0.08 mm. Add that operation's cost to each route that needs it.
>
> **Barriers.** The X-ray margin is $0.6 - 1.0 = -0.4$ mm, and sampling leaves most parts unexamined. It cannot be the main safeguard. Prevent the cavity by design and process control, and use a finer test method where it is justified.
>
> **Gaps.** Real road-load measurements, cavity sizes across batches, fatigue test results for the revised casting, and the number of hinges in service.
>
> **Action now.** Warn riders and recall or withdraw the affected batches. A hinge failure can throw a rider, and waiting for complete data is not justified.

> [!question] Transfer: the pool ceiling  
> A heavy ceiling hangs over an indoor swimming pool from stainless steel rods, hidden above panels. The air is warm and carries chlorine compounds. The builder chose the **highest-strength** grade "for extra margin."
>
> After 12 years, a contractor finds one rod cracked. It has barely stretched, shows little rust, and has fine **branching** cracks. The annual checklist, "ceiling inspected from floor level," is fully signed.
>
> What is your verdict, how sure are you, and what happens today?

> [!check]- Answer & Why  
> **Mechanism.** Stress corrosion cracking (cracks driven by steady tension plus a particular corrosive environment) is **probable**: chlorides, sustained load, branched cracks, little stretching and little metal loss fit together. Hydrogen embrittlement (absorbed hydrogen making metal brittle) is **possible** and not yet excluded.
>
> **Material.** "Stronger gives more margin" is wrong here, because susceptibility to environmental cracking tends to rise with strength, and suitability depends on the alloy in *this* environment.
>
> **Barriers.** Inspection from the floor cannot see hidden rods, so the signed checklist shows nothing about their condition. The rods share material, age and air, so this is a **common-cause** threat: having many rods does not make them independent. One failure also shifts load onto its neighbours.
>
> **Today.** Close the pool area and support or remove the ceiling. You do not need a confirmed mechanism to act.
>
> **To close the gaps.** Examine the crack under a microscope, identify the alloy and deposits, inspect every rod up close, and check the load each carries.
>
> **Lasting fix.** Prefer a lighter or self-supporting design, choose a material proven for this atmosphere, control the humid chloride air, make rods accessible, and specify an inspection method and interval that can actually detect the cracking. If that cannot be shown, do not rely on inspection.

---

### Retention Anchors

**Sequence:** Event → Limit → Make → Fit → Barriers → Chain, confidence, gaps.

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "It's well below yield" | What about peaks, repeated loads, cracks, heat, cold and environment? |
| "We used a stronger grade" | What happened to toughness and environmental cracking? |
| "We inspect it" | Is the critical flaw larger than the detectable one, with time to act? |
| "Printing will get cheaper at volume" | Which cost is actually being spread across parts? |
| "The drawing is within spec" | Can the process hold it, centred, through the whole dimension chain? |
| "All checks were completed" | Did anyone verify that the barrier would work? |

**Invariants**

- Screen before you cost.
- Shape, material and environment act together.
- A verdict is no surer than its weakest necessary link.
- Every gap should name the evidence that would close it.

**Error traps**

- Stopping at the first discipline that offers an explanation.
- Treating the final trigger as the root cause.
- Reading a full checklist or a low injury rate as proof against a major accident.
- Delaying protective action until the diagnosis is certain.

**The one-sentence verdict form:** *"I judge ___ (confidence: ___) because ___; I do not yet know ___; ___ would settle it; meanwhile, ___."*
