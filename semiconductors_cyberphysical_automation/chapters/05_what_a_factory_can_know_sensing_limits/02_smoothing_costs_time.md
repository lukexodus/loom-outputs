## Smoothing costs time

### Advance Organizer

**Where you are:** Chapter 5, *What a Factory Can Know: Sensing Limits*.

**Refresher:** In *The heater that chased static*, a heater reacted to jumpy readings as if the temperature had really changed, even though much of the jumping was **noise** (random scatter), which is different from **bias** (constant offset) and **drift** (slow wandering).

**Problem solved here:** You can calm noisy readings by averaging them. This unit works out how much calmer they get, and what you pay for it. You need both numbers to judge an automation pitch that promises to "filter out the noise."

> [!question] Entry Prediction  
> A thermometer on a wafer hotplate reads 1 °C too high or 1 °C too low at random. You display the average of the last 4 readings instead of the newest one.
>
> 1. Does the typical jitter become about 0.25 °C, 0.5 °C, or stay at 1 °C?
> 2. The plate then really jumps by 8 °C. Ignoring jitter, how much of the jump does the screen show 2 readings later?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **0.5 °C.** Random ups and downs only partly cancel. You will count every case below.
> 2. **4 °C.** Two of the four readings being averaged are new and two are old, so the screen shows half the jump.
>
> The same old readings that help calm the jitter also hold back the news.

### Concrete-to-Abstract Model

#### A thermometer that jitters

The plate is really at 110 °C. The readings arrive as:

$$
111,\ 109,\ 111,\ 111,\ 109
$$

A **filter** is a rule that turns raw readings into a cleaned-up number. A **moving-average filter** reports the average of the most recent $N$ readings. Each time a new reading arrives, the oldest one drops out.

With $N = 4$:

| Readings averaged | Calculation | Screen shows |
| --- | --- | --- |
| 1st to 4th | (111 + 109 + 111 + 111) ÷ 4 | 110.5 °C |
| 2nd to 5th | (109 + 111 + 111 + 109) ÷ 4 | 110.0 °C |

The raw readings swung by 2 °C. The screen moved by only 0.5 °C.

#### Count every outcome

How calm is "calm"? Treat each reading's noise as $+1$ or $-1$, with equal chance, and independent of the other readings (one result tells you nothing about the next). This is a simplified model that lets us list every case.

To measure the **typical size** of the leftover noise:

1. Square each possible result, so that plus and minus cannot cancel.
2. Average those squares over all equally likely cases.
3. Take the square root to get back to °C.

**One reading:** the noise is $+1$ or $-1$. The typical size is 1.

**Two readings:** the cases are `++`, `+−`, `−+`, `−−`, with averages $+1, 0, 0, -1$. The average square is $(1+0+0+1)/4 = 0.5$, so the typical size is $\sqrt{0.5} \approx 0.71$.

**Four readings:** there are 16 equally likely cases.

| Patterns | Ways | Average noise | Square | Ways × square |
| --- | --- | --- | --- | --- |
| `++++` | 1 | +1 | 1 | 1 |
| `+++−` `++−+` `+−++` `−+++` | 4 | +0.5 | 0.25 | 1 |
| `++−−` `+−+−` `+−−+` `−++−` `−+−+` `−−++` | 6 | 0 | 0 | 0 |
| `+−−−` `−+−−` `−−+−` `−−−+` | 4 | −0.5 | 0.25 | 1 |
| `−−−−` | 1 | −1 | 1 | 1 |

The last column adds to 4. The average square is $4/16 = 0.25$, so the typical size is $\sqrt{0.25} = 0.5$.

#### The pattern: a square root

| Readings averaged | Average square | Typical noise |
| --- | --- | --- |
| 1 | 1 | 1 |
| 2 | 1/2 | about 0.71 |
| 4 | 1/4 | 0.5 |

Why does this happen? Add two noise values, $a$ and $b$, and square the total:

$$
(a+b)^2 = a^2 + b^2 + 2ab
$$

The terms $a^2$ and $b^2$ are always 1. The mixed term $ab$ is $+1$ when the two agree and $-1$ when they disagree. Independent noise does each equally often, so $ab$ **averages to zero**.

The same happens with $N$ readings. Only the $N$ squared terms survive, so the sum has an average square of $N$. Averaging divides the sum by $N$, which divides its square by $N^2$. That leaves $N/N^2 = 1/N$.

This gives the **square-root rule**: if one reading has typical noise $s$, the average of $N$ readings has typical noise

$$
\frac{s}{\sqrt{N}}
$$

The rule needs noise that is independent from reading to reading, centred on zero, and of the same typical size throughout. It works for noise of other sizes and shapes too, not only $\pm 1$.

This is the "averages that steady" idea from *Chances that multiply, averages that steady*, now with a number on how fast they steady.

#### Now the real temperature moves

Suppose the plate jumps from 110 °C to 118 °C. This is idealized, since a real plate warms gradually. We also switch the noise off to isolate one effect.

After $k$ new readings (with $k$ no larger than $N$), the filter holds $k$ new values and $N-k$ old ones:

$$
\text{screen} = 110 + 8 \times \frac{k}{N}
$$

| New readings since the jump | 4-reading average | 16-reading average |
| --- | --- | --- |
| 1 | 112 °C | 110.5 °C |
| 2 | 114 °C | 111 °C |
| 4 | 118 °C | 112 °C |
| 8 | 118 °C | 114 °C |
| 16 | 118 °C | 118 °C |

**Filter lag** is how late the filtered value reports a real change. After a sudden jump, a moving average with an even $N$ gets halfway after $N/2$ readings and all the way after $N$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="After a sudden jump, the 4-reading average reaches halfway in 2 readings and the 16-reading average in 8 readings" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Filter lag after a real jump (svg_diagram)</title>  
<text x="70" y="22" fill="currentColor" font-weight="bold">Filter lag after a real jump (svg_diagram)</text>  
<line x1="70" y1="40" x2="70" y2="265" stroke="currentColor" />  
<line x1="70" y1="265" x2="620" y2="265" stroke="currentColor" />  
<line x1="70" y1="150" x2="620" y2="150" stroke="currentColor" stroke-dasharray="2 5" opacity="0.5" />  
<text x="80" y="143" fill="currentColor">halfway</text>  
<text x="62" y="54" fill="currentColor" text-anchor="end">118 °C</text>  
<text x="62" y="154" fill="currentColor" text-anchor="end">114 °C</text>  
<text x="62" y="254" fill="currentColor" text-anchor="end">110 °C</text>  
<text x="170" y="282" fill="currentColor" text-anchor="middle">0</text>  
<text x="270" y="282" fill="currentColor" text-anchor="middle">4</text>  
<text x="370" y="282" fill="currentColor" text-anchor="middle">8</text>  
<text x="570" y="282" fill="currentColor" text-anchor="middle">16</text>  
<text x="345" y="305" fill="currentColor" text-anchor="middle">Readings after the jump</text>  
<polyline points="70,250 170,250 170,50 620,50" fill="none" stroke="currentColor" stroke-width="7" opacity="0.25" />  
<polyline points="70,250 170,250 270,50 620,50" fill="none" stroke="`#2f7de1`" stroke-width="2.5" />  
<polyline points="70,250 170,250 570,50 620,50" fill="none" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="8 4" />  
<circle cx="220" cy="150" r="5" fill="`#2f7de1`" />  
<circle cx="370" cy="150" r="5" fill="`#d9730d`" />  
<text x="228" y="166" fill="currentColor">2 readings</text>  
<text x="378" y="166" fill="currentColor">8 readings</text>  
<line x1="430" y1="190" x2="460" y2="190" stroke="currentColor" stroke-width="7" opacity="0.25" />  
<text x="468" y="194" fill="currentColor">Real temperature</text>  
<line x1="430" y1="212" x2="460" y2="212" stroke="`#2f7de1`" stroke-width="2.5" />  
<text x="468" y="216" fill="currentColor">4-reading average</text>  
<line x1="430" y1="234" x2="460" y2="234" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="8 4" />  
<text x="468" y="238" fill="currentColor">16-reading average</text>  
</svg>

**A steady climb** shows the lag too. If readings rise 1, 2, 3, 4, 5, their average is 3, which was the true value 2 readings ago. In general, the average sits at the middle of its window, $(N-1)/2$ readings in the past. So on a steady climb:

$$
\text{shortfall} = \frac{N-1}{2} \times \text{rise per reading}
$$

#### The invariant

```mermaid
flowchart LR
    R["Newest reading enters"] --> W["Window holds last N readings"]
    W --> D["Oldest reading leaves"]
    W --> A["Add them, divide by N"]
    A --> S["Smoothed value"]
    N["Make N larger"] --> Q["Less random noise: s ÷ √N"]
    N --> L["More delay: halfway at N ÷ 2"]
```

One setting, $N$, controls both effects. **Four times the window halves the noise but makes the delay after a jump four times as long.**

### Worked -> Faded Practice + Misconception Repair

#### Worked example: is there a window that works?

A hotplate sensor has typical noise of 1.2 °C. The brief asks for:

- typical noise on screen of at most 0.3 °C, and
- a sudden real change shown at least halfway within 5 readings.

**Step 1: Find the smallest window the noise limit allows.** A longer window always reduces independent noise, so this limit sets a minimum.

$$
\frac{1.2}{\sqrt{N}} \le 0.3 \;\Rightarrow\; \sqrt{N} \ge 4 \;\Rightarrow\; N \ge 16
$$

**Step 2: Find the largest window the delay limit allows.** A longer window always adds delay, so this limit sets a maximum.

$$
\frac{N}{2} \le 5 \;\Rightarrow\; N \le 10
$$

**Step 3: Compare.** No number is both at least 16 and at most 10. Changing $N$ cannot meet this brief, so something else has to change.

**Step 4: Find the flip point for the sensor.** Use the longest window the delay allows, $N = 10$, and ask how noisy the sensor may be:

$$
s \le 0.3 \times \sqrt{10} \approx 0.95\ \text{°C}
$$

A sensor with noise of about 0.94 °C or less would make the brief achievable. The other option is to renegotiate one of the two requirements.

#### Faded example: your turn

> [!question] Complete steps 2 to 4  
> A gas pressure gauge has typical independent noise of 6 units. You need at most 1.5 units on screen, and a sudden change shown halfway within 10 readings.
>
> - **Step 1 (done for you):** $6/\sqrt{N} \le 1.5$, so $N \ge 16$.
> - **Step 2:** What is the largest $N$ the delay limit allows?
> - **Step 3:** Which $N$ would you choose, and why?
> - **Step 4:** With that $N$, pressure climbs steadily by 0.5 units per reading. How far below the true value is the screen, ignoring noise, once the window is full of climbing readings?

> [!check]- Answer & Why
>
> - **Step 2:** $N/2 \le 10$, so $N \le 20$.
> - **Step 3:** $N = 16$. Any window from 16 to 20 passes, but 16 meets the noise limit with the least delay. Choose more only if you want spare noise margin.
> - **Step 4:** $(16-1)/2 \times 0.5 = 3.75$ units low. The average describes the middle of its window, which is 7.5 readings old. This shortfall is larger than the 1.5 units of noise you were working to achieve, so a brief that only limits delay after jumps has missed something.

#### Repair: "Four times the readings means a quarter of the noise"

It means **half**. Look at the 16 cases again. All four noise values still point up in 1 case out of 16, because independent chances multiply: $(1/2)^4 = 1/16$. Many other cases cancel only partly. To reach a quarter of the noise you need $4^2 = 16$ readings.

You met a similar price in *Sharper has a price: focus and randomness*. Exposing resist with four times as many photons halves the relative random variation in the photon count, but takes about four times the exposure time at the same light power.

#### Repair: "More filtering is always better"

Set $N = 100$ on the hotplate with $\pm 1$ °C noise. Typical noise falls to 0.1 °C. But 10 readings after the 8 °C jump, the screen shows only

$$
110 + 8 \times \frac{10}{100} = 110.8\ \text{°C}
$$

The plate is at 118 °C. The screen is 7.2 °C low, far worse than the 1 °C jitter you set out to remove. A smooth line can be badly out of date.

Averaging also has limits that a longer window does not solve:

- **Bias passes straight through.** A sensor that always reads 2 °C high still averages 2 °C high.
- **Drift largely passes through.** A slow wander is nearly the same across a short window, and a very long window only reports it late.
- **Shared noise cancels poorly.** If neighbouring readings get the same random push, the mixed terms no longer average to zero. If all four share one push, averaging four does nothing.

Software built on those readings, including a "digital twin" (a computer model of the machine), cannot reveal a constant offset from the offset readings alone. That takes a comparison with a trusted reference.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words: why does averaging 4 readings halve the noise instead of quartering it, and why does the same average report a real jump late?

> [!check]- Answer & Why  
> **Noise:** independent ups and downs cancel only partly. When the sum of 4 noise values is squared, the mixed pairs average to zero, leaving an average square of 4. Dividing the sum by 4 divides that square by 16, giving $1/4$. The square root is $1/2$.
>
> **Lag:** the window still contains readings taken before the jump. Until they leave, they pull the average toward the old value.
>
> A complete answer names partial cancellation for the first and old readings in the window for the second.

> [!question] 2. Judge a pitch  
> A vendor says: "We average the last 400 readings from your etch chamber's temperature sensor. That cuts noise 400 times, so you catch faults instantly."
>
> The sensor has 2 °C typical independent noise and reads 1 °C high. It gives one reading each second. A fault raises the real temperature suddenly by 10 °C.
>
> Evaluate the claim. What does the screen show 30 seconds after the fault, ignoring noise? What window would you try if 0.5 °C of noise is acceptable?

> [!check]- Answer & Why
>
> - **Noise:** it falls by $\sqrt{400} = 20$ times, to 0.1 °C, not by 400 times.
> - **Bias:** the screen still reads 1 °C high.
> - **Delay:** halfway takes 200 readings, or 200 seconds. The full jump takes 400 seconds. "Instantly" is false.
> - **At 30 seconds:** the screen has risen by only $10 \times 30/400 = 0.75$ °C. Including bias, it reads 1.75 °C above the old true temperature, while the chamber is 10 °C above it. The screen is 8.25 °C low.
> - **Better setting:** $N = (2/0.5)^2 = 16$. It gets halfway in 8 seconds and all the way in 16. Correct the 1 °C bias separately, by checking against a trusted reference.
>
> Whether 8 seconds is fast enough depends on how quickly the fault damages wafers. The pitch does not say, so that is the missing assumption to ask about.

### Retention Anchors

**Core primitives**

- **Moving-average filter:** the average of the latest $N$ readings.
- **Square-root rule:** typical independent noise becomes $s/\sqrt{N}$.
- **Filter lag:** old readings make real changes show up late.

**Causal edges**

- Larger $N$ → more partial cancellation → less noise, with diminishing returns.
- Larger $N$ → older readings stay longer → more delay.
- After a sudden jump: halfway at $N/2$ readings (even $N$), complete at $N$.
- On a steady climb: the screen trails by $(N-1)/2$ readings.

**Boundary conditions**

- The square-root rule assumes independent noise, centred on zero, with a steady typical size, while the true value holds still.
- Averaging does not remove bias, and it is a poor cure for drift.
- Choose $N$ from both limits: enough to calm the noise, short enough to report changes in time. If no $N$ does both, change the sensor or the requirements.
