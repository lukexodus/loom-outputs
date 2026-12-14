## Chapter 6 Synthesis: AC Circuits, Phasors & Resonance

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Sinusoidal source at one frequency"] --> B["RMS: equal-heating value"]
    A --> C["Phasors: sinusoids as rotating arrows"]
    A --> D["Rates of change set element behaviour"]
    D --> E["R in phase, C current leads, L current lags"]
    E --> F["Series: share current, add voltage arrows"]
    E --> G["Parallel: share voltage, add current arrows"]
    C --> F
    C --> G
    F --> H["Impedance magnitude and phase angle"]
    G --> H
    E -->|"reactance changes with frequency"| I["Frequency response"]
    I --> J["XL equals XC: resonance"]
    J --> K["Q and bandwidth"]
    I --> L["RC and RL filters: cutoff frequency"]
    H --> M["Power factor: share of V times I that becomes average power"]
    B --> M
    D --> N["Changing flux: transformer turns ratio"]
    N --> O["High voltage, low current, low line loss"]
    M -->|"low power factor raises current"| O
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode if swapped |
| --- | --- | --- | --- |
| **RMS** vs **peak** | Computing heating or average power | Finding the largest instantaneous voltage, such as an insulation or capacitor rating | Power off by a factor of 2, or a part rated too low |
| **Phasor addition** vs **scalar addition** | Same-frequency voltages or currents with any phase gap | The waves are exactly in step | Totals too large |
| **Phasors** vs **superposition** | All sources share one frequency | The signal mixes different frequencies: solve each one separately | Arrows rotating at different speeds have no fixed sum |
| **$X_C = 1/\omega C$** vs **$X_L = \omega L$** | Capacitor: opposition falls as $f$ rises, current leads | Inductor: opposition rises as $f$ rises, current lags | Frequency trend and sign of $\varphi$ both reversed |
| **Resistance** vs **reactance** | Energy is turned into heat | Energy is stored and returned each cycle | Predicting power loss in an ideal $L$ or $C$ |
| **Series method** vs **parallel method** | Elements share current: add voltages | Elements share voltage: add currents | Impedances combined by the wrong rule |
| **Series resonance** vs **ideal parallel $LC$ resonance** | $Z$ is minimum ($=R$), current peaks | $Z$ is maximum ($=R$), line current dips | Expecting a current surge in the line where there is a dip |
| **$Q = X_0/R$** vs **$Q = R/X_0$** | Series $RLC$: small $R$ gives a sharp peak | Parallel $RLC$: large $R$ gives a sharp peak | Damping effect of $R$ reversed |
| **$f_0 = 1/2\pi\sqrt{LC}$** vs **$f_c = 1/2\pi\tau$** | Both $L$ and $C$ present: reactances cancel | One reactive element with $R$: ratio is $0.707$ | Looking for a resonant peak in an $RC$ filter |
| **Average power $P$** vs **apparent power $S$** | Energy actually consumed: $VI\cos\varphi$ | Sizing wires and transformers for current: $VI$ | Overstated consumption, or undersized wiring |
| **Transformer voltage ratio** vs **current ratio** | $V_2/V_1 = N_2/N_1$ | $I_2/I_1 = N_1/N_2$ (ideal) | A step-up appears to create power |

### Interleaved Practice Set

> [!question] Problem 1: Three readings and a knob  
> A series circuit has $R = 40\ \Omega$, $X_L = 60\ \Omega$ and $X_C = 30\ \Omega$ at $50\ \text{Hz}$. The source is $100\ \text{V}$ RMS.
>
> 1. Find the current, the phase angle and the average power.
> 2. A student says, "The inductor reads $120\ \text{V}$, which is impossible with a $100\ \text{V}$ source." Respond.
> 3. At what frequency is the current largest, and what is the average power there?

> [!check]- Answer & Why  
> **1.** $Z = \sqrt{40^2 + (60-30)^2} = 50\ \Omega$, so $I = 100/50 = 2.0\ \text{A}$ RMS.
>
> $\varphi = \arctan(30/40) = +36.9^\circ$, so the source voltage leads the current.
>
> $P = I^2R = (2.0)^2(40) = 160\ \text{W}$. Check: $VI\cos\varphi = 100 \times 2.0 \times 0.8 = 160\ \text{W}$.
>
> **2.** The reading is possible. $V_L = 120\ \text{V}$ and $V_C = 60\ \text{V}$ point in opposite directions, leaving a net $60\ \text{V}$. With $V_R = 80\ \text{V}$, the total is $\sqrt{80^2 + 60^2} = 100\ \text{V}$.
>
> **3.** Current peaks at resonance. Since $X_L \propto f$ and $X_C \propto 1/f$:
>
> $$
> f_0 = 50\sqrt{X_C/X_L} = 50\sqrt{30/60} \approx 35.4\ \text{Hz}
> $$
>
> There $Z = R$, so $I = 2.5\ \text{A}$ and $P = 250\ \text{W}$.
>
> **Why:** reactances set the current and phase, but only $R$ consumes average power.

> [!question] Problem 2: Lightening the supply wire  
> A $120\ \text{V}$ RMS, $60\ \text{Hz}$ supply feeds three parallel branches: $R = 60\ \Omega$, an inductor with $X_L = 40\ \Omega$, and a capacitor with $X_C = 120\ \Omega$.
>
> 1. Find the supply current and power factor.
> 2. What extra capacitor, added in parallel, brings the power factor to 1?
> 3. What happens to the supply current and the average power?

> [!check]- Answer & Why  
> **1.** $I_R = 2\ \text{A}$, $I_L = 3\ \text{A}$, $I_C = 1\ \text{A}$.
>
> $$
> I_s = \sqrt{2^2 + (1-3)^2} = 2.83\ \text{A}
> $$
>
> The current lags by $45^\circ$, so $\cos\varphi = 0.707$ and $|Z| = 120/2.83 = 42.4\ \Omega$.
>
> **2.** Unity power factor needs $I_C = I_L = 3\ \text{A}$, so the new capacitor must carry $2\ \text{A}$. Its reactance is $120/2 = 60\ \Omega$.
>
> $$
> C = \frac{1}{2\pi(60)(60)} \approx 44.2\ \mu\text{F}
> $$
>
> **3.** Supply current falls from $2.83\ \text{A}$ to $2.0\ \text{A}$. Average power stays at $120 \times 2 = 240\ \text{W}$.
>
> **Why:** the inductor and capacitor now exchange current with each other, so the supply carries only the resistor's share. This is parallel resonance.

> [!question] Problem 3: Two tones, one capacitor  
> An $RC$ circuit has $R = 1.0\ \text{k}\Omega$ and $C = 159\ \text{nF}$, with the output taken across $C$. The input is the sum of a $100\ \text{Hz}$ wave and a $10\ \text{kHz}$ wave, each $2.0\ \text{V}$ peak.
>
> 1. Find each output amplitude.
> 2. Find the RMS value of the total output.
> 3. Why can you not draw both tones on one phasor diagram and add them?

> [!check]- Answer & Why  
> **1.** $f_c = 1/(2\pi RC) \approx 1.0\ \text{kHz}$. The output is across $C$, so this is low-pass: $H = 1/\sqrt{1 + (f/f_c)^2}$.
>
| Tone | $f/f_c$ | $H$ | Output peak | Phase lag |
| --- | --- | --- | --- | --- |
| $100\ \text{Hz}$ | $0.1$ | $0.995$ | $1.99\ \text{V}$ | $5.7^\circ$ |
| $10\ \text{kHz}$ | $10$ | $0.0995$ | $0.199\ \text{V}$ | $84.3^\circ$ |
>
> **2.** Average the square of the sum over $10\ \text{ms}$, which holds whole cycles of both tones. The cross term averages to zero, so the mean squares add:
>
> $$
> V_\text{rms} = \sqrt{\frac{1.99^2}{2} + \frac{0.199^2}{2}} \approx 1.41\ \text{V}
> $$
>
> **3.** The arrows rotate at different speeds, so the angle between them keeps changing. Use superposition: solve each frequency separately, then add the instantaneous waves.
>
> **Why:** a filter treats each frequency according to its own reactance.

> [!question] Problem 4: The workshop at the end of the line  
> A workshop needs $4.6\ \text{kW}$ at $230\ \text{V}$ RMS with a lagging power factor of $0.80$. The supply line has a total resistance of $2.0\ \Omega$.
>
> 1. Find the line loss if the power is sent at $230\ \text{V}$.
> 2. Find the line loss if it is sent at $2300\ \text{V}$, with an ideal transformer at the workshop. Give the turns ratio and secondary current.
> 3. Would the transformer work on a steady $2300\ \text{V}$ DC line?
>
> Treat the stated voltage as the value at the workshop end of the line.

> [!check]- Answer & Why  
> **1.** $I = P/(V\cos\varphi) = 4600/(230 \times 0.80) = 25\ \text{A}$, so $P_\text{loss} = (25)^2(2.0) = 1250\ \text{W}$.
>
> **2.** $I_\text{line} = 4600/(2300 \times 0.80) = 2.5\ \text{A}$, so $P_\text{loss} = 12.5\ \text{W}$. The turns ratio is $N_1/N_2 = 10$, and the secondary current is $25\ \text{A}$.
>
> **3.** No. Steady DC gives no changing flux, so there is no steady secondary EMF.
>
> **Why:** the line current depends on voltage and power factor. Correcting the power factor to 1 would lower the $2300\ \text{V}$ current to $2.0\ \text{A}$ and the loss to $8\ \text{W}$.

### Novel Transfer Challenge

> [!question] The phone charger with a gap in its transformer  
> A wireless charging pad and a phone form a transformer with an air gap. The pad is driven by $24\ \text{V}$ RMS at $100\ \text{kHz}$ (treat it as sinusoidal).
>
> In a simplified model, the source sees a series load: $R = 8\ \Omega$, representing the power delivered through to the phone side, and an uncancelled inductive reactance $X_L = 32\ \Omega$, from flux that misses the phone's coil. Neglect other losses.
>
> 1. Why does the simple turns-ratio rule fail here?
> 2. Find the current, average power and power factor as described.
> 3. Choose a series capacitor that maximises the power, and find the new current and power.
> 4. What RMS and peak voltage must that capacitor withstand?
> 5. The drive drifts to $110\ \text{kHz}$. Find the new power. Treat $R$ as unchanged.
> 6. In this model, the phone is removed and $R$ falls to $1\ \Omega$ while the reactances stay the same. What is the hazard?

> [!check]- Answer & Why  
> **1.** The turns ratio assumes every turn of both coils shares the same flux. The air gap causes large leakage flux.
>
> **2.** $Z = \sqrt{8^2 + 32^2} = 33.0\ \Omega$, so $I = 0.728\ \text{A}$, $P = I^2R = 4.24\ \text{W}$ and $\cos\varphi = 8/33.0 = 0.24$.
>
> **3.** Cancel the reactance with $X_C = 32\ \Omega$:
>
> $$
> C = \frac{1}{2\pi(10^5)(32)} \approx 49.7\ \text{nF}
> $$
>
> Then $Z = R = 8\ \Omega$, $I = 3.0\ \text{A}$, $P = 72\ \text{W}$ and the power factor is 1.
>
> **4.** $V_C = IX_C = 96\ \text{V}$ RMS, about $136\ \text{V}$ peak. This is $QV$ with $Q = 32/8 = 4$.
>
> **5.** $X_L = 35.2\ \Omega$ and $X_C = 29.1\ \Omega$, so $Z = \sqrt{8^2 + 6.1^2} = 10.07\ \Omega$. Then $I = 2.38\ \text{A}$ and $P \approx 45\ \text{W}$. The bandwidth is about $f_0/Q = 25\ \text{kHz}$, so a $10\ \text{kHz}$ drift costs much of the power.
>
> **6.** $Q$ rises to $32$. At resonance, $I = 24\ \text{A}$ and $V_C = 768\ \text{V}$ RMS, about $1.09\ \text{kV}$ peak. This could overheat the coil and break down the capacitor, so the drive must detect the missing load and limit or stop the current.
>
> **Why:** leakage explains the reactance, resonance cancels it, $Q$ sets both the capacitor stress and the frequency tolerance, and the resistive part alone receives average power.
