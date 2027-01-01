## The scalding shower: delay breeds oscillation

### Advance Organizer

**Where you are.** You can already describe a feedback loop. This unit asks what happens when the loop's information arrives **late**.

**Refreshers.**

- *Measure, compare, act:* a feedback loop reads a value, compares it with a target, and makes a correction.
- *Smoothing costs time:* averaging readings reduces noise, but the average trails behind what is happening now.
- *Blind spots between samples:* what happens between two readings can be missed or misread.

**Problem solved.** A controller with a sensible rule and an accurate sensor can still swing wildly. By the end, you will be able to work through such a loop by hand and say whether it **settles**, **keeps swinging** or **runs away**.

> [!question] Entry Prediction  
> Your shower is at 30 °C and you want 38 °C. Every 4 seconds you feel the water and turn the tap to correct **the whole error you feel**. A long pipe means each change takes 8 seconds to reach you. Your skin reads the temperature perfectly. What happens?
>
> A) You land on 38 °C and stay there.  
> B) You overshoot once, then settle.  
> C) You swing between too hot and too cold indefinitely.

> [!check]- Answer & Why  
> **C**, in this simplified shower. You keep correcting an error that you have *already* corrected, because the correction is still in the pipe. The same thing then happens in the cold direction. You will trace it beat by beat below.

---

### Concrete-to-Abstract Model

#### The grounded case

You feel cool water, so you turn the tap hotter. Nothing changes. You turn it further. Still cool. Then the first adjustment arrives, followed closely by the second, and you are scalded.

The stretch between **making a change** and **sensing its first effect** is called **dead time**, or loop delay. During dead time you learn nothing about what you just did.

This differs from a slow response. A slow oven starts warming right away but takes a while to finish. With dead time, **nothing at all** shows up until the wait is over.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![A bather under cool water turns the tap hotter while hot water from an earlier turn is still travelling through a long pipe toward the showerhead.](Attachments/ch06_it02_v1.jpg)
*The fix is already on its way, but the bather can only feel the past.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

**How the picture maps to control.** The bather's skin is the sensor. The tap hand is the controller. **Hot water in transit** is every move already made but not yet measured. The **long pipe** creates the dead time.

**Where the picture breaks.** A real pipe mixes water and absorbs heat, so the change arrives smeared out, not as a sharp front. Here we pretend it arrives as a clean block, which keeps the arithmetic easy.

#### The rules of the model

Time moves in **beats**: one feel and one tap move per beat (here, 4 seconds). We describe the tap by the temperature of the water it is *now sending into the pipe*.

Let $D$ be the number of beats between a move and feeling it. Here $D = 8 \div 4 = 2$.

Each beat:

1. **Feel** the water. It is what the tap sent $D$ beats ago.
2. **Find the error:** $38 - \text{felt temperature}$.
3. **Move the tap** from where it is now by $G \times \text{error}$.

$G$ is the **gain**, or how hard you react. With $G = 1$ you correct the whole error. With $G = 0.5$ you correct half of it. The numbers are illustrative.

#### The structure

```mermaid
flowchart LR
    T["Target 38 °C"] --> C["Compare: target minus felt"]
    C --> M["Move tap by gain × error"]
    M --> P["Pipe: wait D beats (dead time)"]
    P --> S["Skin feels old water"]
    S --> C
```

#### The invariant

Write $F_n$ for the temperature felt at beat $n$, $S_n$ for the tap setting chosen at beat $n$, and $T$ for the target:

$$
F_n = S_{n-D}
$$

$$
S_n = S_{n-1} + G\,(T - F_n)
$$

In words: **you act on an old result, and add the new move on top of moves you have not yet felt.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: $D = 2$, $G = 1$

The tap has been at 30 °C for a long time, so the pipe is full of 30 °C water.

| Beat | You feel | Error | Tap move | New setting | Why it matters |
| --- | --- | --- | --- | --- | --- |
| 1 | 30 | +8 | +8 | 38 | Correct move |
| 2 | 30 | +8 | +8 | **46** | Beat 1's fix has not arrived, so you fix it twice |
| 3 | **38** | 0 | 0 | 46 | Feels perfect, but 46 is in the pipe |
| 4 | **46** | −8 | −8 | 38 | Scalded |
| 5 | 46 | −8 | −8 | **30** | Same double correction, downward |
| 6 | 38 | 0 | 0 | 30 | Feels perfect again, but 30 is coming |
| 7 | 30 | +8 | +8 | 38 | Back where beat 1 started |

The felt temperature goes 30, 30, 38, 46, 46, 38, then repeats every 6 beats.

Going past the target is called **overshoot**. Swinging back and forth around the target repeatedly is **oscillation**.

Look at beat 3. Being on target *right now* does not mean the loop is finished, because what is in the pipe decides what happens next.

#### Same gain, different delay

Keep $G = 1$ and change only $D$:

| Beat | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D=1$ | 30 | 38 | 38 | 38 | 38 | 38 | 38 | 38 | 38 | 38 | 38 |
| $D=2$ | 30 | 30 | 38 | 46 | 46 | 38 | 30 | 30 | 38 | 46 | 46 |
| $D=3$ | 30 | 30 | 30 | 38 | 46 | 54 | 54 | 46 | 30 | 14 | 6 |

Here $D=1$ means you feel each move by your very next check. The rule that is perfect there swings forever at $D=2$. At $D=3$ the swings **grow**. Growing swings are called **instability**.

#### Misconception 1: "Reacting harder makes up for a slow response"

Keep $D = 2$ and change only the gain:

| Gain | Felt temperature, beats 1 to 10 | Verdict |
| --- | --- | --- |
| 0.25 | 30, 30, 32, 34, 35.5, 36.5, 37.1, 37.5, 37.7, 37.8 | Settles, no overshoot |
| 0.5 | 30, 30, 34, 38, 40, 40, 39, 38, 37.5, 37.5 | Settles after shrinking swings |
| 1 | 30, 30, 38, 46, 46, 38, 30, 30, 38, 46 | Keeps swinging |
| 1.5 | 30, 30, 42, 54, 48, 24, 9, 30, 73.5, 85.5 | Runs away |

A harder reaction cannot shorten the pipe. Your first change still takes $D$ beats to arrive. What a higher gain does is **load more correction into the pipe** while you wait.

Gain is still useful. A very low gain is safe but sluggish. The point is that there is a **ceiling**, and longer dead time lowers it.

For this shower model only:

| Dead time $D$ | Gain that keeps swinging forever | Below it | Above it |
| --- | --- | --- | --- |
| 1 beat | 2 | Settles | Runs away |
| 2 beats | 1 | Settles | Runs away |
| 3 beats | about 0.62 | Settles | Runs away |

The exact numbers change with the system and the control rule. The general lesson carries over: added delay usually means you must react more gently.

**How to judge a trace by hand:** measure how far each peak is from the target, then compare peaks on the same side over at least two full swings.

- **Shrinking** peaks mean it settles.
- **Equal** peaks mean it keeps swinging.
- **Growing** peaks mean it runs away.

#### Faded step: your turn with $D = 3$, $G = 0.5$

> [!question] Complete beats 7 to 10, then give a verdict  
> The pipe starts full of 30 °C water. Remember that $F_n$ is the setting from **3** beats earlier.
>
| Beat | You feel | Error | Tap move | New setting |
| --- | --- | --- | --- | --- |
| 1 | 30 | +8 | +4 | 34 |
| 2 | 30 | +8 | +4 | 38 |
| 3 | 30 | +8 | +4 | 42 |
| 4 | 34 | +4 | +2 | 44 |
| 5 | 38 | 0 | 0 | 44 |
| 6 | 42 | −4 | −2 | 42 |
| 7 | ? | ? | ? | ? |
| 8 | ? | ? | ? | ? |
| 9 | ? | ? | ? | ? |
| 10 | ? | ? | ? | ? |
>
> Later in the run, the felt temperature bottoms out at 33.5 °C (beat 13) and next peaks at 41.25 °C (beat 18). The first hot peak was 44 °C. Does the loop settle?

> [!check]- Answer & Why
>
| Beat | You feel | Error | Tap move | New setting |
| --- | --- | --- | --- | --- |
| 7 | 44 | −6 | −3 | 39 |
| 8 | 44 | −6 | −3 | 36 |
| 9 | 42 | −4 | −2 | 34 |
| 10 | 39 | −1 | −0.5 | 33.5 |
>
> **It settles, slowly.** The distances from 38 °C are +6, then −4.5, then +3.25. The hot peaks shrink from 6 to 3.25. The gain of 0.5 is below the ceiling of about 0.62, but close enough that the swings die out gradually.

#### Misconception 2: "Oscillation always means a faulty sensor"

In every trace above, the sensor was **perfect**. Each reading was exactly the water touching your skin. It was true information about an old decision.

A bad sensor *can* cause swinging, so oscillation does not clear the sensor either. A useful test is to **stop adjusting**, which opens the loop:

| What happens with the tap held still | What it suggests |
| --- | --- |
| Temperature goes steady once the pipe flushes through | The loop was creating the swings |
| Swings continue | Look elsewhere, such as the water supply or the sensor |

> [!question] Blind-spot check  
> In the worked example ($D=2$, $G=1$), a data logger records the felt temperature only at beats 3, 9, 15 and so on. What does its chart show?

> [!check]- Answer & Why  
> A **flat line at exactly 38 °C**. The swing repeats every 6 beats and the logger samples every 6 beats, so it catches the same point each time. A chart that looks perfect can hide a loop that never settles. Check the sampling interval before trusting a calm trend.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain to a colleague how an accurate sensor and a sensible correction rule can still produce growing swings.

> [!check]- Answer & Why  
> A good answer links these steps:
>
> 1. A move takes time to show up at the sensor.
> 2. During that wait, the controller still reads the old error and corrects it again.
> 3. The extra corrections arrive later and push the value past the target.
> 4. The same stacking happens in reverse, and if the gain is too high for the delay, each swing is bigger than the last.
>
> An answer that only says "the system is slow" is incomplete. The key is that **moves already made are invisible while new ones are added**.

> [!question] 2. Judge an automation pitch  
> A chemical cleaning bath in a chip factory has its concentration corrected by a pump. A change takes **60 s** to show at the sensor. An operator checks every **2 minutes**, corrects the whole error, and it works well. A vendor says: "Our automation makes that same full correction every **10 seconds**, so it is 12 times more responsive."
>
> Assume the bath behaves like the shower model. What do you predict, and what would you ask for?

> [!check]- Answer & Why  
> **Predict runaway swings.**
>
> - The operator checks every 120 s, so a 60 s effect is visible by the next check: $D = 1$. A gain of 1 is ideal there.
> - At 10 s checks, $D = 60 \div 10 = 6$ beats.
> - The ceiling is already about 0.62 at $D=3$, and longer delay lowers it further. A gain of 1 is far above it.
>
> **Ask for:** a much lower gain, or a wait long enough to see each correction before making the next, or a shorter dead time (for example, a sensor closer to where the chemical is added). Then ask for a trial trace showing that the swings shrink.
>
> The operator's patience was doing real work. Automating the action without respecting the delay removes it.

> [!question] 3. The "noisy sensor" fix  
> A heater loop behaves like our $D=2$, $G=1$ case and keeps swinging. An engineer blames a jittery sensor and makes the controller use the **average of the last two readings**. Start as before, with all earlier values at 30 and a target of 38. Work out the tap (heater) setting for beats 1 to 5. Do you expect the change to help?

> [!check]- Answer & Why
>
| Beat | New reading | Average used | Move | New setting |
| --- | --- | --- | --- | --- |
| 1 | 30 | 30 | +8 | 38 |
| 2 | 30 | 30 | +8 | 46 |
| 3 | 38 | 34 | +4 | 50 |
| 4 | 46 | 42 | −4 | 46 |
| 5 | 50 | 48 | −10 | 36 |
>
> **It makes things worse.** Continuing the trace, the reading peaks at 50, falls to 23, then climbs to 56.25. The hot-side distance from target grows from 12 to 18.25.
>
> Averaging adds **lateness** inside a loop that was already on the edge. If noise really is a problem and you need smoothing, expect to lower the gain too.

---

### Retention Anchors

**Core primitives**

- **Dead time:** the wait between a change and its first visible effect.
- **Overshoot:** going past the target.
- **Oscillation:** repeated swinging around the target.
- **Instability:** swings that grow instead of shrinking.

**Causal edges**

- Dead time → the controller acts on old information → corrections stack up → overshoot.
- Higher gain → more correction loaded during the wait → bigger swings.
- Longer dead time → lower gain ceiling.
- More smoothing inside the loop → more lateness → possible loss of stability.

**Boundary conditions**

- Delay alone does not doom a loop. A gentle enough gain still settles this model.
- The limits of 2, 1 and 0.62 belong to this shower model, not to every machine.
- "On target now" is not "settled". Ask what is still in the pipe.
- A flat sampled chart can hide a swing.

**One-line recall:** *When the pipe is long, turn gently and wait.*
