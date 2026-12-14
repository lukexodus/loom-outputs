## Alternating Sources & RMS

### Advance Organizer

**Where you are:** this is the first unit on **AC (alternating current)** circuits. In AC, the source voltage keeps reversing direction. **DC (direct current)** means the direction stays the same, and here we use steady DC.

**What you already have:**

- **Antiderivatives:** they let you find the area under a curve, including under sines and cosines.
- **Sinusoids:** $\sin(\omega t)$ repeats every period $T = 2\pi/\omega$, and it completes $f = 1/T$ cycles per second.
- **Sources and power:** a source supplies energy to each unit of charge (EMF), and an element receives power at the rate $p = vi$.

**Where AC comes from:** a loop rotating in a magnetic field (your generator unit) produces the EMF $NBA\omega\sin(\omega t)$. It swings positive, then negative, over and over.

**The problem to solve:** if a voltage never holds still, what single number should describe its ability to deliver energy?

| Term | Plain meaning |
| --- | --- |
| Instantaneous value, $v(t)$ | The value at one particular moment |
| Peak value, $V_\text{peak}$ | The largest size reached in either direction |
| Cycle | One complete back-and-forth swing |
| Average over a cycle, $\langle\ \rangle$ | Area under the curve for one period, divided by the period |

### Entry Prediction

> [!question] Commit before reading on  
> A heater is connected to an AC source whose voltage swings smoothly (as a sine) between $+100$ V and $-100$ V. What steady DC voltage would heat it **equally fast** on average?
>
> (a) 0 V (b) about 64 V (c) about 71 V (d) 100 V
>
> Write your choice and a one-sentence reason.

> [!check]- Answer & Why  
> **(c), about 71 V.** Heating depends on $v^2$, which is never negative. So you must average the *square* of the voltage and then take the square root. Choice (a) averages the voltage itself, (b) averages its size without squaring, and (d) assumes the source sits at its peak all the time.

### Concrete-to-Abstract Model

#### 1. One heater, two sources

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Same heater on AC and on DC (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<path d="M80 85 V50 H240 V80 M240 130 V160 H80 V125" />  
<circle cx="80" cy="105" r="20" />  
<path d="M68 105 q6 -12 12 0 t12 0" />  
<rect x="230" y="80" width="20" height="50" />  
<path d="M400 100 V50 H560 V80 M560 130 V160 H400 V110" />  
<path d="M382 100 H418" />  
<path d="M391 110 H409" stroke-width="5" />  
<rect x="550" y="80" width="20" height="50" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="160" y="25">AC: v(t) = 100 sin(ωt) V</text>  
<text x="480" y="25">DC: steady voltage = ?</text>  
<text x="200" y="110">50 Ω</text>  
<text x="520" y="110">50 Ω</text>  
<text x="320" y="110">same average heating</text>  
<text x="320" y="195">Same heater compared on two sources (svg_diagram)</text>  
</g>  
</svg>

A **sinusoidal source** is a source whose voltage follows a sine curve:

$$
v(t) = V_\text{peak}\sin(\omega t), \qquad \omega = 2\pi f
$$

Here $V_\text{peak} = 100$ V. At $f = 60$ Hz, one cycle lasts about 16.7 ms.

#### 2. Freeze the cycle at eight equally spaced moments

At every instant the heater obeys Ohm's law, $i = v/R$. Its power is therefore $p = vi = v^2/R$.

| $\omega t$ | 0° | 45° | 90° | 135° | 180° | 225° | 270° | 315° |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $v$ (V) | 0 | 70.7 | 100 | 70.7 | 0 | −70.7 | −100 | −70.7 |
| $i$ (A) | 0 | 1.41 | 2 | 1.41 | 0 | −1.41 | −2 | −1.41 |
| $p$ (W) | 0 | 100 | 200 | 100 | 0 | 100 | 200 | 100 |

- **Average voltage:** the positive entries cancel the negative ones, giving $0$ V.
- **Average power:** nothing cancels. The eight values add to 800 W, and $800/8 = 100$ W.

When the voltage turns negative, the current turns negative too. Their product stays positive, so the resistor keeps **absorbing** energy.

#### 3. See the whole cycle

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 690 420" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Voltage and power over one cycle (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M60 20 V180 M60 100 H580" />  
<path d="M60 215 V370 H580" />  
<path d="M60 50.5 H580 M60 300 H580" stroke-dasharray="6 5" />  
</g>  
<path d="M60 100 C102.4 64.1 143 30 190 30 C237 30 277.6 64.1 320 100 C362.4 135.9 403 170 450 170 C497 170 537.6 135.9 580 100" fill="none" stroke="`#2f80ed`" stroke-width="3" />  
<path d="M60 370 C107.3 370 142.7 230 190 230 C237.3 230 272.7 370 320 370 C367.3 370 402.7 230 450 230 C497.3 230 532.7 370 580 370" fill="none" stroke="`#d9730d`" stroke-width="3" />  
<g fill="currentColor">  
<text x="10" y="34">100 V</text>  
<text x="34" y="104">0</text>  
<text x="4" y="174">−100 V</text>  
<text x="8" y="234">200 W</text>  
<text x="34" y="374">0</text>  
<text x="588" y="54">RMS 70.7 V</text>  
<text x="588" y="104">mean 0 V</text>  
<text x="588" y="304">mean 100 W</text>  
<text x="70" y="18">voltage v(t)</text>  
<text x="70" y="214">power p(t) = v²/R</text>  
<text x="185" y="390">¼ cycle</text>  
<text x="315" y="390">½</text>  
<text x="445" y="390">¾</text>  
<text x="575" y="390">1</text>  
<text x="190" y="413">Voltage changes sign, power never does (svg_diagram)</text>  
</g>  
</svg>

The power curve rises and falls **twice** per voltage cycle, because a positive peak and a negative peak heat equally.

#### 4. Why the average is exactly half the peak power

Squaring the source gives

$$
p(t) = \frac{V_\text{peak}^2}{R}\sin^2(\omega t)
$$

so we only need $\langle\sin^2\rangle$, the average of $\sin^2$ over a full cycle.

1. A cosine curve is a sine curve shifted by a quarter cycle. Shifting does not change a full-cycle average, so $\langle\sin^2\rangle = \langle\cos^2\rangle$.
2. Pythagoras applied to the side ratios gives $\sin^2\theta + \cos^2\theta = 1$.
3. Two equal averages that add to 1 must each be $\tfrac12$.

Therefore the **average power in a resistor** on a sinusoidal source is

$$
P_\text{avg} = \frac{V_\text{peak}^2}{2R}
$$

For our heater, $100^2/(2\times 50) = 100$ W, which matches the table.

#### 5. Name the DC equivalent

A DC source gives $P = V_\text{DC}^2/R$. Set the two heating rates equal:

$$
\frac{V_\text{DC}^2}{R} = \frac{\langle v^2\rangle}{R} \quad\Rightarrow\quad V_\text{DC} = \sqrt{\langle v^2\rangle}
$$

This is the **root-mean-square (RMS) value**. Read the name from the inside out: **square**, then take the **mean** (average), then take the square **root**.

$$
V_\text{rms} = \sqrt{\langle v^2\rangle} \qquad \text{and for a sinusoid} \qquad V_\text{rms} = \frac{V_\text{peak}}{\sqrt2} \approx 0.707\,V_\text{peak}
$$

The same holds for current: $I_\text{rms} = I_\text{peak}/\sqrt2$. For a resistor,

$$
P_\text{avg} = V_\text{rms}I_\text{rms} = I_\text{rms}^2R = \frac{V_\text{rms}^2}{R}
$$

```mermaid
flowchart TD
    A["Rotating loop or AC supply"] --> B["Sinusoidal voltage v(t)"]
    B --> C["Ohm's law at each instant: i = v / R"]
    C --> D["Instantaneous power: p = v² / R, never negative"]
    D --> E["Average over one full cycle"]
    E --> F["Match DC heating: V_DC² / R = average p"]
    F --> G["V_rms = square root of average v²"]
    G --> H["Pure sinusoid only: V_rms = V_peak / √2"]
```

**The invariant:** equal RMS voltage across the same resistance means equal average power, whatever the shape of the wave.

#### 6. Run it: where $\sqrt2$ stops working

```python
import math

V_peak, R, N = 100.0, 50.0, 1000

def report(name, wave):
    # s is the fraction of one cycle, from 0 to 1
    v = [wave((k + 0.5) / N) for k in range(N)]
    mean_v = sum(v) / N
    mean_sq = sum(x * x for x in v) / N
    print(f"{name:8s} mean={mean_v:.1f} V  "
          f"rms={math.sqrt(mean_sq):.1f} V  P={mean_sq / R:.1f} W")

report("sine", lambda s: V_peak * math.sin(2 * math.pi * s))
report("square", lambda s: V_peak if s < 0.5 else -V_peak)
report("triangle", lambda s: V_peak * (4 * abs(s - 0.5) - 1))
```

All three waves peak at 100 V and average zero (the script may print `-0.0`, which is rounding noise).

| Wave shape | RMS | Average power in 50 Ω |
| --- | --- | --- |
| Sine | 70.7 V | 100 W |
| Square (jumps between ±100 V) | 100 V | 200 W |
| Triangle (straight ramps) | 57.7 V | 66.7 W |

**Boundary:** $V_\text{rms} = \sqrt{\langle v^2\rangle}$ is the definition and applies to any repeating wave. $V_\text{rms} = V_\text{peak}/\sqrt2$ applies to **pure sinusoids only**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a mains heater

A heater is labelled **1000 W, 230 V, 60 Hz**. Find its resistance, RMS current, peak voltage, peak current, and energy used in 10 minutes. Treat its resistance as constant once hot.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Read the label | $V_\text{rms} = 230$ V, $P_\text{avg} = 1000$ W | AC mains and appliance voltages are quoted as RMS unless stated otherwise |
| 2. Resistance | $R = V_\text{rms}^2/P_\text{avg} = 230^2/1000 = 52.9\ \Omega$ | RMS values go straight into the resistor power formula |
| 3. RMS current | $I_\text{rms} = P_\text{avg}/V_\text{rms} = 4.35$ A | Rearrange $P = VI$ |
| 4. Peak voltage | $V_\text{peak} = \sqrt2 \times 230 = 325$ V | The source is a sinusoid, so the conversion is allowed |
| 5. Peak current | $I_\text{peak} = \sqrt2 \times 4.35 = 6.15$ A | Same shape, same conversion |
| 6. Energy | $E = 1000 \times 600 = 600$ kJ | Energy is *average* power times time, over many cycles |

**Check:** $V_\text{peak}/R = 325/52.9 = 6.15$ A, which agrees with step 5.

The source can be written $v(t) = 325\sin(377t)$ V, since $\omega = 2\pi(60) \approx 377$ rad/s.

#### Faded example

> [!question] Fill in the missing steps  
> A source $v(t) = 34\sin(314t)$ V drives a $12\ \Omega$ resistor.
>
> 1. Read off the peak: $V_\text{peak} = 34$ V.
> 2. Frequency: $f = \omega/2\pi = \,?$
> 3. RMS voltage: $V_\text{rms} = \,?$
> 4. RMS current: $I_\text{rms} = \,?$
> 5. Average power: $P_\text{avg} = \,?$

> [!check]- Answer & Why
>
> - $f = 314/6.283 \approx 50$ Hz. The number multiplying $t$ is $\omega$ in rad/s, not the frequency in hertz.
> - $V_\text{rms} = 34/\sqrt2 = 24.0$ V. The wave is a pure sinusoid.
> - $I_\text{rms} = 24.0/12 = 2.00$ A. Ohm's law holds at every instant, so it also connects the RMS values of a resistor.
> - $P_\text{avg} = 24.0 \times 2.00 = 48$ W. Using peak values, $34^2/12 = 96$ W is the *peak* power, twice the average.

#### Misconception 1: "230 V mains means the voltage tops out at 230 V"

**It does not.** 230 V is the RMS value, and the voltage reaches about **325 V** in each direction.

Test the wrong idea: if 230 V were the peak, the $52.9\ \Omega$ heater would average $230^2/(2\times52.9) = 500$ W, half its rating.

This matters for safety and design. Insulation and components on this supply must withstand at least the 325 V peak, with a margin on top.

#### Misconception 2: "Average voltage is zero, so average power is zero"

**Power depends on the square.** The average of the squares is not the square of the average:

$$
\langle v\rangle^2 = 0 \qquad \text{but} \qquad \langle v^2\rangle = \frac{V_\text{peak}^2}{2}
$$

Charge moving backward does not take heat back out of the resistor. It deposits more.

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Explain the cause  
> A classmate says: "Ignore the minus signs and average the size of the voltage. That gives about 64 V for a 100 V peak sine, so 64 V DC heats equally." Explain the error.

> [!check]- Answer & Why  
> Heating at each instant is $v^2/R$, not something proportional to the size of $v$. Squaring gives large voltages extra weight: doubling $v$ makes the power four times larger. So the heating-equivalent value is $\sqrt{\langle v^2\rangle} = 70.7$ V. A 64 V DC source on 50 Ω would give only about 82 W instead of 100 W.

> [!question] 2. Transfer: generator to load  
> A 200-turn coil of area $0.015\ \text{m}^2$ rotates at 60 revolutions per second in a uniform 0.25 T field. It drives a $40\ \Omega$ resistor. Ignore the coil's own resistance and self-inductance.
>
> (a) Find $V_\text{rms}$ and the average power. (b) If the rotation rate doubles, what happens to the frequency and the average power? (c) Where does the energy come from?

> [!check]- Answer & Why  
> **(a)** $\omega = 2\pi(60) = 377$ rad/s, so $V_\text{peak} = NBA\omega = 200(0.25)(0.015)(377) = 283$ V. Then $V_\text{rms} = 283/\sqrt2 = 200$ V and $P_\text{avg} = 200^2/40 = 1.0$ kW.
>
> **(b)** The frequency doubles to 120 Hz. Faster rotation also doubles the rate of flux change, so the peak and RMS voltages double. Power goes as voltage squared, so it becomes **4.0 kW**.
>
> **(c)** From whatever turns the coil. The induced current produces a torque opposing the rotation, so the drive must do work against it, at least 1.0 kW on average in case (a).

> [!question] 3. Test the boundary  
> A voltage is 12 V for one quarter of each cycle and 0 V for the rest. It drives a $10\ \Omega$ resistor. Find the average voltage, RMS voltage, and average power.

> [!check]- Answer & Why
>
> - Average voltage: $12 \times \tfrac14 = 3$ V.
> - Mean square: $12^2 \times \tfrac14 = 36\ \text{V}^2$, so $V_\text{rms} = 6$ V.
> - Average power: $36/10 = 3.6$ W.
>
> This wave is not a sinusoid, so $12/\sqrt2$ does not apply. Using the average voltage would give $3^2/10 = 0.9$ W, which is also wrong. Go back to the definition: square, average, root.

### Retention Anchors

**Core primitives**

- Sinusoidal source: $v(t) = V_\text{peak}\sin(\omega t)$, with $\omega = 2\pi f$.
- RMS: $\sqrt{\langle v^2\rangle}$, the DC value that gives equal heating in the same resistor.
- Average resistor power: $P_\text{avg} = V_\text{rms}^2/R = I_\text{rms}^2R = V_\text{rms}I_\text{rms}$.

**Causal edges**

- Voltage reverses → current reverses → their product stays positive → the resistor keeps heating.
- Power goes as $v^2$ → average the square → take the root to return to volts.

**Boundary conditions**

- $V_\text{peak}/\sqrt2$: pure sinusoids only.
- The RMS definition: any repeating waveform, averaged over whole cycles.
- The power formulas above: established here for resistors only.
- Mains labelled 230 V: 230 V RMS, about 325 V peak.
