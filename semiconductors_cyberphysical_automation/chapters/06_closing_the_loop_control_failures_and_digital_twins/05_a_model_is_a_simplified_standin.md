## A model is a simplified stand-in

### Advance Organizer

A control loop **measures, compares and acts**. To act *ahead* of a problem, as feedforward does, or to choose hardware before building it, you also need to **predict**. Predictions come from models.

You have already used one: the yield curve. It worked until defects stopped landing independently and started clustering or following the design.

The problem this unit solves: a roadmap or factory pitch says, "Our model matches the data." What has that shown?

Three ideas answer it:

- **Physical model and its assumptions:** an equation based on cause and effect, plus the simplifications that make it usable.
- **Calibration:** choosing the model's adjustable numbers so it matches some measurements.
- **Validation on unseen conditions:** testing the tuned model, unchanged, on cases that were not used to tune it.

> [!question] Entry Prediction  
> An engineer tunes a chip temperature model using one measurement at 36 watts (W). It then predicts the temperature at 72 W *exactly*. At 128 W it predicts 96 °C, and the chip must stay below 100 °C.
>
> Would you approve running the chip at 128 W? Commit to yes or no, and name your reason.

> [!check]- Answer & Why  
> Not on this evidence. The exact match at 72 W shows the model works there. It does not show that whatever the model ignores will stay small at 128 W, where the chip is much hotter. Keep your answer in mind for the measurements below.

### Intuition to Formalism (Concreteness Fading)

#### The concrete case: a chip under a cooler

A chip sits under a metal cooler in 25 °C air. The **workload power** is the electrical power spent doing calculations. It turns into heat, and you set it by choosing how hard the chip works.

You know that temperature rise equals power times thermal resistance. So the model is:

$$
T_{chip} = T_{air} + P_{workload} \times R
$$

Here $R$ is the thermal resistance in °C per watt. The equation is short because it assumes things:

| Assumption | In plain words |
| --- | --- |
| Temperature has settled | We read it after it stops climbing |
| Workload is the only heat source | Nothing else adds meaningful power |
| $R$ stays fixed | The cooler removes heat the same way at every load |
| Air stays at 25 °C | The surroundings do not warm up |

#### Worked example: tune, then test

**Step 1: Calibrate.** At 36 W the chip settles at 45 °C. The only unknown is $R$, so rearrange:

$$
R = \frac{45 - 25}{36} = 0.556 \text{ °C/W}
$$

*Why:* the equation gives the shape of the relationship, and the measurement supplies the number for this particular setup.

**Step 2: Set the pass mark before testing.** Accept a miss of up to 3 °C. *Why:* if you choose the limit after seeing the result, you can always choose one that passes.

**Step 3: Freeze $R$ and predict a new case.** At 72 W:

$$
T = 25 + 72 \times 0.556 = 65 \text{ °C}
$$

**Step 4: Compare.** The measurement is 65 °C, so the model passes. *Why this counts:* the 72 W reading played no part in choosing $R$, so the model could have missed it.

> [!question] Faded Example: your turn  
> Keep $R = 20/36$. The chip is measured at **85 °C at 104 W** and **105 °C at 128 W**. For each load, find the prediction, the miss and the verdict (limit: 3 °C). What would have happened if you had trusted the 128 W prediction?

> [!check]- Answer & Why
>
| Workload | Model predicts | Measured | Miss | Verdict |
| --- | --- | --- | --- | --- |
| 104 W | 82.8 °C | 85 °C | 2.2 °C low | Pass |
| 128 W | 96.1 °C | 105 °C | 8.9 °C low | **Fail** |
>
> The model said 128 W was safely under 100 °C, but the chip exceeded the limit. The error is in the dangerous direction: the real chip is hotter than predicted. The 104 W miss is still a pass, although it hints that a gap is opening.

#### The picture

**Model line versus measurements (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="100%" role="img" aria-label="The straight model line passes through the measurements at 36 and 72 watts, falls slightly below at 104 watts and far below at 128 watts, where the measurement exceeds the 100 degree limit." font-family="sans-serif" font-size="12" fill="currentColor">  
<line x1="60" y1="260" x2="480" y2="260" stroke="currentColor" />  
<line x1="60" y1="260" x2="60" y2="25" stroke="currentColor" />  
<line x1="60" y1="57" x2="480" y2="57" stroke="`#e03131`" stroke-dasharray="6 4" />  
<text x="68" y="50">100 °C limit</text>  
<line x1="60" y1="260" x2="460" y2="49.5" stroke="`#1c7ed6`" stroke-width="2.5" />  
<line x1="425.7" y1="67.6" x2="425.7" y2="43.5" stroke="`#e8590c`" stroke-width="2" stroke-dasharray="3 3" />  
<circle cx="162.9" cy="205.9" r="6" fill="`#e8590c`" />  
<circle cx="265.7" cy="151.8" r="6" fill="`#e8590c`" />  
<circle cx="357.1" cy="97.6" r="6" fill="`#e8590c`" />  
<circle cx="425.7" cy="43.5" r="6" fill="`#e8590c`" />  
<text x="172" y="224">tuned here</text>  
<text x="190" y="145">checked: match</text>  
<text x="434" y="84">miss 8.9 °C</text>  
<text x="318" y="150">blue: model</text>  
<text x="318" y="167">dots: measured</text>  
<text x="154" y="276">36</text>  
<text x="259" y="276">72</text>  
<text x="348" y="276">104</text>  
<text x="416" y="276">128</text>  
<text x="34" y="210">45</text>  
<text x="34" y="156">65</text>  
<text x="34" y="102">85</text>  
<text x="28" y="48">105</text>  
<text x="210" y="295">Workload power (W)</text>  
<text x="14" y="18">Chip temperature (°C)</text>  
</svg>

#### The general rule

```mermaid
flowchart TD
    A["Write the model and list its assumptions"] --> B["Calibrate: tune numbers on some data"]
    B --> C["Freeze the numbers and set a pass mark"]
    C --> D["Validate: predict cases not used in tuning"]
    D --> E{"Miss within pass mark?"}
    E -->|Yes| F["Support for similar conditions only"]
    E -->|No| G["Question the assumptions"]
    G --> A
```

**The invariant:** a passed test supports a model *for conditions like the ones tested, to the accuracy tested*. An effect that was weak or hidden during the test has not really been tested.

### First-Principles Mechanism & Misconceptions

#### Why the straight line broke

Transistors leak current even when they are not switching, and **leakage grows as they get hotter**. That creates a self-reinforcing loop:

**more heat → higher temperature → more leakage → more heat**

The second assumption in the table, "workload is the only heat source," was false. In this illustrative chip, leakage doubles every 20 °C (real rates vary), and the cooler's true $R$ is 0.5 °C/W:

| Workload | Leakage | Total heat | Rise = total × 0.5 | Leakage ÷ workload |
| --- | --- | --- | --- | --- |
| 36 W | 4 W | 40 W | 20 °C | 1/9 |
| 72 W | 8 W | 80 W | 40 °C | 1/9 |
| 104 W | 16 W | 120 W | 60 °C | about 1/6.5 |
| 128 W | 32 W | 160 W | 80 °C | 1/4 |

Two lessons come out of this table.

1. **The tuned number absorbed the neglected effect.** The fitted 0.556 is not the cooler's real resistance. It is 0.5 inflated by one ninth to cover the leakage.
2. **The 72 W test could not expose this.** Leakage was the same fraction of workload as at 36 W, so the inflated $R$ covered it perfectly. At 128 W the fraction is much larger.

> [!question] Misconception 1: predict, then judge  
> A colleague says, "The model matched 36 W and 72 W perfectly, so it is proven correct." What is wrong with this?

> [!check]- Answer & Why  
> **Refute:** the model has a false assumption (no leakage) and a wrong value of $R$, yet it matched both points. One of those matches was guaranteed, because 36 W was used to choose $R$.
>
> **Repair:** say "it predicted 72 W within 3 °C." Then ask which assumption could fail at the load you care about, and test near that load.

> [!question] Misconception 2: predict, then judge  
> Your colleague now re-tunes $R$ using the 128 W reading: $R = 80/128 = 0.625$. "It matches at 128 W, so now it is validated." Predict the temperature at 72 W (measured: 65 °C).

> [!check]- Answer & Why  
> $25 + 72 \times 0.625 = 70$ °C, a 5 °C miss. The model now fails where it used to pass.
>
> **Refute:** the 128 W match was forced by tuning, so it tests nothing. Calibration *uses* data to set numbers. Validation *risks* the model on data it has not used.
>
> **Repair:** one fixed $R$ with no leakage term cannot fit both loads. Add leakage to the model, calibrate it, then validate on readings held back from tuning. More tuning cannot supply a cause that the equation leaves out.

#### Where to be careful

- **Simple can be good enough.** For decisions at 72 W and below, under similar conditions, the one-number model may do the job.
- **Sensors matter.** A noisy reading can cause a false pass or fail. Average repeated readings and set the pass mark with noise in mind.
- **Design choices get no live correction.** A feedback loop can trim a small prediction error while running. It cannot enlarge a cooler that was bought too small.

### Contrasting Cases

#### Case A: yield and the chiplet decision

A fab measures 80% yield on a 1 cm² die. Treating a 4 cm² die as four independent squares gives:

$$
0.8^4 = 0.41
$$

The 1 cm² result calibrated the model. A real batch of 4 cm² dies validates it. Suppose they yield 52% because defects cluster. The model was too pessimistic, so a pitch for splitting the large die into four chiplets would **overstate the yield gain**. The split might still pay off, but the case must be recalculated, including packaging and testing costs.

#### Case B: a stacked package

A top die draws 40 W and reads 45 °C with the die beneath it switched off. So $R = 0.5$ °C/W. With the lower die drawing 30 W, the model for the top die still says 45 °C.

If all the lower die's heat leaves through the top die, the real value is $25 + (40 + 30) \times 0.5 = 60$ °C. Testing the top die alone at more power levels would never reveal the missing neighbor.

#### Case C: the same faulty sensor twice

A sensor reads 3 °C low. You calibrate with it and validate with it. Both can look excellent while every true temperature is 3 °C higher than reported. The shared sensor is a common cause of error, so check against an independent one.

#### Non-example: not validation at all

"We adjusted the model after every run until all ten past runs matched." All ten runs shaped the numbers. This is calibration only.

| Situation | Unseen data tested? | What you may conclude |
| --- | --- | --- |
| Chip model at 72 W | Yes | Works near that case |
| Yield model on 4 cm² dies | Yes, and it failed | Revisit independence of defects |
| Stack model tested die-alone | Not with neighbor on | Nothing yet about the powered stack |
| Ten runs, all used to tune | No | It can reproduce those runs |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain the difference between calibration and validation. Then explain how a wrong model can pass a validation test.

> [!check]- Answer & Why  
> Calibration chooses adjustable numbers using data. Validation freezes them and compares predictions with data not used in tuning. A wrong model can pass if the tuned number absorbs a neglected effect, and that effect behaves in much the same way in the test case as in the tuning case. The test then cannot tell the two apart.

> [!question] 2. Discrimination  
> Which claim reports a validation?
>
> - **A:** "Our etch model matches all 500 wafers we used to fit it."
> - **B:** "We fitted on January wafers, froze the model, and predicted March wafers on a new chip design within the agreed limit."
> - **C:** "Our model is built from real physics, so it needs no testing."

> [!check]- Answer & Why  
> **B.** The March wafers were not used in tuning and the conditions differed. A shows only fit, however many wafers there are. C confuses a sensible starting equation with a tested one, since physics-based models still rest on assumptions. Even B supports the model only for conditions like those tested.

> [!question] 3. Novel transfer: a wafer heating plate  
> Model: heater power = $k$ × (plate temperature − 25 °C).
>
> - At 125 °C the plate needs 100 W.
> - At 175 °C the model is checked: 153 W measured, pass mark ±5 W.
>
> The plate must now run at 625 °C with a 650 W heater. Very hot surfaces also **radiate** (glow away) heat, which grows much faster than the temperature gap. Find $k$ and the predicted power, then say what you expect a feedback controller to do.

> [!check]- Answer & Why  
> $k = 100/100 = 1$ W/°C. The check at 175 °C predicts 150 W, so the 3 W miss passes. At 625 °C the model predicts 600 W.
>
> Expect the real need to be **higher**, because radiation matters far more there and the model has no term for it. Whether it exceeds 650 W cannot be found from these data. If it does, the controller will drive the heater to its limit (saturation), the plate will stay below target, and accumulated error can cause windup. Test at high temperature before relying on the 50 W margin.

> [!question] 4. Novel transfer: a roadmap pitch  
> A company draws a line through its past chips: "Each step to a smaller nanometer name made chips 30% faster. So the next three steps are guaranteed." Give two objections and one test you would request.

> [!check]- Answer & Why  
> **Objections:** A node name is a product label, so it is not a physical size that determines speed. The past line is also a fit, and its conditions may have changed: voltage can no longer fall as it once did, power density limits operation, and wire delay does not improve like transistor delay. Smaller names do not guarantee proportionally faster or cheaper chips.
>
> **Test:** state the prediction first, then measure new-node circuits that include realistic wires and memory, at the same power as the old ones. Ask for cost per good die separately, since speed data says nothing about cost.

> [!question] 5. Spiral link: the yield curve as a model  
> A 0.5 cm² die yields 90%. Predict the yield of a 2 cm² die. The measured value is 55%. What should you conclude, and why is raising the defect density until the curve hits 55% not enough?

> [!check]- Answer & Why  
> Four independent 0.5 cm² pieces give $0.9^4 = 0.656$, about 66%. The measured 55% is well below that, assuming enough dies were tested to rule out chance scatter. Something may differ on the larger design, such as design-related defects, though the single number does not identify the cause.
>
> Raising the defect density is re-calibration. It forces a match at 2 cm² and may spoil the 0.5 cm² match. Investigate the assumption, revise the model, and validate on another die or batch.

### Retention Anchors

**Primitives**

- **Model** = cause-and-effect equation + assumptions.
- **Calibration** = use data to set the adjustable numbers.
- **Validation** = freeze the numbers, then test on unseen conditions against a pass mark set in advance.

**Causal edges**

- Neglected effect present during tuning → fitted number absorbs it → model can look right.
- That effect changes in size → the disguise stops working → predictions miss.
- Hotter chip → more leakage → more heat → hotter still.
- Data used for tuning → no longer an independent test.

**Refuted misconceptions**

- ~~"It fits past data, so it is proven."~~ A wrong model can fit.
- ~~"Calibrating and validating are the same."~~ One sets the numbers; the other tries to catch them failing.

**Question to carry into any pitch:** *What was tuned, what was tested without tuning, and how close were those tests to the conditions you are asking me to pay for?*
