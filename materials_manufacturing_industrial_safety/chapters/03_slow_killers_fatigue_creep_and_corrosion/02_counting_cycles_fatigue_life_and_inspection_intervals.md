## Counting Cycles: Fatigue Life and Inspection Intervals

### Advance Organizer

On 28 April 1988, a large piece of the upper cabin of Aloha Airlines Flight 243, a Boeing 737, tore away in flight. A flight attendant was swept out and killed. The aircraft had been pressurized and depressurized **89,680 times**. It had a maintenance program, but that program failed to find the fatigue damage along a riveted joint.

Two questions would have mattered, and they are the goal of this unit:

1. **How many load repeats can this part take before a crack breaks it?**
2. **If a crack may be growing, how often must someone look for it?**

**What you already have:**

- **Reading a curve:** you can go from a value on one axis, across to the line, and down to the other axis.
- **Critical crack size:** a crack that reaches this length runs suddenly, because the energy released can pay for further crack growth.
- **Fatigue:** repeated loading starts a crack, grows it step by step, and ends in sudden fracture.

**Use this procedure when** a load repeats: a shaft turning, a cabin pressurizing, a press stroking, a truck crossing a bridge.

> [!question] Entry Prediction  
> A steel rod and an aluminum rod are each pushed and pulled in a lab, each at its own stress level. Both are still unbroken after 1,000,000 repeats. Can you promise that either one will survive 100,000,000? Write down your answer and your reason.

> [!check]- Answer & Why  
> Not from that information alone. Many steels, tested smooth in dry air, reach a stress level below which more repeats no longer break them. Aluminum alloys generally do not: the stress they can survive keeps falling as the repeats add up. So the steel rod *might* be safe, if its stress is below that level and service matches the test. The aluminum rod has no such promise. "It has not broken yet" is not the same as "it cannot break."

### Conceptual Why + Worked Example

#### The S–N curve: a record of broken test pieces

A **cycle** is one full repeat of a load: up, down, and back. The **stress amplitude** $S$ is half of the total swing. If stress swings between $+170$ and $-170$ MPa (pull, then push), then $S = 170$ MPa.

To build an **S–N curve**, a lab cycles many **specimens** (small, standard test pieces) at different amplitudes and records $N$, the number of cycles each one survives. A specimen still unbroken when the test is stopped is called a **runout**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 340" width="100%" role="img" aria-label="(svg_diagram) S-N curves: the steel curve flattens at 240 MPa while the aluminum curve keeps falling" fill="currentColor" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) S–N curves for an illustrative steel and aluminum alloy</title>  
<g stroke="currentColor" stroke-opacity="0.2">  
<path d="M70 234H550M70 178H550M70 122H550M70 66H550M190 40V290M310 40V290M430 40V290M550 40V290" />  
</g>  
<path d="M70 40V290H550" fill="none" stroke="currentColor" stroke-width="1.5" />  
<polyline points="70,55 190,111 310,156 430,156 550,156" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<polyline points="70,122 190,167 310,195 430,217 550,231" fill="none" stroke="`#f97316`" stroke-width="3" stroke-dasharray="8 4" />  
<text x="62" y="294" text-anchor="end">0</text>  
<text x="62" y="238" text-anchor="end">100</text>  
<text x="62" y="182" text-anchor="end">200</text>  
<text x="62" y="126" text-anchor="end">300</text>  
<text x="62" y="70" text-anchor="end">400</text>  
<text x="70" y="308" text-anchor="middle">10⁴</text>  
<text x="190" y="308" text-anchor="middle">10⁵</text>  
<text x="310" y="308" text-anchor="middle">10⁶</text>  
<text x="430" y="308" text-anchor="middle">10⁷</text>  
<text x="550" y="308" text-anchor="middle">10⁸</text>  
<text x="310" y="330" text-anchor="middle">Cycles to failure, N (each gridline is ×10)</text>  
<text x="20" y="28">Stress amplitude S (MPa)</text>  
<text x="420" y="146">Steel: levels off at 240</text>  
<text x="400" y="254">Aluminum: keeps falling</text>  
</svg>

The same values as a table. They are **illustrative teaching numbers, not design data**.

| Cycles to failure $N$ | Steel $S$ (MPa) | Aluminum alloy $S$ (MPa) |
| --- | --- | --- |
| $10^4$ | 420 | 300 |
| $10^5$ | 320 | 220 |
| $10^6$ | 240 | 170 |
| $10^7$ | 240 | 130 |
| $10^8$ | 240 | 105 |

#### The endurance limit: a plateau some materials have

The flat part of the steel curve is its **endurance limit**: a stress amplitude below which specimens do not fail by fatigue, however long the test runs (in practice, tens of millions of cycles or so).

**"Every metal has a safe stress below which it never fatigues" is false.** Aluminum alloys, and many other non-steel metals, generally have no true plateau. For them you can only quote a strength *at a stated life*, such as "130 MPa at $10^7$ cycles."

Even the steel plateau is conditional. It is measured on smooth specimens in benign surroundings (dry air, room temperature) under steady, even cycling.

#### Why a damaged-or-not count is not enough

An S–N curve starts from a good specimen. A real part may already carry a flaw from manufacture or rough handling, so its remaining life can be far shorter. That gives two different tools:

| Approach | Assumption | Action |
| --- | --- | --- |
| **Safe life** | The part starts without a significant crack | Retire it before the S–N life is used up |
| **Damage tolerance** | A crack may already be there | Inspect often enough to catch it before it is critical |

A **damage-tolerant inspection interval** is the time between inspections, set shorter than the time a crack takes to grow from **detectable** (the smallest size your method reliably finds) to **critical**.

```mermaid
flowchart TD
    A["Local amplitude = stress concentration factor × average amplitude"] --> B{"Does the curve match material, surface and surroundings?"}
    B -- No --> C["Get matching test data first"]
    B -- Yes --> D{"Below a proven endurance limit?"}
    D -- Yes --> E["No finite life predicted for an unflawed part"]
    D -- No --> F["Read N, divide by scatter factor, convert to time"]
    E --> G{"Could a crack still be present?"}
    F --> G
    G -- "Yes, and it can be inspected" --> H["Interval = growth time from detectable to critical ÷ 2 or more"]
    G -- "Yes, but it cannot be inspected" --> I["Redesign, or prove and retire conservatively"]
    G -- "Ruled out with evidence" --> J["Safe life applies"]
```

#### Worked Example A: life of a bracket with a hole

An aluminum bracket carries an average stress amplitude of 85 MPa, swinging equally in pull and push. A hole gives a stress concentration factor of 2.0. It sees 500 cycles per day.

**Step 1: Find the stress where the crack will start.**

$$
S_{\text{local}} = 2.0 \times 85 = 170 \text{ MPa}
$$

*Why:* cracks start at the peak, not at the average. (Applying the full factor is a cautious simplification.)

**Step 2: Check that the curve fits, then read it.** Assume matching surface and dry air. At 170 MPa, the aluminum curve gives $N = 10^6$ cycles.

*Why:* using a steel curve, or a polished-specimen curve for a rough part, answers a question about a different object.

**Step 3: Allow for scatter.** Identical specimens can differ in life several-fold, and a curve drawn through the middle of the results means about half fail *earlier*. So divide the life by a **scatter factor**, here 4.

$$
N_{\text{safe}} = \frac{1{,}000{,}000}{4} = 250{,}000 \text{ cycles}
$$

**Step 4: Convert cycles to calendar time.**

$$
\frac{250{,}000}{500} = 500 \text{ days (about 16 months)}
$$

*Why:* fatigue counts cycles, but maintenance staff work from calendars. If usage doubles, the days halve.

**Compare steel:** 170 MPa is below the 240 MPa plateau, so the curve predicts no fatigue failure *under the test conditions*.

#### Worked Example B: setting the inspection interval

A different part is loaded 300 times per day. The inspection method reliably finds cracks of 2 mm. The critical size is 20 mm. Crack-growth testing gives:

| Crack grows | Cycles taken |
| --- | --- |
| 2 → 5 mm | 30,000 |
| 5 → 10 mm | 18,000 |
| 10 → 20 mm | 12,000 |

**Step 1: Add the growth time from detectable to critical.**

$$
N_{\text{grow}} = 30{,}000 + 18{,}000 + 12{,}000 = 60{,}000 \text{ cycles}
$$

*Why:* only this window is useful. Before it, the method cannot see the crack. After it, the part has broken.

**Step 2: Divide by the number of chances you want, at least 2.**

$$
I = \frac{60{,}000}{2} = 30{,}000 \text{ cycles}
$$

*Why:* wherever the schedule happens to fall, two inspections land inside the window. If the first misses the crack, there is another.

**Step 3: Convert.** $30{,}000 / 300 = 100$ days.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 320" width="100%" role="img" aria-label="(svg_diagram) Crack length rising ever faster from detectable to critical, with two inspections inside that window" fill="currentColor" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Two inspections inside the crack growth window</title>  
<path d="M70 25V260H565" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M70 40H550M70 238H550" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<path d="M70 238C160 232 250 220 310 205C370 190 420 175 454 150C500 115 530 80 550 40" fill="none" stroke="`#ef4444`" stroke-width="3" />  
<path d="M166 260V70M406 260V70" stroke="`#3b82f6`" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="166" cy="229" r="5" />  
<circle cx="406" cy="176" r="5" />  
<text x="80" y="34">Critical: 20 mm</text>  
<text x="200" y="253">Detectable: 2 mm</text>  
<text x="166" y="62" text-anchor="middle">Inspection 1</text>  
<text x="406" y="62" text-anchor="middle">Inspection 2</text>  
<text x="70" y="278" text-anchor="middle">0</text>  
<text x="310" y="278" text-anchor="middle">30,000</text>  
<text x="550" y="278" text-anchor="middle">60,000</text>  
<text x="310" y="302" text-anchor="middle">Cycles since crack became detectable</text>  
<text x="20" y="18">Crack length</text>  
</svg>

Notice the shape. The crack spends **half the window** getting from 2 to 5 mm, then speeds up. Halfway in length is nowhere near halfway in time.

### Faded Example

A steel shaft with a groove has an average stress amplitude of 160 MPa (equal pull and push) and a stress concentration factor of 2.0. It sees 50 cycles per day. Use a scatter factor of 4 and the steel curve.

Cracks of 3 mm are reliably detectable, and 15 mm is critical. Growth takes 14,000 cycles from 3 to 6 mm, 7,000 from 6 to 10 mm, and 3,000 from 10 to 15 mm.

> [!question] Fill the missing steps
>
> 1. Local amplitude: $2.0 \times 160 = 320$ MPa *(done for you)*
> 2. Life $N$ from the curve: ______
> 3. Safe life in days: ______
> 4. Stress concentration factor that puts the local stress 20% below the endurance limit: ______
> 5. With the original groove, inspection interval in days for two chances: ______
> 6. Interval if the method only reliably finds 6 mm cracks: ______

> [!check]- Answer & Why  
> 2. $N = 10^5$ cycles. 320 MPa is above the 240 MPa limit, so life is finite even though the material is steel.  
> 3. $100{,}000 / 4 = 25{,}000$ cycles, and $25{,}000 / 50 = 500$ days.  
> 4. Target stress is $0.8 \times 240 = 192$ MPa. Then $K \times 160 = 192$, so $K = 1.2$. A gentler groove can do what a change of material might not.  
> 5. Window $= 24{,}000$ cycles. Interval $= 12{,}000$ cycles $= 240$ days.  
> 6. Window $= 7{,}000 + 3{,}000 = 10{,}000$ cycles. Interval $= 5{,}000$ cycles $= 100$ days. A cruder method means **2.4 times as many inspections**, because it wastes the long, slow early growth.

### Boundary Conditions & Failure Modes

| What breaks the procedure | Why | What to do |
| --- | --- | --- |
| Rough surface, tool marks, sharp corners, weld flaws | Cracks start sooner than in a polished specimen | Use data for the real surface and joint |
| Salty, wet or chemically aggressive surroundings | The steel plateau can disappear | Do not rely on the dry-air limit |
| Occasional overloads or mixed amplitudes | Big cycles can start damage that smaller ones then extend | Count the whole load history |
| Steady pull added to the swing | A higher average stress usually shortens life | Use a curve for that average stress |
| Very high cycle counts, especially in high-strength steels | Failures can start at tiny internal flaws beyond the apparent plateau | Check test data out to the service life |
| Several small cracks in a row | They can link into one long crack | Do not analyze one crack in isolation |

#### "Use a stronger steel" can backfire

A stronger steel often has a higher S–N curve when smooth, but it is **not automatically tougher**. For the same crack shape, critical crack size scales with the **square** of fracture toughness and with the inverse square of stress.

So if the new steel has half the toughness at the same stress, its critical crack is **one quarter** as long. The window shrinks, and inspections must be checked again. If you also raise the working stress to "use the strength," the critical crack shrinks further.

#### A signed checklist is not a found crack

"Inspected ✓" helps only if the method can see the size assumed, at the hidden spot where cracks start, at a short enough interval. Two chances also do not guarantee detection: the same poor access or lighting can cause both misses.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the packaging-machine arm  
> An aluminum arm has an average stress amplitude of 65 MPa (equal pull and push) and a stress concentration factor of 2.0. It runs 20,000 cycles per day. Use the aluminum curve and a scatter factor of 4.
>
> Cracks of 1.5 mm are reliably detectable. Growth to the critical 12 mm takes 800,000 cycles.
>
> a) What is the safe life in days?  
> b) What inspection interval gives two chances?  
> c) A supervisor says: "The crack takes 40 days to become critical, so inspect every 40 days." Judge this.

> [!check]- Answer & Why  
> a) Local amplitude is $2.0 \times 65 = 130$ MPa, so $N = 10^7$. Safe life is $2.5 \times 10^6$ cycles, or **125 days**.
>
> b) $800{,}000 / 2 = 400{,}000$ cycles, or **20 days**.
>
> c) The arithmetic $800{,}000 / 20{,}000 = 40$ days is right, but the decision is not. It gives at best one chance, with no room for a missed crack, a late inspection or faster production. The inspection could also happen when the crack is barely below detectable, leaving the next one at the moment of failure.

> [!question] Transfer: the ferry ramp pin  
> A steel hinge pin on a ferry loading ramp is splashed with seawater. Its local stress amplitude is calculated as 200 MPa. A contractor writes: "Below the 240 MPa endurance limit, so no fatigue inspection is needed. For extra safety, fit a higher-strength steel and raise the load." Name the gaps and say what you would require.

> [!check]- Answer & Why
>
> - **Wrong conditions:** the 240 MPa limit is for smooth specimens in dry air. Seawater can remove the plateau, so "never fails" is unsupported.
> - **Unchecked load history:** docking shocks or heavy vehicles may exceed the calculated 200 MPa.
> - **Strength is not toughness:** a stronger pin under a higher load may have a much smaller critical crack and a shorter growth window.
> - **Require:** fatigue and crack-growth data for this steel in seawater, a method that can inspect the pin where cracks start (removing it if necessary), a critical size based on the largest expected load, and an interval of at most half the growth time. If the pin cannot be inspected, redesign it or set a justified, conservative replacement life.

### Retention Anchors

**Decision triggers**

- "The load repeats" → count cycles, not just peak load.
- "There is a hole, groove or weld" → work at the local stress.
- "A crack could be there" → ask for detectable size, critical size and growth time.

**Invariants**

- Interval $\le$ (growth time from detectable to critical) $\div$ 2.
- Many steels level off in benign conditions. Aluminum alloys generally do not.
- A curve is valid only for conditions like those it was tested in.

**Error traps**

- Treating a runout as proof of infinite life.
- Quoting an "endurance limit" for every metal.
- Treating half the crack length as half the time.
- Setting the interval equal to the growth time.
- Assuming stronger means tougher.
