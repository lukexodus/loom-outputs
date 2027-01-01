## The heater that chased static

### Advance Organizer

So far this course has asked what a factory can **make**: how small it can print, how many dies work, and how chips are packaged. Chapter 5 asks what a factory can **know**.

An automatic machine never touches the truth directly. It acts on **readings**, the numbers its sensors report. Consider a hot plate that bakes the light-sensitive resist on a wafer. The bake temperature affects the width of the printed features. If the plate runs a few degrees off, dies can fail and yield can fall, while the control screen still shows the requested temperature.

To see how, we will use something simpler: an oven, a thermometer and an automatic heater.

> [!question] Entry Prediction  
> An oven is being held perfectly steady. Two thermometers inside it report, once an hour:
>
> - **A:** 182, 177, 181, 179, 178, 183
> - **B:** 185.02, 184.98, 185.01, 184.99, 185.00, 185.00
>
> You must connect one to an automatic heater set to 180 °C. Which do you pick, and what real temperature do you expect? Commit to an answer before opening.

> [!check]- Answer & Why  
> Many people pick **B** because it is calm and shows two decimals.
>
> Now add one fact: a trusted thermometer, already checked against known temperatures, showed **180.0 °C** the whole time. A jumps around the truth. B sits very consistently 5 °C above it.
>
> A heater using B would make B read 180, so the real oven would be at **175 °C**. Calmness told you B repeats itself. It did not tell you B is right.

### Intuition to Formalism

#### Concrete: three thermometers, one steady oven

Add a third thermometer, C, to the same oven. The trusted thermometer reads 180.0 °C at every hour.

| Hour | A (°C) | B (°C) | C (°C) |
| --- | --- | --- | --- |
| 0 | 182 | 185.02 | 180.0 |
| 1 | 177 | 184.98 | 180.5 |
| 2 | 181 | 185.01 | 181.0 |
| 3 | 179 | 184.99 | 181.5 |
| 4 | 178 | 185.00 | 182.0 |
| 5 | 183 | 185.00 | 182.5 |
| **Average** | **180.00** | **185.00** | **181.25** |

The oven did not change, so every change or gap in these columns comes from the measuring.

- **A has noise:** random scatter from one reading to the next, high or low with no usable pattern.
- **B has bias:** a constant offset, the same direction and about the same size every time.
- **C has drift:** an offset that slowly wanders as time passes. Here it climbs 0.5 °C per hour.

B also has a little noise (the last decimal flickers). One sensor can have all three faults at once.

#### Representational: the dartboard picture

Think of each reading as a dart and the true temperature as the bullseye. Noise is **scattered but centered**. Bias is **tight but off-center**. Drift is a cluster that **slowly moves**.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Three dartboards with thermometers. First: darts scattered evenly around the center. Second: a tight cluster away from the center. Third: a cluster that starts at the center and gradually moves away over time.](Attachments/ch05_it01_v1.webp)
*Noise scatters, bias shifts, drift moves the shift over time.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

**What maps:** bullseye to true temperature, one dart to one reading, distance from the bullseye to how wrong that reading is.

**Where the picture breaks:** a dart player can see the bullseye. A thermometer screen shows only the darts, never the bullseye. Also, darts can miss in any direction, while a temperature can only be too high or too low.

#### Abstract: the invariant rule

$$
\text{reading} = \text{truth} + \underbrace{b}_{\text{bias}} + \underbrace{d(t)}_{\text{drift}} + \underbrace{n}_{\text{noise}}
$$

- $b$ is the offset at the first check.
- $d(t)$ is how much the offset has changed $t$ hours later, so $d(0)=0$. For steady drift, $d(t) = r\,t$, where $r$ is the change per hour. Real drift can also speed up, slow down or reverse.
- $n$ is different at every reading and averages out near zero. Any part that does not average out belongs to $b$ or $d(t)$.

Suppose the heater keeps the reading hovering at the dial setting $S$, and we ignore noise for a moment. Then:

$$
\text{truth} = S - b - d(t)
$$

**The heater removes the gap between the reading and the dial. It cannot remove the gap between the reading and the truth.**

#### Worked example: diagnose thermometer D

The oven is steady, and the trusted thermometer reads 200.0 °C.

| Time | D's readings (°C) |
| --- | --- |
| Hour 0 | 203.5, 202.5, 203.0 |
| Hour 4 | 205.5, 204.5, 205.0 |

1. **Noise: look within one short batch.** Readings differ by up to 0.5 °C from their batch average. *Why this works:* over such a short time drift has barely moved, and bias does not move, so the jumping is noise.
2. **Bias: compare the first average with the trusted value.** $203.0 - 200.0 = +3.0$ °C. *Why average first:* it calms the noise so the offset shows more clearly. *Why a trusted value:* D alone cannot reveal its own offset.
3. **Drift: repeat the comparison later.** The gap is now $205.0 - 200.0 = +5.0$ °C. It changed by 2.0 °C in 4 hours, so $r = 0.5$ °C per hour. *Why compare gaps:* a change in the gap separates sensor drift from a real temperature change.
4. **Predict the heater.** With the dial at 200, the real oven starts at $200 - 3 = 197$ °C. By hour 4 it has slid to $200 - 3 - 2 = 195$ °C.

Three readings give only an estimate of each average, and two checks cannot prove the drift was steady in between.

> [!question] Faded example: you finish thermometer E  
> The trusted thermometer reads 150.0 °C.
>
> - Hour 0: 146.8, 147.2, 147.0
> - Hour 8: 148.4, 148.8, 148.6
>
> 1. Noise: about ± ___ °C
> 2. Bias at hour 0: ___ °C
> 3. Drift rate: ___ °C per hour
> 4. Real oven temperature at hours 0 and 8, with the dial at 150: ___ and ___

> [!check]- Answer & Why
>
> 1. About **±0.2 °C**, the scatter inside each batch.
> 2. $147.0 - 150.0 =$ **−3.0 °C**. E reads low.
> 3. The gap goes from −3.0 to −1.4, a change of +1.6 over 8 hours, so **+0.2 °C per hour**.
> 4. $150 - (-3) =$ **153 °C**, then $153 - 1.6 =$ **151.4 °C**.
>
> A sensor that reads low makes the heater run **hot**. Here drift happens to shrink the gap for now. That is luck, not repair: if it continues, E will pass the truth and read high.

### First-Principles Mechanism & Misconceptions

#### Why the three faults exist

A sensor turns temperature into an electrical signal, and electronics turn that signal into a number. Each step can go wrong.

- **Noise** can come from the random motion of charges in wires, electrical interference from nearby motors, or a shaky connection.
- **Bias** has a clear example in a resistance thermometer, whose metal tip has more resistance when hotter. A common type gains about 0.385 Ω per °C. Its connecting wires have resistance too. If the electronics cannot separate the two, 0.77 Ω of wire looks like $0.77 / 0.385 = 2$ °C of extra heat.
- **Drift** can come from heat slowly altering the sensor's material, or from a coating building up on it.

```mermaid
flowchart LR
    T["Real oven temperature"] --> S["Sensor"]
    N["Noise: changes every reading"] --> S
    B["Bias: fixed offset"] --> S
    D["Drift: offset that wanders"] --> S
    S --> R["Reading on screen"]
    R --> C["Rule: heat if below 180"]
    C --> H["Heater on or off"]
    H --> T
```

The rule sees only the reading. Whatever the sensor adds is passed on to the heater, and from the heater into the real oven.

#### How each fault misleads the heater

| Sensor | Screen shows | Heater does | Real oven |
| --- | --- | --- | --- |
| A (noise) | Jumps between 177 and 183 | Flips on and off, chasing static | Gets jostled, though roughly 180 on average |
| B (bias) | About 180, calm | Behaves normally | About 175 the whole time |
| C (drift) | About 180, calm | Gradually heats less | 180, then 177.5 at hour 5, then 175 at hour 10 if drift continues |

A's fault is visible, and needless switching can wear out the switch. B and C are harder to catch because their screens look healthy.

A computer copy of the oven (vendors may call it a *digital twin*) does not escape this. If it is built and updated only from B's readings, it will report 180 while the oven sits at 175.

#### Misconception 1: "More decimal places mean a more accurate sensor"

> [!question] Predict  
> Sensor X reports 185.0000 °C. Sensor Y reports 181 °C. The truth is 180 °C. What do the four decimals tell you about which is closer?

> [!check]- Refute and repair  
> **Nothing.** X is 5 °C off and Y is 1 °C off in this reading.
>
> **Repair:** decimal places show how **finely** a sensor reports. Closeness to truth is learned by **comparing with a trusted reference**. A ruler marked in tiny steps still misreads every length if its zero end has been cut off.
>
> You met a similar trap with node names: a precise-looking label is not a checked measurement.

#### Misconception 2: "Averaging enough readings removes every error"

> [!question] Predict  
> You average 10,000 readings from thermometer B instead of 6. Does the average approach 180 °C?

> [!check]- Refute and repair  
> **No. It stays near 185 °C.** Averaging the rule gives:
>
> $$
> \text{average reading} = \text{truth} + b + \text{average of } d(t) + \text{average of } n
> $$
>
> The noise part shrinks toward zero as high and low readings cancel. The bias is in every reading with the same sign, so it has nothing to cancel against.
>
> Drift survives too. C's six-reading average, 181.25 °C, matches neither its first reading (180.0) nor its latest (182.5). It blends old offsets with new ones.
>
> **Repair:** averaging calms **noise**. Bias needs a comparison with a reference. Drift needs that comparison **repeated**.

### Contrasting Cases

| Case | What you observe | Diagnosis | Deciding clue |
| --- | --- | --- | --- |
| Kitchen scale with nothing on it shows 3, 3, 3 g | Same offset each time | Bias | Truth is known to be 0 |
| Same empty scale shows −2, +1, 0, −1, +2 g | Scatter around 0 | Noise | No consistent direction |
| Clock set 5 minutes fast that keeps good time | Always 5 minutes ahead | Bias | Gap stays fixed |
| Clock that gains 1 minute every day | Gap grows daily | Drift | Gap changes slowly |
| **Non-example:** oven door opens, and both the sensor and the trusted thermometer drop 20 °C | Sudden change | **Not a sensor fault** | The truth itself changed |

The non-example matters. A changing reading is not automatically a bad reading. A slow upward trend in one sensor could be drift **or** a slowly warming oven, and you need independent knowledge of the truth to tell which.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a heater using a biased sensor can show a perfect screen while the oven is wrong. Why does averaging not help?

> [!check]- Answer & Why  
> The heater acts until the **reading** matches the dial. If reading = truth + bias, the truth settles at dial − bias, and the screen looks right. Averaging does not help because the same offset is inside every reading, so it is also inside the average.

> [!question] 2. Discrimination  
> A trusted thermometer reads 100.0 °C. Name the main fault in each, and say what a heater set to 100 would do.
>
> - **P:** 96.1, 96.0, 95.9 today, and the same next week
> - **Q:** 103, 97, 101, 99
> - **R:** 100.0 Monday, 101.0 Tuesday, 102.0 Wednesday

> [!check]- Answer & Why
>
> - **P is bias (−4 °C).** The gap is stable. The heater would push the real temperature to about **104 °C**.
> - **Q is noise.** The average is 100, with scatter on both sides. The heater would switch in response to jumps that are not real.
> - **R is drift (+1 °C per day).** The gap grows. By Wednesday the heater would hold the real temperature at about **98 °C**.

> [!question] 3. Novel transfer  
> A vendor says: "Our sensor reports six decimals and averages thousands of readings, so your line can run fully automatically with no manual checks for a year."
>
> Their data sheet says drift is up to 0.2 °C per month. Your process tolerates at most 1 °C of offset. Assume bias is zero right after a check. Evaluate the claim.

> [!check]- Answer & Why
>
> - Six decimals describe reporting fineness, not closeness to truth.
> - Averaging addresses noise, not bias or drift.
> - At the worst-case rate, one year allows $0.2 \times 12 = 2.4$ °C of drift, well beyond 1 °C.
> - The longest safe gap between checks is $1 / 0.2 = 5$ months. A shorter interval, such as 4 months, leaves some margin.
>
> Reject the "no checks for a year" claim. The control can still run automatically, but someone or something must periodically compare it with a trusted reference. Also ask under what conditions the drift figure was measured.

> [!question] 4. Spiral link to averages that steady  
> Earlier you saw that averages of many chance results become steadier. For a sensor, steadier **around what**?

> [!check]- Answer & Why  
> Around the **center of what the sensor reports**, which is truth + bias when there is no drift. A steady average can be steadily wrong. With drift, that center itself moves while you are collecting readings.

### Retention Anchors

**Primitives**

- **Noise:** random scatter between readings.
- **Bias:** constant offset.
- **Drift:** offset that slowly wanders.

**Causal edges**

- Noise → heater reacts to jumps that are not real.
- Bias → reading looks right while the oven is wrong by a fixed amount.
- Drift → oven slides slowly away while the screen still looks right.
- Trusted reference → reveals bias. Repeated reference checks → reveal drift.

**Refuted**

- ✗ More decimals means closer to the truth.
- ✗ Enough averaging removes everything wrong.
- ✗ A calm screen, or a computer model fed by it, proves the oven is right.

**Next:** averaging can calm noise, but the next unit, *Smoothing costs time*, shows what you pay for it.
