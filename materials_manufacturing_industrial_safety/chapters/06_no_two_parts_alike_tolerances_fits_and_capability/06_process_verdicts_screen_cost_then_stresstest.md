## Process Verdicts: Screen, Cost, Then Stress-Test

### Advance Organizer

**Goal.** Given an unfamiliar part and a forecast of how many you need, you will reject the ways of making it that cannot work, price the rest, defend one choice, and state what would reverse it.

**What you bring:**

- **Diagnosing breaks:** match the evidence to a failure mechanism, and separate the root cause from the final trigger.
- **Finding flaws:** an inspection helps only if it can reliably see flaws well below the size that causes failure.
- **Price of precision:** tighter tolerances cost more, so each one should come from what the part has to do.

**Use this procedure** when choosing how to make a new part, or how to replace one that failed.

Two terms come first:

- A **route** is a process *plus* every finishing, heat-treatment and inspection step needed to deliver a usable part.
- A **must-meet** is a requirement that a route passes or fails. A low price cannot make up for a fail.

All prices and material values below are invented for practice. Look up real values for real parts.

> [!question] Entry Prediction  
> A pump lever cracked by fatigue (a crack that grew a little with each load cycle). You need 400 replacements. Four routes quote these unit costs:
>
> - A, sand-cast gray iron: $19
> - B, sand-cast ductile iron: $29
> - C, machined from steel bar: $36.50
> - D, 3D-printed steel: $91.25
>
> Which do you order? What would you need to know first?

> [!check]- Answer & Why  
> You cannot choose from price alone. Nothing here says whether any route survives the repeated load that broke the old lever. As the worked example shows, the $19 route fails that test. Its $10 saving on each of 400 parts would buy $4,000 worth of trouble: levers likely to break again.

### Conceptual Why + Worked Example

The order of the three steps matters.

1. **Screen.** Test every route against every must-meet (limits, geometry, tolerance). *Why first:* if you price first, a cheap number anchors you and tempts you to excuse a weak part.
2. **Cost-rank.** Price only the survivors at the forecast quantity. *Why second:* cost is a fair comparison only between parts that all do the job.
3. **Find flip conditions.** A **flip condition** is a specific change in an input that would change the winner. *Why last:* forecasts, loads and quotes are estimates, so you need to know how wrong they can be.

```mermaid
flowchart TD
    R["Write must-meets: limits, geometry, tolerance"] --> S{"Does the whole route pass every one?"}
    S -->|"No"| X["Reject this route"]
    S -->|"Yes"| C["Cost survivors at forecast quantity"]
    C --> K["Rank by unit cost"]
    K --> F["Find flip conditions"]
    F --> V["Verdict, reasons, and what reverses it"]
    S -->|"No route passes"| D["Redesign, or openly justify a changed requirement"]
    D --> R
```

#### Step 1: Write the must-meets, then screen

The lever carries a repeated nominal (average) stress of 50 MPa. A hole concentrates it by a factor of 2.5. The customer requires a 1.5 margin, so the needed fatigue strength is:

$$
50 \times 2.5 \times 1.5 = 187.5\text{ MPa}
$$

*Why multiply:* the crack starts where the stress peaks, not where it averages. Applying the full concentration factor to fatigue is a deliberately cautious simplification.

The other must-meets are:

- **Elongation** (percent stretch before breaking) of at least 5%, so an overload is more likely to bend the lever than snap it.
- **Shape:** the route can form the lever.
- **Bore:** 20.000 to 20.033 mm, with capability (tolerance width ÷ process spread) of at least 1.33.
- **Flaws:** the critical flaw size is at least twice the inspection's detection limit.

Every route reams the bore (a finishing cut that sizes a hole accurately), giving a centred spread of 0.020 mm. Capability is $0.033 / 0.020 = 1.65$.

| Must-meet | A: gray iron | B: ductile iron | C: machined bar | D: printed* |
| --- | --- | --- | --- | --- |
| Fatigue strength ≥ 187.5 MPa | 90 ✗ | 200 ✓ | 270 ✓ | 250 ✓ |
| Elongation ≥ 5% | 0.5% ✗ | 10% ✓ | 18% ✓ | 12% ✓ |
| Shape | ✓ | ✓ | ✓ | ✓ |
| Bore capability | 1.65 ✓ | 1.65 ✓ | 1.65 ✓ | 1.65 ✓ |
| Flaw size ÷ detection limit ≥ 2 | not checked | 4 ✓ | 5 ✓ | 3 ✓ |
| **Result** | **Reject** | Pass | Pass | Pass |

*D includes hot isostatic pressing (heat plus gas pressure to close internal pores) and machining of the highly stressed surfaces.

*Why use delivered-condition values:* surface roughness, pores and heat treatment change fatigue strength. A handbook value for a polished sample may not describe your part.

#### Step 2: Cost-rank the survivors

$$
\text{unit cost} = \frac{F}{q} + v
$$

Here $F$ is the fixed cost (tooling, setup, programming), $q$ is the quantity and $v$ is the variable cost per part. All finishing and inspection costs belong in these numbers.

| Survivor | $F$ | $v$ | Unit cost at $q = 400$ | Rank |
| --- | --- | --- | --- | --- |
| B | $6,000 | $14 | $15 + 14 =$ **$29** | 1 |
| C | $1,000 | $34 | $2.50 + 34 =$ **$36.50** | 2 |
| D | $500 | $90 | $1.25 + 90 =$ **$91.25** | 3 |

The provisional choice is **B**. It is not the cheapest quote; it is the cheapest route that passed.

<svg viewBox="0 0 640 390" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) Unit cost against quantity: B and C cross at 250 parts</title>  
<text x="60" y="18" font-size="13" fill="currentColor">Unit cost vs. quantity (svg_diagram)</text>  
<line x1="60" y1="320" x2="520" y2="320" stroke="currentColor"/>  
<line x1="60" y1="30" x2="60" y2="320" stroke="currentColor"/>  
<g font-size="12" fill="currentColor">  
<text x="30" y="324">$0</text><text x=''24'' y=''179''>$50</text><text x="18" y="34">$100</text>  
<text x="50" y="338">100</text><text x="148" y="338">250</text><text x="247" y="338">400</text><text x="379" y="338">600</text><text x="508" y="338">800</text>  
<text x="250" y="358">Quantity (parts)</text>  
</g>  
<line x1="158.6" y1="100" x2="158.6" y2="320" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6"/>  
<line x1="257.1" y1="100" x2="257.1" y2="320" stroke="currentColor" stroke-dasharray="8 4" opacity="0.6"/>  
<text x="100" y="94" font-size="12" fill="currentColor">crossover</text>  
<text x="264" y="112" font-size="12" fill="currentColor">forecast</text>  
<polyline fill="none" stroke="`#888888`" stroke-width="2" stroke-dasharray="6 4" points="60,177.9 92.9,216.6 125.7,235.9 158.6,247.5 191.4,255.2 257.1,264.9 322.9,270.7 388.6,274.6 520,279.4"/>  
<polyline fill="none" stroke="`#2563eb`" stroke-width="3" points="60,105.4 92.9,163.4 125.7,192.4 158.6,209.8 191.4,221.4 257.1,235.9 322.9,244.6 388.6,250.4 520,257.7"/>  
<polyline fill="none" stroke="`#d97706`" stroke-width="3" points="60,192.4 92.9,202.1 125.7,206.9 158.6,209.8 191.4,211.7 257.1,214.2 322.9,215.6 388.6,216.6 520,217.8"/>  
<polyline fill="none" stroke="`#7c3aed`" stroke-width="3" points="60,44.5 92.9,49.3 125.7,51.8 191.4,54.2 257.1,55.4 520,57.2"/>  
<circle cx="158.6" cy="209.8" r="5" fill="currentColor"/>  
<g font-size="13">  
<text x="528" y="61" fill="`#7c3aed`">D printed</text>  
<text x="528" y="221" fill="`#d97706`">C machined</text>  
<text x="528" y="260" fill="`#2563eb`">B ductile</text>  
<text x="528" y="286" fill="`#888888`">A rejected</text>  
</g>  
</svg>

#### Step 3: Find the flip conditions

To find where B and C tie, divide the extra tooling cost by the saving per part:

$$
q^* = \frac{6000 - 1000}{34 - 14} = 250
$$

Change one input at a time and keep the others fixed:

| Input | Now | B stops winning when… | Why C then wins |
| --- | --- | --- | --- |
| Total quantity | 400 | below 250 | too few parts to repay B's tooling |
| Nominal stress | 50 MPa | above 53.3 MPa | B **fails the screen**: $200 / (2.5 \times 1.5)$ |
| C's variable cost | $34 | below $26.50 | C becomes cheaper |
| B's fixed cost | $6,000 | above $9,000 | B becomes dearer |
| Deadline | open | B's tooling cannot be ready in time | B misses a new must-meet |

**Defended verdict:** Choose B. It passes every listed must-meet and costs least among survivors at 400 parts. Reconsider if quantity may fall below 250, or if stress may rise by even about 7%.

That second condition is the fragile one. Measure the real load before paying for tooling.

### Faded Example

> [!question] Complete the verdict  
> A freezer-door latch is slammed shut at −25 °C. You need 1,500.
>
> **Must-meets:** yield strength (stress at which permanent bending starts) ≥ 300 MPa; impact-test (Charpy) energy at −25 °C ≥ 20 J; pin-hole capability ≥ 1.33. All routes can form the shape, pass flaw inspection, and ream the hole to a capability of 1.67.
>
| Route | Yield | Impact at −25 °C | $F$ | $v$ |
| --- | --- | --- | --- | --- |
| P: cut from very hard wear plate | 1,100 MPa | 8 J | $600 | $12 |
| Q: investment casting (made in a ceramic mould), tempered | 450 MPa | 27 J | $9,000 | $11 |
| R: machined from tough steel bar | 380 MPa | 40 J | $1,500 | $19 |
>
> 1. P is rejected because ______.
> 2. Unit costs of the survivors: Q = ______, R = ______.
> 3. Winner: ______. The quantity crossover is ______.
> 4. One flip condition unrelated to cost: ______.

> [!check]- Answer & Why
>
> 1. P gives only 8 J against a required 20 J. It is by far the strongest, but **strong is not tough**: strength does not tell you how much energy it absorbs before breaking.
> 2. Q: $9000/1500 + 11 = \$17$. R: $1500/1500 + 19 = \$20$. (P would have been $12.40, the cheapest.)
> 3. Q wins. $q^* = (9000 - 1500)/(19 - 11) = 937.5$, so R is cheaper up to 937 parts and Q from 938.
> 4. If colder service or batch testing shows Q below 20 J at the real temperature, Q is rejected. R wins if it still passes at that temperature.

### Boundary Conditions & Failure Modes

**The list is incomplete.** Passing means "not rejected by these tests", not "proven safe". A completed checklist cannot test a requirement nobody wrote down, such as corrosion by cleaning chemicals.

**The values are for the wrong condition.** Screen welds with welded-joint values, printed parts in their build direction and surface state, and castings with realistic porosity.

**The cost line has steps.** A mould or pattern that wears out adds another fixed cost. Extra machines add capacity, but do not by themselves lower cost per part.

**Volume is assumed to rescue every process.** It does not. Printing has little tooling cost to spread, and each part still needs its machine time. At 10,000 levers, D costs $90.05 and B costs $14.60. Injection moulding, by contrast, spreads an expensive mould over many fast cycles.

**One route beats another on both $F$ and $v$.** There is no positive crossover; the route with both lower costs is cheaper at every quantity.

**The costs are nearly tied.** If the gap is smaller than the uncertainty in the quotes, call it a tie. Decide using a stated reason such as lead time or risk of design change.

**Nothing survives.** Redesign (for example, use a smoother transition to reduce stress concentration), or justify a changed requirement openly. Never relax one silently to rescue a favourite.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: a fluid manifold  
> You need 30 metal manifolds (blocks that distribute fluid), each with **curved internal channels**. Required fatigue strength is 120 MPa. All routes meet the sealing-face tolerance and flaw-inspection requirements.
>
| Route | Fatigue strength | $F$ | $v$ |
| --- | --- | --- | --- |
| X: machined from a solid block | 260 MPa | $500 | $40 |
| Y: printed, pressed and face-machined | 180 MPa | $800 | $220 |
| Z: cast with a disposable core, then machined | 140 MPa | $12,000 | $60 |
>
> Give the verdict and two flip conditions.

> [!check]- Answer & Why  
> **Screen:** X is rejected on geometry. Cutting tools cannot make these curved channels inside one solid block. Its strength and low price do not matter.
>
> **Cost:** Y is $800/30 + 220 = \$246.67$. Z is $12000/30 + 60 = \$460$.
>
> **Verdict:** Y.
>
> **Flip 1, quantity:** $q^* = (12000 - 800)/(220 - 60) = 70$. They tie at 70, and Z wins above it.
>
> **Flip 2, limit:** if required fatigue strength rises above 140 MPa, Z fails, so Y stays the choice at any quantity. Above 180 MPa, Y fails too; X still cannot make the shape, so you must redesign or find another route.

> [!question] Transfer: the cheaper bracket that cracked  
> A team replaced a machined bracket with a welded one to save money. Nominal stress at the critical spot is 40 MPa, and the required margin is 1.5.
>
> - The team screened the weld using the **steel plate's** fatigue strength of 200 MPa.
> - The **welded joint's** fatigue strength is 55 MPa. This already includes the effect of the weld toe (where weld meets plate).
> - The machined design had a stress concentration factor of 2.0 and fatigue strength of 200 MPa.
> - The weld passed a visual check when new. Months later it broke. Curved ridge lines spread from the weld toe across most of the surface, ending in a rough patch.
>
> What happened, where did the procedure fail, and what flip condition should have been recorded?

> [!check]- Answer & Why  
> **Mechanism:** the ridge lines point to fatigue, with a crack starting at the toe and growing in steps. The rough patch is consistent with the final sudden fracture.
>
> **Screen error:** the joint needs $40 \times 1.5 = 60$ MPa but has 55 MPa, so it fails. Do not apply a toe concentration factor again, because the joint value includes it. The machined design needs $40 \times 2.0 \times 1.5 = 120$ MPa and has 200 MPa, so it passes.
>
> **Cause versus trigger:** the likely root cause is that a plate value was used to approve a welded joint. The trigger was the last load on the weakened section. A visual check at delivery could not show that the joint would survive repeated loading.
>
> **Still to confirm:** examine the origin for a starting flaw and measure the actual service stress.
>
> **Flip condition:** welding can pass this fatigue test only if the stress at the toe is no more than $55/1.5 \approx 36.7$ MPa, or if a changed and tested joint reaches at least 60 MPa at 40 MPa stress. Then screen the other must-meets and compare costs again.

### Retention Anchors

**Decision triggers**

- "Which process should we use?" → write the must-meets before reading prices.
- "It's cheaper if we switch" → screen the new route in its delivered condition.
- "The forecast is about $q$" → calculate the crossover and see how close it is.

**Invariants**

- A failed must-meet cannot be bought back with savings.
- Cost ranking applies only to survivors, at a stated quantity.
- A complete verdict has a choice, reasons and flip conditions.

**Error traps**

- Picking the lowest unit cost before screening.
- Treating the strongest material as the toughest.
- Expecting printing costs to fall with volume the way moulding costs do.
- Reading "passed our list" as "cannot fail".
