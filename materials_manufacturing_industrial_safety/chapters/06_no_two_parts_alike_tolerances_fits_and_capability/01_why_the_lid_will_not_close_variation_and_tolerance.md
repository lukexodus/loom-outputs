## Why the Lid Will Not Close: Variation and Tolerance

### Advance Organizer

You can now explain why parts break and compare ways of making them. This chapter asks a quieter question: **did the part come out the size it was meant to be?**

In **ch04.it01: One Bracket, Three Routes**, one bracket could be machined, cast or 3D printed, and unit cost (fixed ÷ quantity + variable) helped decide between them. That sum assumes every bracket made is usable. Whichever route you pick, the brackets will not be identical, so you need a way to say which ones are good enough.

This unit gives you three tools:

| Tool | Question it answers |
| --- | --- |
| **Manufacturing variation** | Why do parts from one process differ? |
| **Nominal size and tolerance limits** | How much difference is allowed? |
| **Measurement uncertainty** | Can my measuring tool actually tell? |

> [!question] Entry Prediction  
> A factory moulds plastic lids. The drawing says the part of the lid that pushes into the container is **80.00 mm** across. The machine has been set up correctly. You measure five lids, one after another, with a tool that reads to 0.01 mm. What do you expect?
>
> - **A.** All five read 80.00 mm.
> - **B.** The five readings differ slightly from one another.
> - **C.** All five read the same, but perhaps not 80.00 mm.

> [!check]- Answer & Why  
> **B.** A correct setting tells the machine what to *aim* for. Each moulding cycle repeats that aim a little differently: the plastic is not in exactly the same state, and it does not shrink by exactly the same amount as it solidifies. A tool reading to 0.01 mm is fine enough to show some of those differences.
>
> If you chose A or C, keep that picture in mind. The next section tests it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a lid that will not close

A customer complains that a lid will not push into its container. You measure it and four others from the same run.

| Lid | Reading (mm) | What the customer noticed |
| --- | --- | --- |
| 1 | 80.06 | closes |
| 2 | 79.93 | closes |
| 3 | 80.11 | closes |
| 4 | 79.97 | closes |
| 5 | 80.27 | **will not close** |

None of the five reads exactly 80.00, yet four work. So "not exactly 80.00" cannot be what makes a lid bad. Somewhere between 80.11 and 80.27 is a line, and the drawing has to say where it is.

#### The words on the drawing

A **specification** (or "spec") is the written requirement a part must meet. For a size, it usually looks like this:

$$
80.00 \pm 0.20 \text{ mm}
$$

- **Nominal size** (80.00): the named target size, the reference the allowance is measured from.
- **Upper limit** (80.20): the largest size allowed.
- **Lower limit** (79.80): the smallest size allowed.
- **Tolerance**: the total allowed width, upper limit minus lower limit. Here it is $80.20 - 79.80 = 0.40$ mm, not 0.20 mm.

A part **conforms** (meets the spec) if its size lies between the limits, including the limits themselves.

The same idea can be written in several ways. Always turn it into two limits first.

| Written on the drawing | Lower limit | Upper limit |
| --- | --- | --- |
| $80.00 \pm 0.20$ | 79.80 | 80.20 |
| $20.00$ with $+0.10 / -0.05$ | 19.95 | 20.10 |
| $19.95$ to $20.10$ | 19.95 | 20.10 |
| $8.00$ minimum | 8.00 | none stated |

Lid 5, at 80.27 mm, is above the upper limit of 80.20 mm. That is the line it crossed.

#### A second problem: the measuring tool is not perfect

A sixth lid reads 80.18 mm. It looks like a pass. You then measure *that same lid* five times and get:

**80.19, 80.22, 80.18, 80.21, 80.20**

The lid did not change in any way that matters. The **measurement** did. You may have squeezed the soft plastic a little harder (elastic strain), tilted the tool slightly, or touched a different spot.

A **gauge** is any measuring tool. **Measurement uncertainty** is the doubt that remains about the true size after you have read the gauge. It is written as $\pm u$. For this lid gauge, take $u = 0.03$ mm, so a reading of 80.18 means the true size plausibly lies anywhere from 80.15 to 80.21 mm. That range crosses the upper limit.

> The values of $u$ in this unit are given for illustration. In real work, $u$ comes from calibrating the gauge and studying how it is used, and it is normally quoted at a stated level of confidence, often about 95%.

#### Representational: three zones, not two

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 730 195" width="100%" role="img">  
<title>Accept, cannot-decide and reject zones for the lid spec (svg_diagram)</title>  
<rect x="0" y="0" width="730" height="195" fill="`#ffffff`" />  
<rect x="40" y="40" width="70" height="90" fill="`#f4c7c3`" />  
<rect x="110" y="40" width="60" height="90" fill="`#fce8b2`" />  
<rect x="170" y="40" width="340" height="90" fill="`#ceead6`" />  
<rect x="510" y="40" width="60" height="90" fill="`#fce8b2`" />  
<rect x="570" y="40" width="120" height="90" fill="`#f4c7c3`" />  
<g font-family="sans-serif" font-size="13" fill="`#202124`" text-anchor="middle">  
<text x="75" y="30">reject</text>  
<text x="140" y="30">can't tell</text>  
<text x="340" y="30">accept</text>  
<text x="540" y="30">can't tell</text>  
<text x="630" y="30">reject</text>  
<text x="270" y="60">L2</text>  
<text x="400" y="60">L1</text>  
<text x="520" y="60">L6</text>  
<text x="310" y="114">L4</text>  
<text x="450" y="114">L3</text>  
<text x="610" y="114">L5</text>  
<text x="140" y="160">79.80</text>  
<text x="340" y="160">80.00</text>  
<text x="540" y="160">80.20</text>  
<text x="140" y="180">lower limit</text>  
<text x="340" y="180">nominal</text>  
<text x="540" y="180">upper limit</text>  
</g>  
<g stroke="`#202124`" stroke-width="2" fill="none">  
<line x1="40" y1="140" x2="690" y2="140" />  
<line x1="140" y1="40" x2="140" y2="145" />  
<line x1="540" y1="40" x2="540" y2="145" />  
<line x1="340" y1="40" x2="340" y2="145" stroke-dasharray="5 4" stroke-width="1" />  
<path d="M240 72H300M240 66V78M300 66V78M370 72H430M370 66V78M430 66V78M490 72H550M490 66V78M550 66V78" />  
<path d="M280 92H340M280 86V98M340 86V98M420 92H480M420 86V98M480 86V98M580 92H640M580 86V98M640 86V98" />  
</g>  
<g fill="`#202124`">  
<circle cx="270" cy="72" r="5" />  
<circle cx="400" cy="72" r="5" />  
<circle cx="520" cy="72" r="5" />  
<circle cx="310" cy="92" r="5" />  
<circle cx="450" cy="92" r="5" />  
<circle cx="610" cy="92" r="5" />  
</g>  
</svg>

Each dot is a reading (L1 means lid 1). Each bar shows $\pm 0.03$ mm around it. If a bar **crosses a limit**, the gauge cannot settle the question.

#### Abstract: the decision rule

Let $L$ be the lower limit, $H$ the upper limit, $R$ the reading and $u$ the uncertainty. The true size plausibly lies between $R-u$ and $R+u$.

| Verdict | Condition |
| --- | --- |
| **Conforms** | The whole range is within limits: $R-u \ge L$ and $R+u \le H$ |
| **Does not conform** | The whole range is outside: $R-u > H$ or $R+u < L$ |
| **Cannot decide** | Anything else: the range crosses a limit |

```mermaid
flowchart TD
    A["Turn the spec into limits L and H"] --> B["Measure: reading R, uncertainty u"]
    B --> C["Form the range R - u to R + u"]
    C --> D{"Whole range within the limits?"}
    D -- Yes --> E["Conforms"]
    D -- No --> F{"Whole range outside the limits?"}
    F -- Yes --> G["Does not conform"]
    F -- No --> H["Cannot decide: flag the part"]
    H --> I["Re-measure with a lower-uncertainty gauge, or apply the agreed rule"]
```

This is the cautious logic of formal decision rules such as those in the standard ISO 14253-1. A buyer and supplier may agree a different rule, so check what the contract says.

#### Worked example: judge the six lids

**Spec:** $80.00 \pm 0.20$ mm. **Gauge:** $u = 0.03$ mm.

**Step 1. Find the limits.** $L = 79.80$ and $H = 80.20$.  
*Why:* parts are judged against limits, not against the nominal size.

**Step 2. Find the readings that are safe to accept.** Move *inward* from each limit by $u$: from $79.83$ to $80.17$.  
*Why:* even if the gauge is off by the full 0.03 in the bad direction, the true size is still inside.

**Step 3. Find the readings that are safe to reject.** Move *outward* by $u$: below $79.77$ or above $80.23$.  
*Why:* even if the gauge is off by 0.03 in the part's favour, the true size is still outside.

**Step 4. Sort.**

| Lids | Readings | Verdict | Reason |
| --- | --- | --- | --- |
| 1, 2, 3, 4 | 80.06, 79.93, 80.11, 79.97 | Conform | all within 79.83 to 80.17 |
| 5 | 80.27 | Does not conform | above 80.23 |
| 6 | 80.18 | Cannot decide | between 80.17 and 80.23 |

#### Faded example: your turn

> [!question] Complete steps 2 to 4  
> A pin's length is specified as $35.00$ mm with $+0.25 / -0.10$. The gauge has $u = 0.04$ mm.
>
> **Step 1 (done for you).** $L = 35.00 - 0.10 = 34.90$ and $H = 35.00 + 0.25 = 35.25$.
>
> **Step 2.** Which readings are safe to accept?  
> **Step 3.** Which readings are safe to reject?  
> **Step 4.** Judge pin A (35.18), pin B (34.88) and pin C (35.30).

> [!check]- Answer & Why  
> **Step 2.** Move inward by 0.04: accept from **34.94 to 35.21**.
>
> **Step 3.** Move outward by 0.04: reject **below 34.86 or above 35.29**.
>
> **Step 4.**
>
> - **A (35.18): conforms.** It is well above the nominal 35.00, but its range, 35.14 to 35.22, is inside the limits. The allowance need not be equal on both sides.
> - **B (34.88): cannot decide.** The reading is *below* the lower limit, but its range, 34.84 to 34.92, crosses 34.90. Doubt works in both directions.
> - **C (35.30): does not conform.** Its whole range, 35.26 to 35.34, is above 35.25.

### First-Principles Mechanism & Misconceptions

#### Why parts differ

A process is a chain of physical events, and no event repeats perfectly. **Manufacturing variation** is the resulting difference in size (or other features) between parts that were meant to be the same.

| How the part is made | Some things that do not repeat exactly |
| --- | --- |
| Machining | The cutting tool wears; tool and part bend slightly under cutting force; each part is clamped a little differently |
| Casting | Solidification shrinkage differs from pour to pour and from thick to thin regions |
| Injection moulding | Shrinkage differs from cycle to cycle; the cavities in one mould are not perfect copies |
| Additive manufacturing | Melting and solidifying differ between layers and locations; locked-in stress can warp the part |

This table lists sources of variation. It does not rank the processes. A well-run process can make the differences small, but not zero.

#### Variation and uncertainty are different things

|  | Manufacturing variation | Measurement uncertainty |
| --- | --- | --- |
| What differs? | The parts themselves | What we know about one part |
| How you notice it | Measure several different parts | Measure one part several times |
| What reduces it | A more consistent process | A better gauge or measuring method |

Readings from different parts contain **both**. A better gauge will not make the parts more alike, and a better machine will not make your gauge more trustworthy.

#### Boundary condition: when the gauge is too coarse

The "accept" zone runs from $L+u$ to $H-u$, so its width is $(H - L) - 2u$. As $u$ grows, that zone shrinks. If $2u$ is larger than the tolerance, **no reading at all** can prove a part conforms.

For the lid, the tolerance is 0.40 mm. A gauge with $u = 0.03$ leaves an accept zone 0.34 mm wide. A gauge with $u = 0.25$ leaves none, because $2u = 0.50$ mm.

When a reading falls in a "cannot decide" zone, do **not** repeat the measurement until a favourable number appears and then keep that one. Use a lower-uncertainty method, or hold the part and apply the agreed rule.

#### Misconception 1: "A correctly set machine makes identical parts"

> [!question] Predict  
> A machinist adjusts a machine until the first pin reads exactly 20.00 mm, then changes no settings. Does this guarantee that pin 200 reads 20.00 mm?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** The setting fixed the *aim*. It did not stop the tool wearing, the pin and tool flexing, or each blank being clamped slightly differently. The five lids came from a correctly set machine and gave five different readings.
>
> **Repair:** A correct setting aims the process well. Only limits, plus measurement, tell you whether a given part is acceptable. One good first part is not proof about later parts.

#### Misconception 2: "A dimension written as 20.00 mm is exact"

> [!question] Predict  
> A drawing shows 20.00 mm with no $\pm$ beside it. Must the part be exactly 20.00000... mm?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** No process can be relied on to hit an exact size, and no gauge could prove it had, because every reading carries some uncertainty. An "exact" requirement could never be shown to be met. Extra zeros on the drawing, or extra digits on a gauge screen, do not remove this. A screen that steps in 0.01 mm may still be wrong by more than 0.01 mm.
>
> **Repair:** 20.00 is the nominal size. The limits are usually given by a general tolerance note in the drawing's **title block** (the information box, often in a corner). If you cannot find any limits, ask for them. Do not invent them.

### Contrasting Cases

The reading is **20.12 mm** and the nominal size is **20.00 mm** in all three cases. Only the spec or the gauge changes.

|  | Case A | Case B | Case C |
| --- | --- | --- | --- |
| Spec | $\pm 0.15$ | $\pm 0.05$ | $\pm 0.15$ |
| Limits | 19.85 to 20.15 | 19.95 to 20.05 | 19.85 to 20.15 |
| Gauge uncertainty | 0.02 (caliper, a sliding-jaw gauge) | 0.02 (same caliper) | 0.5 (steel ruler) |
| Possible range | 20.10 to 20.14 | 20.10 to 20.14 | 19.62 to 20.62 |
| Verdict | Conforms | Does not conform | Cannot decide |

A compared with B shows that **the number alone is not good or bad**: the limits decide. A compared with C shows that **the same number can be informative or nearly useless**: the gauge decides.

#### Non-example: "It passed inspection, so it will not break"

A cast bracket measures within limits on every dimension, then cracks in service. Inspection of the break shows the crack began at **porosity** (small trapped voids).

The size checks were not wrong. They answered a size question. A tolerance on a width says nothing about voids inside the metal, a sharp notch that was never specified, or whether the material was heat treated properly. Those need their own requirements and their own checks, such as non-destructive testing.

### Exit Check (Unassisted Production)

Answer each one before opening its explanation.

> [!question] 1. Mechanism recall  
> Explain (a) why parts from a correctly set process differ, and (b) why one part can give different readings. Which of the two does a better gauge reduce?

> [!check]- Answer & Why  
> **(a)** The physical events that make each part do not repeat exactly: tools wear and flex, parts are held differently, and material shrinks differently as it solidifies. This is manufacturing variation.
>
> **(b)** Measuring is also a physical act. The gauge has its own limits, and pressure, tilt and position change between readings. This is measurement uncertainty.
>
> A better gauge reduces **(b)**. It does not make the parts more alike, although it may show their differences more clearly.

> [!question] 2. Discrimination  
> A cover plate's thickness is specified as $6.00$ mm with $+0.20 / -0.10$. The gauge has $u = 0.02$ mm. Judge the readings 5.91, 6.17, 6.23 and 5.95 mm.

> [!check]- Answer & Why  
> The limits are $L = 5.90$ and $H = 6.20$.
>
| Reading | Range | Verdict |
| --- | --- | --- |
| 5.91 | 5.89 to 5.93 | Cannot decide: crosses 5.90 |
| 6.17 | 6.15 to 6.19 | Conforms |
| 6.23 | 6.21 to 6.25 | Does not conform |
| 5.95 | 5.93 to 5.97 | Conforms |
>
> The trap is 5.91. It is inside the limits as a bare number, but the gauge cannot show that the true thickness is.

> [!question] 3. Novel transfer: a thinning pressure tank  
> A tank holding compressed gas has been corroding. Its wall must be **at least 8.00 mm** thick. An inspector uses an ultrasonic gauge (a non-destructive method that measures thickness using sound) with $u = 0.30$ mm. One spot reads 8.15 mm, and the report says "PASS: 8.15 is greater than 8.00."
>
> Is the conclusion justified? What reading would be needed, and what else is wrong with relying on this report?

> [!check]- Answer & Why  
> **Not justified.** There is only a lower limit, $L = 8.00$. The true thickness plausibly lies from 7.85 to 8.45 mm, which crosses it. The correct verdict is **cannot decide**.
>
> To show conformance with this gauge, the reading must be at least $8.00 + 0.30 = 8.30$ mm. Alternatively, use a method with lower uncertainty. With lost section and stored pressure, an unproven wall should not be reported as a pass.
>
> Also, **one spot speaks for one spot**. Corrosion can be uneven, so a thinner area may exist elsewhere. The limit applies to the whole wall.

> [!question] 4. Spiral link: back to the bracket  
> You cast 500 brackets (ch04.it01). Tooling is $2,000 and variable cost is $6 per bracket. On the critical dimension, 470 conform, 20 do not, and 10 cannot be decided.
>
> What is the cost per bracket **proven good**? What is it if a better gauge later shows that all 10 undecided brackets conform? Assume the extra measuring costs nothing.

> [!check]- Answer & Why  
> Total spend is $2000 + 500 \times 6 = 5000$, so $5,000. Rejected and undecided parts have already been paid for.
>
> - With 470 proven good: $5000 \div 470 \approx$ **$10.64**.
> - With 480 proven good: $5000 \div 480 \approx$ **$10.42**.
>
> If all 500 had conformed, it would be $10.00. Variation raises the cost of each usable part through rejects, and a coarse gauge can add to it by leaving good parts unproven. In real work, the extra measuring would have its own cost.

### Retention Anchors

**Primitives**

- **Variation:** parts meant to be alike differ.
- **Nominal size:** the named target. **Limits:** the smallest and largest sizes allowed.
- **Tolerance:** upper limit minus lower limit.
- **Uncertainty ($\pm u$):** remaining doubt about one part's true size.

**Causal edges**

- Process events do not repeat exactly → parts vary → limits are needed.
- Measuring is imperfect → each reading stands for a range → a range that crosses a limit cannot be judged.
- Larger $u$ → smaller accept zone.

**Refuted misconceptions**

- "A correctly set machine makes identical parts." The setting aims; each part still differs.
- "20.00 mm is exact." It is a nominal size that needs limits.
- "A reading inside the limits is a pass." Only if the whole range $R \pm u$ is inside.
- "In tolerance means sound." Size checks do not find internal flaws.

**Habit to keep:** limits first, then the range $R \pm u$, then the verdict.
