## The Slow Shower: Delay Makes Correction Overshoot

### Advance Organizer

You have met two kinds of loop. A **reinforcing loop** amplifies a change, while a **balancing loop** pushes back toward a target. You have also traced an **update rule** step by step in a table, carrying each result into the next row.

This unit asks what happens when a balancing loop is *slow*. A correction meant to steady things can then push past the target, swing back, and keep swinging. The same pattern can appear in staffing, project recovery and work queues.

> [!question] Entry Prediction  
> Your shower is fed by a very long pipe. Water takes **6 seconds** to travel from the tap to you. You want 38 °C but feel 22 °C.
>
> Every **3 seconds** you check the water and turn the tap by the full gap. If you feel 16 degrees too cold, you turn it 16 degrees hotter. The boiler never changes.
>
> What happens?
>
> - **A.** You settle at 38 °C after a few checks.
> - **B.** You go too hot once, then settle.
> - **C.** You swing between too hot and too cold indefinitely.

> [!check]- Answer & Why  
> **C**, in this simple model (no heat loss, and you never change your habit). You turn the tap again before you can feel your last turn, so you correct the same coldness twice. Later you correct the same heat twice. The trace below shows it.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. The concrete picture

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A hand turns a shower tap hotter. A long clear pipe holds red hot water near the tap that has not reached the shivering person, who is still getting cool blue water.](Attachments/ch03_it02_v1.jpg)
*The heat you asked for is on its way, but your skin only reports what has already arrived.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

In the picture, the **tap** is the action, your **skin** is the information you act on, and the **water still travelling** is the effect of actions you have already taken but cannot yet feel.

The analogy has limits. Here you can see the water in the pipe, but at work the effects still on their way are often invisible. Real delays can also vary, while this model keeps the delay fixed.

This gap in time is called **feedback delay**: the time between making a change and seeing its effect in the information you act on.

#### 2. Worked example: trace it by hand

Setup:

- The tap has been at 22 °C for a long time, and the target is 38 °C.
- A "tap setting" means the temperature that water will have when it reaches you.
- The delay is **2 checks** (6 seconds ÷ 3 seconds per check).

Each row follows four moves:

1. **Feel** the water, which shows the tap setting from 2 checks ago.
2. **Find the gap:** 38 minus what you feel.
3. **Turn** the tap by that gap.
4. **Carry** the new setting forward, because the tap stays where you leave it.

| Check | Felt (°C) | Gap | Turn | New tap setting | What is going on |
| --- | --- | --- | --- | --- | --- |
| 1 | 22 | +16 | +16 | 38 | The tap is now correct, but you can't feel it yet |
| 2 | 22 | +16 | +16 | **54** | Same coldness corrected a second time |
| 3 | 38 | 0 | 0 | 54 | Feels perfect, but hotter water is coming |
| 4 | **54** | −16 | −16 | 38 | The extra turn arrives |
| 5 | **54** | −16 | −16 | 22 | Same heat corrected a second time |
| 6 | 38 | 0 | 0 | 22 | Feels perfect, but colder water is coming |
| 7 | 22 | +16 | +16 | 38 | Same state as check 1 |
| 8 | 22 | +16 | +16 | 54 | The cycle repeats |

You have just seen two new things:

- **Overshoot** is going past the target. Here the water reaches 54 °C, which is 16 degrees past 38.
- **Oscillation** is repeated swinging above and below the target.

#### 3. The causal loop

```mermaid
flowchart LR
    G["Gap: 38 °C minus felt temperature"] -->|"+"| A["Turn of the tap"]
    A -->|"+"| S["Tap setting"]
    S -->|"+ after DELAY in the pipe"| F["Felt temperature"]
    F -->|"−"| G
```

A "+" means the two move in the same direction, and a "−" means they move in opposite directions. This is still a **balancing loop**. Delay does not turn it into a reinforcing loop; it makes the balancing arrive late.

#### 4. The abstract rule

$$
F_t = S_{t-d}
$$

$$
S_t = S_{t-1} + k\,(T - F_t)
$$

| Symbol | Meaning | In the trace |
| --- | --- | --- |
| $t$ | check number | 1, 2, 3, … |
| $S_t$ | tap setting after check $t$ | state carried forward |
| $F_t$ | temperature felt at check $t$ | old information |
| $T$ | target | 38 |
| $d$ | delay, in checks | 2 |
| $k$ | **reaction strength**: degrees of turn per degree of gap | 1 |

The smallest delay here is $d = 1$, meaning you feel each turn at the very next check.

#### 5. Your turn: react more gently

> [!question] Faded Example  
> Keep $d = 2$, but set $k = 0.5$: turn the tap by **half** the gap. Fill in checks 4 to 7.
>
| Check | Felt | Gap | Turn | New setting |
| --- | --- | --- | --- | --- |
| 1 | 22 | +16 | +8 | 30 |
| 2 | 22 | +16 | +8 | 38 |
| 3 | 30 | +8 | +4 | 42 |
| 4 | ? | ? | ? | ? |
| 5 | ? | ? | ? | ? |
| 6 | ? | ? | ? | ? |
| 7 | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| Check | Felt | Gap | Turn | New setting |
| --- | --- | --- | --- | --- |
| 4 | 38 | 0 | 0 | 42 |
| 5 | 42 | −4 | −2 | 40 |
| 6 | 42 | −4 | −2 | 38 |
| 7 | 40 | −2 | −1 | 37 |
>
> Each felt value is the **setting from two rows up**. You still overshoot, to 42 °C, because you still turn again before feeling the last turn. The extra turns are smaller, so each swing is smaller than the one before and the water settles near 38 °C.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

1. You act on **old information**.
2. While the effect is travelling, the gap *looks* unchanged, so you **correct it again**.
3. Those corrections **accumulate** in the tap setting.
4. When they arrive, together they are more than was needed, so you **overshoot**.
5. The same process then runs in the opposite direction, producing **oscillation**.

At work, feedback delay can hide in three places: **noticing** (a report arrives weekly), **deciding** (approval takes days) and **taking effect** (a new person needs training). When these happen one after another, their times add up.

#### Boundary conditions

- **Delay does not guarantee overshoot.** A gentle enough reaction approaches the target without passing it.
- **Delay is not the only cause.** If you turn by more than the whole gap ($k > 1$), you overshoot even when $d = 1$.
- **Waiting helps.** If you turn once and wait until you feel it before turning again, you avoid stacking corrections.
- **Real taps have stops.** A limit caps how far a swing can go, but does not remove its cause.

#### Misconception 1: "React harder and it settles sooner"

> [!question] Predict  
> Keep $d = 2$ and raise $k$ to **1.5**. The tap stops at 10 °C and 60 °C. Does this settle faster? What do you feel at checks 3 to 7?

> [!check]- Answer & Why  
> **Refute:** it gets worse. You feel **46, 60, 48, 15, 10 °C**: scalding, then freezing, with the tap hitting both stops.
>
| Check | Felt | Turn (1.5 × gap) | New setting |
| --- | --- | --- | --- |
| 1 | 22 | +24 | 46 |
| 2 | 22 | +24 | 70, stopped at **60** |
| 3 | 46 | −12 | 48 |
| 4 | 60 | −33 | 15 |
| 5 | 48 | −15 | 0, stopped at **10** |
| 6 | 15 | +34.5 | 44.5 |
| 7 | 10 | +42 | 86.5, stopped at **60** |
>
> **Repair:** reacting harder sends a *bigger* correction down the pipe before you can see any result. It may reach the target sooner the first time, but reaching it is different from staying there.

#### Misconception 2: "If results swing, outside demand must be swinging"

> [!question] Predict  
> In the first trace the felt temperature swung between 22 °C and 54 °C. Which outside condition was changing to cause that?

> [!check]- Answer & Why  
> **None.** The target stayed at 38 °C and the boiler never changed. **Refute:** the loop created the swing from its own delayed corrections, starting from one initial gap.
>
> **Repair:** test where the swing comes from. Stop adjusting for longer than the delay. In this model the temperature then holds steady, showing that the corrections were driving the swings. If swings continue while nobody adjusts, look for an outside cause. Both causes can be present at once.

---

### Contrasting Cases

#### Same shower, two different levers

**Reacting more gently** lowers $k$. **Shortening the delay** lowers $d$, for example with a shorter pipe.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" font-family="sans-serif" font-size="13">  
<title>Felt temperature under three shower settings (svg_diagram)</title>  
<rect width="640" height="360" fill="`#ffffff`" />  
<line x1="50" y1="310" x2="620" y2="310" stroke="`#444444`" />  
<line x1="50" y1="40" x2="50" y2="310" stroke="`#444444`" />  
<line x1="50" y1="175" x2="620" y2="175" stroke="`#999999`" stroke-dasharray="3 4" />  
<g fill="`#222222`" text-anchor="end"><text x="44" y="299">22</text><text x="44" y="179">38</text><text x="44" y="59">54</text></g>  
<g fill="`#222222`" text-anchor="middle"><text x="60" y="328">1</text><text x="110" y="328">2</text><text x="160" y="328">3</text><text x="210" y="328">4</text><text x="260" y="328">5</text><text x="310" y="328">6</text><text x="360" y="328">7</text><text x="410" y="328">8</text><text x="460" y="328">9</text><text x="510" y="328">10</text><text x="560" y="328">11</text><text x="610" y="328">12</text><text x="335" y="350">Check number; felt temperature in °C (svg_diagram)</text></g>  
<polyline fill="none" stroke="`#c62828`" stroke-width="3" points="60,295 110,295 160,175 210,55 260,55 310,175 360,295 410,295 460,175 510,55 560,55 610,175" />  
<polyline fill="none" stroke="`#1565c0`" stroke-width="3" stroke-dasharray="9 5" points="60,295 110,295 160,235 210,175 260,145 310,145 360,160 410,175 460,182.5 510,182.5 560,178.75 610,175" />  
<polyline fill="none" stroke="`#2e7d32`" stroke-width="4" stroke-dasharray="2 4" points="60,295 110,175 160,175 210,175 260,175 310,175 360,175 410,175 460,175 510,175 560,175 610,175" />  
<line x1="60" y1="18" x2="90" y2="18" stroke="`#c62828`" stroke-width="3" />  
<line x1="260" y1="18" x2="290" y2="18" stroke="`#1565c0`" stroke-width="3" stroke-dasharray="9 5" />  
<line x1="460" y1="18" x2="490" y2="18" stroke="`#2e7d32`" stroke-width="4" stroke-dasharray="2 4" />  
<g fill="`#222222`"><text x="96" y="22">delay 2, strength 1</text><text x="296" y="22">delay 2, strength 0.5</text><text x="496" y="22">delay 1, strength 1</text></g>  
</svg>

Gentleness has a price. At $d = 2$, using $k = 0.25$ never overshoots, but you stay chilly longer at the start. At $k = 0.1$, you still feel only about 30 °C at check 8.

A shorter delay lets you react firmly *and* safely. For this rule without tap stops:

| Delay $d$ | No overshoot if $k$ is at most | Swings die out if $k$ is below |
| --- | --- | --- |
| 1 | 1 | 2 |
| 2 | 0.25 | 1 |
| 3 | about 0.15 | about 0.62 |

The longer the delay, the gentler you must be. Shortening it often costs effort or money, while reacting gently may be available immediately. `[Inference]` A practical approach is to calm the reaction first, then work on the delay.

#### Example, example, non-example

|  | Heating a room | Adding reviewers to a slow review queue | Café lunch queue |
| --- | --- | --- | --- |
| **What happens** | Cold room, so the radiator goes up high; later it is stifling | Long queue, so trainees are added repeatedly; later reviewers sit idle | Queue rises at noon and falls by 2 p.m. every day |
| **Is someone correcting?** | Yes | Yes | No; staffing stays the same |
| **Delay** | Radiator and room warm slowly | Training takes weeks | No correction to delay |
| **Source of swing** | Delayed correction | Delayed correction | Outside demand (arrivals) |
| **First thing to try** | Smaller changes, then wait | Add fewer at a time; shorten training | Match capacity to the known rush |

The café is the **non-example**. Its queue rises and falls, but no balancing loop is producing that pattern.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a delayed correction can overshoot.

> [!check]- Answer & Why  
> Your information shows the situation before recent actions have taken effect. You therefore keep correcting a gap that is already being fixed. The extra corrections arrive later and carry the result past the target. A complete answer links **old information**, **repeated correction** and **later arrival**.

> [!question] 2. Discrimination  
> A help desk has two queues.
>
> - **Queue X** peaks every Monday. Its staffing never changes.
> - **Queue Y** swings over several weeks. Incoming requests are flat. Each week the manager changes staffing based on the queue, and staff changes take 3 weeks to take effect.
>
> Which queue shows delayed-correction oscillation, and how would you test it?

> [!check]- Answer & Why  
> **Queue Y.** It has a balancing correction, a delay, and swings without changing demand. Test it by holding further staff changes for more than 3 weeks, after letting changes already made take effect, and checking whether the repeating swing in staffing stops. The queue itself may still be draining or growing, depending on whether capacity matches arrivals.
>
> Queue X follows an outside weekly pattern, with no correction driving it.

> [!question] 3. Novel transfer  
> A team needs 10 trained agents and has 6. Each month the manager requests a change equal to the **full gap**. A positive number adds trainees; a negative number moves agents out. Either change takes effect **2 months later**. No changes were pending at the start.
>
> Trace the trained count for months 1 to 6. Then compare one gentler fix with one shorter-delay fix.

> [!check]- Answer & Why
>
| Month | Trained agents at check | Requested change |
| --- | --- | --- |
| 1 | 6 | +4 |
| 2 | 6 | +4 |
| 3 | 10 | 0 |
| 4 | 14 | −4 |
| 5 | 14 | −4 |
| 6 | 10 | 0 |
>
> The team overshoots to 14 and will swing back to 6. Month 2 repeats a request that was already on its way.
>
> - **Gentler:** request a quarter of the gap. In the rule's arithmetic it approaches 10 without passing it, but the team stays short longer. Real teams need whole people, so rounding would need checking.
> - **Shorter delay:** make changes take 1 month. The first request of 4 arrives by month 2, the gap is then zero, and the team stays at 10. This depends on training and handover actually being shortened without losing quality.

> [!question] 4. Spiral link: pictures of change over time  
> In the first trace, you feel exactly 38 °C at check 3. On a time-series graph, what is the **level**, what is the **steepness** around that point, and why is "we hit the target" misleading?

> [!check]- Answer & Why  
> The level is **38 °C**. The temperature rose 16 degrees from check 2 to check 3, and rises another 16 by check 4. Level tells you where you are; steepness tells you how fast you are moving. The gap is zero, but the tap is already at 54 °C, so the system is passing through the target rather than resting there.

---

### Retention Anchors

**Primitives**

- **Feedback delay:** time from a change until its effect shows up in the information you act on.
- **Overshoot:** going past the target.
- **Oscillation:** repeated swinging above and below the target.

**Causal edges**

- Longer delay → more chance to correct the same gap again.
- Stronger reaction + delay → bigger overshoot.
- Shorter delay → firmer reactions can be used safely.
- Gentler reaction → smaller swings, though too gentle means slow progress.

**Refuted**

- ~~Reacting harder always settles sooner.~~ It can widen the swings.
- ~~Swinging results always mean swinging demand.~~ A delayed correction can create swings on its own.

**One question to carry with you:** *"What have we already changed that has not shown up yet?"*
