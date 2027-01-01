## Measure, compare, act

### Advance Organizer

Chapter 5 was about getting a trustworthy reading. This chapter is about **doing something** with it.

A chip factory bakes the light-sensitive resist on a **hot plate**, a flat heated metal surface. If the bake temperature is wrong, printed lines can come out the wrong width, some dies fail, and yield drops. The problem is how to hold a temperature when the surroundings keep changing.

**Two quick refreshers:**

- *Reading curves:* a steep curve means fast change, and a curve that flattens out is settling.
- *The heater that chased static:* random scatter in a reading can make a heater react to changes that never happened, and averaging calms this but adds lag.

> [!question] Entry Prediction  
> A hot plate starts at room temperature, 20 °C. You want 100 °C. A rule sets the heater to **3 watts for every degree still missing**. The plate also leaks heat into the room.
>
> Where will the temperature come to rest: (a) exactly 100 °C, (b) above 100 °C, or (c) below 100 °C? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(c), and for the plate in this unit it rests at 80 °C.** At 100 °C nothing is missing, so the rule gives 0 watts. But a hot plate with 0 watts cools down. It can only rest where some degrees are still missing, enough to call for the power that replaces the leak.

---

### Intuition to Formalism

#### Concrete: a fixed knob, then a watched knob

Our plate is invented for teaching, with easy numbers:

- To stay warm, it needs **1 watt for every degree above the room**. Holding 100 °C (80 degrees above) takes 80 W.
- Time moves in equal steps. In each step, every watt adds 0.1 °C, and the leak removes one tenth of the plate's rise above the room.

**Plan A: set the knob to 80 W and walk away.** If nothing changes, the plate creeps up to 100 °C. Now someone switches on a fan, and the plate leaks twice as fast. The same 80 W now holds only **60 °C**, and the knob never finds out.

This is an **open loop**: the action does not depend on the result.

**Plan B: keep reading the thermometer, and set the power from what you see.** This is a **closed loop**, also called **feedback**: the result is measured and fed back to choose the next action.

Three words make Plan B exact:

- **Target:** the value you want (100 °C).
- **Error:** target minus reading. A reading of 70 °C gives an error of 30 °C.
- **Controller:** whatever turns the error into an action, whether a person or a circuit.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" role="img" aria-label="(svg_diagram) Closed heating loop">  
<title>(svg_diagram) Closed heating loop: the measured result feeds back into the action</title>  
<rect x="0" y="0" width="720" height="260" fill="`#ffffff`" />  
<g fill="none" stroke="#222" stroke-width="1.6">  
<rect x="8" y="80" width="90" height="44" rx="6" />  
<circle cx="155" cy="102" r="22" />  
<rect x="230" y="80" width="110" height="44" rx="6" />  
<rect x="405" y="80" width="80" height="44" rx="6" />  
<rect x="545" y="80" width="100" height="44" rx="6" />  
<rect x="320" y="190" width="100" height="44" rx="6" />  
<path d="M98,102 L133,102" marker-end="url(#ah61)" />  
<path d="M177,102 L230,102" marker-end="url(#ah61)" />  
<path d="M340,102 L405,102" marker-end="url(#ah61)" />  
<path d="M485,102 L545,102" marker-end="url(#ah61)" />  
<path d="M645,102 L712,102" marker-end="url(#ah61)" />  
<path d="M678,102 L678,212 L420,212" marker-end="url(#ah61)" />  
<path d="M320,212 L155,212 L155,124" marker-end="url(#ah61)" />  
<path d="M595,32 L595,80" marker-end="url(#ah61)" stroke-dasharray="5 4" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="#222" text-anchor="middle">  
<text x="53" y="99">Target</text><text x="53" y="116">100 °C</text>  
<text x="155" y="107">−</text>  
<text x="155" y="68">compare</text>  
<text x="203" y="94">error</text>  
<text x="285" y="99">Controller</text><text x="285" y="116">× K</text>  
<text x="372" y="94">power</text>  
<text x="445" y="107">Heater</text>  
<text x="515" y="94">heat</text>  
<text x="595" y="107">Hot plate</text>  
<text x="678" y="72">temperature</text>  
<text x="595" y="22">fan draft (outside upset)</text>  
<text x="370" y="217">Sensor</text>  
<text x="240" y="204">reading</text>  
</g>  
</svg>

#### Representational: run the loop as a table

Now choose a rule for the controller. **Proportional action** means the power is proportional to the error:

> power = **K** × error

**K** is the **gain**: how many watts the controller sends per degree of error. Each row of the table does four things:

1. Read the temperature and find the error.
2. Multiply by K to get the power.
3. Add the heating (0.1 × power).
4. Subtract the leak (0.1 × rise above 20 °C).

The plate in these tables has a heater large enough to supply every number shown, and each reading is true and current.

**Worked example 1: gain K = 1**

| Step | Reading (°C) | Error (°C) | Power (W) | Heating (+°C) | Leak (−°C) | New temp (°C) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 80 | 80 | 8 | 0 | 28 |
| 2 | 28 | 72 | 72 | 7.2 | 0.8 | 34.4 |
| 3 | 34.4 | 65.6 | 65.6 | 6.56 | 1.44 | 39.52 |
| … | … | … | … | … | … | … |
| rest | 60 | 40 | 40 | 4 | 4 | 60 |

**Why it stops at 60:** as the plate warms, the error shrinks, so the power falls. Meanwhile the leak grows. At 60 °C the two are equal (4 in, 4 out), so nothing changes.

**Worked example 2: gain K = 3**

| Step | Reading (°C) | Error (°C) | Power (W) | Heating (+°C) | Leak (−°C) | New temp (°C) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 80 | 240 | 24 | 0 | 44 |
| 2 | 44 | 56 | 168 | 16.8 | 2.4 | 58.4 |
| 3 | 58.4 | 41.6 | 124.8 | 12.48 | 3.84 | 67.04 |
| … | … | … | … | … | … | … |
| rest | 80 | 20 | 60 | 6 | 6 | 80 |

**Why it is faster and ends closer:** every degree of error now buys three times the power. The plate climbs harder early on, and a smaller leftover error is enough to cover the leak.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" role="img" aria-label="(svg_diagram) Temperature against step for gain 1 and gain 3">  
<title>(svg_diagram) Higher gain climbs faster and rests closer to target</title>  
<rect x="0" y="0" width="720" height="290" fill="`#ffffff`" />  
<g fill="none" stroke="#222" stroke-width="1.4">  
<path d="M70,30 L70,250 L600,250" />  
<path d="M70,50 L690,50" stroke-dasharray="8 5" />  
<path d="M70,100 L600,100" stroke="`#0b5fa5`" stroke-dasharray="2 4" />  
<path d="M70,150 L600,150" stroke="`#b34700`" stroke-dasharray="2 4" />  
</g>  
<polyline fill="none" stroke="`#b34700`" stroke-width="2.5" points="70,250 135,230 200,214 265,201 330,191 395,183 460,176 525,171 590,167" />  
<polyline fill="none" stroke="`#0b5fa5`" stroke-width="2.5" points="70,250 135,190 200,154 265,132 330,119 395,112 460,107 525,104 590,102" />  
<g stroke="#222" stroke-width="1.2">  
<path d="M625,50 L625,100" /><path d="M675,50 L675,150" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="#222">  
<text x="80" y="42">target 100 °C</text>  
<text x="420" y="92" fill="`#0b5fa5`">K = 3 rests at 80</text>  
<text x="420" y="142" fill="`#b34700`">K = 1 rests at 60</text>  
<text x="630" y="80">gap 20</text>  
<text x="680" y="125">gap</text><text x="680" y="141">40</text>  
<text x="40" y="255">20</text><text x="40" y="155">60</text><text x="40" y="105">80</text><text x="36" y="55">100</text>  
<text x="70" y="268">0</text><text x="326" y="268">4</text><text x="586" y="268">8</text>  
<text x="300" y="285">step</text>  
<text x="8" y="20">°C</text>  
</g>  
</svg>

> [!question] Faded example: your turn with K = 7  
> Start at 20 °C.
>
> 1. Fill in steps 1 and 2.
> 2. Find the resting temperature. Try resting errors until heating equals leak.

> [!check]- Answer & Why  
> **Step 1:** error 80, power 560 W, heating 56, leak 0, new temperature **76 °C**.
>
> **Step 2:** error 24, power 168 W, heating 16.8, leak 5.6, new temperature **87.2 °C**.
>
> **Rest:** an error of 10 gives 70 W, so heating is 7. The temperature is then 90 °C, the rise is 70, and the leak is 7. They match, so it rests at **90 °C**.
>
> **Why:** more watts per degree means a smaller error can pay for the leak. It also means a much bigger power demand at the start (560 W against 80 W at K = 1).

#### Comparing the three gains

| Gain K (W per °C) | Rests at | Remaining gap | Distance to resting point left after each step | Steps to cover 95% of the trip |
| --- | --- | --- | --- | --- |
| 1 | 60 °C | 40 °C | × 0.8 | 14 |
| 3 | 80 °C | 20 °C | × 0.6 | 6 |
| 7 | 90 °C | 10 °C | × 0.2 | 2 |

#### Abstract: the rule underneath

With target $r$, reading $y$, power $u$ and gain $K$:

$$
e = r - y \qquad u = K \times e
$$

The plate is at rest when power in equals power leaking out. Let $L$ be the leak in watts per degree, and $D$ the target's height above room temperature. At rest the plate sits $D - e$ degrees above the room, so:

$$
K \times e = L \times (D - e) \quad\Rightarrow\quad e_{\text{rest}} = \frac{L \times D}{K + L}
$$

For our plate, $L = 1$ and $D = 80$, so the gap is $80 / (K + 1)$. A larger $K$ shrinks the gap, but no finite $K$ makes it zero.

---

### First-Principles Mechanism & Misconceptions

#### Why the gap remains

A proportional controller makes power **only out of error**. No error means no power. A plate that leaks needs power just to stay where it is, so it must keep some error. Textbooks call this leftover the **steady-state error**.

Picture filling a leaking bucket, where you pour faster the farther the water is below a painted line.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![A leaking bucket fed by a hose, with the water resting below a painted target line and equal streams entering and leaving.](Attachments/ch06_it01_v1.jpg)
*The level rests where pouring matches leaking, which is below the line.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

Water level stands for temperature, pour rate for heater power, the hole for heat loss, and the painted line for the target. The analogy breaks in the detail of the leak: a real bucket's outflow does not grow in direct proportion to water height, while our plate's leak does grow in proportion to its rise.

#### Misconception 1: "The controller knows the right setting in advance"

> [!question] Predict  
> The K = 3 loop is resting at 80 °C with 60 W. A fan doubles the leak. The controller is not told about the fan. What happens to the power?

> [!check]- Answer & Why  
> **Refute:** the controller needs no knowledge of the fan. The plate cools, the error grows, and the same multiplication produces more power. It comes to rest at **68 °C with 96 W** (error 32 °C).
>
> **Repair:** a proportional controller does not look up or work out the correct wattage. It reacts to the error in front of it. The final power is where the loop *ends up*, and it may still leave the plate short of target.

#### Misconception 2: "Turning up the gain always improves control"

> [!question] Predict  
> The sensor has come partly unstuck and now reads **20 °C low**. Which gain leaves the *real* plate closer to 100 °C: K = 3 or K = 7?

> [!check]- Answer & Why  
> **Refute:** K = 3 does. The controller only sees the reading, so it behaves as if the target were 120 °C.
>
> - At K = 3, the real temperature rests at **95 °C** (5 °C low).
> - At K = 7, it rests at **107.5 °C** (7.5 °C high).
>
> **Repair:** higher gain pulls the *reading* closer to the target. If the reading is biased, the real plate follows the bias. At K = 3, the usual gap happened to hide part of the sensor fault.

Sensor scatter is another cost. If a reading jitters by 1 °C, the power jitters by 1 W at K = 1 and by 7 W at K = 7, because the controller multiplies the scatter along with the real error.

#### Where this table stops applying

- The resting formula says where the plate sits **if it comes to rest**. It does not promise that every gain gets there smoothly.
- This unit tests gains only up to 7. Do not assume the same pattern continues for much larger ones.
- The table assumes a current reading and a heater that can deliver the requested power. A pitch that omits these conditions has not shown that its gain will work.

---

### Contrasting Cases

Ask two questions: **Is the result measured? Does that measurement change the action?** A loop is closed only if both answers are yes.

| Case | Measured? | Changes the action? | Verdict |
| --- | --- | --- | --- |
| Person adjusting a shower by feel | Yes | Yes | Closed loop, run by a human |
| Oven thermostat | Yes | Yes | Closed loop. Many simple ones switch fully on or off, so they are not proportional |
| Toaster with a timer | No | No | Open loop, although automatic |
| **Non-example:** fixed-power plate with a temperature logger | Yes | No | Open loop. Recording is not controlling |

"Automatic" and "closed loop" are separate properties. A person can close a loop, and a fully automatic machine can run open loop.

#### Is closed always better?

| Controller | Normal resting temp | With the fan | Change caused by fan |
| --- | --- | --- | --- |
| Open loop, fixed 80 W | 100 °C | 60 °C | 40 °C |
| Closed, K = 1 | 60 °C | 46.7 °C | 13.3 °C |
| Closed, K = 3 | 80 °C | 68 °C | 12 °C |
| Closed, K = 7 | 90 °C | 82.2 °C | 7.8 °C |

Feedback makes the result **move less** when conditions change. It does not guarantee the result is **closer to target**. The weak K = 1 loop is worse than the fixed knob both with and without the fan.

---

### Exit Check

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a proportional-only heating loop rests below its target.

> [!check]- Answer & Why  
> The controller's power is gain × error, so zero error means zero power. A leaking plate needs power to hold its temperature. It therefore rests where the leftover error is just large enough to produce the power that replaces the leak.

> [!question] 2. Discrimination  
> Classify each as open or closed loop:
>
> - (a) An etching machine removes material for a fixed 60 seconds.
> - (b) A pump's speed is continually set from a chamber's pressure gauge.
> - (c) A wall screen shows chamber pressure while the pump runs at a fixed speed.

> [!check]- Answer & Why
>
> - (a) **Open:** the timer does not check how much material was removed.
> - (b) **Closed:** the measured pressure changes the pump's action.
> - (c) **Open:** there is a measurement, but it never reaches the pump. If a person watched the screen and adjusted the pump, that person would close the loop.

> [!question] 3. Novel transfer  
> A wafer-cleaning liquid bath should be at 60 °C in a 20 °C room. It needs 5 W per degree above the room. A vendor offers a proportional controller with K = 15 W per °C and says: "Raise the gain to 35 and you will hit 60 °C exactly, whatever sensor you use."
>
> Assume the bath settles at both gains. Find the resting temperature for each, then judge the claim.

> [!check]- Answer & Why  
> Here $L = 5$ and $D = 40$, so $L \times D = 200$.
>
> - K = 15: gap = 200 / 20 = **10 °C**, so it rests at 50 °C.
> - K = 35: gap = 200 / 40 = **5 °C**, so it rests at 55 °C.
>
> **The claim is false on both counts.** Raising the gain halves the gap but does not remove it. A biased sensor also shifts the real temperature, because the loop acts on the reading. You would ask for evidence that the bath settles at gain 35, that the heater can supply the starting demand (35 × 40 = 1,400 W), and how accurate the sensor is.

> [!question] 4. Spiral link: the heater that chased static  
> In the bath above, K = 35 and the sensor reading scatters by about 0.5 °C. How much does the power scatter? What would averaging 4 readings do, and what would it cost or fail to fix?

> [!check]- Answer & Why  
> The power scatters by about 35 × 0.5 = **17.5 W**. For independent random noise, averaging 4 readings cuts the scatter by $\sqrt{4} = 2$, to 0.25 °C, so the power scatter falls to about **8.75 W**.
>
> The cost is filter lag: the average responds late to real changes. It also does nothing for bias, because a constant offset survives averaging.

---

### Retention Anchors

**Primitives**

- **Error** = target − reading.
- **Open loop:** the action ignores the result. **Closed loop:** the measured result changes the action.
- **Proportional action:** action = gain × error.

**Causal edges**

- Higher gain → more action per degree → faster approach and smaller resting gap (within the range tested here).
- A leaking system + proportional-only action → a gap must remain to produce the holding power.
- Higher gain → sensor scatter is passed to the heater more strongly.
- Biased sensor → the loop steers the reading, so the real value is off.

**Refuted beliefs**

- ✗ "The controller knows the right setting." ✓ It reacts to the error it sees.
- ✗ "More gain is always better." ✓ It cannot correct a false reading, and it amplifies scatter.
- ✗ "Closed loop means on target." ✓ It means less sensitive to upsets, which is a different promise.
