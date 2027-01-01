## Loops That Amplify and Loops That Damp

### Advance Organizer

In the last unit you sized the **forcing**, the nudge to a planet's energy balance. This unit asks what the planet does next: does the nudge grow or shrink? You need this to judge claims like "this starts a vicious cycle, so warming will run away."

We need loop tracing **first** because the next unit calculates warming, and you have to know what is pushing with the nudge and what is pushing against it.

**Three things you already have:**

- **Albedo** is the fraction of sunlight reflected. Reflected light doesn't heat the reflecting surface, so absorbed = incoming × (1 − albedo).
- **A warmer object gives off more infrared**, which lets a planet settle at a temperature.
- **Forcing** is an imposed change to the energy balance, in W/m².

Numbers in this unit are made-up teaching values unless a source is cited.

> [!question] Entry Prediction  
> A nudge would warm a model planet by 1 °C on its own. That warming triggers a process that adds half as much again (0.5 °C). The extra 0.5 °C triggers it again, adding half of *that*, and so on forever.
>
> Where does the total end up?  
> **A.** It grows without limit. **B.** 1.5 °C. **C.** 2 °C. **D.** 1 °C.

> [!check]- Answer & Why  
> **C.** The additions are 1 + 0.5 + 0.25 + 0.125 + … They never stop, but they shrink so fast that the total closes in on 2 °C. If you chose A, hold on to that idea. This unit shows what would have to be different for it to be true.

---

### Intuition to Formalism

#### Concrete: a patch of sea ice

A **feedback** is a chain of causes that comes back around and pushes on the thing that started changing.

**Worked example.** A patch of ocean is covered in ice. It receives 200 W/m² of sunlight. A nudge warms it.

| Step | What happens | Why |
| --- | --- | --- |
| 1 | Temperature rises | The nudge adds energy |
| 2 | Ice melts, exposing water | Warmth melts ice |
| 3 | Albedo falls from 0.60 to 0.10 | Dark water reflects less than ice |
| 4 | Absorbed sunlight rises from 80 to 180 W/m² | 200 × 0.40 = 80, then 200 × 0.90 = 180 |
| 5 | Temperature rises **further** | More energy is absorbed |

Step 5 pushes the same way as step 1, so the loop **reinforces** the change.

The extra 100 W/m² applies to the patch only. If the patch covered 1% of the planet, with the same sunlight, the planet-wide average would be about 1 W/m². Always check what area a number is averaged over.

Now run it backwards: cooling → more ice → more reflection → less absorbed → **more cooling**. A reinforcing loop amplifies a change in *either* direction.

#### Representational: draw the loops

Label each arrow:

- **Same:** cause goes up, effect goes up (or both go down).
- **Opposite:** cause goes up, effect goes down (or the reverse).

```mermaid
flowchart LR
    T["Surface temperature"]
    V["Water vapour in air"]
    E["Infrared escaping to space"]
    I["Snow and ice area"]
    A["Albedo"]
    S["Sunlight absorbed"]
    T -->|"same: warmer glows harder"| E
    E -->|"opposite: more escape cools"| T
    T -->|"same"| V
    V -->|"opposite: traps heat"| E
    T -->|"opposite: melts"| I
    I -->|"same"| A
    A -->|"opposite"| S
    S -->|"same"| T
```

Follow one loop from temperature back to temperature and **count the "opposite" arrows**.

| Loop | Opposite arrows | Type |
| --- | --- | --- |
| Temperature → escaping infrared → temperature | 1 (odd) | **Balancing**: pushes against the change |
| Temperature → water vapour → escape → temperature | 2 (even) | **Reinforcing**: pushes with the change |
| Temperature → ice → albedo → absorbed → temperature | 2 (even) | **Reinforcing** |

Zero counts as even. Reinforcing loops are also called **positive** feedbacks, and balancing loops **negative** feedbacks.

> [!question] Checkpoint 1 (faded trace)  
> Start with **cooling** and go around the water-vapour loop. Fill in: temperature falls → vapour ___ → infrared escape ___ → temperature ___.

> [!check]- Answer & Why  
> Vapour **falls** (cooler air holds less) → escape **rises** (less gas is absorbing infrared) → temperature **falls further**. The return push matches the starting change, so the loop reinforces cooling too.

#### A balance sheet: all the loops together

Keep the books at one boundary, **space**, so no flow is counted twice. A nudge of 4 W/m² opens a gap: the planet now absorbs more than it sends out.

Suppose 1 °C of warming would close that gap if nothing else changed. But warming also adds vapour (less infrared escapes) and removes ice (more sunlight is absorbed). Both **reopen** part of the gap.

| Round | Gap to close (W/m²) | Warming that closes it (°C) | Reopened by vapour | Reopened by ice | Total warming (°C) |
| --- | --- | --- | --- | --- | --- |
| 1 | 4 | 1 | 1.5 | 0.5 | 1 |
| 2 | 2 | 0.5 | 0.75 | 0.25 | 1.5 |
| 3 | 1 | 0.25 | 0.375 | 0.125 | 1.75 |
| 4 | 0.5 | 0.125 | 0.1875 | 0.0625 | 1.875 |

Each new gap is half the one before, so the total approaches 2 °C. A round is a bookkeeping step, not a stretch of time.

#### Abstract: the rule

Call the share of a warming that the other loops hand back the **pass-along share**, $f$. Here $f = 0.5$.

The total warming $T$ is the first response $T_0$ plus the share handed back from the total:

$$
T = T_0 + fT
$$

Rearranging:

$$
T = \frac{T_0}{1-f}
$$

$T_0$ already includes the balancing effect of extra infrared. $f$ collects the other loops.

| Pass-along share $f$ | Total, when $T_0 = 1$ °C | Meaning |
| --- | --- | --- |
| −0.25 | 0.8 °C | Other loops damp the change |
| 0 | 1 °C | No other loops |
| 0.5 | 2 °C | Amplified, settles |
| 0.9 | 10 °C | Strongly amplified, still settles |
| 1 or more | No settled total | Runaway in this simple model |

For $f$ of 1 or more, each round is at least as large as the last, so don't use the formula there.

> [!question] Checkpoint 2 (faded calculation)  
> $T_0 = 2$ °C and $f = 0.2$. Write the first three additions, then find the total.

> [!check]- Answer & Why  
> The additions are 2, 0.4 and 0.08. The total is $2 / (1 - 0.2) = 2.5$ °C. Each addition is only one fifth of the last, so the sum settles quickly.

---

### First-Principles Mechanism & Misconceptions

#### Why these loops exist

**Water-vapour loop.** Warmer air can hold more water vapour, and water vapour absorbs infrared. Global water vapour rises about 7% per °C of warming. Vapour condenses and falls out when air cannot hold it, so temperature largely controls how much stays. That makes it mainly a **feedback** responding to a nudge. CO₂ does not condense at Earth's surface temperatures, so added CO₂ can act as the nudge. [ipcc](https://ipcc.ch/report/ar6/wg1/chapter/chapter-4?trk=public_post_comment-text)

**Ice–albedo loop.** Ice and snow reflect more than the darker surfaces beneath them. The loop needs ice or snow that can change. Where none is left to melt, that link stops.

**Balancing emission loop.** A warmer planet sends out more infrared, which drains the surplus that caused the warming.

The IPCC, the UN's climate science assessment body, reports with high confidence that the water-vapour and surface-reflection feedbacks are both reinforcing (it assesses vapour together with a related temperature-with-height effect). [ipcc](https://www.ipcc.ch/report/ar6/wg1/downloads/report/IPCC_AR6_WGI_TS.pdf)

**Clouds need care.** They reflect sunlight (cooling) and trap infrared (warming), so one arrow can't give the answer. The IPCC assesses their net effect as amplifying, and as the biggest source of uncertainty among feedbacks. [ipcc](https://www.ipcc.ch/report/ar6/wg1/downloads/report/IPCC_AR6_WGI_TS.pdf)

#### Misconception 1: "Positive feedback is good"

> [!question] Predict  
> A report says melting snow creates a "positive feedback." Is that good news?

> [!check]- Answer & Why  
> **Refute:** "Positive" is not a judgement. It says the loop pushes in the same direction as the starting change.
>
> **Repair:** Say "reinforcing." Whether the result is good or harmful is a separate question, answered by looking at who and what is affected.

#### Misconception 2: "Any reinforcing loop means runaway"

> [!question] Predict  
> Earth has reinforcing loops. Must its warming therefore grow without limit?

> [!check]- Answer & Why  
> **Refute:** No. In the balance sheet, two reinforcing loops doubled the warming, and it still settled. Runaway in the simple model needs $f \geq 1$: the reinforcing loops must hand back at least as much as each round closes.
>
> **Repair:** Ask "**How big is the return push compared with the balancing one?**", not just "Is there a reinforcing loop?"

For the real planet, the IPCC finds that the other feedbacks combined amplify the basic warming response. It also finds it virtually certain that the net result, including extra emission, is still stabilizing. [ipcc](https://www.ipcc.ch/report/ar6/wg1/chapter/technical-summary?trk=public_post_comment-text)[ipcc](https://www.ipcc.ch/report/ar6/wg1/chapter/chapter-7)

**Limits of this rule**

- $f$ need not stay constant. The IPCC expects the net stabilizing effect to weaken as global temperature rises. [ipcc](https://www.ipcc.ch/report/ar6/wg1/chapter/technical-summary?trk=public_post_comment-text)
- "Settles" does not mean "small" or "harmless." Look at $f = 0.9$.
- A stabilizing global energy balance does not show that a particular ice sheet or ecosystem will recover its old state. That needs its own evidence.

---

### Contrasting Cases

| Case | Chain | Returns to its start? | Verdict |
| --- | --- | --- | --- |
| Snow spreads during cooling | Colder → more snow → more reflection → colder | Yes | Reinforcing |
| Hot surface | Hotter → more infrared leaves → cooler | Yes | Balancing |
| Rabbits and foxes (simplified) | More rabbits → more foxes → fewer rabbits | Yes, one opposite arrow | Balancing |
| **Non-example:** the Sun brightens | Brighter Sun → warmer Earth | No: Earth's warmth doesn't change the Sun | Forcing, not feedback |
| **Non-example:** habitat loss | Warmer → less sea ice → seals lose resting sites | Not as written | A consequence; this chain has no return arrow |

The last row is a chain that stops. The same ice loss *is also* part of a loop, through albedo. Trace the particular chain being claimed.

---

### Exit Check

Answer each before opening it. Write or say your reasoning.

> [!question] 1. Mechanism  
> Without using the word "feedback," explain how a process can keep adding warming and still produce a limited total.

> [!check]- Answer & Why  
> Each extra warming causes a further addition **smaller** than itself. The additions shrink toward zero, so their sum approaches a fixed value. If each were as large as the last or larger, there would be no settled total.

> [!question] 2. Discrimination  
> Classify each as reinforcing, balancing or no loop.  
> **(a)** A lake warms, so it gives off more infrared, which cools it.  
> **(b)** A volcanic eruption throws up a reflective haze that cools the planet.  
> **(c)** Cooling lowers water vapour, so more infrared escapes, causing more cooling.

> [!check]- Answer & Why  
> **(a)** Balancing: the response opposes the warming.  
> **(b)** No loop as described: the cooling does not cause the eruption. The haze is a forcing.  
> **(c)** Reinforcing: the return push is also cooling. Direction of temperature change does not decide the loop type.

> [!question] 3. Transfer: audit a flawed assessment  
> A land-use study says: "Warming will shrink spring snow cover and expose dark soil. This is a positive feedback, so it benefits the region. Being positive feedback, it will also cause runaway warming." Its model has $T_0 = 1.5$ °C and $f = 0.25$, with $f$ treated as constant.
>
> Trace the loop, find the errors and calculate the total.

> [!check]- Answer & Why  
> **Loop:** warmer → less snow → lower albedo → more absorbed → warmer. It has two opposite arrows, so it is reinforcing.
>
> **Error 1:** "Positive" describes direction, not benefit.
>
> **Error 2:** A reinforcing loop need not run away. The study's own value of $f$ is below 1.
>
> **Total:** $1.5 / (1 - 0.25) = 2$ °C. The loop adds 0.5 °C.

> [!question] 4. Spiral link  
> During cooling, ice forms on a patch receiving 200 W/m². Its albedo rises from 0.10 to 0.60. How does absorption change? Does the reflected light heat the patch? What works against further cooling?

> [!check]- Answer & Why  
> Absorption falls from 180 to 80 W/m², a drop of 100 W/m². The reflected light does not heat the patch. As things cool they give off **less** infrared, which reduces energy loss and works against further cooling. That is the balancing loop running in the cooling direction.

---

### Retention Anchors

**Primitives**

- **Reinforcing:** the return push goes with the change (even number of opposite arrows).
- **Balancing:** the return push goes against the change (odd number).
- **Forcing** starts the change from outside the loop. **Feedback** is triggered by the change and returns to it.

**Causal edges**

- Warmer → more water vapour → less infrared escapes → warmer.
- Warmer → less ice → lower albedo → more absorbed → warmer.
- Warmer → more infrared emitted → pushes back toward cooler.
- In the simple model, $T = T_0/(1-f)$ for steady shares below 1.

**Refuted**

- "Positive means good." It means reinforcing.
- "Reinforcing means runaway." Size relative to the balancing effect matters.
