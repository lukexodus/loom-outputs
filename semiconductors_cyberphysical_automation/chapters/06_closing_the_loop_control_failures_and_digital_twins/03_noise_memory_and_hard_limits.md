## Noise, memory and hard limits

### Advance Organizer

You have a feedback loop with **proportional action**, meaning the correction is the error multiplied by a gain. You also know that dead time can make that loop overshoot and oscillate.

This unit adds two terms that controllers often use and one physical limit they all face:

| New idea | Problem it addresses | What can go wrong |
| --- | --- | --- |
| Memory of past error | A leftover gap that never closes | A huge stored demand |
| Reaction to the rate of change | Braking before overshoot | Reacting to sensor noise |
| Hardware limits | Every heater and valve has a maximum | Calculation and reality separate |

This matters when judging a factory-automation pitch. "Our controller is more advanced" says nothing about how noisy the sensor is or how hard the equipment can push.

**The toy system used throughout.** A plate bakes wafers at a target of 100 °C.

- Heater power of 40% exactly replaces the heat the plate loses.
- Between one sensor reading and the next, the temperature changes by 0.2 °C for every 1% of power above or below 40%.
- The proportional gain is 4.5% power per °C of error.

This is deliberately simplified. A real plate loses more heat as it gets hotter.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. The plate is truly steady at 100 °C, but the sensor jitters by up to 0.3 °C either way. You add a term that reacts to each change between readings. Does the valve feeding the heat get calmer, stay the same, or get jumpier?
> 2. A cold plate starts up using a controller that adds up past error. When it first reaches 100 °C, is the heater off, near 40%, or still at full power?

> [!check]- Answer & Why
>
> 1. **Jumpier.** The term cannot tell a real temperature change from a jitter. It reacts to both.
> 2. **Still at full power** in the example below. During the long warm-up, the controller stored a large total of past error, and that total does not vanish when the error reaches zero.

### Intuition to Formalism

#### Story 1: the gap that will not close

With proportional action alone, power is $4.5 \times \text{error}$. At zero error the heater gets zero power, but the plate needs 40% to stay hot. So it cannot rest at the target.

It rests where the error is large enough to produce 40%:

$$
4.5 \times e = 40 \quad\Rightarrow\quad e \approx 8.9\ ^\circ\text{C}
$$

The plate sits near 91.1 °C indefinitely.

**The fix: give the controller a memory.** At every reading, add the current error to a running total, and include that total in the power. This is **integral action**. Here each 1 °C of error adds 1% power to the memory per reading.

**Worked example.** Start at the resting point with an empty memory.

| Reading | Temp (°C) | Error | Memory (%) | Proportional part (%) | Total power (%) |
| --- | --- | --- | --- | --- | --- |
| 1 | 91.1 | 8.9 | 8.9 | 40.0 | 48.9 |
| 2 | 92.9 | 7.1 | 8.9 + 7.1 = 16.0 | 32.0 | 48.0 |
| 3 | 94.5 | 5.5 | 16.0 + 5.5 = 21.5 | 24.8 | 46.3 |
| 4 | 95.7 | 4.3 | 21.5 + 4.3 = 25.8 | 19.1 | 44.9 |
| Much later | 100.0 | 0 | 40 | 0 | **40** |

Why each step happens:

1. Total power is above 40%, so the plate warms.
2. Warming shrinks the error, so the proportional part shrinks.
3. The error is still positive, so the memory keeps growing.
4. At zero error the memory stops changing and holds the 40% by itself.

#### Story 2: the valve that chatters

Now suppose warm liquid heats the plate through a valve, and a 40% opening (held by the memory) keeps it at 100 °C.

As a brake against overshoot, you add **derivative action**: react to the *change per reading*. If the temperature is rising, close the valve a little early. Here the strength is 20% of opening per °C of change.

**Worked example.** The true temperature never leaves 100.0 °C. Only the readings jitter. The small changes in the memory are ignored to keep the arithmetic clear.

| Reading (°C) | Change since last | Proportional part (%) | Derivative part (%) | Valve command (%) |
| --- | --- | --- | --- | --- |
| 100.0 | (start) | 0 | 0 | 40 |
| 100.3 | +0.3 | −1.35 | −6 | 32.65 |
| 99.7 | −0.6 | +1.35 | +12 | 53.35 |
| 100.2 | +0.5 | −0.9 | −10 | 29.1 |
| 99.8 | −0.4 | +0.9 | +8 | 48.9 |

Without the derivative part, the command stays between 38.65% and 41.35%. With it, the command swings between 29.1% and 53.35%, about nine times as wide. That rapid, pointless opening and closing is **chatter**. It wears the valve and can disturb a temperature that was fine.

> [!question] Faded example: your turn  
> A gas valve controller has derivative strength 30% per unit of change. Successive pressure readings are 50.0, 50.2, 49.9 and 50.1, while the true pressure is constant. Find the three derivative parts, using the rule "rising reading means close the valve".

> [!check]- Answer & Why  
> The changes are +0.2, −0.3 and +0.2, so the derivative parts are **−6%, +9% and −6%**.
>
> *Why:* the valve is told to move by up to 15 percentage points between readings although the pressure did nothing. Subtracting two noisy readings removes the steady true value and leaves the difference between two doses of noise.

#### Story 3: the heater that cannot obey

The **actuator** is the part that physically acts: a heater, valve or motor. It has a floor and a ceiling. Our heater delivers 0% to 100%, whatever the controller calculates. Sitting at either limit is called **saturation**.

**Worked example.** Cold start at 20 °C with memory switched on from the beginning.

| Reading | Temp (°C) | Memory (%) | Power calculated (%) | Power delivered (%) |
| --- | --- | --- | --- | --- |
| 1 | 20 | 80 | 440 | 100 |
| 3 | 44 | 204 | 456 | 100 |
| 5 | 68 | 280 | 424 | 100 |
| 7 | 92 | 308 | 344 | 100 |
| 8 | **104** | 304 | 286 | **100** |
| 10 | 128 | 260 | 134 | 100 |
| 11 | **140** | 220 | 40 | 40 |

The memory reached 308% although holding the target needs only 40%. Past 100 °C the error turns negative and the memory starts to fall, but from so high that the heater stays at full power for several more readings. The plate peaks 40 °C too hot.

This stored excess is **windup**.

**The fix (called anti-windup):** skip any addition to the memory that would push the request further past a limit the actuator has already reached or would exceed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Cold-start temperature with windup compared with frozen memory (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Cold start: windup versus frozen memory (svg_diagram)</title>  
<text x="60" y="20" fill="currentColor" font-size="14">Cold start: windup vs frozen memory (svg_diagram)</text>  
<line x1="60" y1="40" x2="60" y2="310" stroke="currentColor" />  
<line x1="60" y1="310" x2="610" y2="310" stroke="currentColor" />  
<line x1="60" y1="130" x2="610" y2="130" stroke="currentColor" stroke-dasharray="5 5" opacity="0.6" />  
<text x="68" y="123" fill="currentColor">target 100 °C</text>  
<text x="52" y="62" fill="currentColor" text-anchor="end">140</text>  
<text x="52" y="134" fill="currentColor" text-anchor="end">100</text>  
<text x="52" y="278" fill="currentColor" text-anchor="end">20</text>  
<polyline points="60,274 102,252.4 144,230.8 186,209.2 228,187.6 270,166 312,144.4 354,122.8 396,101.2 438,79.6 480,58 522,58 564,72.4 606,85.4" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="60,274 102,252.4 144,230.8 186,209.2 228,187.6 270,166 312,148 354,142.6 396,139.5 438,137.4 480,135.6 522,134.3 564,133.2 606,132.5" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<text x="501" y="47" fill="`#d9534f`" text-anchor="middle">windup: peak 140 °C</text>  
<text x="490" y="160" fill="`#3b82c4`" text-anchor="middle">frozen memory</text>  
<text x="130" y="82" fill="currentColor">past target, heater still 100%</text>  
<line x1="300" y1="87" x2="350" y2="119" stroke="currentColor" />  
<text x="60" y="328" fill="currentColor" text-anchor="middle">1</text>  
<text x="312" y="328" fill="currentColor" text-anchor="middle">7</text>  
<text x="606" y="328" fill="currentColor" text-anchor="middle">14</text>  
<text x="335" y="348" fill="currentColor" text-anchor="middle">reading number (temperature in °C)</text>  
</svg>

With the memory frozen during the pinned stretch, the same plate approaches 100 °C from below without crossing it.

> [!question] Faded example: your turn  
> A pump's memory starts at 30% and adds 2% per unit of error per reading. The pump is pinned at 100% for five readings with errors 20, 16, 12, 8 and 4.
>
> 1. What is the memory afterwards without protection?
> 2. What does the controller calculate when the error reaches zero and stays there?
> 3. How much total negative error, summed over readings, would return the memory to 30%?

> [!check]- Answer & Why
>
> 1. $30 + 2 \times (20+16+12+8+4) = 150\%$.
> 2. The proportional part is zero and the memory is unchanged, so it calculates **150%** and the pump still delivers 100%.
> 3. $(150 - 30) / 2 = 60$ units, exactly the positive total that built it up.
>
> *Why:* memory moves only when the error is nonzero. It can be paid down only by error of the opposite sign, which means overshooting.

#### The general rule

```mermaid
flowchart LR
    T["Target"] --> E["Error = target - reading"]
    E --> P["Proportional: error now"]
    E --> I["Integral: memory of error"]
    S["Sensor reading + noise"] --> E
    S --> D["Derivative: change per reading"]
    P --> SUM["Calculated output"]
    I --> SUM
    D --> SUM
    SUM --> L["Actuator limits"]
    L --> PL["Plate or chamber"]
    PL --> S
    L -. "at a limit: stop adding" .-> I
```

In symbols, with $r$ for the reading and $K_p, K_i, K_d$ for the three strengths:

$$
I_{\text{new}} = I_{\text{old}} + K_i e
$$

$$
u_{\text{calculated}} = K_p e + I_{\text{new}} - K_d\,(r_{\text{new}} - r_{\text{old}})
$$

$$
u_{\text{delivered}} = u_{\text{calculated}} \text{ held within } [u_{\text{min}},\, u_{\text{max}}]
$$

A controller using all three terms is commonly called **PID** (proportional, integral, derivative).

### First-Principles Mechanism & Misconceptions

#### Why each effect happens

**Memory removes the gap** because any lasting error keeps changing the memory, which keeps changing the power. A stable loop can only come to rest when the error is zero. This has conditions:

- The target must be physically reachable. If holding it needs 110% power, the gap remains and the memory grows.
- The loop drives the *reading* to the target. A sensor with a +2 °C bias leaves the true temperature 2 °C low.

**Derivative action amplifies noise** because a real change needs time to build up, while fresh noise arrives with every reading. Suppose the true temperature rises 0.5 °C per second, and noise is independent from reading to reading:

| Time between readings | Real change | Largest noise jump |
| --- | --- | --- |
| 1 s | 0.5 °C | 0.6 °C |
| 0.1 s | 0.05 °C | 0.6 °C (12 times the real change) |

A moving-average filter quiets this. With a 5-reading average, the largest change falls from 0.6 to $0.6/5 = 0.12$ °C. The price is that the average runs about 2 readings behind, so the brake arrives late.

**Windup happens** because the memory behaves as though its requests are being carried out. Raising a request from 100% to 456% changes nothing at the plate, but it changes what must be undone later.

#### Misconception 1: more terms always means better control

> [!question] Predict  
> A supplier upgrades a proportional controller to all three terms and changes nothing else. The sensor is noisy and the plate often starts cold. Is performance certain to improve?

> [!check]- Answer & Why  
> **Refute:** no. The derivative term widened our valve swing about ninefold, and the unprotected memory caused a 40 °C overshoot.
>
> **Repair:** each term buys something and charges something.
>
| Term | Buys | Charges |
| --- | --- | --- |
| Proportional | Immediate response | Can leave a gap; high gain with delay oscillates |
| Integral | Closes a lasting gap | Windup; stale history can add to oscillation |
| Derivative | Earlier braking | Amplifies noise; filtering adds lag |
>
> Keep a term only if its benefit exceeds its cost on *this* sensor, delay and actuator.

#### Misconception 2: the equipment delivers whatever is calculated

> [!question] Predict  
> The controller's screen shows a request of 456%. A colleague says, "Good, it is heating about 4.5 times as hard as full power." What is happening at the plate?

> [!check]- Answer & Why  
> **Refute:** the plate receives 100%. A request of 456% and a request of 101% heat it identically.
>
> **Repair:** record calculated and delivered output separately. A persistent difference means the loop has lost its ability to push harder, and any memory needs protection. Limits also work downward: a heater at 0% cannot actively cool. Valves and motors can have speed limits too, so a command may arrive later than calculated.

### Contrasting Cases

| Case | What you see | Cause | First thing to try |
| --- | --- | --- | --- |
| **A.** Flow valve twitches while the flow is steady | Fast, irregular moves that follow reading jumps | Derivative action on noise | Reduce or remove the derivative term, or filter and accept lag |
| **B.** Furnace warms for an hour at full power, then runs far past target | One large overshoot after a long saturation | Windup | Stop adding to memory at the limit |
| **Non-example 1.** Shower temperature swings hot and cold at a steady rhythm | The *true* temperature oscillates slowly | Dead time with strong reaction | Lower the gain or shorten the delay |
| **Non-example 2.** Proportional-only heater runs at 100% during warm-up, then eases off | Saturation, with no stored debt | No memory, so no windup | Nothing needed for windup; the leftover gap remains |

The last row separates two ideas that are easy to merge. **Saturation** is the hardware being at its limit. **Windup** is memory continuing to grow while it is there.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can a controller with memory hold 40% power at zero error, and why can that same property cause overshoot?

> [!check]- Answer & Why  
> The memory keeps the sum of past errors, and zero error adds nothing and removes nothing. That lets it hold the needed power. If the sum grew too large while the actuator was pinned, it also persists at zero error and can be reduced only by error on the other side of the target.

> [!question] 2. Discrimination  
> Which mechanism do you suspect in each?  
> (i) After a chamber door is left open for ten minutes and then shut, pressure dives well below its target.  
> (ii) A valve buzzes, and the buzzing stops when the derivative term is switched off.  
> (iii) Temperature settles 6 °C low under proportional-only control.

> [!check]- Answer & Why  
> (i) **Windup.** With the door open the target was unreachable, so the actuator sat at its limit while memory accumulated.  
> (ii) **Noise amplified by derivative action.** Removing the term removes the symptom.  
> (iii) **Proportional leftover gap.** A nonzero error is needed to produce the holding output.

> [!question] 3. Novel transfer  
> A pitch says: "Our upgrade adds integral and derivative action to your liquid-level control, guaranteeing tighter control." The tank's surface is choppy, and the supply valve is often fully open during heavy demand. What do you ask before believing it?

> [!check]- Answer & Why
>
> - **How large are reading-to-reading jumps compared with real level changes?** Choppiness can make derivative action chatter the valve.
> - **What happens to the memory while the valve is fully open?** Without protection, the tank may overfill once demand drops.
> - **What filtering is used, and how much delay does it add?**
> - **What was measured, against which baseline, under which demand conditions?** "Tighter" needs a metric, and a quiet test tank would expose neither failure.

> [!question] 4. Spiral link  
> In the chattering-valve example, someone proposes a 9-reading moving average. Find the largest derivative part, using a largest raw jump of 0.6 °C and strength 20. What is the lag, and why should that worry you?

> [!check]- Answer & Why  
> The largest averaged change is $0.6/9 \approx 0.067$ °C, so the derivative part is at most about **1.3%**, down from 12%. The lag is about $(9-1)/2 = 4$ readings.
>
> *Why worry:* the term was added to act early. As with the heater that chased static, smoothing calms the response, but smoothing costs time, and extra delay in a feedback loop can breed oscillation.

### Retention Anchors

**Primitives**

- **Integral action:** a running total of error. It can hold an output when the error is zero.
- **Derivative action:** a response to change per reading. It brakes early and is sensitive to noise.
- **Saturation:** the actuator is at its floor or ceiling.
- **Windup:** memory grows while extra requests cannot be delivered.

**Causal edges**

- Lasting error → memory keeps changing → gap closes, if the target is reachable.
- Noisy readings → large differences → derivative action → chatter.
- Filtering → less chatter → more lag → later braking.
- Saturation + unprotected memory → windup → delayed release → overshoot.

**Refuted**

- "More terms are always better." Each term adds its own failure mode.
- "The equipment does what the calculation says." Only within its physical limits.
