## Chains that break: uptime and effectiveness

### Advance Organizer

A chip-packaging line has a row of automated machines. Each machine's report says it runs 90% to 99% of the time. At the end of the shift, the line has shipped only about 73% of what the plan promised. Nobody lied. The losses **stacked**.

**Goal:** Given the figures for each machine, you will be able to:

1. predict how often the whole line runs,
2. work out how much of its time produced good parts, and
3. estimate what a waiting spot or a hand-operated backup would win back.

**Refreshers**

- **Chances that multiply (ch00.it04):** if independent events must *all* happen, multiply their chances.
- **Bottlenecks and queues (ch07.it02):** the slowest step caps the line's pace, and work waits in front of it.

**When this applies:** work passes through several **stations** (places where one step is done) in a fixed order, and each station sometimes stops.

> [!question] Entry Prediction  
> Ten stations stand in a row. Each is up (able to work) 99% of the time. They stop independently, and there is nowhere to store parts between them. How often is the **line** running: about 99%, about 95%, or about 90%?

> [!check]- Answer & Why  
> **About 90%.** With no storage, the line runs only when station 1 **and** station 2 **and** all the others are up:
>
> $$
> 0.99^{10} \approx 0.904
> $$
>
> The tempting answer, 99%, describes one station. Each extra station adds another way for the whole line to stop.

### Conceptual Why + Worked Example

#### Idea 1: Uptime of stations in series

**In series** means one after another, so every part must visit every station. With no storage between them, one stopped station stops them all. The stations before it have nowhere to put parts, and the stations after it receive none.

$$
\text{line uptime} = u_1 \times u_2 \times \dots \times u_n
$$

Here $u$ is each station's **uptime**, written as a fraction of planned time.

You have seen this shape before. In the tiny-squares yield model (ch01.it03), a die worked only if **every** square escaped a killer defect. In stacked packaging (ch04.it04), a part survived only if **every** assembly step succeeded.

There is one important difference. A failed assembly step can scrap a part for good. A stopped station loses **time**, and some of that time can be protected.

#### Idea 2: Overall equipment effectiveness

A machine can lose output in three ways: it stops, it runs slowly, or it makes bad parts. **Overall equipment effectiveness (OEE)** captures all three.

| Factor | Question it answers | Calculation |
| --- | --- | --- |
| Uptime | Was it running? | running time ÷ planned time |
| Speed | When running, was it fast? | actual output ÷ output at ideal speed |
| Quality | Were the parts good? | good parts ÷ all parts made |

$$
\text{OEE} = \text{uptime} \times \text{speed} \times \text{quality}
$$

**One machine first.** A die-attach machine glues each die onto its base. It is planned for 600 minutes and its ideal speed is 10 parts per minute. It stops for 60 minutes, makes 4,860 parts, and 243 of them are bad.

| Step | Calculation | Why |
| --- | --- | --- |
| Uptime | $540 / 600 = 0.90$ | Only 540 minutes were running time |
| Speed | $4860 / 5400 = 0.90$ | 540 minutes at ideal speed would give 5,400 |
| Quality | $4617 / 4860 = 0.95$ | Only 4,617 parts were good |
| OEE | $0.90 \times 0.90 \times 0.95 = 0.7695$ | About 77% |

Check it directly: the ideal shift makes $10 \times 600 = 6000$ parts, and $4617 / 6000 = 0.7695$. The multiplication works because each factor takes its share of what the previous one left.

**Where one shift's 600 minutes went (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 175" role="img" aria-label="A 600 minute bar split into 461.7 minutes of good output, 24.3 minutes on bad units, 54 minutes lost to slow running and 60 minutes stopped">  
<title>Lost-time breakdown (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="175" rx="8" fill="`#ffffff`" />  
<rect x="20" y="60" width="461.7" height="50" fill="`#9fd3a8`" />  
<rect x="481.7" y="60" width="24.3" height="50" fill="`#e88a8a`" />  
<rect x="506" y="60" width="54" height="50" fill="`#f3cf7a`" />  
<rect x="560" y="60" width="60" height="50" fill="`#b9bec6`" />  
<text x="250" y="90" text-anchor="middle" font-size="14" fill="`#1d1d1d`">Good output: 461.7 min</text>  
<line x1="494" y1="42" x2="494" y2="60" stroke="`#444444`" />  
<text x="500" y="35" text-anchor="end" font-size="12" fill="`#1d1d1d`">Bad units: 24.3 min</text>  
<line x1="590" y1="42" x2="590" y2="60" stroke="`#444444`" />  
<text x="620" y="35" text-anchor="end" font-size="12" fill="`#1d1d1d`">Stopped: 60 min</text>  
<line x1="533" y1="110" x2="533" y2="126" stroke="`#444444`" />  
<text x="533" y="140" text-anchor="middle" font-size="12" fill="`#1d1d1d`">Slow running: 54 min</text>  
<text x="320" y="164" text-anchor="middle" font-size="13" fill="`#1d1d1d`">Planned time: 600 min</text>  
</svg>

OEE is the green share of the bar: $461.7 / 600 \approx 77\%$.

#### Worked example, part A: the whole line

A packaging line has four stations, each with an ideal speed of 100 parts per hour. It is planned for 10 hours, so a perfect shift gives 1,000 parts.

| Station | Job | Uptime | Good fraction |
| --- | --- | --- | --- |
| Dice | cuts the wafer into dies | 0.95 | 1.00 |
| Attach | glues each die to its base | 0.90 | 0.98 |
| Bond | connects fine wires | 0.96 | 0.97 |
| Mold | seals the part in plastic | 0.99 | 1.00 |

While running, the line actually moves 95 parts per hour.

**Step 1. Multiply the uptimes,** because any one stop halts the line.

$$
0.95 \times 0.90 \times 0.96 \times 0.99 \approx 0.813
$$

**Step 2. Find the speed factor.** The line's pace is shared, so count it once: $95 / 100 = 0.95$.

**Step 3. Multiply the good fractions,** because a good part must pass every station: $0.98 \times 0.97 \approx 0.951$.

**Step 4. Combine,** carrying unrounded values in your calculator.

$$
0.8126 \times 0.95 \times 0.9506 \approx 0.734
$$

The line ships about **734 good parts**, not 1,000.

Mold could report 99% if its scorecard counted only its own breakdowns. That says almost nothing about what the **line** ships. A high score at one machine does not mean high line output.

#### Idea 3: Buffers between stations

A **buffer** is a waiting spot that holds partly finished parts between two stations.

- If the station **before** it stops, the station after keeps working from the stored parts, until the buffer is empty.
- If the station **after** it stops, the station before keeps filling it, until the buffer is full.

```mermaid
flowchart LR
    D["Dice 0.95"] --> A["Attach 0.90"]
    A --> Q[("Buffer")]
    Q --> B["Bond 0.96"]
    B --> M["Mold 0.99"]
    H["Hand backup, half speed"] -. "used when Attach stops" .-> Q
```

#### Worked example, part B: what can a buffer recover?

**Step 5. Split the line at the buffer** and multiply within each side.

- Before: $0.95 \times 0.90 = 0.855$
- After: $0.96 \times 0.99 \approx 0.950$

**Step 6. Take the weaker side.** A very large buffer, never empty or full when needed, lets each side ride through the other's stops. The line still cannot beat its weaker side.

$$
1000 \times 0.855 \times 0.95 \times 0.9506 \approx 772
$$

A real, limited buffer lands **between 734 and 772**. With buffers like this between *every* pair of stations, the ceiling is set by the worst single station, 0.90, giving about **813**.

**How long does it cover?** A buffer holding 24 parts feeds a 95-per-hour line for $24/95$ hours, about 15 minutes. By Little's law, keeping those 24 parts waiting also adds about 15 minutes to each part's trip through the line.

#### Worked example, part C: what can a hand backup recover?

A **manual bypass** is a slower, hand-operated way to do a stopped station's job. Suppose a technician can do Attach at half speed, starting at once, with the same quality.

**Step 7. Credit the station with the work the backup does.** Attach is down 10% of the time, and the backup recovers half of that.

$$
0.90 + 0.10 \times 0.5 = 0.95
$$

**Step 8. Multiply again,** this time without the buffer.

$$
0.95 \times 0.95 \times 0.96 \times 0.99 \approx 0.858
$$

$$
1000 \times 0.858 \times 0.95 \times 0.9506 \approx 775
$$

The backup adds about **41 parts**. A similar half-speed backup at Mold would add only about 4, because Mold is rarely down.

So removing every manual option is not automatically an improvement. A less automated line with a working backup can ship more than a fully automated line without one.

### Faded Example

> [!question] Fill in the missing steps  
> Five stations in a row have uptimes of **0.98, 0.95, 0.90, 0.95, 0.98**. A perfect shift gives 1,000 parts. The line's speed factor is 0.90 and its overall good fraction is 0.96.
>
> 1. *(Given)* Speed × quality $= 0.90 \times 0.96 = 0.864$
> 2. Line uptime with no buffers = ______
> 3. Good parts shipped = ______
> 4. Best place for **one** buffer = ______, with a ceiling of ______ parts
> 5. Good parts with no buffer, but a backup at the 0.90 station running at 40% speed = ______

> [!check]- Answer & Why  
> **2.** $0.98 \times 0.95 \times 0.90 \times 0.95 \times 0.98 \approx 0.780$. Any one stop halts the line.
>
> **3.** $1000 \times 0.780 \times 0.864 \approx 674$.
>
> **4.** Put it **directly before or directly after the 0.90 station**. Either way, one side is $0.98 \times 0.95 \times 0.90 \approx 0.838$ and the other is $0.931$. The weaker side, 0.838, gives a ceiling of about **724**. A buffer after station 1 would leave a weaker side of only about 0.796.
>
> **5.** The station becomes $0.90 + 0.10 \times 0.40 = 0.94$. Line uptime is then about 0.815, giving about **704** parts.

### Boundary Conditions & Failure Modes

#### When multiplying uptimes misleads

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| All stations share one power or air supply | Their stops are not independent | Count the shared supply **once**, then multiply the separate station faults |
| Machines cannot break while standing idle | The product is a little too low (ten at 99% give about 90.8%, not 90.4%) | Treat the product as a close, slightly cautious estimate |
| Buffers exist | The product is too low | It becomes the floor; the weakest segment sets the ceiling |

A **digital twin** (a model updated with live data) does not rescue a wrong assumption. If the model leaves out the shared air supply, fresh data may retune its numbers, but the missing mechanism stays missing.

#### When buffers and backups disappoint

- **Long stops:** a 15-minute buffer cannot hide a two-hour repair.
- **No spare speed:** after a buffer drains, refilling it is slow unless the station feeding it can outpace the one drawing from it.
- **Hidden defects:** more parts wait between a faulty step and the check that catches it, so more bad parts may pile up first.
- **Slow or poorer backup:** start-up delay and extra rejects reduce the gain, so include both.

#### When OEE misleads

Running a non-bottleneck station flat out can raise its own OEE while only growing the queue ahead of the bottleneck. OEE also depends on what counts as "planned time" and "ideal speed". Before comparing two OEE claims, check that both use the same baseline.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A station is planned for 480 minutes and stops for 80. Its ideal speed is 5 parts per minute. It makes 1,800 parts, of which 1,710 are good.
>
> a) Find its uptime, speed factor, quality and OEE.
>
> b) It sits in a line with two other stations, with uptimes of 0.90 and 0.96, and no buffers. All three have the same ideal speed, stops are independent, the line runs at 90% speed, and only the first station makes bad parts. How many good parts ship?
>
> c) At most, how many more could large buffers recover?

> [!check]- Answer & Why  
> **a)** Uptime $= 400/480 \approx 0.833$. Speed $= 1800/2000 = 0.90$. Quality $= 1710/1800 = 0.95$. OEE $= 1710/2400 = 0.7125$, or about **71%**.
>
> **b)** Line uptime $= 0.833 \times 0.90 \times 0.96 = 0.72$. Good parts $= 2400 \times 0.72 \times 0.90 \times 0.95 \approx$ **1,477**.
>
> **c)** The worst station sets the ceiling: $2400 \times 0.833 \times 0.90 \times 0.95 = 1710$. Buffers recover at most about **233** parts. They cannot repair the slow running or the bad parts.

> [!question] Transfer: judge an automation pitch  
> "Our fully automated cell has 20 robot steps in a row, each with 99.5% uptime, so the cell is 99.5% reliable. We removed the manual stations and buffers to cut work in progress. Our digital twin confirms the figure."
>
> All 20 robots also depend on one vacuum pump that is up 98% of the time, separately from the robots' own faults. What is wrong, what uptime do you predict, and what would you ask for?

> [!check]- Answer & Why  
> **The error:** 99.5% describes one robot, not twenty in series.
>
> $$
> 0.995^{20} \approx 0.905
> $$
>
> Including the shared pump **once**:
>
> $$
> 0.905 \times 0.98 \approx 0.887
> $$
>
> That is about **89% line uptime**, before any speed or quality losses.
>
> **The trade-off:** removing buffers does cut work in progress and time through the line. It also removes protection against stops.
>
> **A possible fix:** one very large buffer after step 10 would raise the ceiling on the robot part from about 0.905 to $0.995^{10} \approx 0.951$. It cannot protect against a pump failure that stops both halves.
>
> **The twin:** agreement with its own assumptions is not evidence. Ask for measured line uptime, speed and quality in volume production, a record of simultaneous stops, and the plan for when a step or the pump fails.

### Retention Anchors

**Decision triggers**

- "Each machine is X% reliable": ask **how many are in series**, then multiply.
- "Our machine scores high on OEE": ask what the **line** ships and where the bottleneck is.
- "We removed buffers or manual backups": ask what happens during a stop.

**Invariants**

- OEE = uptime × speed × quality = good output ÷ ideal output in planned time.
- With independent stops and no buffers, line uptime is the product of station uptimes.
- Buffers can raise output toward the weakest segment's limit, never beyond it.
- A bypass raises a station's effective uptime by (downtime fraction × bypass speed fraction).

**Error traps**

- Quoting one station's uptime as the line's uptime.
- Averaging uptimes instead of multiplying them.
- Multiplying a shared failure once for every station it stops.
- Assuming a buffer is free: it adds work in progress and waiting time.
