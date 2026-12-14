## Induced Electric Fields: When the Loop Rule Breaks

### Advance Organizer

**Where this fits.** Earlier in this chapter you learned that a changing magnetic flux through a wire loop produces an EMF of size $\left|\frac{d\Phi_B}{dt}\right|$ (EMF means energy supplied per unit charge). Lenz's law tells you which way it pushes: so as to oppose the change. Every example so far involved a wire. Here we ask what the wire is actually responding to.

**The problem this solves.** In ch03.it05 you learned the loop rule: voltage changes around any closed loop sum to zero. In ch02.it02 you learned that voltage difference is a path-independent quantity, because $\Delta V = -\int \vec E\cdot d\vec l$ gives the same answer along every path between two points. Both facts were built on electric fields made by static charges. A changing magnetic flux creates a different kind of electric field, and for that field both statements fail. Today you find out exactly how they fail and when you can keep using them.

**Three refreshers (one sentence each):**

- *ch02.it02:* For charge-made fields, $V$ is found by summing $-\vec E\cdot d\vec l$ along a path, and the sum depends only on the endpoints, so $E$ is minus the slope of $V$.
- *ch03.it05:* Walking once around a circuit loop, the rises and drops in voltage add to zero.
- *ch05.it02:* The induced effect always opposes the flux change, because otherwise energy would be created from nothing.

**New ideas this unit adds (three):** the Maxwell-Faraday law, non-conservative electric fields, and path-dependent voltmeter readings.

**Assumptions used throughout (defaults, stated once):** the solenoid is ideal and long, so $\vec B$ is uniform inside it and zero outside. The field rises steadily, with $dB/dt = 0.50\ \text{T/s}$ constant. Wires have zero resistance, and voltmeters are ideal, so they draw no current. A current in the ring would make its own magnetic field, and we ignore that effect here. A later unit treats it.

---

> [!question] Entry Prediction  
> A ring of wire circles a long solenoid whose field is rising. Two resistors sit in the ring: $R_1 = 100\ \Omega$ on top and $R_2 = 200\ \Omega$ on the bottom. The two junctions between them are points A and B. Voltmeter V1 is attached to A and B with leads routed over the top, past $R_1$. Voltmeter V2 is attached to the *same* A and B with leads routed under the bottom, past $R_2$. Neither lead path goes through the solenoid. Do the two meters read the same number? If not, which reads more?
>
> Commit to an answer before reading on.

> [!check]- Answer & Why  
> They disagree. V2 reads twice as much as V1, and with the opposite polarity. The ring carries one current $I$, so the drop across each resistor is $I R$, which is twice as large across $R_2$. Each meter's own loop (its leads plus one resistor) encloses no changing flux, so each meter reports the drop across its nearby resistor. You will compute the actual numbers below.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Picture the solenoid as a thin cylinder of radius $a = 2.0\ \text{cm}$. Wrap a 5.0 cm-radius ring of wire around it. The magnetic field inside the solenoid grows steadily. Charges in the ring get pushed around the loop, which is the induced current you already know how to find. The new question is: *what is pushing them?* Only an electric field can push a charge that is initially at rest, since magnetic force needs motion. So there must be an electric field along the ring.

#### Stage 2: Representational view

(svg_diagram) Top view of the ring circuit, with two voltmeters on the same points A and B.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 360" width="100%" style="max-width:520px" role="img" aria-label="(svg_diagram) Ring around a solenoid with two voltmeters on points A and B">  
<title>(svg_diagram) Ring around a rising solenoid field, resistors R1 and R2, and two voltmeters on the same points A and B routed on opposite sides</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="260" cy="180" r="40" />  
<path d="M280,71.83 A110,110 0 0 1 280,288.17" />  
<path d="M240,288.17 A110,110 0 0 1 240,71.83" />  
<rect x="240" y="64" width="40" height="16" />  
<rect x="240" y="280" width="40" height="16" />  
<circle cx="260" cy="180" r="75" stroke-dasharray="6 5" stroke-width="1.5" />  
<path d="M150,180 C120,-20 400,-20 370,180" stroke-width="1.5" />  
<path d="M150,180 C120,380 400,380 370,180" stroke-width="1.5" />  
<circle cx="260" cy="30" r="14" />  
<circle cx="260" cy="330" r="14" />  
</g>  
<g fill="currentColor">  
<polygon points="266,105 254,99 254,111" />  
<polygon points="254,255 266,249 266,261" />  
<circle cx="150" cy="180" r="4" />  
<circle cx="370" cy="180" r="4" />  
<circle cx="245" cy="165" r="2" /><circle cx="260" cy="165" r="2" /><circle cx="275" cy="165" r="2" />  
<circle cx="245" cy="180" r="2" /><circle cx="260" cy="180" r="2" /><circle cx="275" cy="180" r="2" />  
<circle cx="245" cy="195" r="2" /><circle cx="260" cy="195" r="2" /><circle cx="275" cy="195" r="2" />  
<text x="132" y="185" font-size="14">A</text>  
<text x="380" y="185" font-size="14">B</text>  
<text x="260" y="56" font-size="12" text-anchor="middle">R1 = 100 Ω</text>  
<text x="260" y="310" font-size="12" text-anchor="middle">R2 = 200 Ω</text>  
<text x="260" y="35" font-size="12" text-anchor="middle">V1</text>  
<text x="260" y="335" font-size="12" text-anchor="middle">V2</text>  
<text x="260" y="236" font-size="11" text-anchor="middle">solenoid: B out of page, rising</text>  
<text x="402" y="150" font-size="11">dashed circle: E circulates</text>  
<text x="402" y="164" font-size="11">clockwise (arrowheads)</text>  
</g>  
</svg>

Read the diagram as three facts. (1) The dots mark $\vec B$ pointing out of the page and growing. (2) The dashed circle is a closed electric field line: it has no start and no end, unlike the lines from a positive charge to a negative charge you drew in ch02. (3) V1's leads plus $R_1$ enclose no solenoid, and V2's leads plus $R_2$ enclose none either. But V1's path and V2's path *together* circle the solenoid.

Direction check with Lenz: $\vec B$ out of the page and growing means the induced current must make a field into the page, which is clockwise current. So $\vec E$ circulates clockwise, as drawn.

#### Stage 3: The abstract rule

For any closed path fixed in space, wire or no wire:

$$
\oint \vec E\cdot d\vec l = -\frac{d\Phi_B}{dt}
$$

This is the **Maxwell-Faraday law**. The left side is the **circulation** of $\vec E$ (the sum of $\vec E\cdot\Delta\vec l$ around the loop, the same kind of sum as work per unit charge). The right side is the rate of change of magnetic flux through any surface bounded by the path.

**Sign convention:** curl the fingers of your right hand along the direction you walk around the loop. Your thumb gives the direction of positive area. Measure $\Phi_B$ along that thumb. The minus sign is Lenz's law.

---

### Worked Example 1: Compute $E$ with no wire at all

**Goal:** find $E$ at $r = 5.0\ \text{cm}$ from the axis for the solenoid above ($a = 2.0\ \text{cm}$, $dB/dt = 0.50\ \text{T/s}$).

**Step 1: Choose the path.** Take an imaginary circle of radius $r = 0.050\ \text{m}$ centered on the axis. *Why:* by symmetry, $E$ has the same size everywhere on this circle and points along it (no component points in or out, by the same cancellation argument you used for Gauss's law), so $\oint \vec E\cdot d\vec l$ is just $E\cdot 2\pi r$. This is the same trick as picking a Gaussian surface, applied to a loop.

**Step 2: Find the flux.** The circle encloses the whole solenoid, but $B$ exists only inside radius $a$:

$$
\Phi_B = B\,\pi a^2
$$

*Why:* flux is $B$ times area, and only the area where $B \neq 0$ counts. The part of the disk outside $a$ contributes nothing.

**Step 3: Differentiate.** $a$ is constant, so

$$
\left|\frac{d\Phi_B}{dt}\right| = \pi a^2\,\frac{dB}{dt} = \pi(0.020)^2(0.50) = 6.28\times10^{-4}\ \text{V}
$$

**Step 4: Apply the law.**

$$
E\,(2\pi r) = \pi a^2\frac{dB}{dt}\quad\Rightarrow\quad E = \frac{a^2}{2r}\frac{dB}{dt} = \frac{(4.0\times10^{-4})}{2(0.050)}(0.50) = 2.0\times10^{-3}\ \text{V/m}
$$

**Step 5: Sanity-check.** Units: $\text{m}^2/\text{m}\cdot\text{T/s}$ equals $\text{V/m}$, since $1\ \text{T} = 1\ \text{V·s/m}^2$. Consistency: $E \cdot 2\pi r = (2.0\times10^{-3})(0.314) = 6.28\times10^{-4}\ \text{V}$, which matches Step 3.

**Meaning:** a free electron placed at $r = 5\ \text{cm}$ in vacuum feels $F = eE = (1.6\times10^{-19})(2.0\times10^{-3}) = 3.2\times10^{-22}\ \text{N}$ along the circle. Nothing in the calculation mentioned a wire. The $\vec E$ field exists whether or not a conductor is there. The wire only gives charges a path to flow along.

---

#### How $E$ varies with distance

Inside the solenoid ($r < a$) the circle encloses flux $B\pi r^2$, so $E = \frac{r}{2}\frac{dB}{dt}$. Outside, $E = \frac{a^2}{2r}\frac{dB}{dt}$.

| $r$ (cm) | Region | $E$ (mV/m) |
| --- | --- | --- |
| 0.5 | inside | 1.25 |
| 1.0 | inside | 2.50 |
| 2.0 | edge | 5.00 (peak) |
| 5.0 | outside | 2.00 |
| 10.0 | outside | 1.00 |

You can reproduce this table with a short script:

```python
import math
a, dBdt = 0.020, 0.50            # m, T/s
def E(r):
    enclosed_area = math.pi * min(r, a)**2   # only the region with B counts
    return enclosed_area * dBdt / (2*math.pi*r)
for r in [0.005, 0.01, 0.02, 0.05, 0.10]:
    print(f"r = {r*100:5.1f} cm  E = {E(r)*1e3:.2f} mV/m")
```

Notice the outside values: $E$ falls like $1/r$, but the circumference grows like $r$, so $E\cdot 2\pi r$ stays at $0.628\ \text{mV}$ for *every* loop that encloses the solenoid. The circulation depends on how much flux the loop encloses, not on the loop's shape or size.

---

### Worked Example 2: Two voltmeters, one pair of points

Now put the ring circuit from the diagram to work. Total EMF around the ring: $\varepsilon = 6.28\times10^{-4}\ \text{V}$.

**Step 1: Current.** The two resistors are in series around the loop, and the EMF is distributed along the ring rather than sitting at one spot. *Why:* the loop's total push is $\varepsilon$, and the total resistance is $300\ \Omega$:

$$
I = \frac{\varepsilon}{R_1+R_2} = \frac{6.28\times10^{-4}}{300} = 2.09\times10^{-6}\ \text{A}
$$

The current runs clockwise: A to B through $R_1$, then B back to A through $R_2$.

**Step 2: What V1 reads.** V1's leads plus $R_1$ form a loop containing no changing flux, so the ordinary loop rule holds in that loop. Therefore V1 reports the voltage across $R_1$:

$$
V_A - V_B = +IR_1 = +2.09\times10^{-4}\ \text{V} = +0.209\ \text{mV}
$$

*Sign:* current flows A to B through $R_1$, so A is the higher end.

**Step 3: What V2 reads.** Same reasoning for V2's loop with $R_2$. The current in $R_2$ flows B to A, so B is higher:

$$
V_A - V_B = -IR_2 = -4.19\times10^{-4}\ \text{V} = -0.419\ \text{mV}
$$

**Step 4: Check.** The difference between the readings is the EMF of the loop formed by the two meter paths:

$$
0.209 - (-0.419) = 0.628\ \text{mV} = \varepsilon\ \checkmark
$$

Two ideal meters on the same two points read $+0.209\ \text{mV}$ and $-0.419\ \text{mV}$. Neither is broken. The "voltage between A and B" simply has no single value.

---

### Faded Example 1: Different field rate, you finish

Same solenoid ($a = 2.0\ \text{cm}$), but now $dB/dt = 0.80\ \text{T/s}$. Find $E$ at $r = 3.0\ \text{cm}$.

Steps 1–2 are given. *Path:* circle of radius $0.030\ \text{m}$ around the axis. *Region:* $r > a$, so the enclosed flux is $B\pi a^2$, not $B\pi r^2$.

> [!question] Steps 3–4 (you do these)  
> Write the equation $E\,(2\pi r) = \pi a^2\,dB/dt$, solve for $E$, and substitute numbers. Then state which way $E$ circulates if $\vec B$ points out of the page and is increasing.

> [!check]- Answer & Why  
> $E = \dfrac{a^2}{2r}\dfrac{dB}{dt} = \dfrac{4.0\times10^{-4}}{2(0.030)}(0.80) = 6.67\times10^{-3}\times0.80 = 5.3\times10^{-3}\ \text{V/m}$. It circulates clockwise: the field is out of the page and rising, so the induced field must oppose that by pointing into the page inside the loop, which corresponds to clockwise circulation. The common error is using $\pi r^2$ for the flux. The disk outside radius $a$ holds no field, so $a$ sets the flux once $r > a$.

### Faded Example 2: Swap the resistors, you finish

Same ring and solenoid as Worked Example 2 ($\varepsilon = 0.628\ \text{mV}$), but now $R_1 = 300\ \Omega$ and $R_2 = 100\ \Omega$. Step 1 (find $I$) is given: $I = \varepsilon/400\ \Omega$.

> [!question] Remaining steps  
> Compute $I$, then the readings of V1 and V2 with signs (V1 on the $R_1$ side, V2 on the $R_2$ side). Check that they differ by $\varepsilon$.

> [!check]- Answer & Why  
> $I = 6.28\times10^{-4}/400 = 1.57\ \mu\text{A}$. V1 reads $+IR_1 = +0.471\ \text{mV}$. V2 reads $-IR_2 = -0.157\ \text{mV}$. Difference: $0.471 + 0.157 = 0.628\ \text{mV} = \varepsilon$. ✓ Each meter sees only the drop across the resistor on its own side. The two always differ by exactly the loop's EMF, however the resistance is split.

---

### First-Principles Mechanism & Misconceptions

#### Why the old rules break

For a charge-made field, the work per charge around any closed loop is zero. That is exactly why $V$ exists as a single number at each point. An induced field has closed field lines, so a charge carried once around a field line gains energy every lap:

$$
\text{work per charge per lap} = \oint \vec E\cdot d\vec l = \varepsilon \neq 0
$$

A field with nonzero circulation is **non-conservative**: its work around a closed path is not zero. For such a field, $\Delta V = -\int\vec E\cdot d\vec l$ depends on the path you integrate along. Two paths from A to B differ by exactly the circulation of the loop they form together, which is $-d\Phi_B/dt$ for the flux between them.

**Where the energy comes from:** by Lenz's law, the induced current opposes the change. Whatever agent is ramping up the solenoid field must do extra work against that opposition, and that work is what each lap of circulating charge collects.

#### Misconception 1: "No wire, no induced electric field"

**Predict.**

> [!question] Prediction  
> Remove the ring entirely. Leave only the rising solenoid field in vacuum. At $r = 5.0\ \text{cm}$, is the electric field zero or nonzero? Also: $B$ is essentially zero at that spot. Does that change your answer?

> [!check]- Answer & Why  
> $E \neq 0$: it is $2.0\ \text{mV/m}$, as computed in Worked Example 1, where no step referred to a wire. The law applies to any closed path, real or imaginary. $B \approx 0$ at the location doesn't matter, because the induced $E$ is tied to the *changing flux enclosed by the path*, not to the local value of $B$. A wire only provides a channel so the existing force $qE$ can produce a current. Real devices, such as the betatron particle accelerator, push electrons in vacuum using exactly this field.

**Repair:** the induced field is a property of space. A conductor reveals it, as a test charge would, but does not create it.

#### Misconception 2: "Voltage between two points is path-independent, always"

**Predict.**

> [!question] Prediction  
> In Worked Example 2, a third meter V3 takes a path from A to B that goes *through* the solenoid's interior. Would you expect V3 to match V1, match V2, or read something else?

> [!check]- Answer & Why  
> Something else, in general. Each meter's reading is the line integral of the field along its own route, and each route sweeps a different amount of flux between itself and its neighbors. A path through the interior splits the enclosed flux between the two sides. For example, if it passes along the axis in a symmetric setup, it separates the flux roughly evenly, so the reading falls between V1 and V2. Path-independence required $\oint \vec E\cdot d\vec l = 0$, and that no longer holds.

**Repair:** write "voltage between A and B *along this route*." When $d\Phi_B/dt = 0$ for all the loops you care about, the route doesn't matter and the old statement is safe again.

#### Boundary conditions: when you can still use the loop rule

1. **Loops with no changing flux through them:** the ordinary loop rule holds exactly. V1's loop and V2's loop above are examples.
2. **Loops that enclose changing flux:** treat the circulation as a source. Add the EMF $-d\Phi_B/dt$ as a battery-like term in the loop equation, remembering it is spread along the loop. (This is the equation $I = \varepsilon/(R_1+R_2)$ in Worked Example 2.)
3. **Negligible flux:** a circuit loop of area $1\ \text{cm}^2 = 10^{-4}\ \text{m}^2$ in a field changing at $0.50\ \text{T/s}$ picks up $0.05\ \text{mV}$, which is $10^{-5}$ of a 5 V supply. Ignore it.
4. **Flux sealed inside a component:** if the changing flux stays inside a sealed box with two terminals, any loop that goes *around* the outside of the box contains no changing flux. The loop rule then works in the outside circuit, with the box treated as one element that has some terminal voltage.

---

### Contrasting Cases

|  | **Case A: Battery + resistors, steady** | **Case B: Ring around rising solenoid** | **Case C: Ring around constant solenoid** |
| --- | --- | --- | --- |
| Changing flux in loop? | No | Yes, $0.50\ \text{T/s}$ through $\pi a^2$ | No |
| $\oint \vec E\cdot d\vec l$ | $0$ | $-\,6.28\times10^{-4}\ \text{V}$ (clockwise sense) | $0$ |
| Field lines | Start and end on charge | Closed circles | No induced field |
| Voltmeter on A, B | Same for any route | Depends on route (V1 $\neq$ V2) | Same for any route |
| Loop rule | Works | Works only with the EMF term, or for loops that exclude the flux | Works |

**Non-example (looks similar, isn't the same):** a ring placed around a rising solenoid, but the voltmeter leads are routed so that both meters' paths bundle together along the same side. Then the loop formed by V1's and V2's paths encloses no flux, and the two meters agree. Path dependence comes from the flux enclosed *between* the routes, not from the mere presence of a changing field somewhere nearby.

**Cases A and C show the same thing for different reasons:** in A the field is conservative by construction (charges), in C there is no change in flux. Only B has a circulating field.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A long solenoid has radius $a = 3.0\ \text{cm}$ and its field rises at $2.0\ \text{T/s}$. There is no wire anywhere. (a) Find $E$ at $r = 6.0\ \text{cm}$ from the axis. (b) Explain in a sentence why $E \neq 0$ there even though $B \approx 0$ at that point.

> [!check]- Answer & Why  
> (a) Apply the law to a circle of radius $r = 0.060\ \text{m}$: $E(2\pi r) = \pi a^2\,dB/dt$, so $E = \dfrac{a^2}{2r}\dfrac{dB}{dt} = \dfrac{9.0\times10^{-4}}{0.12}(2.0) = 1.5\times10^{-2}\ \text{V/m}$ (15 mV/m). (b) The induced $E$ is set by the changing flux *enclosed by a path through that point*, not by $B$ at the point. The changing field inside the solenoid is the source. The wire is not needed, because the law applies to any closed path.

> [!question] 2. Discrimination  
> Two ideal voltmeters are attached to the same two points of a ring and routed on opposite sides of a solenoid. In which of these can they legitimately disagree? (i) The solenoid current is held constant. (ii) The solenoid current is ramping steadily. (iii) The ring carries a steady current from a battery and there is no solenoid.

> [!check]- Answer & Why  
> Only (ii). The two meter paths together form a loop around the solenoid, and their readings differ by $-d\Phi_B/dt$ through that loop. In (i) and (iii) $d\Phi_B/dt = 0$, so $\oint \vec E\cdot d\vec l = 0$ for every loop and the readings agree.

> [!question] 3. Novel transfer  
> Take the ring around the same solenoid as Worked Example 1 ($a = 2.0\ \text{cm}$, $dB/dt = 0.50\ \text{T/s}$), but with only a single resistor $R = 50\ \Omega$ in an otherwise zero-resistance wire. V1 is attached directly across the resistor's two ends. V2 is attached to the same two ends but its leads run along the wire the long way around the ring. What do V1 and V2 read?

> [!check]- Answer & Why  
> $\varepsilon = 0.628\ \text{mV}$, so $I = 0.628\times10^{-3}/50 = 12.6\ \mu\text{A}$. V1 sees only the resistor: $IR = 0.628\ \text{mV}$. V2's route follows a perfect wire, where there is no drop, so it reads $0$. Check: the readings differ by $0.628\ \text{mV} = \varepsilon$. ✓ The whole EMF appears across the one resistor, while the same two points, measured along the wire, show nothing.

> [!question] 4. Spiral link (voltage as energy per charge, and the loop rule)  
> An electron in vacuum circulates once around the $r = 5.0\ \text{cm}$ circle of Worked Example 1. (a) How much energy does it gain per lap, in eV and in joules? (b) A classmate says "work around a closed loop must be zero, because $V$ is a single-valued function". Which assumption fails here? (c) Where does the energy come from?

> [!check]- Answer & Why  
> (a) Energy per lap $= e\varepsilon = e\times 6.28\times10^{-4}\ \text{V} = 6.28\times10^{-4}\ \text{eV}$, which is $1.0\times10^{-22}\ \text{J}$. Cross-check with force times distance: $(3.2\times10^{-22}\ \text{N})(0.314\ \text{m}) = 1.0\times10^{-22}\ \text{J}$. ✓ (b) A single-valued $V$ exists only for conservative fields, where $\oint\vec E\cdot d\vec l = 0$. The induced field is non-conservative. (c) From whatever agent is ramping the solenoid's field. By Lenz's law, any current that the induced field drives opposes the change, so the agent must supply extra work to keep the field rising.

---

### Retention Anchors

**Primitives**

- $\oint \vec E\cdot d\vec l = -\dfrac{d\Phi_B}{dt}$ holds for any closed path fixed in space, wire or no wire.
- Inside a solenoid: $E = \dfrac{r}{2}\dfrac{dB}{dt}$. Outside: $E = \dfrac{a^2}{2r}\dfrac{dB}{dt}$. The peak is at $r = a$.
- A non-conservative field has nonzero work around a closed loop, so it has no single-valued $V$.
- Two voltmeter readings on the same points differ by the EMF of the loop their paths form.

**Causal edges**

- Changing $B$ inside, then closed circular $\vec E$ everywhere around, then force $q\vec E$ on any charge there, then current if a conductor is present.
- Flux enclosed *between* two routes determines how much their readings differ.
- Energy for the circulating charges comes from whatever agent changes the field (Lenz's law).

**Refuted misconceptions**

- ❌ "No wire, no induced field." ✅ The field exists in vacuum. A wire only lets charges respond.
- ❌ "$V_A - V_B$ is path-independent." ✅ Only when no changing flux lies between the routes. Otherwise, name the route.

**Boundary:** the lumped loop rule stays valid for loops with no changing flux through them, or when the circulation is included as an EMF term. The next unit (ch05.it05) examines what happens when a coil's own changing flux matters inside a circuit.
