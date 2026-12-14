## Resonance, Quality Factor & Power Factor

### Advance Organizer

**Where you are.** Chapter 6 asks how circuits behave when the source keeps swinging up and down (an AC source). So far you have built the tools: phasors, impedance, and the series-RLC phase angle. This unit asks what happens as you sweep the source frequency, and how much power the circuit really uses.

**Quick refreshers (one sentence each):**

- **ch05.it07 (LC oscillation & damped RLC):** an inductor and capacitor trade energy back and forth at the natural frequency $1/\sqrt{LC}$, and resistance drains that energy so the ringing dies out.
- **ch06.it01 (RMS):** the rms value of a sinusoid is its "heating-equivalent" steady value, and the average power in a resistor is $I_{rms}^2 R$.
- **ch06.it05 (parallel AC branches):** with a shared voltage, each branch current is an arrow, the arrows add as vectors, and the capacitor and inductor currents point in opposite directions and partly cancel.
- **ch06.it04 (series RLC, spiral link):** $Z=\sqrt{R^2+X^2}$ with net reactance $X=\omega L-\dfrac{1}{\omega C}$, and the phase angle satisfies $\tan\varphi = X/R$.

**Problem solved.** Given a circuit and a source frequency, you will predict three things: how big the current gets (resonance), how sharply that peak depends on frequency (quality factor and bandwidth), and how many real watts are consumed (power factor).

**Conventions used (defaults chosen here).** All voltages and currents are rms unless marked. $\omega$ is in rad/s and $f=\omega/2\pi$ is in Hz. The example circuit is one fixed series RLC: $L=10\ \text{mH}$, $C=100\ \text{nF}$, $V=2.0\ \text{V}$ rms.

---

> [!question] Entry Prediction  
> A 2.0 V rms source drives a series circuit with $R = 20\ \Omega$, an inductor with $X_L = 316\ \Omega$ and a capacitor with $X_C = 316\ \Omega$ at the source frequency. Commit to a guess: will the voltage across the capacitor alone be (a) about 0 V, (b) about 2 V, or (c) much larger than 2 V? Write down your reason before opening the answer.

> [!check]- Answer & Why  
> **(c).** Because $X_L = X_C$, the net reactance is zero, so $Z = R = 20\ \Omega$ and the current is $2.0/20 = 0.10\ \text{A}$. The capacitor voltage is $I X_C = 0.10 \times 316 \approx 31.6\ \text{V}$, about 16 times the source. The inductor voltage is the same size but opposite in phase, so the two cancel *each other in the loop sum* without either being zero.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case — tuning a radio

An antenna soaks up many stations at once, each broadcasting at its own frequency and each producing a tiny voltage. The tuning circuit is a series RLC. Turning the dial changes the capacitor and moves the one frequency where the inductor and capacitor effects cancel. At that frequency the circuit's impedance is smallest, so that station drives a large current. Every other station meets a large leftover reactance and drives only a small current.

Two practical questions follow:

1. **Where** is the peak? (resonant frequency)
2. **How narrow** is it? A narrow peak separates neighboring stations well, but a real station broadcasts across a small band of frequencies, so too narrow a peak would cut part of it off. (quality factor and bandwidth)

A third question is separate: of the volt-amperes delivered, how many become real heat or work? (power factor)

#### Step 2: Structural picture at resonance

The diagram shows the phasors (rotating-arrow pictures) at resonance. Length is *not* to scale: $V_L$ and $V_C$ are really 15.8 times $V_R$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 270" role="img" aria-label="Phasor diagram at series resonance (svg_diagram)">  
 <title>Phasor diagram at series resonance (svg_diagram)</title>  
 <line x1="70" y1="135" x2="70" y2="40" stroke="`#dc2626`" stroke-width="3" marker-end="url(#arr)" />  
 <line x1="70" y1="135" x2="70" y2="230" stroke="`#2563eb`" stroke-width="3" marker-end="url(#arr)" />  
 <line x1="70" y1="135" x2="190" y2="135" stroke="`#16a34a`" stroke-width="3" marker-end="url(#arr)" />  
 <text x="82" y="52" font-size="13" fill="currentColor">V_L = 31.6 V (leads current by 90°)</text>  
 <text x="82" y="228" font-size="13" fill="currentColor">V_C = 31.6 V (lags current by 90°)</text>  
 <text x="200" y="130" font-size="13" fill="currentColor">V_R = V_source = 2.0 V</text>  
 <text x="200" y="148" font-size="13" fill="currentColor">(same direction as current I)</text>  
 <text x="200" y="100" font-size="13" fill="currentColor">V_L and V_C: equal length,</text>  
 <text x="200" y="116" font-size="13" fill="currentColor">opposite directions, sum = 0</text>  
</svg>

Read the picture: the vertical arrows cancel as a vector sum, so the source only has to supply the horizontal arrow. The source "sees" just the resistor, even though the capacitor and inductor each carry large voltages.

---

#### Step 3: The invariants (abstract form)

**Resonant frequency.** Resonance is the condition $X_L = X_C$:

$$
\omega L=\frac{1}{\omega C}\ \Rightarrow\ \omega_0=\frac{1}{\sqrt{LC}},\qquad f_0=\frac{\omega_0}{2\pi}
$$

This is the same number as the natural ringing frequency of ch05. The source is "pushing at the circuit's own rhythm". There $Z=R$, $\varphi=0$, and the current is its largest possible value, $I_{max}=V/R$.

**Quality factor** (a number rating how sharp the peak is). For the series circuit:

$$
Q=\frac{\omega_0 L}{R}=\frac{X_0}{R}
$$

where $X_0=\omega_0L=1/(\omega_0C)$ is the common reactance at resonance. Two meanings follow:

- Each of $V_L$ and $V_C$ at resonance equals $Q\times V_{source}$.
- Bigger $Q$ means a narrower peak.

**Bandwidth** (the width of the peak) is measured between the two **half-power points**, the frequencies where the current has dropped to $I_{max}/\sqrt2$. Power in the resistor goes as $I^2$, so this is where the power is half its peak. Half power happens when $Z=\sqrt2R$, which means $|X|=R$. The algebra then gives $\Delta\omega=R/L$ exactly (we check this numerically below), and so:

$$
\Delta f=\frac{f_0}{Q}
$$

| Quantity | Series RLC |
| --- | --- |
| $\omega_0$ | $1/\sqrt{LC}$ |
| $Q$ | $X_0/R$ |
| Bandwidth | $\Delta\omega=R/L=\omega_0/Q$ |

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: Resonance, Q and bandwidth

Circuit: $L=10\ \text{mH}$, $C=100\ \text{nF}$, $R=20\ \Omega$, $V=2.0\ \text{V}$.

1. **Resonant frequency.** $\omega_0=1/\sqrt{(10^{-2})(10^{-7})}=1/\sqrt{10^{-9}}\approx 31{,}623\ \text{rad/s}$, so $f_0=31{,}623/2\pi\approx 5033\ \text{Hz}$. *Why:* this is where $X_L=X_C$.
2. **Reactances.** $X_L=\omega_0L=316.2\ \Omega$, and $X_C=1/(\omega_0C)=316.2\ \Omega$. *Why check:* equal values confirm we are at resonance.
3. **Current.** $Z=R=20\ \Omega$, so $I=2.0/20=0.100\ \text{A}$. *Why:* the reactances cancel, leaving only the resistor.
4. **Quality factor.** $Q=316.2/20\approx15.8$.
5. **Reactive voltages.** $V_C=V_L=0.100\times316.2\approx31.6\ \text{V}$. *Check:* $Q\times V=15.8\times2.0=31.6\ \text{V}$ ✓.
6. **Bandwidth.** $\Delta f=f_0/Q=5033/15.8\approx 318\ \text{Hz}$. *Check:* $R/L=2000\ \text{rad/s}$, and $2000/2\pi\approx318\ \text{Hz}$ ✓.
7. **Real power.** $P=I^2R=(0.100)^2(20)=0.20\ \text{W}$.

---

#### Worked Example B: Power factor away from resonance

Same circuit, but the source runs at $\omega=20{,}000\ \text{rad/s}$ (below resonance).

**New tool, derived from what you know.** Ideal inductors and capacitors store energy and give it back each cycle, so they absorb zero average power. Only the resistor consumes power: $P=I_{rms}^2R$. From the impedance triangle, $\cos\varphi=R/Z$ and $V=IZ$. Then:

$$
P=I\,(IR)=I\,(V\cos\varphi)=V_{rms}I_{rms}\cos\varphi
$$

The product $S=V_{rms}I_{rms}$ is called **apparent power** (unit: volt-ampere, VA). The fraction $P/S=\cos\varphi$ is the **power factor**.

1. $X_L=\omega L=200\ \Omega$, and $X_C=1/(\omega C)=1/(20{,}000\times10^{-7})=500\ \Omega$.
2. $X=200-500=-300\ \Omega$. The negative sign means capacitor-dominated, so the current *leads* the voltage.
3. $Z=\sqrt{20^2+300^2}\approx300.7\ \Omega$, and $I=2.0/300.7\approx6.65\ \text{mA}$.
4. $\cos\varphi=R/Z=20/300.7\approx0.0665$, with $\varphi\approx-86.2^\circ$.
5. Apparent power: $S=2.0\times0.00665\approx13.3\ \text{mVA}$.
6. Real power: $P=I^2R=(0.00665)^2(20)\approx0.885\ \text{mW}$. *Check:* $S\cos\varphi=13.3\ \text{mVA}\times0.0665\approx0.885\ \text{mW}$ ✓.

The causal chain, all in one view:

```mermaid
flowchart TD
  A["Source frequency ω"] --> B["Net reactance X = ωL − 1/(ωC)"]
  B --> C["Impedance Z = √(R² + X²)"]
  B --> E["Phase angle φ, tan φ = X/R"]
  C --> D["Current I = V/Z"]
  E --> F["Power factor cos φ = R/Z"]
  D --> G["Real power P = I²R = V·I·cos φ"]
  F --> G
```

---

#### Faded Practice 1: Make the circuit sharper

> [!question] Faded Step 1: Same $L$, $C$, $V$ but $R=5\ \Omega$  
> Fill in the blanks. (1) $\omega_0$ and $X_0$ are unchanged: $31{,}623\ \text{rad/s}$ and $316.2\ \Omega$. (2) $Q=X_0/R=\ $***. (3) $\Delta f=f_0/Q=\ $***. (4) At resonance, $V_C=\ $___ and $P=I^2R=\ $___.

> [!check]- Answer & Why  
> (2) $Q=316.2/5\approx63.2$. (3) $\Delta f=5033/63.2\approx79.6\ \text{Hz}$, four times narrower than before. (4) $V_C=63.2\times2.0\approx126.5\ \text{V}$. The current is $2.0/5=0.40\ \text{A}$, so $P=0.40^2\times5=0.80\ \text{W}$. **Why:** $\omega_0$ depends only on $L$ and $C$, so it did not move. Only $R$ changed, and it enters $Q$ and bandwidth. Less resistance means a taller, narrower peak. This matches the 400 mA at resonance in the table below.

A numeric scan (current in mA, $x=\omega/\omega_0$) shows the two peaks side by side:

| $x=\omega/\omega_0$ | 0.90 | 0.98 | 1.00 | 1.02 | 1.10 |
| --- | --- | --- | --- | --- | --- |
| $R=20\ \Omega$ | 28.7 | 84.3 | 100 | 84.8 | 31.5 |
| $R=5\ \Omega$ | 29.9 | 145.8 | 400 | 148.3 | 33.0 |

Just 2% off resonance, the $R=20\ \Omega$ circuit keeps about 84% of its peak, while the $R=5\ \Omega$ circuit keeps only about 36%.

A short script reproduces the table:

```python
import math
L, C, V = 10e-3, 100e-9, 2.0
w0 = 1 / math.sqrt(L * C)
X0 = w0 * L
for R in (20, 5):
    Q = X0 / R
    print(f"R={R} ohm  Q={Q:.1f}  bandwidth={w0 / Q / (2 * math.pi):.1f} Hz")
    for x in (0.9, 0.98, 1.0, 1.02, 1.1):
        w = x * w0
        X = w * L - 1 / (w * C)
        Z = math.hypot(R, X)
        print(f"  w/w0={x:4.2f}  I={1000 * V / Z:6.2f} mA  PF={R / Z:.3f}")
```

---

#### Faded Practice 2: Power factor above resonance

> [!question] Faded Step 2: $R=20\ \Omega$, source at $\omega=40{,}000\ \text{rad/s}$  
> Given $X_L=400\ \Omega$. Find: $X_C=\ $***, net $X=\ $*** (does the current lead or lag?), $Z=\ $***, $\cos\varphi=\ $***, $I=\ $***, and $P=\ $***.

> [!check]- Answer & Why  
> $X_C=1/(40{,}000\times10^{-7})=250\ \Omega$. Net $X=400-250=+150\ \Omega$, which is inductor-dominated, so the current lags the voltage. $Z=\sqrt{20^2+150^2}\approx151.3\ \Omega$ and $\cos\varphi=20/151.3\approx0.132$. $I=2.0/151.3\approx13.2\ \text{mA}$, and $P=I^2R\approx3.49\ \text{mW}$. **Why:** here $|X|=150\ \Omega$ is half the $300\ \Omega$ of Example B, so the current is about twice as large and $P$ about four times larger. This is the same resonance trend seen from the other side: the smaller the leftover reactance, the more real power.

---

#### Misconception Repair

> [!warning] Misconception 1: "At resonance the individual L and C voltages are zero."  
> **Refutation:** only their *vector sum* is zero. In Worked Example A each is 31.6 V while the source is 2.0 V, so $V_L$ and $V_C$ are each $Q$ times the source voltage. The cancellation is between opposite-pointing arrows, not between zero-length ones.  
> **Boundary:** a high-$Q$ circuit can put voltages across single parts that are far above the source voltage. This is why high-$Q$ parts must be rated for $Q\times V$, not just $V$.

> [!warning] Misconception 2: "$V_{rms}\times I_{rms}$ is always the power consumed."  
> **Refutation:** in Example B, $V_{rms}I_{rms}=13.3\ \text{mVA}$ but only $0.885\ \text{mW}$ is consumed, a factor of about 15 smaller. The product equals real power only when voltage and current are in phase ($\cos\varphi=1$).  
> **Boundary:** $P=VI\cos\varphi$ assumes a single sinusoidal frequency and ideal $L$ and $C$ (no resistance of their own).

---

#### Boundary Condition: Series vs. Parallel

The rule "resistance broadens resonance" is true for **series** resistance. Put $R$ *in parallel* with $L$ and $C$ (all sharing the source voltage) and the opposite happens.

At $\omega_0$ the inductor and capacitor branch currents are equal and point opposite ways, so they cancel (the ch06.it05 cancellation). The source supplies only the resistor current $V/R$. Impedance is at its **maximum** ($Z=R$), so the line current is at its **minimum**. Compare the two forms of $Q$:

|  | Series RLC | Parallel R ∥ L ∥ C |
| --- | --- | --- |
| At $\omega_0$ | Current is maximum, $Z=R$ | Line current is minimum, $Z=R$ |
| $Q$ | $X_0/R$ | $R/X_0=R\sqrt{C/L}$ |
| Bigger $R$ gives | Lower $Q$, broader peak | Higher $Q$, sharper peak |
| Bandwidth $\Delta\omega$ | $R/L$ | $1/(RC)$ |
| Circulating quantity | $V_L=V_C=Q\,V$ | $I_L=I_C=Q\,I_{line}$ |

The intuition is that a large parallel $R$ drains little energy from the $L$–$C$ swapping, so the ringing is lightly damped and the response is sharp. For $L=10\ \text{mH}$ and $C=100\ \text{nF}$ ($X_0=316.2\ \Omega$), $R=20\ \text{k}\Omega$ gives $Q\approx63$, while $R=2\ \text{k}\Omega$ gives $Q\approx6.3$.

*Spiral link (ch05.it07):* the energy in a ringing series RLC decays as $e^{-Rt/L}$, and $R/L$ is exactly the series bandwidth $\Delta\omega$. A wide peak and fast ringing decay are two views of the same damping.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words: (a) Why can the capacitor voltage exceed the source voltage in a series RLC at resonance without violating the loop rule? (b) Why does adding a resistor in series broaden the peak, while adding more parallel resistance sharpens it?

> [!check]- Answer & Why  
> (a) The loop rule applies to the *phasor sum* of voltages. $V_L$ and $V_C$ are equal and 180° apart, so they cancel, leaving $V_R=V_{source}$. Each one is individually $I X_0=Q\,V_{source}$ and can be larger than the source. (b) Series $R$ is the only thing limiting current at resonance (Z = R). More $R$ lowers the peak and makes a given reactance mismatch matter *less*, since $|X|=R$ is reached farther from $\omega_0$. That is a lower $Q$ and a broader peak. In the parallel circuit, a *larger* $R$ drains less current from the $L$–$C$ swapping, so the circuit is less damped (higher $Q=R/X_0$) and sharper.

> [!question] Exit Check 2: Novel application (series)  
> A series circuit has $L=50\ \text{mH}$, $C=2.0\ \mu\text{F}$, $R=4.0\ \Omega$, driven by $1.5\ \text{V}$ rms. Find (a) $\omega_0$ and $f_0$, (b) $Q$, (c) the capacitor voltage at resonance, (d) the bandwidth $\Delta f$, and (e) the real power at resonance.

> [!check]- Answer & Why  
> (a) $\omega_0=1/\sqrt{(0.05)(2\times10^{-6})}=1/\sqrt{10^{-7}}\approx3162\ \text{rad/s}$, so $f_0\approx503\ \text{Hz}$. (b) $X_0=\omega_0L\approx158.1\ \Omega$, so $Q=158.1/4.0\approx39.5$. (c) At resonance $I=1.5/4.0=0.375\ \text{A}$, so $V_C=IX_C=0.375\times158.1\approx59.3\ \text{V}$ ($=Q\times1.5\ \text{V}$ ✓). (d) $\Delta f=f_0/Q=503/39.5\approx12.7\ \text{Hz}$ (check: $R/L=80\ \text{rad/s}$, which gives $12.7\ \text{Hz}$ ✓). (e) $P=I^2R=0.375^2\times4.0\approx0.563\ \text{W}$, equal to $V\,I$ since $\cos\varphi=1$. **Why:** each result follows from "$X_L=X_C$, so only $R$ remains."

> [!question] Exit Check 3: Transfer to power factor  
> A load is connected to a 120 V rms source. It draws 0.50 A rms, and the current lags the voltage with power factor 0.80. Find (a) the apparent power, (b) the real power, (c) the equivalent series resistance of the load, and (d) the magnitude of the net reactance, and say whether it is inductive or capacitive.

> [!check]- Answer & Why  
> (a) $S=120\times0.50=60\ \text{VA}$. (b) $P=S\cos\varphi=60\times0.80=48\ \text{W}$. (c) $P=I^2R$ gives $R=48/0.25=192\ \Omega$. (d) $Z=V/I=240\ \Omega$, so $|X|=\sqrt{240^2-192^2}=\sqrt{20{,}736}=144\ \Omega$. A lagging current means the inductive effect dominates, so the net reactance is **inductive**. **Why:** the resistor part of the impedance accounts for real power, and the leftover reactance accounts for the apparent power that is not consumed.

---

### Retention Anchors

**Core primitives**

- Resonance: $X_L=X_C$, so $\omega_0=1/\sqrt{LC}$, $Z=R$ and $\varphi=0$ (series).
- Quality factor: $Q_{series}=X_0/R$; $Q_{parallel}=R/X_0$.
- Bandwidth: between half-power points ($I=I_{max}/\sqrt2$); $\Delta f=f_0/Q$.
- Power factor: $\cos\varphi=R/Z=P/S$, and $P=V_{rms}I_{rms}\cos\varphi$.

**Causal edges**

- Equal and opposite reactances cancel in the sum, so only $R$ limits current, so current peaks (series).
- Smaller series $R$ means higher $Q$, a taller and narrower peak, and larger $V_L=V_C=QV$.
- Only the resistor consumes average power, so $P=I^2R$, so a large phase angle means small $P$ even if $V\times I$ is large.

**Boundary conditions**

- $V_L=V_C=QV$ holds at resonance for the series circuit; the parallel analogue is $I_L=I_C=QI_{line}$.
- Series $R$ lowers $Q$ and broadens the peak; parallel $R$ (across $L$ and $C$) raises $Q$ and sharpens it.
- $P=VI\cos\varphi$ assumes a single sinusoidal frequency and ideal inductor and capacitor.

**Next:** ch06.it07 uses the same frequency-scan lens on RC and RL circuits.
