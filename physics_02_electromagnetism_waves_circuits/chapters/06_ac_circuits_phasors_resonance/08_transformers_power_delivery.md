## Transformers & Power Delivery

### Advance Organizer

**Where you are:** Chapter 6 (AC circuits). You can now describe an alternating source, its rms value, and how resistors, capacitors and inductors respond to it.

**What you already hold (one line each):**

- **Sources, EMF & power (ch03):** power delivered to a device is $P = VI$, and for a resistor this becomes $P = I^2R$ (since $V = IR$).
- **Inductance & magnetic energy (ch05):** a coil with a changing current makes a changing magnetic flux, and that flux induces an EMF in any coil it threads (Faraday's law, $\text{EMF} = -N\,d\Phi_B/dt$).
- **Alternating sources & RMS (ch06):** the rms value of an AC voltage or current is the steady value that would heat a resistor equally.

**The problem this unit solves:** a power plant makes electricity far from your home. How do we change an AC voltage up or down with no moving parts, and why does the grid bother?

**New ideas (three):** the *turns ratio*, *ideal power balance*, and *line loss* $I^2R$ with the case for high-voltage transmission.

> [!question] Entry Prediction  
> A plant must send 100 kW along a wire whose total resistance is 2 Ω. You can push the power through at 1,000 V or at 100,000 V. Predict: which choice wastes less power as heat in the wire, and roughly how much less? Commit to a guess before reading on.

> [!check]- Answer & Why  
> The 100,000 V choice wastes far less. Delivering the same power at 100 times the voltage needs only $1/100$ of the current, and wire heating depends on the *square* of current, so the loss falls by a factor of $100^2 = 10{,}000$. The numbers are worked out below. If you guessed "about 100 times less," your reasoning was linear, and the square is the surprise.

---

### Concrete-to-Abstract Model

**Concrete case: two coils on one iron ring.** A *winding* is wire wrapped into a coil, and each loop is a *turn*. Wrap $N_1$ turns of wire on one side of an iron ring and $N_2$ turns on the other. The iron *core* guides magnetic flux so that nearly all of it passes through both coils. The coil connected to the AC source is the *primary*, and the coil connected to the load is the *secondary*.

<svg viewBox="0 0 360 215" width="100%" style="max-width:420px" role="img" aria-label="(svg_diagram) Two coils on an iron ring share one loop of changing flux">  
<title>(svg_diagram) Two coils on an iron ring share one loop of changing flux</title>  
<defs><marker id="ah" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" /></marker></defs>  
<rect x="90" y="40" width="180" height="130" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="18" />  
<g stroke="currentColor" stroke-width="2.5" fill="none">  
<line x1="74" y1="76" x2="106" y2="64" /><line x1="74" y1="88" x2="106" y2="76" /><line x1="74" y1="100" x2="106" y2="88" /><line x1="74" y1="112" x2="106" y2="100" /><line x1="74" y1="124" x2="106" y2="112" /><line x1="74" y1="136" x2="106" y2="124" />  
<line x1="254" y1="76" x2="286" y2="64" /><line x1="254" y1="88" x2="286" y2="76" /><line x1="254" y1="100" x2="286" y2="88" /><line x1="254" y1="112" x2="286" y2="100" /><line x1="254" y1="124" x2="286" y2="112" /><line x1="254" y1="136" x2="286" y2="124" />  
</g>  
<path d="M130,70 L230,70 L230,142 L130,142 L130,70" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#ah)" />  
<text x="180" y="110" text-anchor="middle" font-size="13" fill="currentColor">shared flux Φ</text>  
<text x="90" y="196" text-anchor="middle" font-size="13" fill="currentColor">Primary: N₁ turns, v₁</text>  
<text x="270" y="196" text-anchor="middle" font-size="13" fill="currentColor">Secondary: N₂ turns, v₂</text>  
</svg>

**Why the voltages are related.** Faraday's law gives each turn an EMF equal to the rate of change of flux through it, $d\Phi_B/dt$. The primary is an inductor, so the flux it builds produces an opposing EMF that settles at the source voltage. Because (in the ideal case) the *same* flux passes through *every* turn of *both* coils:

$$
v_1 = N_1\frac{d\Phi_B}{dt}, \qquad v_2 = N_2\frac{d\Phi_B}{dt}
$$

Dividing the two gives the **turns ratio** rule:

$$
\boxed{\frac{v_2}{v_1} = \frac{N_2}{N_1}}
$$

This holds at every instant, so it also holds for rms values. $N_2 > N_1$ is a *step-up* transformer, and $N_2 < N_1$ is *step-down*. The voltage is simply set by how many turns share the same flux.

---

**Ideal power balance.** Now suppose a resistive load is attached to the secondary. For a resistive load, rms voltage and current are in phase, so average power is $P = V_{rms}I_{rms}$. An *ideal* transformer wastes nothing, so the power going in must equal the power coming out (conservation of energy):

$$
V_1 I_1 = V_2 I_2 \quad\Rightarrow\quad \frac{I_2}{I_1} = \frac{N_1}{N_2}
$$

**Why the primary "knows" about the load (causal chain):** current in the secondary makes its own flux that, by Lenz's law, opposes the core flux. The primary EMF would then fall out of balance with the source, so the primary draws extra current until the flux is restored. That extra primary current is what carries the load's power.

Voltage and current trade places, like a gearbox that trades speed for torque while mechanical power (their product) stays the same.

```mermaid
graph LR
  G["Generator<br/>modest voltage, huge current"] --> U["Step-up transformer<br/>N2 greater than N1"]
  U --> L["Transmission line<br/>very high voltage, small current<br/>heat loss = I²R is small"]
  L --> D["Step-down transformer<br/>N2 less than N1"]
  D --> H["House outlet<br/>safe voltage, larger current"]
```

**Line loss.** The line wire has resistance $R_{line}$, so a current $I$ through it heats it at $P_{loss} = I^2R_{line}$ (units check: A²·Ω = W). The current needed to deliver power $P$ at line voltage $V$ is $I = P/V$, so

$$
P_{loss} = \left(\frac{P}{V}\right)^2 R_{line}\ \propto\ \frac{1}{V^2}
$$

Ten times the voltage means a hundred times less loss. That is the entire case for high-voltage transmission, and transformers are what make it possible, because they raise the voltage for the trip and lower it again for the house.

**Run it yourself** (a short script, then the output it prints):

```python
P = 100_000   # W delivered
R = 2.0       # ohm, whole line
for V in (1_000, 10_000, 100_000):
    I = P / V
    loss = I**2 * R
    print(f"{V:>7} V  I={I:>6.1f} A  loss={loss:>8.1f} W  ({100*loss/P:.3f}%)")
```

```
   1000 V  I= 100.0 A  loss= 20000.0 W  (20.000%)
  10000 V  I=  10.0 A  loss=   200.0 W  (0.200%)
 100000 V  I=   1.0 A  loss=     2.0 W  (0.002%)
```

*Default assumption stated:* here $V$ is treated as the line voltage and the small voltage drop along the wire ($IR$) is ignored when finding $I$. At 1,000 V the drop (200 V) is not small, so that row is only approximate; the other two are good.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: a bench step-up

**Given:** primary $N_1 = 100$ turns on a $230\ \text{V}$ rms source. Secondary $N_2 = 1000$ turns, feeding a $2300\ \Omega$ resistor. Find $V_2$, $I_2$, $I_1$, and check power.

| Step | Work | Reason |
| --- | --- | --- |
| 1. Secondary voltage | $V_2 = 230 \times \tfrac{1000}{100} = 2300\ \text{V}$ | Turns ratio: shared flux, 10 times the turns gives 10 times the EMF |
| 2. Secondary current | $I_2 = V_2/R = 2300/2300 = 1\ \text{A}$ | Ohm's law on the load |
| 3. Power out | $P_2 = V_2 I_2 = 2300\ \text{W}$ | Resistive load, rms in phase |
| 4. Primary current | $I_1 = P/V_1 = 2300/230 = 10\ \text{A}$ | Ideal power balance: the same 2300 W must come in |
| 5. Check | $I_2/I_1 = 1/10 = N_1/N_2$ ✓ | Current ratio is the *inverse* of the voltage ratio |

The load sees 10 times the voltage, yet the source supplies 10 times the current. No power was created.

#### Worked Example 2: the long line, step by step

Send 100 kW over $R_{line} = 2\ \Omega$ at 100,000 V. In the script above, the current is $I = 100{,}000/100{,}000 = 1\ \text{A}$, the loss is $1^2 \times 2 = 2\ \text{W}$, and that is $0.002\%$ of the power sent. At 1,000 V, the current is 100 A and the loss is $100^2 \times 2 = 20{,}000\ \text{W}$, so one fifth of the plant's output would heat the wire.

#### Faded Example: the pole transformer near a house

A step-down transformer takes the line at $11{,}500\ \text{V}$ and delivers $230\ \text{V}$. The house draws $I_2 = 40\ \text{A}$.

- Step 1 (done for you): the voltage ratio is $V_1/V_2 = 11{,}500/230 = 50$, so $N_1/N_2 = 50$.
- Step 2 (done for you): the power delivered to the house is $P = V_2 I_2 = 230 \times 40 = 9{,}200\ \text{W}$.
- **Step 3 (yours):** find the primary current $I_1$ from ideal power balance, then check it against the turns ratio.

> [!question]  
> Compute $I_1$, and confirm it agrees with $I_2/I_1 = N_1/N_2$.

> [!check]- Answer & Why  
> $I_1 = P/V_1 = 9200/11{,}500 = 0.8\ \text{A}$. Check: $I_2/I_1 = 40/0.8 = 50 = N_1/N_2$ ✓. The primary current is small *because* the primary voltage is large: the same 9.2 kW needs only 0.8 A at 11.5 kV. This is the line-loss logic in miniature, since a thin wire carrying 0.8 A barely heats.

#### Misconception Repair

**Misconception 1: "A transformer works on steady DC."**  
It does not. The secondary EMF is $N_2\,d\Phi_B/dt$, and a steady DC current builds a *constant* flux, so $d\Phi_B/dt = 0$ and the secondary voltage is zero. Only a *changing* flux induces an EMF. Worse, a DC source on the primary has no opposing EMF once the current settles, so only the wire's small resistance limits the current, and the winding overheats.

> [!question]  
> At the instant you connect a battery to the primary, the secondary voltmeter flickers briefly, then reads zero. Using Faraday's law, explain both observations.

> [!check]- Answer & Why  
> While the primary current rises from 0 to its steady value, the flux changes, so $d\Phi_B/dt \neq 0$ and the secondary briefly has an EMF (the flicker). Once the current is steady, the flux is constant, $d\Phi_B/dt = 0$, and the EMF vanishes. A transformer responds to *change*, which is why the grid uses AC, whose flux changes continuously.

**Misconception 2: "Stepping the voltage up creates extra power."**  
Voltage is only one factor in $P = VI$. In Worked Example 1, the secondary voltage rose tenfold while its current fell tenfold, so the product stayed at 2300 W. Energy conservation forbids a gain, and the Lenz-law chain above shows the mechanism: the primary draws exactly the current the load demands.

---

### Exit Check (Production & Transfer)

> [!question]  
> **Q1 (causal explanation).** In your own words, explain why a power company steps the voltage *up* before a long transmission line even though this does not increase the power. Name each cause-and-effect link from voltage to heat in the wire.

> [!check]- Answer & Why  
> For a fixed delivered power $P = VI$, a higher $V$ means a smaller current $I = P/V$. The wire's heating is $I^2R_{line}$, which depends on the *square* of current, so a smaller current cuts the heat much more than proportionally ($\propto 1/V^2$). The transformer's role is to change $V$ and $I$ in opposite directions while conserving power, so the energy delivered stays the same while the waste shrinks. The common error is to say "higher voltage means more power" or to forget that the heating depends on current squared.

> [!question]  
> **Q2 (novel application).** A generator makes 500 kW at 500 V. A town lies on a line whose total resistance is $8\ \Omega$. (a) What is the generator current? (b) Compare line loss if the power is sent at 5 kV versus 50 kV, as watts and as a percentage of 500 kW. (c) For the 50 kV case, what turns ratio $N_2/N_1$ must the step-up transformer have, and what is the line current there? Ignore the voltage drop along the line when finding $I$.

> [!check]- Answer & Why  
> (a) $I = P/V = 500{,}000/500 = 1000\ \text{A}$.  
> (b) At 5 kV, $I = 100\ \text{A}$ and loss $= 100^2 \times 8 = 80{,}000\ \text{W}$, which is $16\%$ of 500 kW. At 50 kV, $I = 10\ \text{A}$ and loss $= 10^2 \times 8 = 800\ \text{W}$, which is $0.16\%$. A tenfold voltage increase gave a hundredfold loss reduction.  
> (c) $N_2/N_1 = V_2/V_1 = 50{,}000/500 = 100$. Check the currents: $I_1/I_2 = 1000/10 = 100 = N_2/N_1$ ✓, so the power balance holds. Without the transformer, 1000 A through $8\ \Omega$ would dissipate $8 \times 10^6\ \text{W}$ (8 MW), far more than the 500 kW being sent, so the plant could not deliver anything useful.

---

### Retention Anchors

**Core primitives**

- **Turns ratio:** $V_2/V_1 = N_2/N_1$. The same changing flux threads every turn, so voltage per turn is shared.
- **Ideal power balance:** $V_1I_1 = V_2I_2$, so $I_2/I_1 = N_1/N_2$. Voltage and current trade places and power stays fixed.
- **Line loss:** $P_{loss} = I^2R_{line} = (P/V)^2R_{line}$. Tenfold voltage gives a hundredfold lower loss.

**Causal edges**

- Changing primary current → changing flux → EMF in *both* coils (Faraday).
- Load current in secondary → opposing flux (Lenz) → primary draws more current until balance returns.
- Higher line voltage → lower current for the same power → much lower $I^2R$ heating → more energy reaches the house.

**Boundary conditions (when the ideal model breaks)**

- **AC only:** a steady (DC) flux has $d\Phi_B/dt = 0$, so no steady secondary EMF.
- **Leakage flux:** real coils do not share all flux, so the ratio is only approximate.
- **Winding resistance:** the coils' own $I^2R$ heating wastes some power.
- **Core losses:** changing flux drives eddy currents and flips the core's magnetic domains, wasting energy as heat (cores are built from thin insulated sheets to reduce this).
- **Result:** large real transformers can still be very efficient, but $P_{in} > P_{out}$ strictly, and the ideal power balance is a limit, not an exact law.
- **Not free:** very high voltage requires heavier insulation and larger clearances, which is why the voltage is stepped back down near homes.
