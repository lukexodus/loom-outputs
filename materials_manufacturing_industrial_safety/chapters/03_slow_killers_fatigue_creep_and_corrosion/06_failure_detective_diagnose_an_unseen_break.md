## Failure Detective: Diagnose an Unseen Break

### Advance Organizer

**Goal.** You are handed a broken part you have never seen. You will rank the possible explanations, name the limit that was exceeded, and say what evidence you still need.

**When this applies.** Use it when something has cracked, snapped, burst or sagged and someone is about to write down a cause.

**What you already have:**

- **Reading the break:** a ductile tear stretches and necks (narrows) before parting, while a brittle snap is flat with little stretch.
- **Wartime ships:** cold can make some steels brittle, and a welded structure gives a crack a continuous path.
- **Fatigue:** repeated loads start a crack and grow it in steps until the remainder breaks suddenly.
- **Creep:** a material under steady load can slowly stretch when it is hot relative to its melting or glass transition temperature.
- **Environment:** corrosive surroundings or absorbed hydrogen can crack a metal under tension, even below its yield strength.

> [!question] Entry Prediction  
> A steel rod in a factory hoist has lifted a 24 kN bin (24,000 N) many thousands of times. Today it lifts a 30 kN bin and snaps. When new, it could have held about 157 kN.
>
> The supervisor writes: "Cause: overweight bin." Do you agree? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **Disagree.** The heavy bin is less than one fifth of what a sound rod could hold. Something must have removed most of the rod's strength *before* today. The bin explains *when* it broke, not *why* it was able to break.

### Conceptual Why + Worked Example

#### Three ideas that run the method

**1. Evidence-to-mechanism matching.** A *mechanism* is the physical way a part failed, such as fatigue or creep. Each mechanism predicts certain clues. Compare what you see with what each one predicts. One clear contradiction counts for more than several vague matches.

**2. Root cause vs. final trigger.** The **final trigger** is the last event that pushed the part over. A **root cause** is a condition that, if removed, would have prevented the failure. Test it by asking: *"If I remove this, does the failure go away, or just move to another day?"*

**3. Discriminating evidence still needed.** This is a check whose result would come out *differently* for your two leading explanations. A check that both would pass teaches you nothing.

You have met this trap before. The Comet airliners broke up under ordinary cabin pressure after fatigue cracks had grown from cut-outs in the skin. The tanker *Schenectady* split while moored in calm water. In neither case would "what was the load just then?" have found the cause.

```mermaid
flowchart TD
    A["1. FACTS: material, temperature, surroundings, load history, last event"] --> B["2. FACE: find the origin and read the marks"]
    B --> C["3. FORCE: compare stress with the material's limits"]
    C --> D["4. FIT: rank the suspects, for and against"]
    D --> E["5. FAULT: name the limit, split root cause from trigger"]
    E --> F["6. FIND OUT: request evidence that separates the top two"]
    F -->|"new result"| D
```

#### The suspect line-up

The **origin** is the spot where the break started. **Chevrons** are V-shaped ridges whose points aim back to the origin. **Beach marks** are curved bands, like tide lines, that ring the origin of a growing crack.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![Five broken parts showing a necked tear, a flat face with chevrons, a face with beach marks and a final snap zone, a bulged split tube with fine cracks, and a pitted thinned bar.](Attachments/ch03_it06_v1.jpg)
*Different mechanisms leave different signatures. Real parts are messier than these schematics.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

| Suspect | What the part shows | History that fits | Limit exceeded | Separating evidence |
| --- | --- | --- | --- | --- |
| **Ductile overload** | Neck, stretch, dull torn face | One unusually large load | Tensile strength (yield, if only bent) | Load estimate; hardness test for wrong or soft material |
| **Brittle fracture** | Flat face, chevrons, little stretch | Cold, sharp notch or flaw, impact | Fracture toughness (crack reached critical size) | Charpy test at the failure temperature; flaw at origin |
| **Fatigue** | Beach marks, separate final snap zone | Many load cycles | Endurance limit or S–N life | Microscope search for fine repeating stripes; cycle count |
| **Creep** | Slow stretch or bulge, tiny holes and cracks between grains | Long time hot | Creep life at that stress and temperature | Temperature records; size compared with the drawing |
| **Corrosion: metal loss** | Rust, pits, thinning | Wet or chemical surroundings | Strength of the *remaining* section | Thickness measurements; analysis of deposits |
| **Corrosion: cracking or hydrogen** | Fine cracks or flat break, little metal lost | Steady tension plus a harmful environment or hydrogen source | Crack resistance lowered by the environment | Microscope crack path; chemical and processing history |

> [!question] Quick sort: name the leading suspect
>
> 1. A stainless steel hanger rod above an indoor pool breaks under its usual steady load. It has fine branching cracks and has lost hardly any metal.
> 2. A steel lifting eye is stretched and necked after a crane was used to yank a stuck object free.
> 3. A lead pipe at room temperature sags a little more every decade.
> 4. A steel bracket struck in a −30 °C freezer breaks flat into pieces.

> [!check]- Answer & Why
>
> 1. **Stress corrosion cracking.** Steady tension plus chlorides from pool water, with cracking rather than thinning.
> 2. **Ductile overload.** Necking and one abnormal pull.
> 3. **Creep.** Lead melts near 600 K, so room temperature (about 293 K) is already about half of its melting temperature.
> 4. **Brittle fracture.** Cold, impact and a flat break.
>
> These are first suspects, not verdicts. Each still needs confirming evidence.

#### Worked example: the hoist rod

**Step 1, Facts.** The rod's smallest diameter is 20 mm, at a sharp-cornered groove that multiplies stress by 3 (peak ÷ average). The steel has a yield strength of 350 MPa and a tensile strength of 500 MPa. For this repeated zero-to-load lifting pattern, its endurance limit is 200 MPa peak stress. The hoist is indoors, dry, at 25 °C, and has made about 500,000 lifts.

*Why:* collect these before hearing opinions, so the last event does not steer you.

**Step 2, Face.** Beach marks fan out from a point at the bottom of the groove and cover about 82% of the face. The other 18% is rough and torn.

*Why:* the beach marks show a crack that grew over time. The rough patch is what was left to carry the final load.

**Step 3, Force.** The area is $\pi \times 10^2 \approx 314\text{ mm}^2$.

| Question | Calculation | Meaning |
| --- | --- | --- |
| Force to break a sound rod? | $500 \times 314 \approx 157{,}000$ N | Far above 30 kN |
| Peak stress at the groove, heavy bin? | $3 \times 30{,}000/314 \approx 287$ MPa | Below yield |
| Peak stress at the groove, *usual* bin? | $3 \times 24{,}000/314 \approx 229$ MPa | **Above the 200 MPa endurance limit** |

*Why:* check the everyday load too. Here the damaging load was the ordinary one.

After cracking, only $0.18 \times 314 \approx 56.5\text{ mm}^2$ remained:

$$
\frac{30{,}000}{56.5} \approx 531\text{ MPa} > 500\text{ MPa}
$$

The usual bin would give only $24{,}000/56.5 \approx 425$ MPa. It would have broken the rod once the crack left about $24{,}000/500 = 48\text{ mm}^2$. This is an estimate, since it ignores the extra crowding at the crack tip, but the lesson holds: the heavy bin chose the day.

**Step 4, Fit.**

| Rank | Suspect | For | Against |
| --- | --- | --- | --- |
| 1 | Fatigue from the groove | Beach marks, many cycles, stress above endurance limit | Nothing so far |
| 2 | Fatigue helped by corrosion | Would also give beach marks | Dry indoors; origin not yet magnified |
| 3 | Ductile overload alone | Rough torn patch | Needs about 157 kN on a sound rod |
| 4 | Brittle fracture | Sudden ending | Warm, no chevrons, most of the face grew slowly |
| 5 | Creep | Long service | Steel at 25 °C is far too cool |

**Step 5, Fault.**

- **Limit exceeded first:** the endurance limit, at the groove, on every ordinary lift.
- **Limit exceeded last:** tensile strength, on the shrunken remaining area.
- **Trigger:** the 30 kN lift.
- **Root cause:** the sharp groove. A rounded corner with a factor of 1.5 would give $1.5 \times 76.4 \approx 115$ MPa on usual lifts, well below 200 MPa. A missed inspection, if one was due, would be a further contributing cause.

```mermaid
flowchart LR
    A["ROOT CAUSE: sharp groove"] --> B["Peak stress above endurance limit on every lift"]
    B --> C["Crack starts and grows"]
    C --> D["Remaining area shrinks"]
    D --> F["Sudden break"]
    E["TRIGGER: heavier bin"] --> F
```

**Step 6, Find out.** Magnify the origin: a corrosion pit or a material flaw there would change the fix. Compare the groove's corner with the design drawing to learn whether it was designed sharp or made wrong. Inspect the sister rods now, because they share the same history.

### Faded Example

**The "upgraded" bolt.** Maintenance replaces bolts that had served for years with much stronger ones "to be safe." The new bolts are coated with zinc in an electrically driven liquid bath (*electroplating*), a process that can push hydrogen atoms into steel. They are tightened to the same force as before. Overnight, with nothing touching it, one head drops off.

**Step 1, Facts (done).** Force 50 kN. Area at the break 84 mm². Old bolt tensile strength 800 MPa; new bolt 1220 MPa. Indoors at 20 °C.

**Step 2, Face (done).** Flat and grainy, almost no stretch, no beach marks.

> [!question] Complete steps 3 to 6  
> 3. **Force:** Find the stress and express it as a percentage of the new bolt's tensile strength.  
> 4. **Fit:** Name your top suspect. Give one fact against ductile overload and one against fatigue.  
> 5. **Fault:** What limit was exceeded? Separate the trigger from the root cause.  
> 6. **Find out:** Name two pieces of discriminating evidence.

> [!check]- Answer & Why  
> **3.** $50{,}000/84 \approx 595$ MPa, and $595/1220 \approx 49\%$. On paper, the bolt had plenty of margin.
>
> **4.** **Hydrogen embrittlement.** Against ductile overload: no neck or stretch, and stress at only about half of strength. Against fatigue: no repeated loading overnight and no beach marks.
>
> **5.** Hydrogen lowered the steel's crack resistance until it could no longer carry even the steady tightening stress. There is no dramatic trigger: sustained tension plus time finished it. The root cause is **hydrogen introduced into a very high-strength steel and not removed**. Choosing that strength and coating together created the hazard.
>
> **6.** A microscope check of whether the crack ran along grain boundaries, which supports hydrogen damage. Plating records showing whether the bolts were baked soon afterwards (hours at about 200 °C to drive hydrogen out). Also useful: a hardness test, and a long steady-load test on unused bolts from the same batch.
>
> **Why this matters:** stronger is not automatically tougher or safer. Here the "upgrade" made the steel *more* susceptible.

### Boundary Conditions & Failure Modes

| Where the method can mislead you | What to do |
| --- | --- |
| The broken faces rubbed together or rusted *after* the break | Do not mistake later damage for the cause. Look for protected areas of the face. |
| Two mechanisms worked together, such as a corrosion pit starting a fatigue crack | Report the sequence instead of forcing one label. |
| No beach marks are visible | This does not rule out fatigue. Very steady cycling may leave none you can see. |
| A truly huge load broke a sound part | Trigger and cause may nearly coincide. Still ask why such a load could be applied. |
| Several parts broke | Find which failed first. The others may have been overloaded as a result. |
| You know the physical mechanism | You are not finished if nobody has asked why the flaw or condition went unnoticed. |

**Protect the evidence.** Photograph the part first. Keep the broken faces dry and covered. Do not fit the halves back together or wire-brush them, because both can erase the marks you need. Make the area safe before anyone collects anything.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the split steam tube  
> A low-alloy steel boiler tube (melting point about 1500 °C) has run for 11 years with its metal at 580 °C. It splits lengthwise during a restart in which pressure rose 4% above normal. Its diameter has grown from 50 mm to 52 mm. The split has thick, blunt edges, with many fine lengthwise cracks nearby.
>
> Calculate any useful ratios, rank your top two explanations, name the limit exceeded, separate trigger from root cause, and request the evidence you still need.

> [!check]- Answer & Why  
> **Ratios.** Strain around the tube is $2/50 = 4\%$. Temperature ratio in kelvin is $(580+273)/(1500+273) = 853/1773 \approx 0.48$, hot enough for creep.
>
> **Ranking.** (1) **Long-term creep:** years hot, permanent swelling, thick-edged split, many small cracks. (2) **Wall thinned by corrosion:** this would raise wall stress and must be checked. A brief severe overheating is less likely, since it typically leaves more swelling and thin, knife-like edges.
>
> **Limit.** The tube's creep life at its operating stress and temperature.
>
> **Trigger and root.** The 4% pressure rise is the trigger, since it raised wall stress only slightly. The root cause is long service at a stress and temperature that used up the creep life. Why it stayed in service that long, or whether it ran hotter than designed, needs investigating.
>
> **Evidence.** Microscope samples for holes and cracks between grains, wall thickness measurements, temperature logs, and the design life. Check neighbouring tubes.

> [!question] Transfer: rewrite this accident report  
> A welded steel tank split suddenly on a −5 °C morning while being filled to a level it had held hundreds of times. Wall stress was 110 MPa; yield strength is 250 MPa. Charpy tests on this grade put its ductile-to-brittle transition near +10 °C. The face is flat, with chevrons pointing to a short flaw in a weld. The draft report reads: "Cause: tank was being filled."
>
> Give a better diagnosis and name the one observation that would tell you whether the flaw had been *growing*.

> [!check]- Answer & Why  
> **Leading mechanism: brittle fracture.** The steel was below its transition temperature, the break is flat, and the chevrons lead to a flaw. At 110 MPa, well below yield, ductile overload is very unlikely.
>
> **Limit.** Fracture toughness: at that temperature and stress, the flaw had reached critical size. The load was ordinary. The cold had lowered the tank's tolerance for cracks.
>
> **Trigger and root.** Trigger: filling on a cold morning. Root causes: a weld flaw *and* a steel that is brittle at the temperatures it serves in.
>
> **Was it growing?** Magnify the region between the weld flaw and the start of the chevrons. **Beach marks there** would indicate fatigue growth from repeated filling and emptying. A change straight from weld flaw to chevrons would point away from that. Also confirm toughness with Charpy specimens cut from this tank at −5 °C, since a typical value for the grade may not match this plate.

### Retention Anchors

**Order of work:** Facts → Face → Force → Fit → Fault → Find out.

**Decision triggers**

- Beach marks: think **fatigue**, and check the *ordinary* load.
- Flat face with chevrons: think **brittle fracture**, then check temperature and the flaw.
- Bulge or slow stretch in a hot part: think **creep**.
- Cracks or thinning in a harsh environment: think **corrosion**.
- Delayed break in a very strong plated steel: think **hydrogen**.
- Neck plus one abnormal load: think **ductile overload**.

**Invariants**

- The load at the moment of breaking tells you about the trigger. It does not, by itself, tell you the root cause.
- A part has failed because stress exceeded what it could bear *at that time, in that condition*. Either side may have changed.
- A diagnosis stays provisional while a check could still separate your top two suspects.

**Error traps**

- "It broke while lifting, so lifting caused it."
- "It's a stronger material, so it must be safer."
- "No load above yield, so it cannot have failed."
- "One clue fits, so the case is closed."
