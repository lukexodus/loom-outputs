## The Price of Precision

### Advance Organizer

You can now ask whether a process can **hold** a limit, using capability and centering. This unit asks the question that comes first: **should the limit be that narrow at all?**

Four ideas you will lean on:

- **Costs the quote leaves out:** a price per part can omit finishing, inspection and rejects.
- **Casting:** metal shrinks as it freezes, which shifts dimensions and can leave hidden voids.
- **Forging and machining:** each route leaves its own surface and internal history.
- **Capability and centering:** compare the tolerance width with the process spread (the width nearly all parts fall across), then check the room to the nearest limit.

A **tolerance** is the permitted range of a dimension. A "tight" tolerance means a narrow range.

> [!question] Entry Prediction  
> A steel shaft cracked by fatigue at a step where its diameter changes, and the corner of the step is sharp. A manager proposes tightening the diameter tolerance from ±0.1 mm to ±0.01 mm "to improve quality".
>
> What happens to fatigue life and to cost? Commit to an answer before opening the next block.

> [!check]- Answer & Why  
> Expect **little or no gain in life, at a clearly higher cost**. The crack started because force flow crowds at a sharp notch. Holding the diameter ten times more closely leaves the corner just as sharp. A larger corner radius attacks the cause.

---

### Intuition to Formalism

#### Concrete: one shaft, different needs

A pump shaft carries a **bearing**: a ring-shaped part with balls inside that lets the shaft turn easily. Its inner ring is pushed onto a short length of shaft called the **bearing seat**, using an interference fit.

- If the seat is too small, the ring can spin on the shaft and wear it away.
- If the seat is too large, the hard ring is stretched too much and may crack.
- If the free end of the shaft is 0.3 mm long or short, perhaps nothing happens at all.

One part therefore has dimensions that deserve very different limits.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![Stepped shaft with a bearing on a highlighted seat, a rounded corner at the step and a loosely toleranced free end.](Attachments/ch06_it05_v1.jpg)
*Tight limits belong where function depends on them: the bearing seat, not the free end.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

#### Representational: what each route can hold

Some terms first:

- **Sand casting:** pouring metal into a mold of packed sand.
- **Investment casting:** casting in a fine shell mold built around a wax copy of the part.
- **As-cast** (or as-built, for printing): the surface is left as it came out, with no cutting.
- **Machining:** cutting metal away, for example by **turning**, where the part spins against a tool.
- **Grinding:** shaving very thin layers with a spinning abrasive wheel.
- **Lapping:** rubbing the surface against a plate with fine gritty paste.

| Route | Rough band it can hold | What sets the limit |
| --- | --- | --- |
| Sand casting, as-cast | ±0.5 to ±2 mm | Sand mold movement, shrinkage |
| Investment casting, as-cast | ±0.1 to ±0.3 mm | Shrinkage, pattern and shell variation |
| Metal 3D printing, as-built | ±0.1 to ±0.2 mm | Heating, cooling, warping from locked-in stress |
| Machining | ±0.02 to ±0.1 mm | Tool wear, bending under cutting force, heat |
| Grinding | ±0.005 to ±0.01 mm | Wheel wear, heat, measurement |
| Lapping | ±0.001 to ±0.002 mm | Measurement, temperature, operator time |

These are order-of-magnitude values for metal dimensions of a few tens of millimetres. They change with size, material and shop, so a real decision needs the shop's own measured spread. This is **achievable tolerance by process route**.

Routes are often chained. A casting is made with a little extra metal on one surface, that surface is machined, and perhaps one small band of it is then ground.

(svg_diagram) Cost rises steeply as the tolerance band narrows

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 370" role="img" aria-label="Schematic curve of relative cost rising steeply as tolerance tightens from plus or minus 1 millimetre to plus or minus 0.001 millimetre (svg_diagram)">  
 <title>Cost versus tolerance (svg_diagram)</title>  
 <rect x="0" y="0" width="660" height="370" fill="`#ffffff`" />  
 <line x1="70" y1="300" x2="620" y2="300" stroke="`#222222`" stroke-width="2" />  
 <line x1="70" y1="300" x2="70" y2="30" stroke="`#222222`" stroke-width="2" />  
 <polyline points="100,284 232,268 308,244 435,188 552,60" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
 <circle cx="100" cy="284" r="5" fill="`#1f5fbf`" />  
 <circle cx="232" cy="268" r="5" fill="`#1f5fbf`" />  
 <circle cx="308" cy="244" r="5" fill="`#1f5fbf`" />  
 <circle cx="435" cy="188" r="5" fill="`#1f5fbf`" />  
 <circle cx="552" cy="60" r="5" fill="`#1f5fbf`" />  
 <g font-family="sans-serif" font-size="13" fill="`#222222`" text-anchor="middle">  
 <text x="112" y="268">Sand casting</text>  
 <text x="205" y="247">Investment casting</text>  
 <text x="308" y="224">Machining</text>  
 <text x="408" y="170">Grinding</text>  
 <text x="513" y="55">Lapping</text>  
 <text x="100" y="320">±1</text>  
 <text x="260" y="320">±0.1</text>  
 <text x="420" y="320">±0.01</text>  
 <text x="580" y="320">±0.001</text>  
 <text x="345" y="345">Tolerance in mm (powers of ten; tighter to the right)</text>  
 <text x="345" y="364" fill="`#666666`">Schematic shape only, not price data</text>  
 </g>  
 <text x="30" y="165" font-family="sans-serif" font-size="13" fill="`#222222`" text-anchor="middle" transform="rotate(-90 30 165)">Relative cost per good part</text>  
</svg>

#### Abstract: the invariant rule

> **Function-driven tolerancing:** start from what the part must do, find the widest limits that still do it, and then choose a route whose spread fits inside those limits.

The direction matters: **function → limits → process**. Starting from "what is the best our grinder can do?" runs the logic backwards.

#### Worked example: a shaft in a sleeve

A shaft turns inside a sleeve, nominal size 40 mm. The sleeve's bore (its inside diameter) is already fixed at **40.020 to 40.050 mm**. The gap between them, the clearance, must be:

- at least **0.020 mm**, to leave room for oil, and
- at most **0.080 mm**, or the shaft wobbles.

**Step 1: find the largest shaft.** The gap is smallest when a large shaft meets the smallest bore. So the largest shaft is $40.020 - 0.020 = 40.000$ mm.

**Step 2: find the smallest shaft.** The gap is largest when a small shaft meets the largest bore. So the smallest shaft is $40.050 - 0.080 = 39.970$ mm.

The tolerance width is **0.030 mm**, and it came from the function.

**Step 3: test the routes.** Suppose the shop measures a spread of 0.12 mm for its turning and 0.012 mm for its grinding.

$$
\text{capability (turning)} = \frac{0.030}{0.12} = 0.25 \qquad \text{capability (grinding)} = \frac{0.030}{0.012} = 2.5
$$

Turning alone cannot hold it. Grinding can, provided it stays centred near 39.985 mm.

**Step 4: cost per good part.** A rejected part still cost money, so divide the spend per part by the fraction that is good. Assume rejects are scrapped.

| Route | Spend per part made | Good parts | Cost per good part |
| --- | --- | --- | --- |
| Turn, then check every part | $5 + $1 = $6.00 | 50 of 100 | $6.00 ÷ 0.50 = **$12.00** |
| Turn, grind, spot-check | $5 + $4 + $0.20 = $9.20 | about 100 of 100 | **$9.20** |

The route with more operations is cheaper here, because it stops throwing away half the parts.

**Step 5: resist over-tightening.** A drawing asking for ±0.002 mm (width 0.004) gives grinding a capability of $0.004 / 0.012 = 0.33$. You would now need lapping, say $12 more per part. The clearance already met its requirement, so the shaft works no better. On 5,000 shafts that is $60,000 for nothing the function can use.

#### Faded example: your turn

> [!question] Pin in a plate  
> A pin is pressed into a hole measuring **10.000 to 10.015 mm**. To stay put without splitting the plate, the interference (pin size minus hole size) must be **0.010 to 0.040 mm**. Grinding spread is 0.012 mm and machining spread is 0.05 mm.
>
> Find the pin limits, then choose a route.

> [!check]- Answer & Why
>
> - **Smallest pin:** it must still grip the largest hole, so $10.015 + 0.010 = 10.025$ mm.
> - **Largest pin:** it must not over-stretch around the smallest hole, so $10.000 + 0.040 = 10.040$ mm.
> - **Width:** 0.015 mm.
> - **Grinding:** $0.015 / 0.012 = 1.25$. It fits, with little room to drift. Aim at 10.0325 mm.
> - **Machining:** $0.015 / 0.05 = 0.3$. It does not fit.
>
> Each limit comes from the **worst pairing**: the pair most likely to come loose sets the minimum, and the pair most likely to overstress sets the maximum.

---

### First-Principles Mechanism & Misconceptions

#### Why does narrowing the band cost more?

**Cost escalation with tighter tolerance** has physical causes that pile up:

1. **Things bend.** Cutting force deflects the tool and part like springs, and they spring back afterwards. Smaller error needs lighter cuts and more passes, so more machine time.
2. **Things expand.** Steel grows about $12 \times 10^{-6}$ of its length per °C. A 40 mm shaft that is 20 °C too warm is oversize by $40 \times 12 \times 10^{-6} \times 20 \approx 0.010$ mm. That is more than twice the whole width of a ±0.002 limit.
3. **Tools wear.** The size drifts to one side, so tools must be adjusted or replaced more often.
4. **Measuring gets harder.** Measurement uncertainty must be small compared with the band. A common rule of thumb asks the gauge to resolve about a tenth of the width. Very narrow bands can need better instruments and temperature control.
5. **Rejects rise.** With the same spread, a narrower band means lower capability.
6. **New operations appear.** Past what one route can hold, you must add another, with its own setup, handling and lead time.

Cause 6 makes the real cost curve **step-like**. Tightening from ±0.5 to ±0.2 on a machined face may cost almost nothing. Tightening from ±0.05 to ±0.008 may force a move to grinding. The smooth line in the schematic hides those jumps.

#### Misconception: "Tighter tolerances always make a better product"

**Predict:** if every dimension on a drawing is made ten times tighter, the product must be at least somewhat better.

**Refute:**

- A dimension that affects nothing gains nothing, like the free end of the pump shaft.
- Tolerance controls **size**. It does not by itself give a rounder corner, a smoother surface, a tougher material or a part without voids.
- A **tight tolerance** is not the same as a **tight fit**. A very narrow band can be centred on the wrong size. A pin held precisely at too much interference will precisely overstress its plate.

**Repair:** a tolerance is good when it is **just narrow enough for the function**, correctly centred and actually held. For each limit, ask: *what goes wrong, physically, if a part lands just outside it?* If nobody can answer, the limit has not yet earned its cost. That is a reason to investigate, not to loosen it blindly, because an unrecorded reason (such as a dimension chain) may depend on it.

```mermaid
flowchart TD
    A["Pick one dimension"] --> B{"What fails if it is off?"}
    B -->|"Nothing known"| C["Check dimension chains and mating parts"]
    C -->|"Still nothing"| D["Use the route's ordinary band"]
    C -->|"Something depends on it"| E["Calculate limits from the worst pairing"]
    B -->|"Fit, seal, motion or assembly"| E
    E --> F{"Can the planned route hold them?"}
    F -->|"Yes, with centering"| G["Keep the route and verify"]
    F -->|"No"| H["Redesign to widen limits, or add a finishing step"]
    H --> I["Recount cost per good part"]
```

**Boundary condition:** some features truly need very narrow limits, such as fuel injector parts, precision bearings and measuring blocks. The rule is not "loose is better". It is "pay for precision where it does work".

---

### Contrasting Cases

| Case | Function at stake | Sensible choice | Why |
| --- | --- | --- | --- |
| Cast machine base, outer edge | None beyond fitting the floor space | Leave as-cast, ±1 mm or wider | Cutting it adds cost only |
| Same base, motor mounting face | Motor must sit in line with what it drives | Machine that face only | As-cast scatter is too large here |
| Printed metal valve body, sealing bore | Must seal without leaking | Print, then machine the bore (grind if needed) | As-built band is far too wide |
| **Non-example:** ±0.01 mm on every surface "for quality" | Not stated | Return to function | A limit chosen with no failure in mind is not function-driven |

Two connections are worth noticing.

**Printing does not remove per-part finishing.** If 1,000 printed valve bodies each need a machined bore, you pay for 1,000 bore operations. Printing also lacks the fast, repeated mold cycle that lets injection molding spread its tooling cost over huge quantities.

**Cutting a casting can reveal what freezing left behind.** Machining removes the outer skin and may open shrinkage pores in a thick section. A sealing face placed over a hot spot can pass its size check and still leak.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Name at least three physical or practical reasons why a narrower band costs more. Why can cost jump instead of rising smoothly?

> [!check]- Answer & Why  
> Any three of: bending under cutting force, thermal expansion, tool wear, harder measurement, more rejects, and added operations.
>
> Cost jumps because each route has a range it can hold. Once the limit passes that range, a whole new operation is needed, with its own setup, handling and time.

> [!question] 2. Discrimination  
> A cast gearbox cover has: (a) its outside width, (b) two holes for pins that locate the cover so the gears line up, and (c) oversize holes that bolts pass through freely. Which deserves the tightest limits, and why?

> [!check]- Answer & Why  
> **(b), the locating pin holes.** Their size and position decide whether the gears line up. The bolt holes are deliberately roomy, so small variation changes nothing. The outside width matters only if something must fit around it. "All holes are tight" is the trap: similar-looking features can do different jobs.

> [!question] 3. Novel transfer: a failure report  
> A hardened gear pressed onto a shaft split a few hours after assembly. The drawing requires 0.020 to 0.050 mm interference. Measurement shows 0.090 mm. The shaft had been turned, with a spread of about 0.10 mm, although grinding was specified. The inspection sheet has a tick beside "checked" and no recorded sizes.
>
> Judge the cause. Then judge two proposed fixes: "use a stronger steel" and "halve every tolerance on both parts". What evidence would you still want?

> [!check]- Answer & Why  
> **Leading explanation:** excess interference stretched the hard gear beyond what it could bear. Skipping grinding left a route that could not hold a 0.030 mm width (capability $0.030 / 0.10 = 0.3$). The deeper cause includes how an unfinished shaft got through: a tick records that someone acted, not that the size was within limits.
>
> **Stronger steel:** a poor first fix. Higher strength often comes with lower toughness, and the excess interference would remain.
>
> **Halve every tolerance:** adds cost across features unrelated to the split, and does nothing if the specified process is still skipped. Restore grinding and record measured seat sizes.
>
> **Still needed:** the fracture surface, to find the origin and confirm brittle fracture; a check for earlier cracks from hardening; the measured bore size; and the gear's hardness and material records.

> [!question] 4. Spiral link: crossover volume  
> A part can be machined from bar ($400 setup, $22 per part) or cast ($8,000 tooling, $6 per part). One face needs ±0.1 mm. Bar machining achieves this within its $22. The casting is sand cast and needs an extra $7 machining pass. Ignore any extra setup. How does the tolerance change the crossover quantity?

> [!check]- Answer & Why  
> **Without the tight face:**
>
> $$
> Q = \frac{8000 - 400}{22 - 6} = 475
> $$
>
> **With it:** the casting costs $6 + 7 = 13$ per part.
>
> $$
> Q = \frac{7600}{22 - 13} \approx 844.4
> $$
>
> Casting now wins from **845 parts**. The limit cut the saving per part from $16 to $9, so more parts are needed to repay the tooling. One tolerance note can reverse a process choice for an order of, say, 600 parts.

---

### Retention Anchors

**Primitives**

- **Cost escalation:** narrower band → slower work, better measurement, more rejects or extra operations.
- **Achievable tolerance by route:** cast or printed surfaces are wide, machined are narrower, ground and lapped are narrower still.
- **Function-driven tolerancing:** function → limits → process.

**Causal edges**

- Fit requirement + worst pairing → limits on size.
- Limits ÷ process spread → capability → rejects or an added operation.
- Added per-part finishing → different unit cost → possibly a different crossover quantity.

**Refuted misconceptions**

- "Tighter is always better." Precision with no job to do is only cost.
- "A tight tolerance means a tight fit." One is the width of the band, the other is the gap or overlap between parts.
- "A printed or cast part is finished when it comes out." Critical features may still need cutting, part by part.
