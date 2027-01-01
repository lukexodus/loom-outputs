## Code a Second-by-Second Frequency Model

### Advance Organizer

**Goal.** Write a short loop that follows grid frequency after a power plant trips. Then change one setting, predict what will happen, and run the loop to check.

**When to use it.** Use this for the first seconds to a minute after a sudden loss of generation.

**What you need first:**

- **Loops (ch00.it10):** a `for` loop repeats the same lines once per step, and an `if` acts only when a condition is true.
- **Inertia (ch03.it03):** spinning machines store energy, and drawing on it slows them, which lowers frequency.
- **Droop (ch03.it04):** each responding plant adds power in proportion to how far frequency has fallen, with no central command.

**A real case.** On 9 August 2019, Great Britain lost about 2,100 MW of generation, more than the response held in reserve. Frequency fell from its normal 50 Hz region to 48.8 Hz. Automatic load shedding then cut about 5% of demand, or 1.1 million customers. [publishing.service.gov.uk](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/836626/20191003_E3C_Interim_Report_into_GB_Power_Disruption.pdf)[sciencemediacentre](https://www.sciencemediacentre.org/?p=35195)

That event involved several losses. You will model something simpler: **one trip**.

> [!question] Entry Prediction  
> A 1,000 MW plant trips, and **nothing else responds**. Grid B has twice the stored spinning energy of Grid A. After 30 seconds, what has happened on Grid B?
>
> 1. Frequency is still at 50 Hz.
> 2. Frequency fell a little, then levelled off.
> 3. Frequency is still falling, and has fallen half as far as on Grid A.

> [!check]- Answer & Why  
> **Choice 3.** The missing 1,000 MW has to come out of the spinning machines every second. A bigger store makes each second's frequency drop smaller, but the drain never stops.
>
> With the numbers used below, after 30 s the model gives 42.5 Hz for Grid A and 46.25 Hz for Grid B. Real protection would act long before either value. Inertia **slows** the fall. It supplies no lasting replacement power.

### Conceptual Why: Three Updates per Second

A **time-step simulation** cuts time into short slices. In each slice you use the current values to work out the next ones, like updating a bathtub's water level once per second.

Here the "water" is the stored spinning energy, and frequency is the gauge that shows its level.

```mermaid
flowchart LR
    A["Plant trips"] --> B["Power gap = lost − response"]
    B -->|"stored energy sets how fast"| C["Frequency falls or rises"]
    C -->|"droop sets how much is wanted"| D["Target response"]
    D -->|"delay: plants need time"| E["Actual response"]
    E -->|"shrinks the gap"| B
```

This is the **balancing loop with a delay** from the bathtub model (ch00.it05). Each arrow becomes a line of code.

**Update 1: the gap.**

$$
\text{gap} = \text{lost} - \text{response}
$$

**Update 2: the frequency.** Stored spinning energy goes with speed squared. A 1% fall in frequency therefore releases about 2% of the energy, because $0.99^2 \approx 0.98$. Turning that around:

$$
\text{change in } f = -\frac{f_0 \times \text{gap} \times dt}{2E}
$$

Here $f_0$ is normal frequency, $E$ is the stored energy and $dt$ is the length of one step.

**Update 3: the response.** First find what droop asks for:

$$
\text{target} = K \times (f_0 - f), \qquad K = \frac{C}{\text{droop} \times f_0}
$$

$C$ is the capacity of the responding plants. $K$ is the number of extra MW requested for each hertz of drop.

Plants cannot jump to the target instantly. Each step, they close a fraction $dt/T$ of the remaining distance. With $T = 4$ s and $dt = 1$ s, that is one quarter.

### Worked Example

These values are invented for teaching. They do not describe a particular grid.

| Name in code | Meaning | Value |
| --- | --- | --- |
| `f0` | normal frequency | 50 Hz |
| `E` | stored spinning energy | 100,000 MW·s |
| `lost` | generation that trips | 1,000 MW |
| `C` | responding capacity | 5,000 MW |
| `droop` | droop setting | 5% |
| `T` | response delay setting | 4 s |
| `dt` | one time step | 1 s |

A MW·s (megawatt-second) is one megawatt flowing for one second, which is one megajoule.

**Set up.** $K = 5000 / (0.05 \times 50) = 2000$ MW per Hz.

**Second 1.** Why start here? No plant has had time to respond, so inertia carries the whole loss.

- Gap: $1000 - 0 = 1000$ MW
- Frequency: $50 - (50 \times 1000)/200000 = 49.75$ Hz
- Target: $2000 \times 0.25 = 500$ MW
- Response: $0 + (500 - 0)/4 = 125$ MW

**Second 2.** The gap is now smaller, so frequency falls less.

- Gap: $1000 - 125 = 875$ MW
- Frequency: $49.75 - 0.219 = 49.531$ Hz
- Target: $2000 \times 0.469 = 937.5$ MW
- Response: $125 + (937.5 - 125)/4 = 328$ MW

#### The same steps as a loop

```python
f0 = 50.0        # Hz
E = 100000       # MW·s
lost = 1000      # MW
C = 5000         # MW
droop = 0.05
T = 4            # s
dt = 1           # s

K = C / (droop * f0)     # MW per Hz
f = f0
response = 0
low = f0
low_time = 0

for t in range(1, 61):                   # seconds 1 to 60
    gap = lost - response                # who is still missing?
    f = f - f0 * gap / (2 * E) * dt      # spinning store covers it
    target = K * (f0 - f)                # droop reads new frequency
    response = response + (target - response) * dt / T   # delay
    if f < low:                          # remember the lowest value
        low = f
        low_time = t

print("Low point:", round(low, 3), "Hz at second", low_time)
print("Frequency at second 60:", round(f, 3), "Hz")
```

Output:

```text
Low point: 49.202 Hz at second 6
Frequency at second 60: 49.5 Hz
```

#### Read the result

The **frequency low point** (also called the *nadir*) is the lowest value reached before recovery.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" width="100%" role="img" aria-label="Frequency over 30 seconds. With droop response it dips to 49.2 hertz at 6 seconds and then settles near 49.5 hertz. With no response it keeps falling in a straight line." font-family="sans-serif" font-size="13" fill="currentColor">  
 <title>Frequency after the trip (svg_diagram)</title>  
 <text x="60" y="20" font-size="14">Frequency after the trip (svg_diagram)</text>  
 <line x1="60" y1="35" x2="60" y2="300" stroke="currentColor" />  
 <line x1="60" y1="300" x2="610" y2="300" stroke="currentColor" />  
 <line x1="60" y1="55" x2="610" y2="55" stroke="currentColor" stroke-opacity="0.3" />  
 <line x1="60" y1="142" x2="610" y2="142" stroke="currentColor" stroke-opacity="0.3" />  
 <text x="15" y="59">50.0</text>  
 <text x="15" y="146">49.5</text>  
 <text x="15" y="199">49.2</text>  
 <text x="15" y="304">48.6</text>  
 <text x="55" y="318">0</text>  
 <text x="236" y="318">10</text>  
 <text x="420" y="318">20</text>  
 <text x="600" y="318">30</text>  
 <text x="300" y="338">seconds after trip</text>  
 <polyline fill="none" stroke="currentColor" stroke-width="2.5" points="60,55 78,99 97,137 115,166 133,185 152,194 170,195 188,188 207,178 225,165 243,153 262,143 280,135 298,130 317,128 335,128 353,130 372,133 390,136 408,140 427,143 445,145 463,146 482,147 500,146 518,146 537,145 555,144 573,143 592,142 610,142" />  
 <line x1="60" y1="55" x2="163" y2="300" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
 <circle cx="170" cy="195" r="5" />  
 <text x="182" y="213">low point: 49.20 Hz at 6 s</text>  
 <text x="430" y="125">settles near 49.5 Hz</text>  
 <text x="170" y="285">dashed: no response at all</text>  
</svg>

**Why does the fall stop at second 6?** By then the response has caught up with the 1,000 MW loss, so the gap reaches zero. Before that, the spinning store was still being drained.

**Why does it recover?** The response rises past 1,000 MW (to about 1,280 MW near second 8). The surplus puts energy back into the machines. The response then eases back toward 1,000 MW.

**Why does it settle at 49.5 Hz and not 50?** The response must stay at 1,000 MW, and droop only asks for that while frequency stays low:

$$
\text{lasting drop} = \frac{\text{lost}}{K} = \frac{1000}{2000} = 0.5 \text{ Hz}
$$

Notice that $E$ is **not** in this formula.

### Faded Example: Your First Experiment

A **one-parameter experiment** changes exactly one setting and holds the rest fixed. Any difference in the result then comes from that setting.

> [!question] Experiment A: double the stored energy  
> Set `E = 200000`. Keep everything else the same.
>
> 1. Second 1: frequency = ______, response = ______
> 2. Second 2: frequency = ______, response = ______
> 3. **Before running:** will the low point be higher, lower or the same? Earlier or later?
> 4. Will the settling frequency change?

> [!check]- Answer & Why
>
> 1. $f = 50 - (50 \times 1000)/400000 = 49.875$ Hz. The target is $2000 \times 0.125 = 250$ MW, so response is $250/4 = 62.5$ MW.
> 2. The gap is $937.5$ MW and $f = 49.875 - 0.117 = 49.758$ Hz. The target is about $484$ MW, so response is about $168$ MW.
> 3. **Higher and later:** 49.38 Hz at second 9, compared with 49.20 Hz at second 6. The slower fall gives the delayed plants time to act before frequency has dropped as far.
> 4. **No.** It is still 49.5 Hz, because $\text{lost}/K$ does not contain $E$.
>
> So inertia can make the dip shallower **when something else is responding**. It cannot remove the dip or set where frequency settles.

> [!question] Experiment B: stronger droop  
> Restore `E = 100000`. Set `droop = 0.04`. A smaller percentage means a **stronger** response.
>
> Find $K$ and the settling frequency. Then predict which way the low point moves.

> [!check]- Answer & Why  
> $K = 5000/(0.04 \times 50) = 2500$ MW per Hz. The settling frequency is $50 - 1000/2500 = 49.6$ Hz.
>
> The low point rises to 49.30 Hz, because each hertz of drop now calls up more power.
>
| Run | Low point | Time of low | Settles at |
| --- | --- | --- | --- |
| Base | 49.20 Hz | 6 s | 49.5 Hz |
| Half the energy | 48.94 Hz | 3 s | 49.5 Hz |
| Double the energy | 49.38 Hz | 9 s | 49.5 Hz |
| Droop 4% | 49.30 Hz | 5 s | 49.6 Hz |
| Droop 10% | 48.76 Hz | 9 s | 49.0 Hz |

### Boundary Conditions & Failure Modes

A loop can run perfectly and still give a wrong picture of the grid. Check these points.

**1. The response can run out.** The code lets plants add whatever droop asks for. Suppose they have only 800 MW spare. Add this after the `target` line:

```python
    if target > 800:
        target = 800
```

A 200 MW gap now remains, so frequency keeps falling by 0.05 Hz each second until something else acts.

**2. Power also needs stored energy or fuel.** A battery supplying 1,000 MW for 30 minutes needs at least 500 MWh of usable energy. The model never checks this.

**3. The step may be too coarse.** With `dt = 0.1`, the base low point is 49.16 Hz at 5.8 s instead of 49.20 Hz at 6 s. To repeat this, loop 600 times and report time as `t * dt`. Shrink the step until the change no longer matters for your decision.

**4. Large drops break the model.** It is an approximation for frequencies near normal. It also leaves out plants tripping to protect themselves.

**5. Other things are missing.** These include:

- demand from some motors easing as frequency falls
- load shedding
- slower secondary control that returns frequency to 50 Hz
- later reserve layers (ch03.it05)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Use `E = 120000`, `lost = 1200`, `C = 7500`, `droop = 0.05`, `T = 5`, `f0 = 50`, `dt = 1`.
>
> 1. Find $K$.
> 2. Work out frequency and response for seconds 1 and 2.
> 3. Find the settling frequency.
> 4. What must be true of the response at the low point?

> [!check]- Answer & Why
>
> 1. $K = 7500/(0.05 \times 50) = 3000$ MW per Hz.
> 2. **Second 1:** $f = 50 - (50 \times 1200)/240000 = 49.75$ Hz. Response is $750/5 = 150$ MW.  
>    **Second 2:** the gap is 1,050 MW and $f = 49.531$ Hz. The target is about 1,406 MW, so response is $150 + (1406 - 150)/5 \approx 401$ MW.
> 3. $50 - 1200/3000 = 49.6$ Hz.
> 4. It has just caught up with the 1,200 MW loss. In the 1 s run, the low is 49.22 Hz at second 5.

> [!question] Transfer: judge a proposal  
> A developer says: "Our spinning flywheels will double stored energy to 240,000 MW·s. The grid can then stop paying for fast droop response."
>
> Using the unassisted-problem grid, evaluate the claim. How long does frequency take to reach 48.8 Hz with no response, before and after adding the flywheels?

> [!check]- Answer & Why  
> **The claim fails.**
>
> With no response, the initial grid falls $1200 \times 50/240000 = 0.25$ Hz per second. It reaches 48.8 Hz, a drop of 1.2 Hz, in **4.8 s**. With the flywheels it falls 0.125 Hz per second and reaches that level in **9.6 s**. The developer has bought about 4.8 extra seconds.
>
> The flywheels do have value **alongside** droop response. The model's low point improves from 49.22 to 49.41 Hz. The settling frequency stays at 49.6 Hz.
>
> A sound decision would ask how much slowing is needed for responding plants to act. It would not treat stored spinning energy as a replacement for them.

### Retention Anchors

**Loop order:** gap → frequency → target → delayed response.

**Decision triggers:**

| If someone asks about... | Look first at... |
| --- | --- |
| How fast frequency starts falling | loss and stored energy |
| How deep the dip goes | loss, stored energy, droop, delay and spare capacity |
| Where droop response settles it | loss and $K$, if spare capacity is enough |
| Getting back to 50 Hz | secondary control and reserves |

**Invariants in this model:**

- Frequency falls while loss exceeds response.
- The low point comes when response catches up with loss.
- Inertia changes the path but supplies no lasting power.

**Common traps:**

- "More inertia prevents the drop." It slows the fall and buys time.
- "A smaller droop percentage is weaker." It is stronger.
- "The code ran, so the answer is right." Check spare capacity, stored energy and step size.

**Next:** this model treats the whole grid as one point with one frequency. Chapter 4 asks how power actually travels between places, starting with why transmission uses high voltage.
