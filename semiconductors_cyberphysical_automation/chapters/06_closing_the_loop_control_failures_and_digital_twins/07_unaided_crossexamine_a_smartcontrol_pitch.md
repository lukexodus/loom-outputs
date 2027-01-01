## Unaided: cross-examine a smart-control pitch

### Advance Organizer

In the scalding shower, you turn the tap, the hot water takes a few seconds to arrive, you keep turning, and then you get burned. A factory controller can make the same mistake, even with clever software behind it.

**Goal:** given a new "self-optimizing twin" pitch, you can answer three questions without help. A **digital twin** here means a computer model of a machine that is updated with live data. A **self-optimizing** twin also changes the machine's settings (its **recipe**) on its own.

| Pass | New term | Plain meaning | Question to ask |
| --- | --- | --- | --- |
| 1 | **Loop delay budget** | Every wait between an error happening and its correction taking effect, added up | How late does the controller learn what it did? |
| 2 | **Validated operating range** | The conditions under which the system was actually tested and checked | Which production conditions were never tried? |
| 3 | **Safe fallback behavior** | A response decided in advance for when a sensor or model cannot be trusted | What does the machine do then? |

**Use this procedure** whenever a system measures something and then acts on the result: tool recipes, heaters, cooling, robot positioning.

**Quick refreshers**

- **Noise, memory and hard limits:** smoothing noisy readings adds delay, and a controller that accumulates error can keep pushing after its actuator (the part that acts, such as a valve) has hit its limit.
- **When correcting makes things worse:** reacting too hard, too late or to random scatter can enlarge the error.
- **Missing physics:** a twin adjusted to fit one set of conditions knows nothing about causes that were never built into it.

One more reminder: **gain** is the share of the measured error that each correction tries to remove. A gain of 0.8 aims to remove 80%.

> [!question] Entry Prediction  
> A tool lays a thin film on one wafer at a time. In a demo, a twin with gain 0.8 removed a 10 nm thickness error within three wafers. During the demo, the tool **waited** for each measurement before starting the next wafer.
>
> In production it will not wait. Two more wafers will start before each reading can change the recipe. Same software, same gain. Will the error (a) shrink as before, (b) shrink more slowly, or (c) swing and grow?

> [!check]- Answer & Why  
> **(c), it swings and grows.** While old readings still show "too thick", the controller keeps cutting, even though earlier cuts are already on their way. The total cut is too large, so the film ends up too thin, and the controller then over-corrects in the other direction. This is the shower again. The demo never tested it, because waiting for each reading removed the delay's effect.

### Conceptual Why + Worked Example

**The pitch:** "Our self-optimizing twin removed a 10 nm film error within three wafers. Switch it on in production."

#### Pass 1: Total the loop delay budget

**Why:** a correction can only use what has already been measured. Any wafer that starts before the new recipe loads is made "blind" to that reading, and a started wafer cannot be recalled.

In production, a new wafer starts every 4 minutes.

| Step after a wafer finishes | Demo | Production |
| --- | --- | --- |
| Waiting for the measuring gauge | 0 min | 5.5 min |
| Measuring | 1.5 min | 1.5 min |
| Twin computes | 0.4 min | 0.4 min |
| Recipe loads | 0.1 min | 0.1 min |
| **Total** | **2.0 min** | **7.5 min** |
| Does the tool wait? | Yes | No |
| **Blind wafers** | **0** | **2** |

For a tool that does not wait:

$$
\text{blind wafers}=\frac{\text{total delay}}{\text{time per wafer}},\ \text{rounded up} = \frac{7.5}{4}\approx 1.9 \rightarrow 2
$$

Notice that the twin's 0.4 minutes is a small part of the 7.5. A fast computer does not make a fast loop.

```mermaid
flowchart LR
    T["Tool finishes a wafer"] --> Q["Waits for the gauge<br/>5.5 min"]
    Q --> M["Gauge measures<br/>1.5 min"]
    M --> C["Twin computes correction<br/>0.4 min"]
    C --> L["New recipe loads<br/>0.1 min"]
    L --> T
    M -. "reading not believable" .-> F["Fallback: freeze proven recipe,<br/>hold wafers, raise alarm"]
    C -. "outside tested range" .-> F
```

#### Replay the corrections with the delay

**Why:** the delay total matters only through what it does to the error, so step through it. Assume for now that the twin predicts the effect of each recipe change exactly, and that there is no noise.

Each new error = previous error − 0.8 × **the error in the newest reading available**.

| Wafer | No blind wafers | Two blind wafers |
| --- | --- | --- |
| 1 | 10 | 10 |
| 2 | 10 − 0.8×10 = 2 | 10 (no reading yet) |
| 3 | 2 − 0.8×2 = 0.4 | 10 (no reading yet) |
| 4 | 0.08 | 10 − 0.8×10 = 2 (uses wafer 1) |
| 5 | about 0 | 2 − 0.8×10 = **−6** (uses wafer 2) |
| 6 | about 0 | −6 − 0.8×10 = **−14** (uses wafer 3) |
| 7 | about 0 | −14 − 0.8×2 = **−15.6** |
| 8 to 11 | about 0 | −10.8, 0.4, 12.9, **21.5** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img">  
<title>Same gain, different delay (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="`#808080`">Same gain, different delay (svg_diagram)</text>  
<line x1="60" y1="35" x2="60" y2="280" stroke="`#808080`" />  
<line x1="60" y1="170" x2="610" y2="170" stroke="`#808080`" />  
<g font-size="11" fill="`#808080`" text-anchor="end">  
<text x="52" y="64">+20</text><text x="52" y="119">+10</text><text x="52" y="174">0</text><text x="52" y="229">−10</text><text x="52" y="284">−20</text>  
</g>  
<text x="16" y="170" font-size="11" fill="`#808080`" text-anchor="middle" transform="rotate(-90 16 170)">Thickness error (nm)</text>  
<g font-size="11" fill="`#808080`" text-anchor="middle">  
<text x="70" y="296">1</text><text x="118" y="296">2</text><text x="166" y="296">3</text><text x="214" y="296">4</text><text x="262" y="296">5</text><text x="310" y="296">6</text><text x="358" y="296">7</text><text x="406" y="296">8</text><text x="454" y="296">9</text><text x="502" y="296">10</text><text x="550" y="296">11</text><text x="598" y="296">12</text>  
<text x="334" y="311">Wafer number</text>  
</g>  
<polyline fill="none" stroke="`#2f81f7`" stroke-width="3" points="70,115 118,159 166,168 214,170 262,170 310,170 358,170 406,170 454,170 502,170 550,170 598,170" />  
<polyline fill="none" stroke="`#e5760a`" stroke-width="3" stroke-dasharray="8 5" points="70,115 118,115 166,115 214,159 262,203 310,247 358,256 406,229 454,168 502,99 550,52 598,53" />  
<line x1="90" y1="328" x2="120" y2="328" stroke="`#2f81f7`" stroke-width="3" />  
<text x="126" y="332" font-size="11" fill="`#808080`">Solid: no blind wafers (demo)</text>  
<line x1="350" y1="328" x2="380" y2="328" stroke="`#e5760a`" stroke-width="3" stroke-dasharray="8 5" />  
<text x="386" y="332" font-size="11" fill="`#808080`">Dashed: two blind wafers</text>  
</svg>

The demo was correct about what it showed. It showed nothing about the dashed line.

**Two repairs, with the reason each works:**

- **Lower the gain to 0.2.** The errors run 10, 10, 10, 8, 6, 4, 2.4, 1.2, 0.4, then dip only slightly below zero. Small steps mean that corrections still in progress cannot add up to a large overshoot.
- **Keep gain 0.8, but correct only every third wafer.** The errors run 10, 10, 10, 2, 2, 2, 0.4. Each correction is seen before the next is made.

The price of both is that wafers stay off target longer than the demo suggested.

#### Pass 2: Mark the validated operating range

**Why:** a test is evidence only about the conditions it contained. Delay is one of those conditions.

| Condition | Demo tested | Production needs | Covered? |
| --- | --- | --- | --- |
| Blind wafers | 0 | 2, more if the queue grows | No |
| Wafer type | Blank (no circuit pattern) | Several patterned products | No |
| Chamber condition | Freshly cleaned | Coating builds up between cleanings | No |
| Kind of error | One sudden 10 nm step | Steps, slow drift and noise | No |

"Not covered" does not mean "will fail". It means **nobody knows yet**.

#### Pass 3: State the safe fallback

**Why:** the controller drives the **reading** to target, not the real film. If the gauge develops a bias and reads 3 nm too thick, the twin thins the film until the screen shows zero error. The real film is then 3 nm too thin while everything looks perfect.

A fallback needs three parts:

| Fault | Trigger (how it is noticed) | Action | Condition to resume |
| --- | --- | --- | --- |
| Sensor wrong | A second, independent gauge checks every 25th wafer and disagrees by over 1.5 nm | Freeze the last verified recipe; hold wafers made since the last good check | Gauge recalibrated and agrees |
| Model wrong | Measured result misses the twin's prediction repeatedly, or total recipe change passes a set cap | Stop automatic corrections; raise an alarm; pause if the film is out of tolerance | Cause found, then twin retested |

Comparing the twin against the **same** gauge that feeds it would miss the bias. Both would share the error, which is a common-cause failure. The second gauge only checks now and then, so a fault can hide between checks. This is the blind spot between samples again.

**Verdict on the pitch:** the demo supports "stable with gain 0.8 on blank wafers, in a clean chamber, when the tool waits." It does not support switching on in production. Ask for a trial with the real queue, real products and an ageing chamber, a justified gain, and a tested fallback.

### Faded Example

**Pitch:** "Our twin keeps our polishing tool on target with gain 0.6." A polishing tool rubs a wafer's top film down to a set thickness, using a pad that slowly wears.

- The demo used a new pad, measured every wafer and waited for each result.
- Production starts a wafer every 3 minutes and does not wait.
- Only every 5th wafer is measured (5, 10, 15 and so on), and a correction is made only when a reading arrives.
- Delay: queue 9 min, measure 2 min, compute 0.3 min, load 0.2 min.

> [!question] Fill in the missing steps
>
> 1. Total delay = ____ min. Blind **wafers** after a measured wafer = ____.
> 2. Blind **corrections** (new corrections made before the last one is measured) = ____.
> 3. A sudden fault begins on wafer 6. How many wafers run with it before a corrected one starts? ____
> 4. Name two untested conditions: ____ and ____.
> 5. The gauge suddenly reports a thickness far outside anything ever seen. Trigger: given. Action: ____. Resume when: ____.

> [!check]- Answer & Why
>
> 1. 9 + 2 + 0.3 + 0.2 = **11.5 min**. 11.5 ÷ 3 ≈ 3.8, rounded up to **4 blind wafers**.
> 2. **Zero.** The next reading comes 5 wafers later, and the recipe has already changed by then. In the correction-by-correction replay, this behaves like the no-delay case, so gain 0.6 does not build up swings.
> 3. Wafers 6 to 14, so **9 wafers**. Wafers 6 to 9 go unmeasured, wafer 10 reveals the fault, and wafers 11 to 14 start before the new recipe loads. Wafer 15 is the first corrected one. A stable loop can still produce many bad wafers.
> 4. Any two of: worn pad, unmeasured wafers, queue delay, patterned products. A queue only 1 minute longer pushes the delay to 12.5 min, so wafer 15 would start on the old recipe.
> 5. **Action:** reject the reading, make no correction from it, hold the affected wafers and raise an alarm. Keep polishing only within a set wafer limit, if independent checks allow it. **Resume when:** the gauge passes a check on a sample of known thickness. Acting on an impossible reading would turn a sensor fault into a process fault.

The lesson to carry forward: **blind corrections decide whether the loop swings; blind and unmeasured wafers decide how much product is at risk.**

### Boundary Conditions & Failure Modes

**How far to trust the replay.** It assumes one setting, one reading, a fixed delay and an exact model. For that simple case only, these are the gain limits when correcting every wafer:

| Blind corrections | Errors eventually shrink only if gain is below about |
| --- | --- |
| 0 | 2 |
| 1 | 1 |
| 2 | 0.62 |
| 3 | 0.45 |

Being below the limit does not mean being well behaved. A gain close to it swings for a long time.

The procedure needs more than this table when:

- **The model is wrong.** If the tool responds 1.5 times as strongly as the twin expects, a gain of 0.8 acts like 1.2. That is stable with no delay and unstable with one blind correction. Adding live data does not supply a missing cause.
- **The delay varies.** Budget for a realistic bad day, not the average.
- **Readings are noisy.** High gain chases scatter. A moving-average filter helps, but its lag belongs in the delay budget.
- **The actuator hits a limit.** A controller that keeps accumulating error can wind up.
- **Conditions combine.** Testing a worn pad and a new product separately does not test them together.
- **"Off" or "freeze" is not safe.** Switching off cooling can cause damage, and a frozen recipe slowly goes wrong if the process drifts. State how long the fallback may run, and test the fallback itself.
- **Stable is not the same as accurate.** A biased gauge gives a calm loop at the wrong value.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A pitch says: "Our twin controls trench depth on our etching tool (it carves trenches into wafers). In testing it was stable at gain 0.5." The test waited for every result. Production corrects after every wafer, starts one every 5 minutes and does not wait. Delay: queue 12 min, measure 3 min, compute and load 1 min.
>
> 1. How many blind wafers, and what do you predict?
> 2. What was not validated?
> 3. The gauge freezes, always reporting "2 nm too deep". What happens after 10 corrections? Give a fallback.

> [!check]- Answer & Why
>
> 1. 16 min ÷ 5 = 3.2, rounded up to **4 blind wafers**. The limit is about 0.45 at three and is lower still at four, so gain 0.5 is **expected to swing and grow**. Lower the gain well below the limit and test it, or correct once every 5th wafer so each change is seen first.
> 2. The delay was not validated. Nothing stated shows that product variety, tool wear, drift or noise were tested either.
> 3. Each correction removes 0.5 × 2 = 1 nm of depth, so after 10 the trenches are **10 nm shallower**, while the screen still says "too deep". **Trigger:** identical readings repeating (real measurements scatter), or total recipe change passing a cap. **Action:** freeze the last verified recipe, hold suspect wafers, raise an alarm. **Resume:** after the gauge is checked against a known sample. The cap matters because it works even if you did not foresee the particular fault.

> [!question] Transfer: a new setting  
> "A year of winter data trained our self-optimizing twin to hold a chip-printing machine's lens at constant temperature by moving a cooling-water valve. It reads a sensor every 60 s and corrects with gain 0.9. Deploy it in June."
>
> After a reading: compute 5 s, valve moves 15 s, water reaches the lens 90 s, sensor responds 60 s.
>
> Cross-examine the pitch using all three passes.

> [!check]- Answer & Why  
> **Delay:** 5 + 15 + 90 + 60 = **170 s** before a reading can reflect the change. The readings at 60 s and 120 s are blind, and the one at 180 s is the first informed one. That is 2 blind corrections, and 0.9 is above the rough limit of 0.62. Temperature changes gradually, so this simple replay is only a screening test. It is enough to demand a proper delayed test before deployment.
>
> **Range:** winter data does not cover summer supply water. Also ask about a worn pump, a fully open valve and heavier machine use.
>
> **Fallback:** if the sensor falsely reads cold, the twin closes the valve and the lens overheats. **Trigger:** an implausible reading or disagreement with a second sensor. **Action:** move the valve to a fixed position proven safe under summer load, raise an alarm, and pause printing if temperature cannot be confirmed. **Resume:** after the sensor is verified. "Close the valve and stop controlling" would not be safe.

### Retention Anchors

**Decision triggers**

- "It worked in the demo" → ask: **did the machine wait for the measurement?**
- "Updates in seconds" → total **every** delay, not only computing time.
- "Trained on lots of data" → list the conditions that data did **not** contain.
- "Self-optimizing" → ask what happens when the sensor or the model is wrong.

**Invariants**

- More blind corrections leave less room for gain.
- A test says nothing certain about conditions it never contained.
- A controller fixes what the sensor reports, which may differ from reality.
- A fallback is a **trigger, an action and a condition to resume**.

**Error traps**

- Treating a successful demo as proof of stability in production.
- Confusing a stable loop with a correct one.
- Checking a twin only against the sensor that feeds it.
- Assuming "switch it off" is always safe.
