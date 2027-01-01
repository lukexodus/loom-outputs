## When a sensor lies

### Advance Organizer

This chapter asks what a factory can actually know about its own process. So far the problem has been **one** sensor:

- *The heater that chased static:* a controller that trusts a noisy reading moves the heater for no real reason.
- *Smoothing costs time:* averaging recent readings calms the noise, but the result lags behind reality.

Smoothing cannot fix a sensor that is consistently wrong. The obvious next move is to buy more sensors. This unit shows what that buys you, and the case where it buys nothing.

**The setting.** A chip factory (a "fab") bakes wafers coated with light-sensitive resist on a hot plate. The recipe calls for 110 °C. The temperature is read by **thermocouples**, which are pairs of different metal wires whose joint produces a small voltage that changes with temperature. A controller adds heat when the reading is low and cuts heat when it is high.

> [!question] Entry Prediction  
> The plate has two identical thermocouples, A and B. The controller holds their **average** at 110 °C. Sensor B slowly drifts until it reads 6 °C higher than the truth. Sensor A is still correct. Ignore noise.
>
> 1. What is the plate's true temperature?
> 2. From the two readings alone, can you tell which sensor is wrong?

> [!check]- Answer & Why
>
> 1. **107 °C.** If the true temperature is $T$, A reads $T$ and B reads $T+6$. Their average is $T+3$. The controller forces $T+3=110$, so $T=107$. Half of B's drift reaches the plate.
> 2. **No.** The screen shows A at 107 and B at 113. "A is right and B reads high" fits these numbers. "B is right and A reads low" fits them equally well.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

**Redundancy** means using more than one sensor to measure the *same* quantity, so that one failure does not decide the outcome.

With three sensors you can **vote**. For number readings, the usual vote is the **median**: sort the three and take the middle one. A single wild reading lands at one end and is ignored.

#### Step 2: The same plate under five conditions

In each row the controller holds its chosen number at 110 °C. A "drift" means reading 6 °C high.

| Setup | Readings when true temperature is $T$ | Controller uses | Plate settles at | What you can see |
| --- | --- | --- | --- | --- |
| One sensor, drifted | $T+6$ | $T+6$ | **104** | Nothing |
| Two, one drifted, averaged | $T$, $T+6$ | $T+3$ | **107** | A 6 °C gap, culprit unknown |
| Three, one drifted, median | $T$, $T$, $T+6$ | $T$ | **110** | One stands apart |
| Three, two drifted alike, median | $T$, $T+6$, $T+6$ | $T+6$ | **104** | The *good* one looks faulty |
| Three, all shifted together | $T+6$, $T+6$, $T+6$ | $T+6$ | **104** | Nothing: perfect agreement |

The last row is a **common-cause failure**: one underlying problem that makes several supposedly separate parts fail together.

Here is a realistic way it happens. A thermocouple's voltage reflects the *difference* in temperature between its hot tip and its far end. The readout box therefore measures the temperature of its own connection terminals and adds it to each result. If all three thermocouples plug into one box, and that box measures its terminals 6 °C too high, all three readings rise by about 6 °C at once.

```mermaid
flowchart LR
    P["Hot plate: true temperature"] --> A["Thermocouple A"]
    P --> B["Thermocouple B"]
    P --> C["Thermocouple C"]
    F["Own fault: one probe drifts"] -.-> C
    A --> R["Shared readout box"]
    B --> R
    C --> R
    S["Shared fault: box adds 6 °C too much"] -.-> R
    R --> V["Vote: take the median"]
    V --> H["Heater control"]
    H --> P
```

The vote can defend against the fault entering at C. It cannot defend against the fault entering at the box, because that fault sits on all three paths.

#### Step 3: The invariant rule

Write each sensor's reading $r$ as the truth plus three kinds of disturbance:

$$
r_A = T + s + d_A + n_A
$$

- $s$ is a **shared** shift that hits every sensor equally.
- $d_A$ is sensor A's **own** offset or drift.
- $n_A$ is A's own random noise.

Comparing two sensors means subtracting them:

$$
r_A - r_B = (d_A - d_B) + (n_A - n_B)
$$

Both $T$ and $s$ have cancelled. **Comparing sensors can reveal only how they differ. Anything they share is invisible to the comparison.**

### First-Principles Mechanism & Misconceptions

#### Trusting some sensors more than others

Sensors are rarely equally good. **Trust-weighted combining** gives a steadier sensor a bigger share of the final number. When the noise in each sensor is independent and neither has an offset, the best weight is one divided by the spread squared, $1/\sigma^2$ (here $\sigma$ is the spread of a sensor's noise).

**Worked example.** A has a spread of 1 °C and B has a spread of 2 °C. A reads 110.5 and B reads 108.0.

1. **Weights.** A gets $1/1^2 = 1$. B gets $1/2^2 = 0.25$. Twice the noise earns a quarter of the say.
2. **Shares.** Divide each weight by the total, 1.25, so the shares add to 1. A gets 0.8 and B gets 0.2.
3. **Combine.** $0.8 \times 110.5 + 0.2 \times 108.0 = 110.0$ °C.
4. **Check the noise.** Independent spreads combine through their squares: $\sqrt{(0.8 \times 1)^2 + (0.2 \times 2)^2} \approx 0.89$ °C.

| Method | Noise spread |
| --- | --- |
| A alone | 1.00 °C |
| Plain average of A and B | 1.12 °C |
| Trust-weighted | **0.89 °C** |

A plain average is *worse* than using A alone, because it gives the noisy sensor too much say. Weighting beats both.

> [!question] Faded step  
> A has a spread of 1 °C and B has a spread of 3 °C. Find both shares. Then suppose A drifts 5 °C high while the controller holds the weighted value at 200 °C. Where does the true temperature settle (ignore noise)?

> [!check]- Answer & Why  
> The weights are $1$ and $1/9$, so the shares are **0.9 and 0.1**. A's drift shifts the combined value by $0.9 \times 5 = 4.5$ °C, so the plate settles at **195.5 °C**. Each sensor's offset passes through in proportion to its share. The sensor you trust most can therefore do the most damage.

#### Misconception 1: "Combining sensors always recovers the truth"

**Predict.** In the worked example, the trusted sensor A drifts 6 °C high. Does trust weighting protect you better than a plain average?

**Refute.** No. The weighted value shifts by $0.8 \times 6 = 4.8$ °C and the plate settles at 105.2 °C. A plain average would have left it at 107 °C. The weights came from each sensor's *scatter*, and a drifting sensor can have very little scatter while being badly wrong.

**Repair.** Weighting reduces **noise**. It does not remove **offset**. Check whether the sensors agree *before* combining them. If they differ by more than their noise can explain, find out why instead of blending them. A line that stops and calls a technician may do better here than one that silently averages and keeps running.

Smoothing helps with that check. For A and B above, the gap between single readings has a spread of about 2.2 °C. Averaging 25 independent readings cuts it to about 0.45 °C, so a 6 °C gap stands out clearly. The price is lag.

#### Misconception 2: "Two identical sensors protect against every failure"

**Predict.** Each of two sensors has a 1-in-100 chance of going wrong on its own during a month. How likely is it that both are wrong?

**Refute.** If the failures are independent, the chances multiply: $0.01 \times 0.01 = 0.0001$, or 1 in 10,000. Now add a shared cause with a 1-in-200 chance that takes out both:

$$
0.005 + 0.995 \times 0.0001 \approx 0.0051
$$

That is about **51 in 10,000**, roughly 51 times worse. The shared cause supplies almost all of the risk.

**Repair.** Identical sensors tend to share weaknesses: the same design, supplier, mounting spot, wiring and readout. To reduce shared causes, **make the paths differ**. Use a separate readout, a different sensing principle, or an outside check such as measuring the printed lines on wafers after the bake.

You have met this pattern on a chip. A spare circuit placed right beside the original can be destroyed by the same cluster of defects. There is also a difference: chip testing can find which circuit failed, but a drifting sensor does not announce itself.

#### Where the rules stop working

- A **median of three** survives one bad sensor. It fails if two go wrong in the same direction.
- A median also smooths noise a little less well than a plain average of three healthy sensors.
- **$1/\sigma^2$ weighting** assumes that the noise is independent between sensors, the spreads are known and steady, and there are no offsets.
- **More identical sensors** can shrink independent noise and outvote independent faults. They do nothing to a shift that all of them share.

### Contrasting Cases

| Case | What goes wrong | What the setup does | Why |
| --- | --- | --- | --- |
| Two pressure gauges on one chamber | One drifts | Detects a mismatch, cannot name the culprit | One difference, two explanations |
| Three thermocouples, separate readouts | One drifts | Median stays near the truth | Two healthy sensors form a majority |
| Three identical light-based thermometers viewing through one window | Film slowly coats the window | All read low together, so the controller overheats the wafer | Shared optical path |
| **Non-example:** one sensor read 100 times | It reads 3 °C high | Noise shrinks, the 3 °C stays | Repeated readings are not redundancy |
| **Non-example:** sensors at plate center and edge | They differ by 4 °C | The gap may be real | They measure two different temperatures |

A real case outside the fab: in the 2009 loss of Air France Flight 447, the French investigation concluded that the airspeed probes were likely blocked by ice crystals, producing inconsistent readings. There were three probe systems, but all were exposed to the same icy air. This triggered the sequence of events. The accident also involved how the crew responded afterwards.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can no amount of comparing sensors reveal a shift that all of them share?

> [!check]- Answer & Why  
> Comparing means taking differences. A shift added equally to every reading cancels when one reading is subtracted from another. Detecting it needs information from **outside** the shared path.

> [!question] 2. Discrimination  
> For each, say whether you can detect a problem and whether you can identify its source.  
> (a) Two sensors suddenly differ by 8 °C.  
> (b) One of three suddenly differs from the other two by 8 °C.  
> (c) Three sensors agree closely, but measurements of finished wafers have shifted.

> [!check]- Answer & Why  
> (a) **Detect yes, identify no.** Either sensor could be the bad one.  
> (b) **Detect yes, identify probably.** The lone sensor is the likely culprit. This assumes the other two did not fail together.  
> (c) **The sensors alone detect nothing.** The outside measurement raises the suspicion. A shared sensor fault is one candidate, but something else in the process could also have changed, so check both.

> [!question] 3. Novel transfer  
> A vendor says: "Three identical sensors in one module. Each fails 1 time in 100 per year, so our system is fooled only 1 time in a million." The system takes the median. Assume a 1-in-500 yearly chance of a module fault that shifts all three, and that failed sensors drift the same way. Audit the claim.

> [!check]- Answer & Why  
> There are two missing pieces.
>
> - **Wrong failure count.** A median is fooled when *two* fail, not only all three. There are three possible pairs, so the chance from independent faults is about $3 \times 0.01^2 = 0.0003$, or 300 in a million.
> - **Shared cause ignored.** The module fault adds $1/500 = 0.002$, or 2,000 in a million.
>
> The total is about **2,300 in a million**, some 2,300 times worse than claimed. Ask what the three sensors share, how a shared fault would be caught, and what evidence supports the failure rates.

> [!question] 4. Spiral link: chances that multiply, averages that steady  
> Four sensors each have independent noise with a spread of 2 °C. All four also read 3 °C high for the same reason. What does their average look like?

> [!check]- Answer & Why  
> The noise spread falls to $2/\sqrt{4} = 1$ °C, but the average stays centered **3 °C too high**. The square-root rule, like multiplying failure chances, relies on independence. The result is steadier and still wrong.

### Retention Anchors

**Primitives**

- **Redundancy and voting:** several sensors on one quantity; the median of three ignores one outlier.
- **Trust-weighted combining:** share the answer in proportion to $1/\sigma^2$.
- **Common-cause failure:** one problem hits several "separate" sensors together.

**Causal edges**

- One of two drifts → visible gap, unknown culprit → a plain average passes on half the drift.
- One of three drifts → it is outvoted by the median.
- Two of three drift alike → the healthy sensor is outvoted.
- Shared cause → all shift → agreement stays perfect → the controller moves the real process the wrong way.

**Refuted**

- ~~"Two identical sensors protect against every failure."~~ They cannot name which one drifted, and they can fail together.
- ~~"Combining sensors always recovers the truth."~~ It reduces independent noise; offsets still get through.

**One question to carry into any automation pitch:** *What do these sensors share?*
