## A digital twin cannot invent missing physics

### Advance Organizer

**Where this fits.** This chapter is about closing the loop: measure a machine, compare the result with the target, and correct. This unit asks what happens when the corrections are applied to a *model* of the machine. Next, you will cross-examine a smart-control pitch without help.

**Two refreshers.**

- *When a sensor lies:* a reading can be noisy, biased or drifting, so it is evidence about the truth and can differ from it.
- *A model is a simplified stand-in:* it keeps some causes, leaves others out, and needs testing on conditions it was not tuned on.

**The problem this solves.** A vendor says, "Our system learns from live data, so it stays accurate." You need to know when that is true and when it hides a failure.

> [!question] Entry Prediction  
> A machine uses a steel arm to place small chips. An on-screen copy of the arm predicts where each chip will land. The copy knows the arm's drawing dimensions and holds one correction number, updated from camera measurements.
>
> For three months the arm has run at a steady 30 °C, and predictions have matched the camera within 2 µm. After a weekend shutdown it restarts at 20 °C. The first placements will be:
>
> - **A.** Still within 2 µm, because three months of data is a lot
> - **B.** Slightly worse, perhaps 3 µm
> - **C.** Far outside 2 µm
>
> Commit to one, with a reason.

> [!check]- Answer & Why  
> **C.** In the worked scenario below, the miss is about 60 µm. All three months of data came from a warm arm. The correction number absorbed the effect of warmth, but the copy has no idea that warmth caused it. When the warmth goes away, the correction stays.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one arm, one cause left out

A placement arm sets chiplets onto a package substrate. Each must land within **±10 µm** of its target. This allowed miss is called the **tolerance**.

The arm is 500 mm of steel at 20 °C. Steel gets slightly longer when warmed (*thermal expansion*). For this arm that is about 6 µm per °C. To keep things simple, assume the whole arm has one temperature and its length sets where the chip lands.

The factory builds a **digital twin**: a computer model of *this particular machine* that keeps being updated with live measurements from it. A model that is never updated from its machine is not a twin in this sense, although sales material sometimes uses the word loosely.

This twin contains the drawing length, 500 mm, and one stored correction. It contains **no temperature**.

In the picture below, compare the **real arm** with the **on-screen twin**. At the tuning temperature they coincide over the **target pad**. When the real arm warms, it lengthens and the twin does not. The **gap is magnified** so that you can see it.

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![Two panels. Left, at 20 degrees, a real arm and its twin outline overlap with both tips on the target pad. Right, at 30 degrees, the real arm is longer and overshoots the pad while the twin outline still ends on it.](Attachments/ch06_it06_v1.jpg)
*The twin matches where it was tuned. Warmth lengthens the real arm only. The gap is greatly magnified.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

#### Representational: follow four moments

"+" means the chip lands too far out, and "−" means it lands short.

| Moment | Arm temperature | Real extra length | Twin's stored correction | Actual miss |
| --- | --- | --- | --- | --- |
| 1. Tuning | 20 °C | 0 µm | 0 µm | **0 µm** |
| 2. Warmed, before next camera check | 30 °C | +60 µm | 0 µm | **+60 µm** |
| 3. Warm, after many updates | 30 °C | +60 µm | −60 µm | **0 µm** |
| 4. Cold restart | 20 °C | 0 µm | −60 µm | **−60 µm** |

Moment 3 is the trap. The screen and the camera agree, so the twin *looks* repaired. It has only memorised "pull back 60 µm." At moment 4 that memory is wrong, and chiplets land six times outside tolerance. Each may spoil a package that also holds other known good dies.

```mermaid
flowchart LR
    G["Target position"] --> C["Command = target minus stored correction"]
    C --> R["Real arm"]
    H["Arm temperature"] --> R
    C --> M["Twin model with no temperature input"]
    R --> S["Camera measures landing"]
    M --> P["Twin predicts landing"]
    S --> D["Gap between measured and predicted"]
    P --> D
    D -->|"updates one number"| K["Stored correction"]
    K --> C
    K --> M
```

Temperature has an arrow into the real arm and **none into the twin**. The twin can notice the *result* of warmth only afterwards, through the camera.

#### Abstract: the invariant rule

Let $g = 6$ µm per °C, and let $T_{\text{tune}}$ be the temperature at which the correction was learned. Once the correction has settled:

$$
\text{miss} = g \times (T - T_{\text{tune}})
$$

At $T = T_{\text{tune}}$ the miss is zero, however much the model leaves out. That is why testing at familiar conditions cannot expose the problem.

Staying within 10 µm requires the temperature to stay within $10 \div 6 \approx 1.7$ °C of the tuning temperature.

> **Rule:** live data can adjust the numbers a model already has. It cannot, by adjusting them, add a cause the model does not have.

Two names for what went wrong:

- **Missing-mechanism error:** error from a real physical cause that the model has no place for. Here the cause is heat growth.
- **Extrapolation beyond the tested range:** using a model at conditions outside those where it was checked against reality. Here that is 20 °C for a correction learned at 30 °C.

### First-Principles Mechanism & Misconceptions

#### Why re-tuning hides the fault

One correction number can stand in for many causes: heat growth, a bent bracket, a shifted mounting. While conditions hold still, they all look identical, as "the chip lands 60 µm long." They differ only in how they respond when something changes. A shifted mounting stays put when the arm cools, while heat growth disappears.

Updates also **lag**, like a moving-average filter. Suppose each camera check removes half the remaining miss. After a sudden 60 µm change, the misses are 60, then 30, then 15, then 7.5 µm. Parts placed during the first three stages are out of tolerance.

If warming is slow compared with the camera checks, the updates keep up and the misses stay small. The twin can then run well for months, until a sudden restart exposes what it never represented.

#### The repair: represent the cause

Add a temperature sensor and a heat-growth term:

$$
\text{correction} = -\,g \times (T - 20)
$$

At 20 °C it gives 0 µm, and at 30 °C it gives −60 µm, *before* any chip misses. This is feedforward: act on a measured disturbance before it shows up as error. Live camera data can still tune $g$ and catch what remains.

The repair has limits. The arm may heat unevenly, and the temperature sensor can lie. The improved twin still needs testing on temperatures that were not used to tune it.

#### Misconception 1: "Enough live data will fix a bad model"

> [!question] Predict  
> The twin with no temperature collects a *full year* of data, all at 30 °C. How much better will it do at the cold restart?

> [!check]- Answer & Why  
> **No better.** It will still hold −60 µm and miss by 60 µm.
>
> **Refute:** more readings at 30 °C average away random noise, but none of them shows what happens at 20 °C.
>
> **Repair:** to learn how temperature matters, you need (1) temperature measured, (2) a model that can use it and (3) data in which it changes. A flexible data-fitting program can learn the relationship if it has all three. Its result still needs checking outside the temperatures it saw.

#### Misconception 2: "A lifelike 3D view means accurate predictions"

> [!question] Predict  
> The screen draws the 500 mm arm 1,000 pixels long, with realistic shine and shadows. Could you see the 60 µm error by eye if the real arm and twin were drawn at true scale?

> [!check]- Answer & Why  
> **No.** The scale is 2 pixels per mm, and 60 µm is 0.06 mm, so the gap is $0.06 \times 2 = 0.12$ pixels.
>
> **Refute:** the picture is drawn *from the model's numbers*. Better graphics display the same belief more attractively, right or wrong.
>
> **Repair:** ask for predictions recorded *before* the measurements were seen, at conditions not used for tuning, set beside what actually happened.

### Contrasting Cases

#### Case 1, fully worked: a new speed

A twin was tuned while the arm bent 4 µm each time it stopped, and its correction is 4 µm. Now each move must take half the time.

1. **Speed doubles**, because the same distance is covered in half the time.
2. **Speed must change 4 times as quickly**, because twice the speed is gained or lost in half the time.
3. **The stopping push is 4 times as large**, because push grows in proportion to how quickly a given mass changes speed.
4. **The bend is 4 times as large**, assuming the arm flexes like a simple spring: $4 \times 4 = 16$ µm.
5. **The miss is** $16 - 4 = 12$ µm, which exceeds the 10 µm tolerance.

The twin has no bending in it, so nothing warns you before the speed-up. A real arm may also vibrate, which this estimate ignores.

#### Case 2, your turn: a new load

> [!question] Faded Example  
> A different arm has 2 kg of total moving mass and bends 8 µm. Its twin stores an 8 µm correction. Bend is proportional to moving mass, and tolerance is ±10 µm.
>
> 1. A heavier tool raises the moving mass to 3 kg. What are the bend and the miss?
> 2. With that tool, each move must also take half the time. What are the bend and the miss now?

> [!check]- Answer & Why
>
> 1. Bend is $8 \times 3/2 = 12$ µm, so the miss is $12 - 8 = 4$ µm. **This passes.** Extrapolation means *unproven*, and it does not always mean failure.
> 2. Halving the time multiplies the push by 4, so bend is $12 \times 4 = 48$ µm and the miss is 40 µm. **This fails badly.** The effects of mass and speed multiply.

#### Case 3: a twin of a production line

A yield twin re-fits defect density $D$ every week using $Y = e^{-DA}$ and 1 cm² dies. Current yield is 64%. For a 4 cm² die it predicts $0.64^4 \approx 17\%$.

Trial wafers give 25%. Here the defects are clustered: several killers often pile onto the same die, leaving more large dies untouched than the simple curve expects. Weekly re-fitting at one die size never tests how yield changes with area. The error here is **pessimistic**, and could lead a company to reject a workable product.

#### Side by side, with a non-example

| Situation | What differs from the model? | Does re-tuning solve it? |
| --- | --- | --- |
| Arm warms | A cause is absent: heat growth | Only near the newly learned temperature |
| Arm speeds up | A cause is absent: bending | Only near the newly learned motion |
| Large die on yield twin | A cause is absent: clustering | Not from small-die data alone |
| **Non-example:** arm remounted 20 µm farther out | A number is wrong, and the correction has a place for it | **Yes**, and it stays right when temperature or speed changes (if those effects are otherwise handled) |

The diagnostic question is: **"If conditions change, will this learned correction still be right?"**

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how a twin can agree closely with live measurements and still be badly wrong tomorrow.

> [!check]- Answer & Why  
> Re-tuning folds the effect of an absent cause into an existing number. That number fits while conditions stay as they were. When speed, load, temperature or another condition changes, the real effect changes and the stored number does not follow it in advance.
>
> A full answer needs both halves: **why it fits now** and **why it stops fitting**.

> [!question] 2. Discrimination  
> Placements are checked by one camera. Classify each event, and say what re-tuning does.
>
> - **P.** The camera is bumped and now reads 15 µm too far right.
> - **Q.** A replacement gripper sits 15 µm farther out.
> - **R.** Higher speed produces a new 15 µm miss.

> [!check]- Answer & Why
>
> - **P is a lying sensor (bias).** Re-tuning shifts real chips 15 µm left until the camera reads zero. Agreement looks excellent while parts are wrong. You need an independent measurement.
> - **Q is a wrong number.** Re-tuning can fix it, because a constant correction matches a constant shift.
> - **R is a missing mechanism.** Re-tuning can cancel it at this speed, but another speed needs a different correction.
>
> The size of the miss is the same in all three, so size alone cannot identify the cause.

> [!question] 3. Novel transfer  
> A pitch says: "Our photo-realistic twin of an etch chamber matched measurements within 1% for six months on recipe A. You can therefore start recipe B, at twice the power, without trial wafers."
>
> Give your verdict and name the evidence you would require.

> [!check]- Answer & Why  
> **The claim is not supported.** Recipe B is outside the tested range. Twice the power may bring in heating or other effects that barely mattered on recipe A and may be absent from the model. The realistic graphics add no evidence.
>
> Require:
>
> - Whether the 1% compares predictions made *before* each measurement was used for re-tuning
> - Which physical causes and live inputs the model contains
> - Trial wafers on recipe B, with predictions written down first and compared with independent measurements
>
> The twin may still turn out to work. The six months do not show that it will.

> [!question] 4. Spiral link: where the yield curve breaks  
> A twin fitted on 1 cm² dies has a yield of 81%, and uses $Y = e^{-DA}$ to predict a new 4 cm² design. The new design has its own weak circuit pattern, which independently ruins 10% of dies that have no random killer defect. What does the twin predict, what really happens, and why will more small-die data not help?

> [!check]- Answer & Why  
> The twin predicts $0.81^4 \approx 43\%$. The real yield is $0.43 \times 0.90 \approx 39\%$.
>
> The small die does not contain the new weak pattern, so its data cannot reveal that failure. This time the error is **optimistic**. A simplified model can miss in either direction, and you find out by testing the new condition.

### Retention Anchors

**Primitives**

- **Digital twin:** a model of a particular physical system, updated by its live data.
- **Extrapolation:** use beyond the conditions that were tested.
- **Missing-mechanism error:** a real cause has no place in the model.

**Causal edges**

- Absent cause + steady conditions + re-tuning → the fault is hidden.
- Hidden fault + changed conditions → the stored correction can fail.
- Cause measured, represented and tested → it can be corrected *before* it produces a miss.
- Biased sensor + re-tuning → the twin agrees while the machine goes wrong.

**Refuted**

- ~~More live data fixes any model.~~ Data from one condition cannot show what happens at another.
- ~~A lifelike picture proves accuracy.~~ The picture displays what the model already believes.

**Carry this question into any pitch:** *"What did it predict correctly, before seeing the answer, under conditions like the ones you now propose?"*
