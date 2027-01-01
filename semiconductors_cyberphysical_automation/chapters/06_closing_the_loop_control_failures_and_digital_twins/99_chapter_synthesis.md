## Chapter 6 Synthesis: Closing the Loop: Control Failures and Digital Twins

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Target"] --> E["Error = target - reading"]
    S["Sensor reading"] --> E
    E --> C["Controller: proportional, integral, derivative"]
    C --> A["Actuator with floor and ceiling"]
    A --> P["Real machine"]
    P --> S

    B["Sensor bias"] -->|"loop steers a false value"| S
    N["Sensor noise"] -->|"amplified by gain and derivative"| C
    N -->|"full correction of scatter"| TM["Tampering: wider spread"]
    D["Dead time and filter lag"] -->|"old information"| O["Overshoot, oscillation, instability"]
    C -->|"high gain worsens"| O
    A -->|"saturation plus running memory"| W["Windup, then overshoot"]

    X["Measured upstream cause"] -->|"feedforward, acts early"| A

    P --> M["Model: equations plus assumptions"]
    M --> CAL["Calibrate: set the numbers"]
    CAL --> VAL["Validate: frozen numbers, unseen conditions"]
    VAL --> TW["Digital twin: model updated by live data"]
    S --> TW
    MM["Missing mechanism"] -->|"hidden by re-tuning"| TW
    TW -->|"informs, does not prove"| C

    O --> F["Fallback: trigger, action, resume condition"]
    W --> F
    B --> F
    MM --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | Failure if confused |
| --- | --- | --- | --- |
| **Open loop** vs **closed loop** | The action follows a fixed plan and ignores the result | The measured result changes the action | A timed demo gets sold as self-correcting |
| **More gain** (A) vs **integral action** (B) | You want a faster response and the delay allows it | A steady gap must be removed and the target is reachable | Gain is raised to remove a gap, and the loop starts swinging |
| **Derivative action** (A) vs **filtering** (B) | The reading is clean and you need earlier braking | The reading is noisy and some extra lag is tolerable | Derivative causes chatter, or heavy filtering causes late braking |
| **Delay oscillation** (A) vs **windup overshoot** (B) | Corrections pile up before their effect is visible | The actuator sat at a limit while memory kept growing | Gain is cut when the memory needs protecting, or the reverse |
| **Random scatter** (A: leave it) vs **persistent shift or drift** (B: correct it) | Misses jump both ways and do not predict the next one | Misses keep the same side or move steadily | Tampering widens the spread, or a real fault is ignored |
| **Feedback** vs **feedforward** | The cause is unknown or unmeasured, so you react to the result | The cause is measurable before it acts and its effect is known | Feedback alone is late, and feedforward alone misses surprises |
| **Sensor noise** (A) vs **sensor bias** (B) | Readings scatter around a value | Readings are offset in one direction | Averaging is used to fix bias, which it cannot do |
| **Calibration** vs **validation** | You are setting the model's numbers | You are testing frozen numbers on unseen conditions | A good fit is presented as proof |
| **Stable** vs **correct** | Swings die out | The real value, checked independently, is on target | A calm chart hides a wrong product |

### Interleaved Practice Set

> [!question] Problem 1: The hotplate that "just needs more gain"  
> A wafer hotplate has a target of 100 °C and uses proportional-only control with gain 8 % power per °C. Holding the plate hot takes 40 % power (assume this stays the same over the few degrees involved). The sensor reads 2 °C **higher** than the true temperature, and its readings scatter by ±0.5 °C.
>
> 1. Where do the reading and the true temperature come to rest?
> 2. The vendor doubles the gain. What improves, what gets worse, and what stays the same?
> 3. Would adding integral action put the plate at 100 °C?

> [!check]- Answer & Why
>
> 1. Holding power = gain × error, so error = 40 / 8 = 5 °C. The **reading** rests at 95 °C and the **true** temperature at 93 °C.
> 2. At gain 16 the error is 40 / 16 = 2.5 °C, so the reading is 97.5 °C and the true value 95.5 °C.
>    - Better: the resting gap is halved.
>    - Worse: the scatter sent to the heater grows from ±4 % to ±8 % power. Any dead time now has a better chance of causing swings.
>    - Unchanged: the 2 °C bias.
> 3. No. Integral action drives the **reading** to 100 °C, which leaves the plate at 98 °C. It removes the control gap, not the measurement error. Fix the sensor by checking it against an independent reference.

> [!question] Problem 2: Two thickness logs  
> A film target is 100 nm. After every batch, an operator changes the recipe by the full size of the last miss. These logs show what each line produces **when left alone**:
>
> - Line A: 102, 98, 99, 102, 97, 101
> - Line B: 104, 103, 105, 104, 103, 105
>
> 1. What should the operator do on each line?
> 2. On Line B, suppose each result arrives only after two more batches have started, and the operator still corrects in full. Take the true shift as a steady +4 nm with no noise. What do batches 4, 5 and 6 produce?

> [!check]- Answer & Why
>
> 1. **Line A:** leave it alone and keep watching. The misses fall on both sides of target with no visible pattern. If they are independent noise, full correction makes the typical miss about 1.41 times larger.  
>    **Line B:** correct it. Every result is high, so the measurement does tell you about the next batch. A partial correction (for example half the miss, with prompt results) closes the shift while copying less noise into the product.
> 2. Batches 1, 2 and 3 all read 104, and each triggers a −4 nm correction, applied to batches 4, 5 and 6.
>    - Batch 4: 104 − 4 = **100 nm**
>    - Batch 5: 104 − 8 = **96 nm**
>    - Batch 6: 104 − 12 = **92 nm**
>
>    One error was corrected three times. Lower the gain, or account for corrections already in the pipe before adding another.

> [!question] Problem 3: The model that passed on the second try  
> A thermal model says temperature rise = k × power. At 20 W the measured rise is 10 °C, so k = 0.5. The agreed pass mark is ±1 °C. At 40 W the measured rise is 23 °C. The engineer changes k to 0.575, reports "model now matches 40 W, validated", and proposes running at 60 W.
>
> Find every problem with that claim.

> [!check]- Answer & Why
>
> - The original model predicted 20 °C at 40 W and missed by 3 °C. **It failed validation.**
> - Re-fitting k to the 40 W point turns that point into calibration data. It is no longer an independent test.
> - The new k = 0.575 gives 11.5 °C at 20 W, a 1.5 °C miss that also fails the pass mark. One straight line through zero cannot fit both points.
> - That pattern points to a missing mechanism. Leakage is a candidate: a hotter chip leaks more, which makes more heat.
> - 60 W is extrapolation. The model says 34.5 °C. If growing leakage is the cause, expect the real rise to be higher.
>
> Next step: represent the missing effect, freeze the numbers, then test at an unused condition with safe temperature limits in place.

> [!question] Problem 4: Two symptoms, one oven  
> An oven with integral action starts cold. The heater stays at 100 % for several minutes, then the temperature shoots well past target. Later, engineers add heavy averaging to quiet a noisy sensor and raise the gain to "make up for the sluggishness". The temperature now swings around target, with each swing larger than the last.
>
> Name the mechanism behind each symptom and give a fix for each.

> [!check]- Answer & Why  
> **Startup overshoot is windup.** The heater was saturated, but the running total of error kept growing. That stored memory held the heater on too long. Fix: stop or limit the integral while the actuator is at its limit.
>
> **Growing swings are instability from lag plus gain.** Averaging makes the information older, which lowers the gain ceiling, and the gain was raised at the same time. Fix: lower the gain first, then reduce the averaging or improve the sensor signal at its source.
>
> Protecting the integral does not cure the second fault, and lowering gain alone is not a reliable cure for the first.

### Novel Transfer Challenge

> [!question] The "self-optimizing" water chlorination twin  
> A vendor offers a controller for a town water plant. A pump doses chlorine at the inlet of a holding tank, and the only sensor sits at the outlet. At night-time flow, water takes 40 minutes to pass through. At morning peak it takes 15 minutes.
>
> The pitch: "Our digital twin updates every 5 seconds and re-tunes itself nightly. In a two-week demo on night-time flow, it matched the sensor within 1 %."
>
> Cross-examine the pitch. Say what can go wrong, what evidence you would demand, and what fallback you would require.

> [!check]- Answer & Why  
> **Delay**
>
> - A 5-second update does not remove a 15 to 40 minute wait for the water. High gain would stack corrections and swing the chlorine level.
> - Dead time changes with flow. A gain tuned at one flow may behave badly at another, and the longest delay sets the tightest limit.
>
> **Untested conditions**
>
> - The demo had night flow only. It says nothing certain about morning peak, rapid flow changes, dirtier incoming water after heavy rain, or temperature changes.
> - Chlorine consumed by contamination is a missing mechanism if the model has no place for it. Nightly re-tuning can hide it until conditions change.
>
> **Agreement with its own sensor**
>
> - Matching within 1 % after re-tuning on that sensor is not validation.
> - A fouled or biased sensor would make the twin agree while the water is wrong. A reading that is too low causes overdosing, and one that is too high causes underdosing.
>
> **Control design**
>
> - Flow can be measured before its effect reaches the outlet, so use it as feedforward to pace the dose. Feedback then trims what remains.
> - Pump limits mean any integral term needs windup protection.
>
> **Evidence to demand**
>
> - Freeze the model, then predict outlet chlorine during morning peak and rain events before seeing the results.
> - Set the pass mark in advance and compare against independent hand samples, not only the online sensor.
>
> **Fallback**
>
> - **Trigger:** sensor and hand sample disagree beyond the agreed limit, the signal is lost, chlorine leaves its safe band, or the pump stays at a limit.
> - **Action:** alert an operator and switch to a verified flow-paced dose with manual sampling. Switching dosing off would leave water untreated.
> - **Resume:** the cause is found, the sensor is cleaned and checked, and readings agree with hand samples over an agreed period.
