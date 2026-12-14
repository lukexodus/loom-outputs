## Resistance, Resistivity & Ohm's Law

### Advance Organizer

**Where you are:** Chapter 3, DC Circuits. You know how charge moves (current) and what pushes it (potential difference). This unit connects the two: *how much current does a given push produce?*

**Two refreshers:**

- **Field and Potential (ch02.it02):** potential difference is the field summed along a path, $\Delta V = -\int \vec{E}\cdot d\vec{l}$, so a uniform field $E$ across a length $L$ gives $V = EL$.
- **Current (ch03.it01):** current is charge per time, $I = dq/dt$, and current density $J = I/A$ is current per unit cross-sectional area.

**Problem solved:** Given a piece of material, predict its current for a given voltage. Given measured data, decide whether a simple rule applies at all.

**Three new ideas (budget):**

1. **Resistance** $R = V/I$ describes an *object*.
2. **Resistivity** $\rho$ describes a *material*, and gives $R = \rho L/A$.
3. **Ohmic vs non-ohmic** tells you whether $R$ stays constant as $V$ changes.

**Defaults used here:** room temperature (about 20 °C) and copper $\rho = 1.7\times10^{-8}\ \Omega\cdot\text{m}$.

> [!question] Entry Prediction  
> You double the voltage across (a) a short copper wire and (b) a red LED (a small light-emitting diode). Commit to a prediction for each: does the current stay the same, double, or do something else? Why might the two differ?

> [!check]- Answer & Why  
> **(a)** The current roughly doubles, because the wire responds in proportion to the push. **(b)** The current can multiply many times over, or be almost zero. An LED passes almost nothing until the voltage nears about 1.8 V, then the current climbs steeply. Both devices carry the same kind of moving charge. The difference is in how the material answers the field, which is the subject of this unit.

---

### Concrete-to-Abstract Model

#### Concrete: two measured devices

A lab measures current at several voltages for a resistor (a part built to have a steady, known resistance) and an LED. Resistance, defined below, is just the ratio $V/I$ computed at each row.

| $V$ (V) | $I$ resistor (mA) | $V/I$ resistor | $I$ LED (mA) | $V/I$ LED |
| --- | --- | --- | --- | --- |
| 0.5 | 2.5 | 200 Ω | < 0.01 | > 50 kΩ |
| 1.0 | 5.0 | 200 Ω | < 0.01 | > 100 kΩ |
| 1.5 | 7.5 | 200 Ω | 0.1 | 15 kΩ |
| 1.8 | 9.0 | 200 Ω | 2.0 | 900 Ω |
| 2.0 | 10.0 | 200 Ω | 8.0 | 250 Ω |
| 2.2 | 11.0 | 200 Ω | 20 | 110 Ω |

(Convert units first: 1.0 V ÷ 5.0 mA = 1.0 V ÷ 0.0050 A = 200 V/A.)

The resistor's ratio never moves. The LED's ratio falls by more than a factor of 100.

#### Representational: the I–V graph

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 270" width="100%" role="img">  
<title>I–V curves of a 200 Ω resistor and a red LED (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="50" y1="220" x2="355" y2="220" />  
<line x1="50" y1="220" x2="50" y2="15" />  
<line x1="50" y1="220" x2="325" y2="128.3" />  
<polyline stroke-dasharray="6 4" points="50,220 175,220 237.5,219.2 275,203.3 300,153.3 325,53.3" />  
</g>  
<g fill="currentColor" font-size="11" font-family="sans-serif">  
<text x="330" y="240">V (volts)</text>  
<text x="8" y="14">I (mA)</text>  
<text x="170" y="238">1.0</text><text x="295" y="238">2.0</text>  
<text x="22" y="140">10</text><text x="22" y="60">20</text>  
<text x="200" y="150">resistor: straight line, slope = 1/R</text>  
<text x="250" y="48">LED: bends sharply upward</text>  
</g>  
</svg>

Slope of the I–V line is $I/V = 1/R$. A straight line through the origin means constant $R$.

#### Run and read

```python
rows = [(1.5, 7.5e-3, 0.1e-3), (1.8, 9.0e-3, 2.0e-3), (2.0, 10.0e-3, 8.0e-3), (2.2, 11.0e-3, 20e-3)]
for V, I_res, I_led in rows:
    print(f"V={V}  R_res={V/I_res:.0f}  R_led={V/I_led:.0f}")
```

The first column of ratios prints 200 every time. The second changes every line.

#### Abstract: the definitions

**Resistance** of an object at a given operating point:

$$
R = \frac{V}{I}, \qquad 1\ \Omega = 1\ \text{V/A}
$$

This is a *definition*, so you can compute it for any device at any row of data. Constancy is a separate, testable claim.

**Ohmic** means $R$ stays the same as $V$ changes, so the I–V graph is a straight line through the origin. **Non-ohmic** means it does not. (Named for Georg Ohm, who first reported the straight-line behavior of metals.)

---

### Concrete-to-Abstract Model (continued): Why Shape and Material Matter

#### Concrete: a uniform wire

Take a wire of length $L$ and cross-section area $A$ with voltage $V$ across its ends. Inside, the field is uniform, so $E = V/L$ (from your field-and-potential refresher). That field pushes the mobile charges, and the current density is $J = I/A$.

For many materials, the current density that results is proportional to the field. We name the constant of proportionality by its inverse:

$$
E = \rho J \qquad [\rho] = \Omega\cdot\text{m}
$$

**Resistivity** $\rho$ is a property of the *material* (and its temperature), independent of the wire's shape. Substituting:

$$
V = EL = \rho\frac{I}{A}L \;\Rightarrow\; \frac{V}{I} = \rho\frac{L}{A}
$$

$$
\boxed{R = \frac{\rho L}{A}}
$$

**Dimensional check:** $(\Omega\cdot\text{m})(\text{m})/\text{m}^2 = \Omega$ ✓

#### Structure

```mermaid
flowchart LR
  M["Material: resistivity ρ"] --> R["Resistance R = ρL/A"]
  L["Length L (longer: weaker E for same V)"] --> R
  A["Area A (wider: more charge carries I)"] --> R
  R --> I["Current I = V/R"]
  V["Applied V"] --> I
  I --> D{"Is R constant as V changes?"}
  D -->|yes| O["Ohmic: straight I-V line"]
  D -->|no| N["Non-ohmic: curved I-V line"]
```

#### Causal reading (simplified picture)

- **Longer $L$ ⇒ larger $R$:** for the same $V$, the field $E=V/L$ is weaker, so the charges are pushed less and the current is smaller.
- **Larger $A$ ⇒ smaller $R$:** more parallel paths carry current at the same field, so the current is larger.
- **Material:** in a metal, the mobile charges are repeatedly deflected by vibrating atoms. A simple picture is that this keeps the average drift speed proportional to $E$, which is why $J \propto E$ and $\rho$ is constant. Heating raises $\rho$ because the atoms vibrate harder.

**Invariant:** $R$ describes an object ($\rho$, $L$, $A$ together), $\rho$ describes a material, and $V/I$ is the working definition of both.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example (every step explained)

**Problem:** A copper wire is 2.0 m long with diameter 1.0 mm. Find its resistance, then the current when 0.10 V is across it.

**Step 1: Convert to SI first** (prefix sense: milli = $10^{-3}$).  
Diameter $d = 1.0\ \text{mm} = 1.0\times10^{-3}$ m, so radius $r = 0.50\times10^{-3}$ m.  
*Why:* $\rho$ is in Ω·m, so every length must be in meters or the units will not cancel.

**Step 2: Find the cross-section area** (a circle).  
$A = \pi r^2 = \pi(0.50\times10^{-3})^2 = 7.85\times10^{-7}\ \text{m}^2$  
*Why:* the current spreads over the *face* of the wire, so $A$ is the area of the circular cut, not the surface of the wire.

**Step 3: Apply $R=\rho L/A$.**

$$
R = \frac{(1.7\times10^{-8})(2.0)}{7.85\times10^{-7}} = 0.043\ \Omega
$$

*Why:* a tiny $\rho$ and a fat cross-section give a tiny $R$, which is why copper is used for wiring.

**Step 4: Rearrange $R = V/I$ for $I$.**

$$
I = \frac{V}{R} = \frac{0.10}{0.043} = 2.3\ \text{A}
$$

*Why:* we isolate the unknown, and the units check: V ÷ Ω = A ✓

#### Faded example (you complete steps 3 and 4)

**Problem:** A **nichrome** wire (a heating-wire alloy, $\rho = 1.1\times10^{-6}\ \Omega\cdot\text{m}$) has the **same dimensions** as the copper wire above: 2.0 m long, area $7.85\times10^{-7}\ \text{m}^2$.

Step 1–2: Dimensions already in SI, $A = 7.85\times10^{-7}\ \text{m}^2$.  
Step 3: Compute $R$.  
Step 4: Compare it with the copper wire's $R$ as a ratio.

> [!question] Faded Step  
> Complete steps 3 and 4. What is $R$ for the nichrome wire, and how many times larger is it than the copper wire's?

> [!check]- Answer & Why  
> $R = \dfrac{(1.1\times10^{-6})(2.0)}{7.85\times10^{-7}} = 2.8\ \Omega$. The ratio is $2.8/0.043 \approx 65$, which equals $\rho_{\text{nichrome}}/\rho_{\text{copper}} = 1.1\times10^{-6}/1.7\times10^{-8} \approx 65$. Since $L$ and $A$ are identical, the whole ratio comes from the material. Checking the answer against the ratio of resistivities is a quick way to catch arithmetic slips.

#### Misconception repair

**Misconception 1: "Every device obeys $V = IR$ with a constant $R$."**  
*Refutation:* $R = V/I$ can always be *calculated*, but the LED table shows $R$ falling from 15 kΩ to 110 Ω over a small voltage range. "Ohm's law" is the specific claim that $R$ is constant. It holds for metals and resistors, and fails for diodes and LEDs.

**Misconception 2: "Raising the voltage raises an ohmic resistor's resistance."**  
*Refutation:* $R=\rho L/A$ contains no $V$. Doubling $V$ doubles $I$, so $V/I$ is unchanged (200 Ω in every row of the resistor column).

**Boundary condition:** $\rho$ itself depends on temperature. A metal filament that carries enough current to glow hot has a much larger $R$ than when cold, so its I–V curve bends even though it is "just a wire." Ohmic behavior is a statement about a *range* of operation.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal Explanation  
> A copper wire is replaced by one of the same material that is twice as long and has half the diameter. By what factor does $R$ change? Explain in terms of the field and the area available for current, not just the formula.

> [!check]- Answer & Why  
> $R$ becomes **8 times larger**. Doubling $L$ doubles $R$ (for the same $V$ the field is half as strong, so charges are pushed less). Halving the diameter quarters the area ($A\propto d^2$), which multiplies $R$ by 4 (fewer parallel paths for charge). Combined: $2\times4=8$. The material is unchanged, so $\rho$ stays the same.

> [!question] Exit 2: Novel Application  
> (a) A device gives these data: $V$ = 1, 2, 3, 4 V and $I$ = 1, 4, 9, 16 mA. Is it ohmic? Compute $V/I$ at each point.   
> (b) A 10 m copper cable has a cross-section of 2.5 mm². Find its $R$, and the voltage across it when it carries 16 A. (Watch the area units.)

> [!check]- Answer & Why  
> **(a)** $V/I$ = 1000, 500, 333, 250 Ω. It is **non-ohmic**: the ratio changes (here $I\propto V^2$, so the I–V graph curves upward). A single point such as 3 V gives $R\approx333\ \Omega$ for that operating point only.  
> **(b)** Convert first: 2.5 mm² = $2.5\times10^{-6}$ m² (since $1\ \text{mm}^2 = (10^{-3})^2\ \text{m}^2 = 10^{-6}\ \text{m}^2$). $R = \dfrac{(1.7\times10^{-8})(10)}{2.5\times10^{-6}} = 0.068\ \Omega$. The voltage is $V=IR = 16\times0.068 \approx 1.1$ V. The classic error is using 2.5 instead of $2.5\times10^{-6}$, which gives an answer off by a factor of a million.

---

### Retention Anchors

**Core primitives**

- $R = V/I$, in ohms (V/A), is a definition usable at any operating point.
- $\rho$ (Ω·m) is a material property with $E = \rho J$, and $R = \rho L/A$ for a uniform wire.
- Ohmic means constant $R$, a straight I–V line through the origin.

**Causal edges**

- Longer $L$ at fixed $V$ gives a weaker field, so less current, so larger $R$.
- Larger $A$ means more carriers share the push, so smaller $R$.
- Higher $\rho$ (material or temperature) means more scattering, so larger $R$.
- $R$ depends on $\rho, L, A$, not on $V$ or $I$.

**Boundary conditions**

- Diodes and LEDs are non-ohmic (steep, one-directional curves).
- Strongly heated filaments change $\rho$ and so change $R$.
- Always convert prefixes and areas to SI (mm² → $10^{-6}$ m²) before computing.
