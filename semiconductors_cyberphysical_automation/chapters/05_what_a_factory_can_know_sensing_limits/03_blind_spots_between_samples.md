## Blind spots between samples

### Advance Organizer

In old films, a wagon wheel sometimes seems to turn slowly backwards while the wagon rolls forwards. The camera only looks 24 times per second, and your brain joins the snapshots into the wrong motion. A factory computer reading a sensor can be fooled the same way.

**What you already have:**

- *Waves that add and cancel:* a wave's **phase** is where it is within its cycle, and waves a whole cycle apart are in the same position.
- *The heater that chased static:* readings carry noise, bias and drift, and a moving average reduces noise at the price of lag.

**What this unit solves:** even a sensor with no noise, bias or drift can mislead, because it looks only at certain moments and takes time to notice change.

Two terms first. **Frequency** is the number of cycles per second, measured in hertz (Hz). **Sampling rate** is the number of readings taken per second. A sampling rate of 10 per second means one reading every 0.1 s, and that gap is the **sample interval**.

> [!question] Entry Prediction  
> A vacuum pump beside a chip-making tool shakes at 9 Hz. A logger reads its position 10 times per second. What will the plot of readings show?
>
> (A) A fast 9 Hz shake, a bit jagged. (B) A smooth swing about once per second. (C) Random scatter.

> [!check]- Answer & Why  
> **(B).** Between two readings, the pump completes 0.9 of a cycle. That leaves it in the same position as if it had moved 0.1 of a cycle *backwards*. The logger cannot tell these apart, so it records a slow backward creep that completes one cycle per second.

---

### Concrete-to-Abstract Model

#### Step 1: Mark the sample points

The pump swings between +1 and −1 (in whatever distance unit the sensor reports). The first reading lands as it passes the middle, heading upward.

To find each reading, count the cycles completed ($9 \times t$), drop the whole cycles, and take the sine of what is left (one cycle = 360°).

| Time $t$ (s) | Cycles completed | Leftover fraction | Reading |
| --- | --- | --- | --- |
| 0.0 | 0.0 | 0.0 | 0.00 |
| 0.1 | 0.9 | 0.9 | −0.59 |
| 0.2 | 1.8 | 0.8 | −0.95 |
| 0.3 | 2.7 | 0.7 | −0.95 |
| 0.4 | 3.6 | 0.6 | −0.59 |
| 0.5 | 4.5 | 0.5 | 0.00 |

From 0.6 s to 1.0 s the same values return with positive signs, ending at zero.

#### Step 2: Join the dots

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" role="img">  
<title>A 9 Hz wave sampled 10 times per second looks like a 1 Hz wave (svg_diagram)</title>  
<line x1="60" y1="130" x2="660" y2="130" stroke="`#888888`" stroke-width="1" />  
<path d="M60 130 C74.2 23.3 79.1 23.3 93.3 130 S112.5 236.7 126.7 130 S145.8 23.3 160 130 S179.1 236.7 193.3 130 S212.5 23.3 226.7 130 S245.8 236.7 260 130 S279.1 23.3 293.3 130 S312.5 236.7 326.7 130 S345.8 23.3 360 130 S379.1 236.7 393.3 130 S412.5 23.3 426.7 130 S445.8 236.7 460 130 S479.1 23.3 493.3 130 S512.5 236.7 526.7 130 S545.8 23.3 560 130 S579.1 236.7 593.3 130 S612.5 23.3 626.7 130 S645.8 236.7 660 130" fill="none" stroke="`#888888`" stroke-width="1.5" />  
<path d="M60 130 C187.3 236.7 232.7 236.7 360 130 S532.7 23.3 660 130" fill="none" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 6" />  
<g fill="`#1c7ed6`">  
<circle cx="60" cy="130" r="6" /><circle cx="120" cy="177" r="6" /><circle cx="180" cy="206" r="6" /><circle cx="240" cy="206" r="6" /><circle cx="300" cy="177" r="6" /><circle cx="360" cy="130" r="6" /><circle cx="420" cy="83" r="6" /><circle cx="480" cy="54" r="6" /><circle cx="540" cy="54" r="6" /><circle cx="600" cy="83" r="6" /><circle cx="660" cy="130" r="6" />  
</g>  
<g fill="`#888888`" font-size="14" font-family="sans-serif">  
<text x="60" y="255" text-anchor="middle">0 s</text>  
<text x="360" y="255" text-anchor="middle">0.5 s</text>  
<text x="660" y="255" text-anchor="middle">1.0 s</text>  
<text x="60" y="280">Grey: real 9 Hz shake</text>  
<text x="280" y="280" fill="`#1c7ed6`">Dots: readings</text>  
<text x="450" y="280" fill="`#e8590c`">Dashed: false 1 Hz wave</text>  
</g>  
</svg>

Every dot lies on **both** curves. The logger receives only the dots.

#### Step 3: The rule

This is **aliasing**: a fast pattern appearing as a false slower one because it was sampled too rarely. It happens because whole cycles between readings leave no trace.

For a steady wave of true frequency $f$, read at a steady sampling rate $f_s$:

$$
f_{\text{seen}} = |f - k f_s|
$$

Here $k$ is the whole number that makes the result smallest. In words, find the distance from the true frequency to the nearest multiple of the sampling rate. For the pump, $|9 - 1 \times 10| = 1$ Hz.

To see a wave's true frequency, you need $f_s$ **greater than** $2f$, which means more than two readings per cycle.

---

### Sensors also take time to notice

Put a cold kitchen thermometer into hot water. The number climbs for several seconds before settling, although the water was hot the whole time.

**Sensor response time** is how long the output takes to catch up after the real value changes. In this unit it means the time to cover 90% of a sudden jump.

Suppose the real temperature jumps from 20 °C to 80 °C and the response time is 8 s. For a typical smoothly settling sensor:

- After 8 s, 10% of the 60 °C gap remains, so it reads 74 °C.
- After 16 s, 10% of *that* remains, so it reads 79.4 °C.

Datasheets do not all use 90%. Some quote the time to cover about 63%, which gives a smaller and better-looking number. Check the metric before comparing two sensors.

A slow sensor also shrinks fast swings, because the real value reverses before the output catches up. A calm-looking trace is therefore no proof of a calm machine.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: how old is the news?

A bath of hot chemical etches wafers. Its temperature suddenly jumps. How long before the computer can act?

- Sensor response time: 8 s
- Sample interval: 2 s
- Moving average: 5 readings
- Computing and sending: 0.5 s

```mermaid
flowchart TD
    A["Real temperature jumps"] -->|"sensor response time"| B["Sensor output has covered 90%"]
    B -->|"wait for next sample: up to 1 interval"| C["First up-to-date sample"]
    C -->|"N - 1 more intervals"| D["All N samples in the average are up to date"]
    D -->|"computing and sending"| E["Earliest moment anything can act"]
```

| Stage | Why it costs time | Worst case |
| --- | --- | --- |
| Sensor | Output must catch up | 8 s |
| Next sample | The change may just miss a reading | 2 s |
| Filter | 4 more readings must replace old values | $4 \times 2 = 8$ s |
| Computer | Processing and sending | 0.5 s |
| **Total** |  | **18.5 s** |

This is a cautious worst case for seeing at least 90% of the jump. A partial change shows up earlier.

If the hotter bath removes an extra 0.2 nm of material each second, then $18.5 \times 0.2 = 3.7$ nm of extra material is gone before any response can begin.

**Which fix helps?** Sampling every 0.1 s gives $8 + 0.1 + 0.4 + 0.5 = 9.0$ s. Sampling 100 times faster still gives about 8.5 s. After the first improvement, the sensor is the binding constraint.

#### Faded step 1: reading age

> [!question] Complete the budget  
> A gas pressure sensor has response time 0.2 s, sample interval 0.5 s, a 4-reading average and 0.1 s of computing.
>
> Total = 0.2 + ____ + ____ + 0.1 = ____ s
>
> Which saves more time: a sensor with response time 0.02 s, or a sample interval of 0.05 s?

> [!check]- Answer & Why  
> Total $= 0.2 + 0.5 + (3 \times 0.5) + 0.1 = 2.3$ s.
>
> - **Faster sensor:** $0.02 + 0.5 + 1.5 + 0.1 = 2.12$ s, saving 0.18 s.
> - **Faster sampling:** $0.2 + 0.05 + 0.15 + 0.1 = 0.50$ s, saving 1.8 s.
>
> Faster sampling wins because the interval is paid four times here: once waiting and three more times filling the average. Find the largest term before buying hardware.

#### Faded step 2: the false pattern

> [!question] Predict the trace  
> A fan shakes at 23 Hz and is read 10 times per second. Nearest multiple of 10 = ____, so the logger shows ____ Hz.

> [!check]- Answer & Why  
> The nearest multiple is 20, so the logger shows $|23 - 20| = 3$ Hz. Between readings the fan completes 2.3 cycles. The 2 whole cycles leave no trace, and only the extra 0.3 is visible.

#### Repair: "One reading per cycle is enough"

Read a 10 Hz shake 10 times per second. Every reading lands at the **same phase**, so you get the same number every time. A violently shaking machine plots as a flat line.

Exactly two readings per cycle can also fail: if both land at the middle crossings, every reading is zero. More than two is the bare minimum for frequency. To see the shape and peak size well, engineers commonly use several times that.

Averaging afterwards does not rescue you. The false 1 Hz readings are identical to readings from a real 1 Hz motion. A useful test is to **change the sampling rate**. At 12 readings per second, the 9 Hz pump appears at 3 Hz, while a real 1 Hz motion would stay at 1 Hz.

#### Repair: "The sensor shows what is happening now"

The screen shows what the sensor had registered at its last reading, after any filtering and sending. That number then sits unchanged, growing older, until the next one arrives. Read every value as a report about the past.

---

### Exit Check (Production & Transfer)

> [!question] 1. The mystery wobble  
> A vendor's system reads motor vibration 100 times per second and reports "a slow 4 Hz wobble, found by our AI." The motor is known to vibrate at 196 Hz.
>
> Explain what is probably happening, why analysing the saved readings cannot settle it, and what test you would run.

> [!check]- Answer & Why  
> The nearest multiple of 100 to 196 is 200, so 196 Hz appears as 4 Hz. The motor completes 1.96 cycles between readings, which looks like a small 0.04-cycle step backwards.
>
> The saved readings match those of a 4 Hz motion with the matching phase, so software has no information to separate them.
>
> Change the rate to 90 per second. A 196 Hz shake would then appear at $|196 - 180| = 16$ Hz, while a real 4 Hz wobble would remain at 4 Hz. To capture 196 Hz properly, sample above 392 per second, preferably several times higher, with a sensor fast enough to follow it.

> [!question] 2. The instant-reaction pitch  
> "We read coolant temperature every 10 ms, so our automation reacts within 10 ms." The sensor's response time is 3 s, the system averages 20 readings, and computing takes 50 ms. Evaluate the claim and name the upgrade that matters.

> [!check]- Answer & Why  
> Worst case: $3 + 0.01 + (19 \times 0.01) + 0.05 = 3.25$ s, which is 325 times the claimed 10 ms. The claim treats the sample interval as the whole delay.
>
> The sensor dominates, so a faster-responding sensor is the upgrade that matters. At 0.5 s response time, the total falls to 0.75 s. Faster sampling or computing could remove at most 0.25 s from the original system.

---

### Retention Anchors

**Core primitives**

- **Sampling rate:** readings per second.
- **Aliasing:** a fast pattern disguised as a slow one.
- **Sensor response time:** how long the output takes to catch up with a change.

**Causal edges**

- Too few readings → whole cycles vanish between them → a false slow pattern or a flat line.
- Response time + sample wait + filter filling + computing → the age of information before action.
- Faster sampling shortens only the parts that depend on the sample interval.

**Boundary conditions**

- The aliasing formula assumes a steady wave and evenly spaced readings. A real signal can mix several frequencies, and each can alias separately.
- To stop a fast shake from disguising itself, either sample fast enough or smooth the electrical signal **before** it is sampled. Smoothing removes the fast detail rather than revealing it.
- A computer model of a machine (often sold as a "digital twin") fed with aliased readings inherits the false pattern. More automation acting on old readings is still acting on the past.
