## Charge buckets, energy, power and heat

### Advance Organizer

**Where this sits:** Chip and factory claims often come down to "how much energy does each action take, and how fast does that become heat?" This unit gives you the tools to check.

**Refresher:** Charge (measured in coulombs, C) flows as current (coulombs per second, called amperes, A), voltage (V) is the push per coulomb, and resistance (ohms, Ω) links them by $V = I \times R$.

**Problem solved:** Every time a signal inside a chip changes, something tiny gets filled with charge or emptied. You will work out what that costs.

> [!question] Entry Prediction  
> A supply held at a fixed voltage fills an empty charge store through a wire until it is full. Compared with the energy that ends up stored, how much energy did the supply spend?
>
> (a) The same (b) Twice as much (c) It depends on the wire's resistance
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **(b), twice as much.** The supply pushes every coulomb at full voltage, but the store's voltage starts at zero and only climbs gradually. On average, each coulomb keeps half its energy, and the other half becomes heat along the way. A lower resistance fills the store faster but does not change that half.

### Concrete-to-Abstract Model

#### A case: the camera flash

A small battery cannot power a blinding camera flash directly. Instead, the flash unit spends a few seconds filling a **capacitor**, then empties it in about a thousandth of a second.

A capacitor is two metal surfaces separated by an insulator (a material that blocks current). Charge is moved off one surface and onto the other, and a voltage builds between them.

**Capacitance** ($C$) says how much charge it takes to raise that voltage by one volt:

$$
C = \frac{Q}{V}
$$

Here $Q$ is the charge moved. The unit is the farad (F): one coulomb per volt. For the same voltage, a bigger $C$ holds more charge.

#### A picture to think with

Imagine a huge tank whose water surface stays at one height, feeding an empty bucket through a pipe.

<!-- tapestry-visual:start id=ch00.it06.v1 -->
![A large tank feeds a half-filled bucket through a narrow pipe, with an arrow showing the height difference between the two water surfaces.](Attachments/ch00_it06_v1.jpg)
*Water starts at full supply height and ends at the bucket's current level.*
<!-- tapestry-visual:end id=ch00.it06.v1 -->

Water height plays the role of voltage, the amount of water is charge, and the bucket's floor area is capacitance. The first water poured in sits near the bottom, and the last sits near the top, so the **average** stored height is half the final height.

**Where the picture breaks:** a capacitor does not collect extra charge overall. One surface gains exactly what the other loses, and $Q$ means the amount moved across.

#### Concrete numbers: four parcels of charge

**Energy** is the ability to make something happen (heat, light, motion), measured in **joules** (J). One volt means one joule for each coulomb, so energy = charge × voltage.

A supply fixed at 8 V fills a capacitor with 4 C, in four parcels of 1 C each. The capacitor's voltage climbs steadily from 0 V to 8 V.

| Parcel | Average capacitor voltage as it arrives | Stored | Supply spends | Lost as heat |
| --- | --- | --- | --- | --- |
| 1st | 1 V | 1 J | 8 J | 7 J |
| 2nd | 3 V | 3 J | 8 J | 5 J |
| 3rd | 5 V | 5 J | 8 J | 3 J |
| 4th | 7 V | 7 J | 8 J | 1 J |
| **Total** | **4 V** | **16 J** | **32 J** | **16 J** |

The average voltage is 4 V, exactly half of 8 V.

#### The same thing as a shape

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 360" width="100%" role="img">  
<title>(svg_diagram) Voltage against charge: stored energy and heat are two equal triangles</title>  
<text x="245" y="24" text-anchor="middle" font-size="14" fill="currentColor">(svg_diagram) Supply spends the whole rectangle: QV</text>  
<polygon points="70,300 420,300 420,60" fill="`#3b82f6`" fill-opacity="0.3" />  
<polygon points="70,300 70,60 420,60" fill="`#f97316`" fill-opacity="0.3" />  
<rect x="70" y="60" width="350" height="240" fill="none" stroke="`#888888`" stroke-width="1.5" />  
<line x1="70" y1="300" x2="420" y2="60" stroke="`#888888`" stroke-width="3" />  
<line x1="70" y1="180" x2="420" y2="180" stroke="`#888888`" stroke-dasharray="6 5" />  
<text x="175" y="120" text-anchor="middle" font-size="15" fill="currentColor">Heat: ½ QV</text>  
<text x="320" y="250" text-anchor="middle" font-size="15" fill="currentColor">Stored: ½ QV</text>  
<text x="62" y="65" text-anchor="end" font-size="13" fill="currentColor">V</text>  
<text x="62" y="185" text-anchor="end" font-size="13" fill="currentColor">V/2</text>  
<text x="62" y="305" text-anchor="end" font-size="13" fill="currentColor">0</text>  
<text x="420" y="320" text-anchor="middle" font-size="13" fill="currentColor">Q</text>  
<text x="245" y="345" text-anchor="middle" font-size="13" fill="currentColor">Charge moved</text>  
<text x="20" y="180" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 20 180)">Capacitor voltage</text>  
</svg>

The sloped line is the capacitor's voltage as it fills. The area under it is what gets stored. The area above it, up to the supply voltage, is what gets lost.

Since $Q = C \times V$:

$$
E_{\text{stored}} = Q \times \frac{V}{2} = \tfrac{1}{2}CV^2
$$

$$
E_{\text{supply}} = Q \times V = CV^2
$$

**Invariant:** filling an empty capacitor from a fixed-voltage supply through a resistance stores half of what the supply spends. When the capacitor is later emptied through a resistance, the stored half becomes heat too.

```mermaid
flowchart LR
    S["Supply spends C × V²"] --> P{"Filling path<br/>with resistance"}
    P -->|"half"| H1["Heat while filling"]
    P -->|"half"| K["Stored in capacitor"]
    K -->|"emptied through resistance"| H2["Heat while emptying"]
```

#### Energy versus power

**Power** is how fast energy is transferred. Its unit is the **watt** (W), one joule per second:

$$
P = \frac{E}{t}
$$

The flash capacitor has $C = 100$ µF (0.0001 F) and is filled to 300 V, so it stores $\tfrac{1}{2} \times 0.0001 \times 300^2 = 4.5$ J.

| Device | Power | Time | Energy |
| --- | --- | --- | --- |
| Camera flash | 4,500 W | 0.001 s | 4.5 J |
| Electric shower heater | 3,500 W | 600 s | 2,100,000 J |

The flash has the higher power, yet uses hundreds of thousands of times less energy.

(Flash units fill their capacitors through a special voltage-converting circuit, not straight from a fixed supply, so the half-lost rule does not describe their charging.)

#### Resistive heating

**Resistive heating** is energy turning into heat as current pushes through resistance. Multiplying voltage (joules per coulomb) by current (coulombs per second) gives joules per second, so $P = V \times I$.

For a resistance, $V$ is the voltage across it, $V = I \times R$, which gives:

$$
P = I^2 R
$$

A power connection of 0.001 Ω carrying 100 A makes $100^2 \times 0.001 = 10$ W of heat. At 200 A it makes 40 W. Doubling the current makes **four times** the heat, the same squaring pattern you saw with area and side length.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one wire on a chip

**Given (illustrative values):** a wire and the inputs it feeds have $C = 2$ pF (a picofarad, pF, is $10^{-12}$ F). The supply is 0.8 V. The wire is filled and emptied 1 billion ($10^9$) times each second.

**Step 1: energy stored per fill.** This is what the capacitor holds.

$$
\tfrac{1}{2} \times 2\times10^{-12} \times 0.8^2 = 0.64\times10^{-12}\text{ J}
$$

**Step 2: energy the supply spends per fill-and-empty cycle.** Use the full $CV^2$, because the supply pays for both halves. Emptying draws nothing extra from the supply.

$$
2\times10^{-12} \times 0.64 = 1.28\times10^{-12}\text{ J}
$$

**Step 3: turn energy per event into watts.** Multiply joules per cycle by cycles per second.

$$
1.28\times10^{-12} \times 10^9 = 1.28\times10^{-3}\text{ W} = 1.28\text{ mW}
$$

**Step 4: scale up.** 10,000 such wires, all switching at that rate, make 12.8 W of heat.

The general rule, with $f$ as the number of fill-and-empty cycles per second:

$$
P = C V^2 f
$$

#### Faded example: connecting two pieces of a processor

A **chiplet** is a small chip that sits with others inside one protective casing (a **package**), where they work together as one larger chip. A design team compares two ways to connect two pieces, using simplified, illustrative values:

| Connection | $C$ per wire | Voltage | Cycles per second | Wires |
| --- | --- | --- | --- | --- |
| A: separate packages on a circuit board | 5 pF | 1 V | 2 billion | 1,000 |
| B: chiplets in one package | 0.5 pF | 1 V | 2 billion | 1,000 |

Connection A is done for you: each cycle costs $CV^2 = 5$ pJ (picojoules). One wire uses $5\times10^{-12} \times 2\times10^9 = 0.01$ W, so 1,000 wires use **10 W**.

> [!question] Your turn  
> Find the total power for connection B. Then say what causes the difference, and name one thing this calculation does **not** tell you about choosing chiplets.

> [!check]- Answer & Why  
> Each cycle costs $0.5$ pJ. One wire uses $0.5\times10^{-12} \times 2\times10^9 = 0.001$ W, so 1,000 wires use **1 W**.
>
> **Why:** the shorter connection has one tenth the capacitance, so each cycle moves one tenth the charge at the same voltage.
>
> **Not covered:** how hard the package is to assemble, whether its connections are reliable, how to get heat out of chips packed closely together, or the energy used by the sending and receiving circuits. A lower wire energy is one side of the trade-off, not the whole decision.

#### Misconception repair

**"Energy and power are the same thing."** Energy is a total amount, and power is a rate. The flash beats the shower heater on power and loses enormously on energy. A battery's size limits how much energy you have, while cooling must keep up with power.

**"Charging a capacitor costs only what ends up stored."** The supply pushes all the charge at full voltage, so it spends $CV^2$. Only $\tfrac{1}{2}CV^2$ is stored. A better wire will not rescue the other half in this setup: less resistance means a larger current for a shorter time, with the same total heat.

**Boundary:** this half is not a law for every possible charging method. Raising the supply voltage gradually or in several steps, or using a suitable converting circuit, can waste less.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A colleague says, "We will use a much lower-resistance wire, so almost all the supply's energy will end up in the capacitor." The supply is fixed-voltage and starts connected to an empty capacitor. Explain what is wrong.

> [!check]- Answer & Why  
> The supply spends $Q \times V$ because every coulomb leaves at full voltage. The capacitor's voltage climbs steadily with charge, so the average coulomb is stored at $V/2$, giving $\tfrac{1}{2}QV$. The difference must go somewhere, and in this circuit model it becomes heat in the filling path.
>
> **Why resistance does not matter to the total:** it sets how quickly the filling happens, not the starting voltage, ending voltage or amount of charge. Those three fix the energy split.

> [!question] Test a roadmap claim  
> A pitch says: "Our chip generation goes from '3 nm' to '2 nm', so chip power drops by a third." The data sheet shows capacitance per switch down 15%, supply voltage unchanged, and switching cycles per second up 30%. The number of circuits switching stays the same. What happens to energy per cycle and to power?

> [!check]- Answer & Why  
> Energy per cycle, $CV^2$, becomes $0.85$ times the old value: **down 15%**.
>
> Power, $CV^2 f$, becomes $0.85 \times 1.30 = 1.105$ times the old value: **up about 11%**.
>
> **Why the pitch fails:** it treats the nanometer label as if power scaled with it. Today's "nm" generation names are not direct measurements of one feature on the chip, and power depends on capacitance, voltage, how often circuits switch and how many do. Each action got cheaper, but actions happen enough faster that total heat rises. This calculation covers switching power only, not current that leaks while circuits sit idle.

### Retention Anchors

**Core primitives**

- Capacitance: $C = Q/V$, the charge moved per volt.
- Energy is a total (joules). Power is a rate (watts, or joules per second).
- Resistive heating: $P = V \times I = I^2R$.

**Causal edges**

- Voltage rises steadily as charge arrives → average is $V/2$ → stored energy is $\tfrac{1}{2}CV^2$.
- Supply pushes all charge at $V$ → spends $CV^2$ → the other half heats the path.
- Energy per cycle × cycles per second → power ($CV^2f$ per switching wire).

**Boundary conditions**

- The half-and-half split assumes a fixed-voltage supply, an empty capacitor, a resistive path, constant capacitance and enough time to fill.
- $CV^2f$ assumes a full fill and empty in every cycle. Circuits that switch less often use less.
- A generation label such as "2 nm" does not by itself tell you $C$, $V$, $f$ or power.
