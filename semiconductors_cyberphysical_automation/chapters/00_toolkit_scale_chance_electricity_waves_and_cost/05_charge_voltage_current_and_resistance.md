## Charge, voltage, current and resistance

### Advance Organizer

A sensor in a factory tank is moved far from its control box, on a long cable. The tank has not changed, yet the reading is now 4% low. To explain that, you need four ideas: what moves in a wire, how fast it moves past a point, what pushes it, and what holds it back.

| Toolkit question | Quantity | Unit |
| --- | --- | --- |
| What is moving? | Charge, $Q$ | coulomb (C) |
| How much passes per second? | Current, $I$ | ampere (A) |
| How hard is each unit of charge pushed? | Voltage, $V$ | volt (V) |
| How much push does each amp need? | Resistance, $R$ | ohm (Ω) |

Chips, sensors and motor controls are all built from circuits that these quantities describe. This unit stays with the simplest case, a **single loop**: one unbranched path from a supply (such as a battery), through components, and back.

**Refresher (ch00.it02):** successive percentage changes multiply rather than add, and you can solve a one-unknown equation by doing the same operation to both sides.

> [!question] Entry Prediction  
> A 12 V battery drives a single loop containing one **resistor** (a part made to hold back charge flow), labelled 240 Ω. A meter just *before* the resistor shows that 50 thousandths of a coulomb pass each second.
>
> 1. What does a second meter just *after* the resistor show: less, the same, or zero?
> 2. If you swap in a 480 Ω resistor, what happens to the reading?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **The same.** A single loop has no other path and, in steady operation, no place where charge keeps piling up. What goes in each second comes out each second.
> 2. **It halves**, to 25 thousandths of a coulomb per second. The battery gives the same push, but each unit of flow now needs twice as much of it.

### Intuition to Formalism

#### Step 1: Concrete scene

**Charge** is a property of the tiny particles in matter. In a metal wire, some particles called **electrons** are free to move, and each carries the same small amount of charge. We count charge in **coulombs**. One coulomb is the charge of about $6.24 \times 10^{18}$ electrons.

Picture a closed loop of pipe already full of water, with a pump in one place and a narrow section in another.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![A closed water loop with a pump and a narrow section. Flow arrows are the same size everywhere, and pressure is higher before the narrow section than after it.](Attachments/ch00_it05_v1.jpg)
*One loop: the flow is the same all round, and the pressure differs across the narrow part.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

| Water loop | Electric loop |
| --- | --- |
| Amount of water | Charge |
| Litres passing a point each second | Current |
| Pressure difference between two points | Voltage |
| Narrow section | Resistance |

**Where the analogy breaks:** a cut pipe spills water, but a cut wire spills nothing, and the current stops everywhere in the loop. Water through a narrow section also need not follow the simple proportional rule you will see below.

#### Step 2: Representational

Here is the loop from your prediction, drawn with standard symbols.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 300" width="100%" role="img" aria-label="Single loop circuit (svg_diagram)">  
<title>Single loop: equal current at two meters, voltage measured across the resistor (svg_diagram)</title>  
<rect x="0" y="0" width="580" height="300" fill="`#ffffff`" />  
<g stroke="`#222222`" stroke-width="2" fill="none">  
<path d="M80 140 V60 H240 M280 60 H440 V110 M440 190 V240 H280 M240 240 H80 V160" />  
<line x1="58" y1="140" x2="102" y2="140" />  
<line x1="68" y1="160" x2="92" y2="160" stroke-width="6" />  
<rect x="425" y="110" width="30" height="80" />  
<circle cx="260" cy="60" r="20" />  
<circle cx="260" cy="240" r="20" />  
<path d="M440 90 H510 V130 M510 170 V210 H440" />  
<circle cx="510" cy="150" r="20" />  
</g>  
<g fill="`#222222`">  
<polygon points="170,60 156,53 156,67" />  
<polygon points="150,240 164,233 164,247" />  
<circle cx="440" cy="90" r="4" />  
<circle cx="440" cy="210" r="4" />  
</g>  
<g font-family="sans-serif" font-size="14" fill="`#222222`" text-anchor="middle">  
<text x="260" y="65">A</text>  
<text x="260" y="245">A</text>  
<text x="510" y="155">V</text>  
<text x="30" y="155">12 V</text>  
<text x="112" y="134">+</text>  
<text x="112" y="175">−</text>  
<text x="390" y="155">240 Ω</text>  
<text x="260" y="28">50 mA</text>  
<text x="260" y="280">50 mA</text>  
<text x="510" y="234">12 V</text>  
<text x="165" y="42">current</text>  
</g>  
</svg>

- An **ammeter** (circle A) sits *in* the path and counts charge per second going through it.
- A **voltmeter** (circle V) touches *two points* and compares them.
- Arrows show **conventional current**, drawn from + round to −. Electrons, being negatively charged, actually drift the other way. The calculations work as long as you keep one convention.

Now change one thing at a time (mA means milliamps, thousandths of an amp):

| Supply voltage | Resistance | Current | What changed from row 1 |
| --- | --- | --- | --- |
| 6 V | 100 Ω | 60 mA | starting case |
| 12 V | 100 Ω | 120 mA | voltage ×2, current ×2 |
| 6 V | 200 Ω | 30 mA | resistance ×2, current ×½ |
| 12 V | 200 Ω | 60 mA | both ×2, current unchanged |

#### Step 3: Abstract rules

**Current** is charge passing a point per second:

$$
I = \frac{Q}{t} \qquad 1\ \text{A} = 1\ \text{C per second}
$$

**Voltage** is the push per unit of charge *between two points*, measured in volts. "Push" is a working picture, not a force you would measure in newtons. The next unit sharpens it.

**Resistance** is how many volts it takes across a component for each amp through it:

$$
R = \frac{V}{I} \qquad \text{so} \qquad V = I \times R \qquad \text{and} \qquad I = \frac{V}{R}
$$

For metal wires and ordinary resistors at a steady temperature, $R$ stays about the same when you change $V$. That behaviour is called **Ohm's law**.

#### Worked Example 1: find the current, then the charge

A 12 V supply, one 240 Ω resistor. How much charge passes in one minute?

1. **Choose the form with the unknown alone.** We want current: $I = V/R$.
2. **Check that the voltage belongs to that resistance.** The resistor is the only resistance, so all 12 V is across it.
3. **Calculate.** $I = 12 / 240 = 0.05$ A $= 50$ mA.
4. **Turn a rate into an amount.** $Q = I \times t = 0.05 \times 60 = 3$ C.

#### Worked Example 2: choose a resistance

You want 20 mA from a 24 V supply.

1. **Convert units first**, so volts, amps and ohms match: 20 mA = 0.02 A.
2. **Rearrange:** divide both sides of $V = I \times R$ by $I$, giving $R = V/I$.
3. **Calculate:** $R = 24/0.02 = 1200$ Ω $= 1.2$ kΩ.
4. **Sanity check:** $0.02 \times 1200 = 24$ V.

#### Faded Example: your turn

> [!question] Complete the steps  
> A 5 V supply drives 2 mA through one resistor.
>
> 1. Convert the current to amps: ____
> 2. Find the resistance: ____
> 3. The supply is changed to 3.3 V with the same resistor. Find the new current: ____

> [!check]- Answer & Why
>
> 1. 2 mA = 0.002 A. Skipping this gives an answer 1000 times off.
> 2. $R = 5/0.002 = 2500$ Ω.
> 3. $I = 3.3/2500 = 0.00132$ A = 1.32 mA. The resistance belongs to the component, so it carries over. The current does not, because it depends on the voltage applied.

### First-Principles Mechanism & Misconceptions

#### Why the loop behaves this way

The supply keeps a voltage between its two ends. That makes free charges all round the loop drift, almost as soon as the loop closes. They do not have to travel from the battery to the resistor first, because the wire is already full of them.

The current settles at the value where the voltage needed across all the parts equals the voltage supplied. When resistances come one after another in a single loop, the same current passes through each, their voltages add, and so their resistances add:

$$
V_{\text{supply}} = I R_1 + I R_2 = I\,(R_1 + R_2)
$$

```mermaid
flowchart LR
  V["Supply voltage"] -->|"raise it: current rises"| I["Loop current<br/>same at every point"]
  R["Total loop resistance"] -->|"raise it: current falls"| I
  I --> D["Voltage across each part<br/>= current × that part's resistance"]
```

#### Misconception 1: "Current gets used up in a component"

> [!question] Predict  
> Suppose 0.5 C entered a resistor each second and only 0.3 C left. What would be true inside it after 10 seconds?

> [!check]- Answer & Why  
> **Refute:** 2 extra coulombs would be stuck inside (0.2 C each second for 10 s), and the pile would keep growing. In a steady loop that does not happen, and ammeters on both sides read the same.
>
> **Repair:** what differs between the two sides of a resistor is the *voltage level*, not the *charge per second*. A battery does run down, but not because current disappears. The next unit identifies what is being spent.

#### Misconception 2: "Voltage flows along the wire"

> [!question] Predict  
> (a) A 12 V battery sits on a shelf, connected to nothing. (b) In the circuit above, a voltmeter touches two points a short distance apart on one thick wire. What are the voltage and current in each case?

> [!check]- Answer & Why  
> **(a)** 12 V between its ends, 0 A. Voltage exists with nothing flowing.
>
> **(b)** Almost 0 V, while the full 50 mA passes. A short thick wire has very little resistance, so $I \times R$ is tiny.
>
> **Repair:** current goes **through** a point. Voltage is **across** two points. If voltage were a substance flowing along the wire, the meter in (b) would read about 12 V.

#### Boundary conditions

- **Not every component has a fixed $R$.** In diodes and LEDs (one-way parts, some of which light up), current is not proportional to voltage. Do not apply one resistance value at all voltages.
- **Real supplies and wires are not ideal.** $I = V/R$ suggests enormous current as $R$ approaches zero. In reality the battery and wires limit it, but it can still be dangerous. Never connect a battery's ends directly together.
- **Wire shape matters.** For the same material, resistance grows with length and shrinks as the cross-section area grows. Halve both the width and height of a wire at the same length: area becomes ¼, so resistance becomes at least 4 times larger. In extremely narrow chip wires it rises even more than that. This is one reason making everything smaller does not automatically make a chip better.

### Contrasting Cases

Now return to the tank sensor. Its long cable adds 10 Ω of wire resistance in total. Compare two ways of sending the reading.

|  | Voltage signal (fails) | Current signal (holds) |
| --- | --- | --- |
| What the sensor holds fixed | 5.00 V at its own end | 20 mA in the loop |
| Receiver resistance | 240 Ω | 250 Ω |
| Effect of 10 Ω wire | Total is 250 Ω, so $I = 5/250 = 20$ mA | Sensor still drives 20 mA |
| Voltage at receiver | $0.02 \times 240 = 4.80$ V | $0.02 \times 250 = 5.00$ V |
| Result | Reads 4% low | Reads correctly |

In the voltage case, the wire takes 0.2 V of the 5 V for itself. This example exaggerates the effect: a well-designed voltage input has very high resistance, draws very little current and so loses very little in the wire.

The current method is widely used in industry as the **4–20 mA loop**. With a 250 Ω receiver, 4 mA appears as 1 V and 20 mA as 5 V.

**The non-example.** The current-signal sensor is *not* a fixed-voltage supply. Its electronics adjust their output to hold the chosen current, so adding wire resistance does not lower $I$. $V = IR$ still holds for the wire and the receiver. What changed is *which quantity the source controls*. This works only while the supply has enough voltage to drive that current.

| Situation | Held fixed | Add resistance, and... |
| --- | --- | --- |
| Battery and resistor | Voltage (ideally) | current falls |
| Current-loop sensor | Current (within limits) | total voltage needed rises |

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain why two ammeters on opposite sides of a resistor in a single loop agree, and what a voltmeter across that resistor tells you.

> [!check]- Answer & Why  
> There is one path and charge does not keep accumulating, so the same charge per second passes every point. The voltmeter reads the difference in push per unit of charge between the resistor's two ends, equal to $I \times R$. A good answer keeps "through" for current and "across" for voltage.

> [!question] 2. Discrimination  
> Which statements are correct?
>
> - A. "12 volts are flowing through the wire."
> - B. "There is 12 V between the battery's ends, even with the switch open."
> - C. "The current is smaller after the second resistor than before the first."
> - D. "Doubling the resistance with a fixed-voltage supply halves the current."

> [!check]- Answer & Why  
> **B and D** are correct. A treats voltage as a moving substance. C treats current as consumed. B works because voltage needs no flow. D follows from $I = V/R$, given a constant $R$ for each setting and an ideal supply.

> [!question] 3. Novel transfer  
> A factory conveyor uses a 24 V supply to drive a **relay coil** (an electrically operated switch), with resistance 480 Ω. A corroded connector in the same loop adds 120 Ω. Suppose the relay needs at least 45 mA to switch reliably.
>
> A technician says: "The connector uses up some current, so less goes back to the supply than came out."
>
> (a) Correct the technician. (b) Find the current. (c) Find the largest connector resistance that still allows 45 mA.

> [!check]- Answer & Why  
> **(a)** The current is the same leaving and returning. The connector reduces the current *everywhere in the loop* by raising total resistance.
>
> **(b)** $I = 24/(480 + 120) = 24/600 = 0.04$ A = 40 mA, below the 45 mA needed. Without corrosion it would be $24/480 = 50$ mA. The connector takes $0.04 \times 120 = 4.8$ V, leaving 19.2 V for the coil.
>
> **(c)** Largest total: $24/0.045 \approx 533$ Ω. Subtract the coil: about **53 Ω**. This is why a fault in a cheap connector can stop an expensive machine.

> [!question] 4. Spiral link: percentages that compound (ch00.it02)  
> A supply's voltage falls by 10% and the loop's resistance rises by 20%. By what percentage does the current change?

> [!check]- Answer & Why  
> New current = old × $0.90/1.20$ = old × 0.75, a **25% fall**. Adding the percentages to get 30% is wrong: the changes act as multiplying and dividing factors.

### Retention Anchors

**Primitives**

- Charge $Q$: what moves (C)
- Current $I = Q/t$: charge per second **through** a point (A)
- Voltage $V$: push per unit of charge **across** two points (V)
- Resistance $R = V/I$: volts needed per amp (Ω)

**Causal edges (single loop)**

- Fixed voltage: more resistance → less current
- Fixed resistance: more voltage → proportionally more current
- Source that holds current fixed: more resistance → more voltage needed
- Resistances one after another add

**Refuted**

- ~~Current is used up~~: it is the same all round a single loop.
- ~~Voltage flows~~: it is a difference between two points, and can exist with no current.
