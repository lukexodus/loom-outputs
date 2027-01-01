## Early Warnings and Their Limits

### Advance Organizer

In **Balls and Valleys**, a system's state was a ball resting in a valley. **Resilience** was how big a shove it could take without crossing the ridge into a different state. Crossing a **tipping threshold** can be hard to undo.

The problem is that nobody can see the valley. You only have a **monitoring record**, which is a series of measurements taken over time. This unit asks two questions:

1. Can the record show that the valley is getting shallower?
2. What can it *not* show, even when it is read correctly?

Two earlier tools matter here. From **Weather Is Not Climate**, a few noisy days can happen with no change in the long-run pattern. From **Typical and Unusual**, the *average* is the typical level and the *spread* (here, the range) is highest minus lowest.

The lake and peatland numbers below are invented for teaching unless a real study is named.

> [!question] Entry Prediction  
> A lake's summer average of algae is 10 units in Year 1, 10 in Year 3 and 11 in Year 5. A report says: "The average is stable, so the lake is no closer to tipping."
>
> Do you agree? If not, what else would you look at in the record? Commit to an answer before reading on.

> [!check]- Answer & Why  
> The conclusion does not follow. A valley can become much shallower while the ball's average position barely moves. Two other features can change first: **how long the lake takes to recover from a small disturbance**, and **how widely the readings swing**.

---

### Intuition to Formalism

#### Step 1. Concrete: the same bump, three summers

A storm washes nutrients (food for algae) into the lake. Algae jumps **8 units** above its usual level. The units are micrograms per litre (millionths of a gram in each litre) of chlorophyll, the green pigment used to estimate how much algae there is.

Call the distance from the usual level the **gap**. Watch it shrink.

| Days after storm | Year 1 gap | Year 3 gap | Year 5 gap |
| --- | --- | --- | --- |
| 0 | 8 | 8 | 8 |
| 1 | 4 | 6 | 7.2 |
| 2 | 2 | 4.5 | 6.5 |
| 3 | 1 | 3.4 | 5.8 |
| Share of gap closed each day | 50% | 25% | 10% |
| Days until half the gap is gone | 1 | 3 | 7 |

The bump is the same size each time, but the return takes longer. This is **slower recovery from small shocks**. Scientists often call it *critical slowing down*.

#### Step 2. Representational: the same shoves, a wider swing

Real lakes get shoved every day by wind, rain and sunshine. Let $r$ be the share of the gap closed each day. A simple update rule is:

$$
\text{new gap} = (1 - r) \times \text{old gap} + \text{today's shove}
$$

Give a fast lake ($r = 0.5$) and a slow lake ($r = 0.1$) the same shoves. A wet spell pushes +2 each day. A separate dry spell pushes −2 each day. Both spells start at a gap of zero.

| Gap at end of day | Fast lake, wet | Slow lake, wet | Fast lake, dry | Slow lake, dry |
| --- | --- | --- | --- | --- |
| 1 | 2 | 2 | −2 | −2 |
| 2 | 3 | 3.8 | −3 | −3.8 |
| 3 | 3.5 | 5.42 | −3.5 | −5.42 |

Across both spells, the fast lake's spread is $3.5 - (-3.5) = 7$. The slow lake's spread is $5.42 - (-5.42) = 10.84$.

The shoves were identical. The slow lake swings more because **each new shove lands before the earlier ones have faded**, so they pile up. This is **rising variability**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 270" role="img" aria-label="A deep valley with a high ridge beside a shallow valley with a low ridge">  
<title>Deep and shallow valleys (svg_diagram)</title>  
<text x="330" y="18" text-anchor="middle" font-size="14" fill="currentColor">Same shoves, different valleys (svg_diagram)</text>  
<path d="M20 50 C40 130 55 170 90 170 C135 170 160 65 200 65 C230 65 235 150 260 150 C280 150 290 100 300 60" fill="none" stroke="currentColor" stroke-width="3" />  
<circle cx="90" cy="158" r="11" fill="currentColor" />  
<line x1="68" y1="135" x2="112" y2="135" stroke="currentColor" stroke-width="2" />  
<polygon points="62,135 72,130 72,140" fill="currentColor" />  
<polygon points="118,135 108,130 108,140" fill="currentColor" />  
<text x="200" y="53" text-anchor="middle" font-size="12" fill="currentColor">high ridge</text>  
<text x="260" y="170" text-anchor="middle" font-size="12" fill="currentColor">other state</text>  
<path d="M350 80 C375 135 395 152 430 152 C475 152 500 125 530 125 C560 125 570 188 598 188 C620 188 630 165 640 135" fill="none" stroke="currentColor" stroke-width="3" />  
<circle cx="430" cy="140" r="11" fill="currentColor" />  
<line x1="388" y1="118" x2="472" y2="118" stroke="currentColor" stroke-width="2" />  
<polygon points="382,118 392,113 392,123" fill="currentColor" />  
<polygon points="478,118 468,113 468,123" fill="currentColor" />  
<text x="530" y="112" text-anchor="middle" font-size="12" fill="currentColor">low ridge</text>  
<text x="598" y="208" text-anchor="middle" font-size="12" fill="currentColor">other state</text>  
<text x="160" y="236" text-anchor="middle" font-size="13" fill="currentColor">Deep: strong pull back</text>  
<text x="160" y="255" text-anchor="middle" font-size="13" fill="currentColor">small swings, quick return</text>  
<text x="495" y="236" text-anchor="middle" font-size="13" fill="currentColor">Shallow: weak pull back</text>  
<text x="495" y="255" text-anchor="middle" font-size="13" fill="currentColor">wide swings, slow return</text>  
</svg>

#### Step 3. Abstract: the rule

> **If the outside shoves stay about the same, a weaker pull back toward the usual state produces both slower recovery and wider swings.**

The "if" at the start is essential. Without it, wider swings could simply mean bigger shoves.

---

### Worked Example: Inspecting a Record

Each window below covers 60 daily summer readings from the same sensor.

| Feature | Year 1 | Year 3 | Year 5 |
| --- | --- | --- | --- |
| Average algae | 10 | 10 | 11 |
| Lowest to highest reading | 7 to 13 | 6 to 15 | 5 to 20 |
| Spread | 6 | 9 | 15 |
| Days to halve the gap after similar storms | 1 | 3 | 7 |
| Spread of daily rainfall (mm) | 40 | 42 | 41 |

**Step 1: Check that the windows are comparable.** Sensor, season and number of readings match. *Why:* a new sensor can change the spread by itself, and a longer window has more chances to catch extreme values.

**Step 2: Check the outside shoves.** Rainfall spread stays near 40 mm, and recovery is compared after similar storms. *Why:* this tests the "if" in the rule. Rain is only one kind of shove, so this check is partial.

**Step 3: Compare recovery.** It goes from 1 day to 3 to 7. *Why:* this is the most direct look at the strength of the pull back.

**Step 4: Compare spread.** It goes from 6 to 9 to 15, a rise of $(15 - 6) \div 6 = 150\%$. Also look for a steady drift within each window, and measure swings around that trend if there is one. *Why:* drift alone can stretch the range.

**Step 5: State the finding and its limit.** "Slower recovery and wider swings are consistent with the lake losing resilience. The record does not show that it will tip, when it would, or what it would become."

```mermaid
flowchart TD
    A["Monitoring record"] --> B{"Windows comparable?"}
    B -- No --> X["Cannot judge from this comparison"]
    B -- Yes --> C{"Outside shoves about the same?"}
    C -- No --> Y["Wider spread is ambiguous.<br/>Compare recovery after matched shocks"]
    C -- Yes --> D{"Recovery slower and spread wider?"}
    D -- Yes --> E["Consistent with a weaker pull back"]
    D -- "No or mixed" --> F["No clear sign. This does not mean safe"]
    E --> G["Still unknown: whether, when and what next"]
    F --> G
```

#### Your turn: a faded example

A peatland (waterlogged ground that stores carbon) is monitored by its **water table**, the depth at which the ground is saturated. Both windows use the same sensor, season and number of readings.

| Feature | Window A | Window B |
| --- | --- | --- |
| Spread of water-table depth | 10 cm | 20 cm |
| Days to halve the gap after matched storms | 6 | 6 |
| Spread of daily rainfall | 25 mm | 50 mm |

> [!question] Faded Step A  
> The windows are comparable. What do the rainfall figures tell you about the doubled spread?

> [!check]- Answer & Why  
> The outside shoves became about twice as variable. That alone could double the water-table swings, with the pull back unchanged. The "same shoves" condition fails, so spread cannot be read as lost resilience.

> [!question] Faded Step B  
> Write the finding and its limit in two sentences.

> [!check]- Answer & Why  
> "This record shows no evidence that recovery has weakened: recovery still takes 6 days, and the wider spread matches more variable rain. It does not show that the peatland is safe, because a large enough drought or a sudden drainage could still push it over a threshold."
>
> The second sentence matters. More variable rain may not weaken the pull back, yet it can still deliver bigger shoves toward the ridge.

---

### First-Principles Mechanism & Misconceptions

#### Why the two signals appear together

You have met **restoring strength** for climate: a weaker restoring strength means the same forcing causes more warming. The lake works in a similar way. If a +2 shove continues every day, the gap levels off where the daily pull back equals the daily shove:

$$
\text{settled gap} = \text{shove} \div r
$$

That gives $2 \div 0.5 = 4$ for the fast lake and $2 \div 0.1 = 20$ for the slow one.

```mermaid
flowchart LR
    P["Slowly rising stress"] --> V["Valley gets shallower"]
    V --> W["Weaker pull back"]
    W --> S["Slower recovery"]
    W --> U["Shoves pile up: wider swings"]
    V --> R["Lower ridge: smaller shove can tip it"]
```

The signals are easiest to trust when four conditions hold:

- The stress rises **slowly** compared with how fast the system recovers.
- The outside shoves stay **similar** in size and timing.
- The readings are **frequent and long-running** enough to measure recovery.
- You measure something that **actually responds** to the weakening pull.

#### Misconception: every tipping point announces itself in time to act

> [!question] Predict  
> A manager says: "We installed a sensor. If the lake heads toward tipping, the warning will rise and we will have time to fix things." Which parts of this could fail?

> [!check]- Answer & Why  
> All of them. The warning may never rise, it may rise when no tip is coming, or it may rise too late for the fix to work.

**Refute, part 1: missed tips.** A **missed tip** is a shift that happens without a detected warning.

| Why the warning is missed | What happens |
| --- | --- |
| One huge shove | The ball is thrown over the ridge while the valley is still deep |
| Stress rises quickly | The system changes before enough readings build up |
| Sparse or short record | Readings a month apart cannot reveal a recovery lasting days |
| Wrong measurement | The measured quantity barely responds to the weakening |

**Refute, part 2: false alarms.** A **false alarm** is a warning with no tip following.

| Why the alarm is misleading | What happens |
| --- | --- |
| Outside shoves grow | Swings widen although the pull back is unchanged |
| Measurement changes | A new sensor or sampling routine alters the spread |
| Smooth but sensitive response | Recovery slows, but there is no jump to another state |
| Chance | A short noisy stretch looks like a rise |

#### How much does an alarm tell you?

Suppose you tally 100 invented lakes, of which 10 eventually tip.

|  | Tipped | Did not tip | Total |
| --- | --- | --- | --- |
| Warning rose | 6 | 18 (false alarms) | 24 |
| No warning | 4 (missed tips) | 72 | 76 |
| Total | 10 | 90 | 100 |

Among lakes with a warning, $6 \div 24 = 25\%$ tipped. Among quiet lakes, $4 \div 76 \approx 5\%$ tipped.

So in this example the signal is **useful**, because it separates higher-risk lakes from lower-risk ones. It is **not a verdict**: most alarms were false, and quiet did not mean zero risk. Real error rates differ between systems and are often poorly known.

#### True warnings can still come too late

Suppose a warning arrives 15 months before a shift. Agreeing on action takes 6 months, and nutrient cuts then take 24 months to work. The response needs $6 + 24 = 30$ months, so it is **15 months short**.

**Repair.** Treat an early-warning signal as evidence that resilience *may* be falling. It is a reason to investigate and possibly to reduce stress early. It is not a countdown, and silence is not an all-clear.

---

### Contrasting Cases

**Case 1: a warning that preceded a real shift.** In a whole-lake experiment published in 2011, Stephen Carpenter and colleagues added largemouth bass, a predator, to a lake dominated by small fish. They also watched a nearby comparison lake. Statistical warning signs in the altered lake appeared more than a year before the food web had finished shifting. This was a trophic cascade being reversed. The researchers knew a push was under way and sampled intensively, which most monitoring programmes cannot assume.

**Case 2: wider swings from noisier input.** The peatland spread doubled, rain variability doubled and recovery stayed at 6 days. This is not good evidence of a weaker pull back.

**Case 3: a shift with no useful warning.** A single extreme flood buries a healthy seagrass bed in mud. The bed recovered quickly from small disturbances right up to that day. There was no gradual weakening to detect. Theoretical work, including a 2010 study by Alan Hastings and Derin Wysham, also shows that some systems can shift abruptly without these signals.

**Non-example: a trend alone.** Average algae rises steadily from 10 to 14, while spread and recovery time stay the same. The change may matter a great deal, but it is not evidence of slower recovery or rising variability.

---

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can a shallower valley cause both slower recovery and wider swings?

> [!check]- Answer & Why  
> Both come from a weaker pull back. After one shock, less of the gap closes in each time step, so recovery is slower. Under repeated shocks, new ones arrive before old ones fade, so they accumulate and the swings widen. This assumes the shocks themselves have not changed.

> [!question] 2. Measure it  
> After matched shocks, the daily gaps in an early window are 20, 12, 7.2. In a later window they are 20, 17, 14.45. Find the share of the gap closed each day in each window. About how many days does each take to halve the gap?

> [!check]- Answer & Why  
> Early: $12 \div 20 = 0.6$ of the gap remains, so **40%** closes each day. The gap is below 10 by day 2 (7.2).
>
> Later: $17 \div 20 = 0.85$ remains, so **15%** closes each day. Continuing gives about 12.3, 10.4 and 8.9, so the gap is below 10 by day 5.
>
> Recovery has slowed. This suggests a weaker pull back but gives no tipping date.

> [!question] 3. Tell them apart  
> Which record gives the strongest sign of lost resilience?
>
> - (a) Wider swings, after the old sensor was replaced
> - (b) Wider swings during a run of unusually violent storms
> - (c) Slower recovery from matched shocks and wider swings, with steady outside conditions and methods
> - (d) One record-high reading

> [!check]- Answer & Why  
> **(c).** Two signals agree, and the main alternative explanations are limited. In (a) the measurement changed, in (b) the shoves changed, and (d) is one unusual value that says nothing about recovery. Even (c) does not guarantee a tip.

> [!question] 4. Novel transfer: a flawed impact assessment  
> A developer proposes draining part of a wetland over three months. The assessment says: "Twelve monthly water readings from last year show no rise in variability. There is therefore no tipping risk, and drainage is safe."
>
> Give a verdict (supported, overstated or unverifiable), at least three reasons and the evidence you would request.

> [!check]- Answer & Why  
> **Verdict: overstated.** The readings may be accurate, but "no tipping risk" goes far beyond them.
>
> - Monthly readings cannot measure recovery that takes days.
> - One year gives no well-supported earlier period for comparison.
> - Rapid drainage is a large, fast push, so a gradual warning should not be expected first.
> - No detected signal can be a missed tip.
> - Past behaviour of an undrained wetland does not show how the drained one will respond.
>
> **Request:** frequent, multi-year water-table records; recovery times after comparable rain or dry spells; matching data from a control wetland; evidence on how far the water table can fall before plants and peat stop recovering; and the effects beyond the drained area.

> [!question] 5. Spiral link: weather and climate  
> A headline says: "Three wildly swinging weeks prove this lake is about to tip." What is wrong?

> [!check]- Answer & Why  
> Three weeks may be ordinary short-term variability, perhaps driven by stormy weather. You would need comparable windows from a longer record, a check on the outside shoves and a measure of recovery. Even a confirmed rise would not *prove* a tip is coming.

> [!question] 6. Spiral link: balls and valleys  
> The lake tips despite a warning. Managers later return nutrient inflow to its level just before the shift. Must the lake return to clear water?

> [!check]- Answer & Why  
> No. With **hysteresis**, the path back differs from the path out. The new state may maintain itself, so nutrients might need to fall well below the earlier level. Some shifts may not reverse on human timescales. An early-warning signal does not tell you which kind of recovery to expect.

---

### Retention Anchors

**Primitives**

- **Slower recovery:** after a similar small shock, the gap takes longer to close.
- **Rising variability:** under similar shoves, readings swing more widely.
- **False alarm:** a warning without a tip.
- **Missed tip:** a tip without a detected warning.

**Causal edges**

- Weaker pull back → slower recovery.
- Weaker pull back + repeated shocks → wider swings.
- Bigger outside shocks → wider swings, even with no loss of pull back.

**Inspection routine**  
Comparable windows → outside shoves → recovery → spread → finding **and its limits**.

**Refuted**

- "A stable average means stable resilience."
- "Wider swings prove a tip is coming."
- "No warning means safe."
- "Every tipping point announces itself in time to act."
