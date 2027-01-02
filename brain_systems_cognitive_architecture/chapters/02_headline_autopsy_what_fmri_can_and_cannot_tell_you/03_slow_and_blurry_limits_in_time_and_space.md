## Slow and Blurry: Limits in Time and Space

### Advance Organizer

You know that fMRI tracks a **blood** signal (BOLD, blood-oxygen-level-dependent), not spikes. This unit asks the next question: **how fine a detail can that signal show?**

There are two limits:

- **Time:** how close together two events can be and still be told apart.
- **Space:** how small a thing the scan can pick out.

A headline can fail on either one. If it claims a detail finer than the measurement can deliver, the study's data cannot support it.

> [!question] Entry Prediction  
> A person in a scanner sees two brief flashes, **0.2 seconds apart**. Both drive the same small patch of brain. What will the blood signal from that patch look like?
>
> A. Two separate bumps, 0.2 seconds apart  
> B. One larger bump, arriving seconds later  
> C. One bump at the exact moment of the flashes
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> **B.** Blood flow changes over seconds. Each flash starts its own slow rise and fall, and the two overlap almost completely. The scanner records their combined total, which looks like one bump. A is what you would expect if the signal were as fast as the neurons. C ignores the time blood vessels take to respond.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one second inside a scanner

Mia lies in a scanner. A face appears. Within about half a second she recognises it, and by one second she has pressed a button.

Her neurons have done the whole job in about one second. The blood response has barely started. It peaks about **5 seconds** after a brief event and takes well over 10 seconds to settle.

This lag between neural activity and the blood response is the **hemodynamic delay** (*hemo* means blood, *dynamic* means changing, so read it as "blood-response delay").

#### Representational: two events, two nearly identical curves

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" font-family="sans-serif" font-size="13" width="100%">  
<title>Two brief events 0.2 seconds apart produce almost overlapping blood responses (svg_diagram)</title>  
<text x="60" y="22" fill="currentColor" font-size="14">Blood response to two events 0.2 s apart (svg_diagram)</text>  
<line x1="60" y1="240" x2="610" y2="240" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="45" x2="60" y2="285" stroke="currentColor" stroke-width="1" />  
<line x1="195" y1="60" x2="195" y2="240" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
<text x="195" y="47" text-anchor="middle" fill="currentColor">peak, about 5 s</text>  
<polyline fill="none" stroke="`#3b82f6`" stroke-width="3" points="60,240 87,236 100,226 114,202 127,171 141,137 154,105 168,80 181,65 195,60 208,64 222,76 249,109 276,148 303,181 330,208 357,226 384,240 438,253 492,256 546,253 600,249" />  
<polyline fill="none" stroke="`#f97316`" stroke-width="2" stroke-dasharray="7 5" points="65,240 92,236 105,226 119,202 132,171 146,137 159,105 173,80 186,65 200,60 213,64 227,76 254,109 281,148 308,181 335,208 362,226 389,240 443,253 497,256 551,253 605,249" />  
<line x1="61" y1="262" x2="61" y2="282" stroke="`#3b82f6`" stroke-width="3" />  
<line x1="66" y1="262" x2="66" y2="282" stroke="`#f97316`" stroke-width="3" />  
<text x="76" y="276" fill="currentColor">the two events themselves</text>  
<line x1="390" y1="80" x2="425" y2="80" stroke="`#3b82f6`" stroke-width="3" />  
<text x="433" y="84" fill="currentColor">response to event A</text>  
<line x1="390" y1="104" x2="425" y2="104" stroke="`#f97316`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="433" y="108" fill="currentColor">response to event B</text>  
<text x="60" y="301" text-anchor="middle" fill="currentColor">0</text>  
<text x="195" y="301" text-anchor="middle" fill="currentColor">5</text>  
<text x="330" y="301" text-anchor="middle" fill="currentColor">10</text>  
<text x="465" y="301" text-anchor="middle" fill="currentColor">15</text>  
<text x="600" y="301" text-anchor="middle" fill="currentColor">20</text>  
<text x="330" y="322" text-anchor="middle" fill="currentColor">seconds after event A (schematic shape)</text>  
</svg>

The scanner does not get these two curves separately. It gets roughly their **sum**: one broad bump.

**Temporal resolution** is the smallest time gap between two events that a measurement can tell apart (*temporal* means to do with time). Neurons work in fractions of a second. The BOLD signal is spread over seconds, so its temporal resolution is poor for split-second questions.

#### Representational: one box, one number

The scanner divides the brain into small 3D boxes. Each box is a **voxel** (think "volume pixel"). A typical voxel is 2 to 3 millimetres on each side, and each snapshot gives **one number per voxel**.

**Spatial resolution** is the smallest distance at which a measurement can tell two things apart.

How many neurons share that one number? Take a 3 mm voxel filled with cortex:

$$
3 \times 3 \times 3 = 27 \text{ cubic millimetres}
$$

Using a rough round figure of 30,000 neurons per cubic millimetre (the real value varies by area):

$$
27 \times 30{,}000 = 810{,}000 \text{ neurons}
$$

A 2 mm voxel holds $8 \times 30{,}000 = 240{,}000$. So a typical voxel pools **hundreds of thousands of neurons or more**.

```mermaid
flowchart TD
    A["Brief event"] --> B["Neural activity in hundreds of thousands of neurons<br/>(fractions of a second)"]
    B --> C["Blood vessels respond<br/>(peak about 5 s later)"]
    C --> D["One pooled number per voxel"]
    D --> E["Compare task with control"]
    E --> F["Coloured activation map"]
    B -. "fine timing is smeared here" .-> C
    C -. "who did what is lost here" .-> D
```

#### Abstract: the invariant rule

> **A claim cannot be finer than the measurement behind it.**
>
> - A slow, spread-out signal cannot settle the order of events much closer together than its spread and its variation.
> - A pooled number cannot tell you what the individual members of the pool did.

### First-Principles Mechanism & Misconceptions

#### Why the delay does not simply cancel out

You might object: "If the signal is always 5 seconds late, just subtract 5 seconds."

That would work if every patch of brain were late by **exactly the same amount** and the response were sharp. Neither is true:

1. **It is spread out.** Blood vessels widen and flow changes gradually, so one instant of activity becomes many seconds of signal.
2. **The lag varies.** Peak time can differ by a second or more between brain areas and between people, partly because their blood supply differs.

Suppose area X's signal peaks 0.5 seconds before area Y's. X's neurons may have acted first. Or Y may just have slower blood vessels, even if its neurons acted first. Blood supply is a **confound** for neural order.

#### Why the blur in space happens

A voxel adds together everything inside its box. Blood also does not respect the box edges: it drains through veins that can carry the signal some distance from the active neurons.

Research scanners can use voxels under 1 mm. That helps, but a 1 mm cube of cortex still holds tens of thousands of neurons. Smaller boxes also give weaker, noisier readings, so sharpness has a price.

#### Misconception 1: "fMRI shows the brain working in real time, like a video"

> [!question] Predict  
> A scanner takes a whole-brain snapshot every second. Does that make it a live video of thought, accurate to the second?

> [!check]- Answer & Why  
> **Refute:** No. The snapshot taken now mostly reflects activity from several seconds ago, blended with activity from other moments. Taking snapshots faster only traces the same slow curve in finer steps.
>
> **Repair:** *How often you sample* is different from *how fast the thing you sample can change*. Checking a slow thermometer ten times a second does not make it respond faster. The coloured maps in headlines are also usually built from many trials and a task-minus-control comparison, so they are summaries and not live frames.

#### Misconception 2: "A voxel is like a camera pixel showing single neurons"

> [!question] Predict  
> A voxel shows no difference between task and control. Can you conclude that none of its neurons changed what they were doing?

> [!check]- Answer & Why  
> **Refute:** No. A small group may have changed while being swamped by the rest. Or some neurons became more active while others became less active, leaving the total about the same.
>
> **Repair:** Picture one noise meter for a whole stadium section. It reports how loud the crowd is, not who said what. The analogy breaks in one way that makes fMRI even more indirect: a noise meter measures sound as it happens, while a voxel measures a blood change, seconds late, and not the spikes themselves.

The same caution applies to coloured blobs. The BOLD signal reflects input and local processing more than output firing. A blob marks where the signal **differed** between task and control. It does not show a lone "centre" doing the job by itself, and uncoloured areas are not necessarily idle.

#### Boundary conditions: what fMRI *can* do with time

- **Slow sequences are readable.** If a waiting period and a response period are separated by many seconds, their signals can be told apart.
- **Same patch, two conditions.** Comparing one area with itself keeps its blood supply the same. With careful design and many trials, shifts of a fraction of a second can sometimes be detected.

So "fMRI knows nothing about timing" is too strong. The weak point is reading **split-second order**, especially **between different areas**.

### Contrasting Cases

#### Worked example (fully solved)

**Headline:** *"Scans reveal your emotion area reacts a split second before your reasoning area."*

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. What detail does the claim need? | Order of two areas, less than a second apart | The claim sets the bar |
| 2. What can the measurement deliver? | A blood response peaking about 5 s later, spread over seconds, with lag that differs by area | This is the limit of the tool |
| 3. Any other explanation? | The "first" area may simply have faster blood vessels | A confound can produce the same result |
| 4. Verdict | **Not supported** by comparing BOLD timing | The needed detail is finer than the dependable detail |

The verdict does not say the order is false. It says this evidence cannot show it.

#### Faded example (you finish it)

> [!question] Your turn  
> **Headline:** *"Brain scan pinpoints the single neuron that stores your grandmother's face."* The study used 3 mm voxels.
>
> 1. Detail needed: **one neuron**
> 2. Detail delivered: ______
> 3. What could produce a lit voxel: ______
> 4. Verdict: ______

> [!check]- Answer & Why  
> 2. One pooled blood-based number for a box holding roughly 810,000 neurons (if filled with cortex).  
> 3. Changes across many neurons in the box. The number cannot say which ones or how many.  
> 4. **Not supported.** The claim is finer than the measurement by a factor of hundreds of thousands. Averaging more trials would give a steadier number for the box, but would not split the box into neurons.

#### Side by side

| Claim from an fMRI study | Detail needed | Fit? |
| --- | --- | --- |
| A visual area responds more during 20 s of pictures than 20 s of blank screen | Large area, tens of seconds | **Yes**, both limits are respected |
| Activity in a patch stays raised during a 12 s wait, before the answer period | Slow phases, seconds apart | **Yes**, plausible with a suitable design |
| Area A acts a tenth of a second before area B, so A triggers B | Split-second order across areas | **No**, timing limit (and order alone would not prove cause) |
| *Non-example:* An area lights up during music, so it is necessary for enjoying music | Neither fine timing nor fine location | **No**, but for a different reason |

The last row matters. Time and space limits are not the flaw there. The flaw is on the claim-strength ladder: activation shows **involved**, not **necessary**. Check resolution, then keep checking.

### Exit Check (Unassisted Production)

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> Explain why a scanner that takes faster snapshots still cannot reveal the split-second order of thoughts.

> [!check]- Answer & Why  
> The limit is in the signal, not mainly in the camera. The blood response peaks about 5 seconds after a brief event and is spread over many seconds, so close events overlap. Its lag also varies between areas. Faster snapshots trace this slow, uneven curve more finely but do not make it follow neurons more closely.

> [!question] 2. Discrimination  
> Which claim is more believable from fMRI, and why?  
> (a) "This patch was more active while people held a number in mind for 15 seconds than while they rested."  
> (b) "Within this voxel, neurons for the number 7 fired just before neurons for the number 3."

> [!check]- Answer & Why  
> **(a).** It needs only a difference lasting many seconds, measured for a whole patch. (b) fails twice: it needs to separate neurons inside one voxel (space) and order split-second firing (time). It also treats a blood signal as a direct record of spikes.

> [!question] 3. Novel transfer  
> An ad says: *"Our scans prove that within half a second of starting our focus app, attention travels from the front of your brain to the back."* Judge it.

> [!check]- Answer & Why  
> **Not supported by fMRI.** It needs split-second order between areas. The BOLD signal is delayed by seconds and smeared, and front and back areas may differ in how fast their blood responds. Even a real change in the map would not show that "attention travels", or that the app improves focus. The second claim would need a fair comparison, such as random assignment to the app or a control activity.

> [!question] 4. Spiral link: noise and averaging  
> A team repeats an experiment for 200 trials and averages. Which problem does this reduce: random noise, blood-vessel lag that differs between areas, or many neurons sharing a voxel?

> [!check]- Answer & Why  
> **Random noise only.** Noise goes up on some trials and down on others, so it tends to cancel. An area's slower blood supply pushes in the same direction every trial, so it survives averaging. The pooling inside a voxel happens in every measurement too. Averaging gives a **cleaner** picture of a blurred signal, not an unblurred one.

### Retention Anchors

**Lean primitives**

- **Hemodynamic delay:** the blood response lags neural activity and peaks about 5 s after a brief event.
- **Temporal resolution:** the smallest time gap a measurement can tell apart.
- **Voxel:** a small 3D box of brain that yields one number per snapshot.
- **Spatial resolution:** the smallest distance a measurement can tell apart.

**Causal edges**

- Slow blood response → close events overlap → split-second order is lost.
- Lag differs between areas → BOLD order can mislead about neural order.
- Many neurons pooled per voxel → individual neuron activity is hidden.
- Averaging → less random noise, same systematic lag and same pooling.

**Refuted misconceptions**

- ✗ "fMRI is a live video." ✓ It is a delayed, smeared blood signal, usually summarised over many trials.
- ✗ "A voxel is a pixel showing neurons." ✓ It is one pooled reading from a very large population.
- ✗ "A coloured area is a solo centre that fires." ✓ It marks a blood-signal difference between conditions, not a direct record of spikes or proof of working alone.

**One-line test:** *Is the claim finer in time or space than the signal behind it?*
