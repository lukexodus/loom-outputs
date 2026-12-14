## RC & RL Filters

### Advance Organizer

**Goal.** Given a resistor plus one capacitor (or one inductor) and a sinusoidal input, you will compute the output-to-input amplitude ratio at any frequency, find the **cutoff frequency**, say whether the circuit is **low-pass** or **high-pass**, and predict when a load breaks your answer.

**Refreshers (one line each):**

- *Dividers (ch03.it06):* in a series loop, each element's share of the voltage equals its share of the total opposition, $V_\text{out}=V_\text{in}\,R_2/(R_1+R_2)$ for resistors.
- *RC delay (ch03.it11):* a resistor charging a capacitor has time constant $\tau = RC$, and a step takes $\tau\ln 2$ to travel half its swing.
- *Series impedance (ch06.it04):* in a series loop the current phasor is the common reference, and the total opposition is $Z=\sqrt{R^2+X^2}$, where $X$ is the reactance of the one reactive element. Here $X_C = 1/(\omega C)$ and $X_L=\omega L$.

**Anchor problem.** A recording has a steady *hiss*: fast, thin, high-pitched junk, mostly at several kHz (1 kHz = 1000 cycles per second). The music and voice you want sit lower. We want a circuit with one resistor and one capacitor that lets low frequencies through and weakens high ones.

**Three new ideas** (defined as they appear):

1. **Frequency-dependent voltage divider:** a divider whose split changes with frequency because one element is reactive.
2. **Cutoff frequency $f_c$:** the frequency where the output amplitude falls to $1/\sqrt2\approx0.707$ of the input.
3. **Low-pass vs high-pass:** which side of $f_c$ the circuit favors.

**Applies when:** sinusoidal input, one resistor in series with one reactive element, and the output taken across one of the two while its load draws negligible current.

> [!question] Entry Prediction  
> A source drives a $1.0\ \text{k}\Omega$ resistor in series with a capacitor. At the test frequency the capacitor's reactance is also $X_C = 1.0\ \text{k}\Omega$. The output is the voltage across the capacitor. Using the ordinary divider rule with reactance in place of resistance, $X_C/(R+X_C)=0.50$. Is the true ratio $|V_\text{out}|/|V_\text{in}|$ bigger than, smaller than, or equal to $0.50$?

> [!check]- Answer & Why  
> **Bigger: it is about $0.707$.** The resistor voltage is in phase with the current, while the capacitor voltage lags the current by a quarter cycle. The two voltages are $90^\circ$ apart, so their *amplitudes* do not add arithmetically. They add like the perpendicular sides of a right triangle: $|V_\text{in}| = I\sqrt{R^2+X_C^2}$. With $R = X_C$ this gives $|V_\text{out}|/|V_\text{in}| = X_C/\sqrt{R^2+X_C^2}=1/\sqrt2\approx0.707$.
>
> Check with the naive $0.50$: then $V_R$ and $V_C$ would each be $0.5\,|V_\text{in}|$. Their squares would sum to $0.5\,|V_\text{in}|^2$, not $|V_\text{in}|^2$, which is impossible for perpendicular phasors.

### Conceptual Why + Worked Example

**Why a divider can depend on frequency.** In a series loop, one current $i$ flows through everything. The resistor's opposition is $R$ at every frequency. The capacitor obeys $i=C\,dv/dt$: a faster-changing voltage drives more current, so each volt of swing costs less current. Its opposition therefore *falls* as frequency rises:

$$
X_C=\frac{1}{\omega C}=\frac{1}{2\pi f C}.
$$

The split of voltage between $R$ and $C$ depends on $f$. That is a **frequency-dependent voltage divider**.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 150" role="img" aria-label="RC divider schematic with two possible output taps">  
<title>(svg_diagram) Series RC divider: output across C is low-pass, output across R is high-pass</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="20" y1="40" x2="80" y2="40" />  
<rect x="80" y="30" width="60" height="20" />  
<line x1="140" y1="40" x2="260" y2="40" />  
<line x1="20" y1="40" x2="20" y2="66" />  
<circle cx="20" cy="80" r="14" />  
<line x1="20" y1="94" x2="20" y2="120" />  
<line x1="20" y1="120" x2="260" y2="120" />  
<line x1="200" y1="40" x2="200" y2="72" />  
<line x1="184" y1="72" x2="216" y2="72" />  
<line x1="184" y1="82" x2="216" y2="82" />  
<line x1="200" y1="82" x2="200" y2="120" />  
<line x1="260" y1="40" x2="260" y2="120" stroke-dasharray="4 3" />  
</g>  
<g stroke="`#f97316`" stroke-width="2" fill="none" stroke-dasharray="5 3">  
<path d="M80 24 L80 18 L140 18 L140 24" />  
</g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="12" y="84" font-size="10">~</text>  
<text x="2" y="30">Vin</text>  
<text x="104" y="45">R</text>  
<text x="222" y="80">C</text>  
<text x="268" y="84" fill="`#3b82f6`">Vout across C: low-pass</text>  
<text x="40" y="12" fill="`#f97316`">Vout across R: high-pass</text>  
<text x="165" y="138">same current through R and C</text>  
</g>  
</svg>

**Output across C.** The divider ratio is the output element's opposition over the *total* opposition, both as magnitudes:

$$
H_{LP}=\frac{|V_\text{out}|}{|V_\text{in}|}=\frac{X_C}{\sqrt{R^2+X_C^2}}=\frac{1}{\sqrt{1+(\omega RC)^2}}.
$$

**The cutoff.** The ratio drops to $1/\sqrt2$ when $X_C=R$, i.e. $\omega RC=1$:

$$
\boxed{f_c=\frac{1}{2\pi RC}=\frac{1}{2\pi\tau}}
$$

This ties the cutoff to the time constant from ch03.it11. At $f_c$ the output amplitude is $0.707$ of the input, so the output *power* ($P\propto V^2$) is half. This is only a convention for "where it starts to matter," not a cliff.

**Output across R instead.** The same triangle gives $H_{HP}=R/\sqrt{R^2+X_C^2}$, with the same $f_c$. Because the two perpendicular voltage amplitudes satisfy $V_R^2+V_C^2=V_\text{in}^2$, we get $H_{LP}^2+H_{HP}^2=1$ at every frequency. The two taps trade off.

Writing $x=f/f_c$:

| Circuit | Output across | Type | $f_c$ | Ratio | Output phase vs input |
| --- | --- | --- | --- | --- | --- |
| RC | C | low-pass | $1/(2\pi RC)$ | $1/\sqrt{1+x^2}$ | lags by $\arctan x$ |
| RC | R | high-pass | $1/(2\pi RC)$ | $x/\sqrt{1+x^2}$ | leads by $\arctan(1/x)$ |
| RL | R | low-pass | $R/(2\pi L)$ | $1/\sqrt{1+x^2}$ | lags by $\arctan x$ |
| RL | L | high-pass | $R/(2\pi L)$ | $x/\sqrt{1+x^2}$ | leads by $\arctan(1/x)$ |

For RL, $X_L=\omega L$ *rises* with frequency, so the roles swap. The cutoff is at $X_L=R$, and $f_c = 1/(2\pi\tau)$ with $\tau=L/R$.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" role="img" aria-label="Output to input ratio versus frequency for low-pass and high-pass">  
<title>(svg_diagram) Ratio |Vout|/|Vin| versus f/fc on a log axis for low-pass and high-pass</title>  
<g stroke="currentColor" stroke-width="1" fill="none" opacity="0.35">  
<line x1="50" y1="30" x2="470" y2="30" />  
<line x1="50" y1="105" x2="470" y2="105" stroke-dasharray="3 3" />  
<line x1="50" y1="74" x2="470" y2="74" stroke-dasharray="3 3" />  
<line x1="250" y1="30" x2="250" y2="180" stroke-dasharray="3 3" />  
</g>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="50" y1="30" x2="50" y2="180" />  
<line x1="50" y1="180" x2="470" y2="180" />  
</g>  
<polyline fill="none" stroke="`#3b82f6`" stroke-width="3" points="50,30 98,30 150,31 198,36 220,46 250,74 280,113 298,133 350,165 398,175 450,178" />  
<polyline fill="none" stroke="`#f97316`" stroke-width="3" points="50,178 98,175 150,165 198,137 220,113 250,74 280,46 298,38 350,31 398,30 450,30" />  
<circle cx="250" cy="74" r="4" fill="currentColor" />  
<g fill="currentColor" font-size="11" font-family="sans-serif">  
<text x="30" y="34">1</text><text x="22" y="108">0.5</text><text x="30" y="184">0</text>  
<text x="2" y="78">0.707</text>  
<text x="42" y="196">0.01</text><text x="142" y="196">0.1</text><text x="236" y="196">1 = fc</text><text x="344" y="196">10</text><text x="440" y="196">100</text>  
<text x="150" y="214">f / fc (each tick is ×10)</text>  
<text x="256" y="68">cutoff</text>  
<text x="300" y="150" fill="`#3b82f6`">low-pass</text>  
<text x="100" y="150" fill="`#f97316`">high-pass</text>  
<text x="4" y="20">ratio |Vout|/|Vin|</text>  
</g>  
</svg>

Both curves pass through $0.707$ at $f_c$. Far from $f_c$ the curves bend gradually and never reach zero. For $f\gg f_c$ the low-pass ratio is $\approx f_c/f$ (inverse scaling): ten times the frequency gives about one tenth the output.

#### Worked Example: the hiss filter

**Given:** $R=3.3\ \text{k}\Omega$, $C=10\ \text{nF}=1.0\times10^{-8}\ \text{F}$, output across $C$ (a low-pass), driven by sinusoids at 440 Hz (the musical note A), 12 kHz and 48 kHz.

**Step 1: time constant.** $\tau=RC=(3.3\times10^3)(1.0\times10^{-8})=3.3\times10^{-5}\ \text{s}=33\ \mu\text{s}$. *Why:* every later number comes from $\tau$.

**Step 2: cutoff.** $f_c=1/(2\pi\tau)=1/(2.07\times10^{-4})\approx4.8\ \text{kHz}$. *Why:* this is where $X_C=R$ and the ratio is $0.707$.

**Step 3: ratio at 12 kHz.** First the reactance: $X_C=1/(2\pi\cdot12000\cdot10^{-8})\approx1326\ \Omega$. Then the total opposition $Z=\sqrt{3300^2+1326^2}\approx3556\ \Omega$. The ratio is $1326/3556\approx0.373$. *Why:* the magnitudes combine at right angles. The naive $X_C/(R+X_C)=0.287$ underestimates the output.

**Step 4: the shortcut agrees.** $x=12000/4823=2.49$, so $1/\sqrt{1+6.19}=0.373$ ✓.

**Step 5: the other frequencies.** At 440 Hz $x=0.091$ and the ratio is $\approx0.996$ (the note passes almost untouched). At 48 kHz $x\approx9.95$ and the ratio is $\approx0.100$.

> **Two traps, refuted by these numbers.**
>
> - *"A low-pass removes everything above cutoff."* No. At 12 kHz, 2.5 times $f_c$, the hiss still has 37% of its amplitude. Attenuation grows gradually, roughly $f_c/f$.
> - *"The ratio is $X_C/(R+X_C)$."* No. That treats opposite-phase voltages as if they were in phase. The correct denominator is $\sqrt{R^2+X_C^2}$.

Run it to confirm. The "right" column should read about 0.996, 0.707, 0.373, 0.100:

```python
import math
R, C = 3300, 10e-9
fc = 1 / (2 * math.pi * R * C)
print(f"fc = {fc:.0f} Hz")
for f in [440, fc, 12_000, 48_000]:
    Xc = 1 / (2 * math.pi * f * C)
    Z = math.sqrt(R**2 + Xc**2)
    print(f"{f:8.0f} Hz  right: {Xc/Z:.3f}   naive: {Xc/(R+Xc):.3f}")
```

**Time-domain link (ch03.it11).** The same $\tau=33\ \mu$s means a sudden voltage step at the input reaches half its swing at the output after $\tau\ln2\approx23\ \mu$s. A low-pass smooths fast edges in the time domain, just as it weakens high frequencies.

### Faded Example

**Task.** Mains hum at 60 Hz leaks into a microphone line that carries voice near 1 kHz. Use an RC *high-pass*: output across $R$, with $R=1.0\ \text{k}\Omega$ and $C=1.0\ \mu\text{F}$.

**Step 1 (done).** $\tau=RC=(10^3)(10^{-6})=1\ \text{ms}$, so $f_c=1/(2\pi\cdot10^{-3})\approx159\ \text{Hz}$.

**Step 2 (done).** At 60 Hz, $X_C=1/(2\pi\cdot60\cdot10^{-6})\approx2653\ \Omega$.

> [!question]  
> **Step 3.** Find $Z=\sqrt{R^2+X_C^2}$ at 60 Hz, then the high-pass ratio $R/Z$.  
> **Step 4.** Repeat at 1 kHz (find $X_C$ first).  
> **Step 5.** Does this circuit "remove" the hum? Compare the output *power* ratio at 60 Hz.

> [!check]- Answer & Why  
> **Step 3.** $Z=\sqrt{1000^2+2653^2}=\sqrt{8.04\times10^6}\approx2835\ \Omega$. Ratio $=1000/2835\approx0.353$. *Why:* with the output across $R$, the numerator is $R$ and the denominator is the full magnitude $Z$. The shortcut agrees: $x=60/159=0.377$ and $x/\sqrt{1+x^2}=0.377/1.069=0.353$.
>
> **Step 4.** $X_C=1/(2\pi\cdot1000\cdot10^{-6})\approx159\ \Omega$, $Z=\sqrt{10^6+159^2}\approx1013\ \Omega$, ratio $\approx0.988$. The voice passes with about a 1% loss.
>
> **Step 5.** No. The hum amplitude is cut to 35%, so its power is $0.353^2\approx0.12$, about an eighth. It is reduced, not removed. To suppress it harder you would need a higher $f_c$, which would also start cutting low voice frequencies. A single resistor and capacitor have a gradual slope, so this is a trade-off.

### Boundary Conditions & Failure Modes

**1. Loading (the assumption we made).** Our formulas assume the next stage draws negligible current. Suppose a load resistor $R_L$ sits across $C$. By the Thévenin idea (ch03.it08), the capacitor now "sees" an equivalent source:

- Thévenin voltage $V_\text{in}\,R_L/(R+R_L)$,
- Thévenin resistance $R\parallel R_L$.

The filter is the same shape but with a smaller passband and a shifted cutoff. For the hiss filter with $R_L=3.3\ \text{k}\Omega$: the passband ratio becomes $0.5$, and $f_c'=1/(2\pi\cdot1.65\ \text{k}\Omega\cdot10\ \text{nF})\approx9.6\ \text{kHz}$. The cutoff roughly *doubled*, which defeats the design. The same logic applies to a source with its own internal resistance $R_s$: it adds to $R$. Rule of thumb: keep $R_L\gtrsim10R$ and $R_s\ll R$.

**2. Wrong tap.** The tap decides low-pass versus high-pass. Always identify which element the output is across, and whether it is $R$ or the reactive one.

**3. Sinusoids only.** The ratio formulas describe steady sinusoidal input. For a step or a pulse, use $\tau$ and the transient equations. Complex signals such as music can be treated as sums of sinusoids, a standard result beyond this unit.

**4. Real parts.** Real inductors have winding resistance, and real capacitors leak slightly. Within the audio range with ordinary parts, the ideal formulas are a good first estimate. At very high frequencies, expect departures [Inference].

**5. Gentle slope.** One R and one reactive element gives only a gradual roll-off. A steeper cut needs more stages, which is beyond this unit.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** An RL circuit has $R=470\ \Omega$ and $L=75\ \text{mH}$. The output is taken across $R$.  
> (a) Find $\tau$ and $f_c$.  
> (b) Is it low-pass or high-pass?  
> (c) Find $|V_\text{out}|/|V_\text{in}|$ at 5 kHz, using $X_L$ and $Z$.  
> (d) What would the ratio be if the output were taken across $L$ instead? Check your two answers against each other.

> [!check]- Answer & Why  
> (a) $\tau=L/R=0.075/470\approx1.60\times10^{-4}\ \text{s}$, and $f_c=1/(2\pi\tau)\approx997\ \text{Hz}\approx1.0\ \text{kHz}$. *Why:* for RL the cutoff is where $X_L=R$.
>
> (b) **Low-pass.** The inductor's reactance rises with frequency, so at high $f$ most of the voltage falls across $L$ and little across $R$.
>
> (c) $X_L=2\pi(5000)(0.075)\approx2356\ \Omega$, $Z=\sqrt{470^2+2356^2}\approx2402\ \Omega$, ratio $=470/2402\approx0.196$. *Why:* the output is the resistor's share of the magnitude of the total opposition. The shortcut agrees: $x=5.01$ and $1/\sqrt{1+25.1}=0.196$.
>
> (d) Across $L$: $2356/2402\approx0.981$. Check: $0.196^2+0.981^2=0.038+0.962=1.00$ ✓, as expected from perpendicular voltages that must add to $V_\text{in}$.

> [!question]  
> **Transfer (novel case).** A slow temperature sensor line carries a DC-like signal plus 60 Hz hum. You add $R=10\ \text{k}\Omega$ in series and $C=1.0\ \mu\text{F}$ to ground, with the output taken across $C$ into an input that draws negligible current.  
> (a) Find $\tau$ and $f_c$.  
> (b) By what factor is the 60 Hz hum amplitude reduced?  
> (c) A real temperature change arrives as a sudden step. How long does the output take to reach half of that step?  
> (d) What does this tell you about the trade-off?

> [!check]- Answer & Why  
> (a) $\tau=(10^4)(10^{-6})=10\ \text{ms}$, $f_c=1/(2\pi\cdot0.01)\approx15.9\ \text{Hz}$.
>
> (b) $x=60/15.9=3.77$, ratio $=1/\sqrt{1+14.2}\approx0.26$. Check with reactances: $X_C=2653\ \Omega$, $Z=\sqrt{10^8+2653^2}\approx10345\ \Omega$, $H=2653/10345=0.256$ ✓. The hum is cut to about a quarter of its amplitude.
>
> (c) $\tau\ln2=10\ \text{ms}\times0.693\approx6.9\ \text{ms}$.
>
> (d) The cutoff is set by one number, $\tau$. A larger $\tau$ lowers $f_c$ and suppresses hum more, but it also slows the sensor's response in proportion. The frequency view and the time view are two readings of the same $\tau$.

### Retention Anchors

(svg_diagram)

```mermaid
flowchart TD
    A["Series R + one reactive element, same current"] --> B{"Which element is the output across?"}
    B -->|"C in RC, or R in RL"| C["Low-pass: ratio near 1 below fc"]
    B -->|"R in RC, or L in RL"| D["High-pass: ratio near 1 above fc"]
    C --> E["fc = 1/(2 pi tau); ratio 0.707 at fc"]
    D --> E
    E --> F{"Load current negligible?"}
    F -->|"Yes"| G["Use ratio formulas directly"]
    F -->|"No"| H["Thevenin: use R in parallel with RL, and scale the passband"]
```

**Decision triggers**

- Need to pass low and weaken high → take the output across $C$ in RC, or across $R$ in RL.
- Need to pass high and weaken low → take the output across $R$ in RC, or across $L$ in RL.
- Any filter question → compute $\tau$, then $f_c=1/(2\pi\tau)$, then $x=f/f_c$.

**Invariants**

- At $f_c$: ratio $=0.707$, output power is half, phase shift is $45^\circ$.
- $H_{LP}^2+H_{HP}^2=1$ at every frequency (perpendicular phasors).
- Far above $f_c$ the low-pass ratio is about $f_c/f$: it falls gradually, never to zero.

**Error traps**

- Using $X_C/(R+X_C)$: wrong, use $X_C/\sqrt{R^2+X_C^2}$.
- Believing a low-pass "removes" everything above cutoff: it only attenuates, as $\approx f_c/f$.
- Forgetting $f=\omega/2\pi$: $f_c=1/(2\pi RC)$, but $\omega_c=1/RC$.
- Ignoring a heavy load or a high source resistance: the cutoff shifts and the passband shrinks.
