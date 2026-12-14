## Current: Charge in Motion

### Advance Organizer

So far, charges have mostly **sat still**. In *electrostatic equilibrium* (all charge rearrangement finished), the electric field inside a conductor is zero. This unit asks what happens when something keeps that equilibrium from being reached, so charge keeps moving. This is the starting point for every circuit in this chapter.

Three refreshers:

- **Rate of change:** $\frac{dq}{dt}$ is how fast a quantity $q$ changes at one instant, which is the slope of the tangent on a $q$-$t$ graph.
- **Conductors:** A metal has **mobile** electrons that can travel through it, while the positive metal ions (atoms missing an electron) stay fixed in place.
- **Equilibrium:** If a field exists inside a conductor, it pushes the mobile electrons, so they can only be at rest overall when that field is zero.

Charge is still **conserved** (never created or destroyed) and comes in multiples of $e = 1.60\times10^{-19}$ C.

> [!question] Entry Prediction  
> A lamp is wired to a battery with 2 m of copper wire between the switch and the bulb. You close the switch.
>
> 1. About how long does an electron starting at the switch take to reach the bulb: nanoseconds, seconds, or hours?
> 2. Is the flow of charge leaving the bulb smaller than, equal to, or larger than the flow entering it?
>
> Write down both answers and one reason before opening.

> [!check]- Answer & Why
>
> 1. **Hours.** The electrons creep forward very slowly. The lamp still responds almost at once, because electrons *already inside the bulb* start moving almost at once.
> 2. **Equal**, once the flow is steady. The bulb receives energy from the circuit but does not destroy or store up charge.
>
> If you guessed differently, that is useful: you have found the exact idea this unit will repair.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scene, counting at a gate

Picture a copper wire. Slice it straight across with an imaginary flat surface. That slice is called a **cross-section**. Now stand there like a gatekeeper and count the charge that passes through.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" style="max-width:100%;height:auto">  
<title>Counting charge through one cross-section (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="`#111111`">Counting charge through one cross-section (svg_diagram)</text>  
<rect x="60" y="80" width="520" height="80" fill="`#f6d7b0`" stroke="`#92400e`" />  
<rect x="320" y="80" width="110" height="80" fill="`#bfdbfe`" opacity="0.8" />  
<ellipse cx="320" cy="120" rx="14" ry="40" fill="none" stroke="`#111111`" stroke-width="2" stroke-dasharray="5 4" />  
<g fill="`#1d4ed8`"><circle cx="110" cy="105" r="8" /><circle cx="190" cy="138" r="8" /><circle cx="260" cy="103" r="8" /><circle cx="355" cy="102" r="8" /><circle cx="400" cy="140" r="8" /><circle cx="490" cy="110" r="8" /><circle cx="540" cy="140" r="8" /></g>  
<g stroke="`#ffffff`" stroke-width="2"><path d="M106,105h8M186,138h8M256,103h8M351,102h8M396,140h8M486,110h8M536,140h8" /></g>  
<line x1="345" y1="122" x2="300" y2="122" stroke="`#1d4ed8`" stroke-width="3" marker-end="url(#ah-blue)" />  
<text x="320" y="68" text-anchor="middle" font-size="13" fill="`#111111`">cross-section, area A</text>  
<path d="M320,170 v8 h110 v-8" fill="none" stroke="`#111111`" />  
<text x="375" y="195" text-anchor="middle" font-size="13" fill="`#111111`">length v_d Δt</text>  
<line x1="80" y1="50" x2="190" y2="50" stroke="`#15803d`" stroke-width="3" marker-end="url(#ah-green)" />  
<text x="135" y="42" text-anchor="middle" font-size="13" fill="`#15803d`">field E</text>  
<line x1="450" y1="50" x2="560" y2="50" stroke="`#b91c1c`" stroke-width="3" marker-end="url(#ah-red)" />  
<text x="505" y="42" text-anchor="middle" font-size="13" fill="`#b91c1c`">conventional current I</text>  
<text x="60" y="180" font-size="12" fill="`#111111`">higher V</text>  
<text x="580" y="180" text-anchor="end" font-size="12" fill="`#111111`">lower V</text>  
<text x="320" y="230" text-anchor="middle" font-size="13" fill="`#1d4ed8`">Blue: mobile electrons, drifting LEFT (against E)</text>  
<text x="320" y="252" text-anchor="middle" font-size="12" fill="`#111111`">Shaded electrons are the ones that cross the dashed surface during time Δt</text>  
</svg>

**Worked Example A: count to current.** In 4.0 s, $2.5\times10^{19}$ electrons cross the slice, all moving left.

1. **Turn the count into charge**, because the gate measures coulombs: $|q| = Ne = (2.5\times10^{19})(1.60\times10^{-19}) = 4.0$ C.
2. **Divide by time**, because we want charge *per second*: $4.0\text{ C}/4.0\text{ s} = 1.0$ C/s.
3. **Name the unit:** 1 C/s is **1 ampere (A)**. The flow is $1.0$ A.
4. **State the direction:** By convention, we report the direction *positive* charge would move to produce the same transfer. Negative charge going left is equivalent to positive charge going right, so the current points **right**.

#### Step 2: From average rate to instantaneous rate

The flow need not be steady. Suppose the total charge that has passed the gate is $q(t) = 0.50\,t^2$ (in coulombs, with $t$ in seconds). Watch the average rate near $t = 2$ s:

| Time window | $\Delta q / \Delta t$ |
| --- | --- |
| 2 s to 3 s | 2.5 A |
| 2 s to 2.1 s | 2.05 A |
| 2 s to 2.01 s | 2.005 A |
| shrinking to zero | **2.0 A** |

This limit is the **electric current**:

$$
I = \frac{dq}{dt}
$$

Here $I = \frac{d}{dt}(0.50t^2) = 1.0\,t$, so $I(2) = 2.0$ A. Running it backwards, the charge that passes between two times is the area under the $I$-$t$ graph:

$$
\Delta q = \int_{t_1}^{t_2} I\,dt
$$

**Conventional current direction** is the direction of net positive charge flow. It is opposite to the motion of electrons. The convention was fixed before anyone knew that the moving charges in metals are negative, and it still works consistently.

#### Step 3: How fast are the electrons moving?

Even with no battery, mobile electrons in copper dart about at roughly $10^6$ m/s, but in random directions. As many cross the slice leftward as rightward, so the net flow is zero.

A field adds a small shared bias on top of that random motion. This average velocity of the whole crowd is the **drift velocity**, and $v_d$ is its size.

To connect $v_d$ to current, use the shaded slab in the diagram. Let $n$ be the number of mobile carriers per cubic metre, and $|q|$ the size of each one's charge.

| Step | Quantity | Why |
| --- | --- | --- |
| Distance drifted in $\Delta t$ | $v_d\,\Delta t$ | speed × time |
| Volume that empties through the slice | $A\,v_d\,\Delta t$ | area × length |
| Carriers in that volume | $n A v_d \Delta t$ | density × volume |
| Charge crossing | $\Delta q = n\lvert q\rvert A v_d \Delta t$ | each carries $\lvert q\rvert$ |
| Current | $I = n\lvert q\rvert A v_d$ | divide by $\Delta t$ |

#### Step 4: Crowding of the flow

The same 1 A squeezed through a thinner wire is more concentrated. **Current density** $J$ is current per unit cross-sectional area (units A/m²). For flow spread evenly and straight through the slice:

$$
J = \frac{I}{A} = n|q|v_d
$$

As a vector, $\vec J = nq\vec v_d$, where $\vec v_d$ is the drift velocity and $q$ keeps its sign. For electrons, $q$ is negative and $\vec v_d$ points against $\vec E$, so $\vec J$ points **along** $\vec E$. If the flow is uneven over the surface, add it up patch by patch, just as with flux:

$$
I = \int \vec J\cdot d\vec A
$$

#### Worked Example B: the real drift speed

A copper wire with $A = 1.0$ mm² carries 1.0 A. Copper has $n = 8.5\times10^{28}$ mobile electrons per m³. Find $v_d$ and the time to drift 1.0 m.

1. **Convert the area**, so units agree: $1.0\text{ mm}^2 = 1.0\times10^{-6}\text{ m}^2$.
2. **Find $J$**, which removes the wire's thickness from the problem: $J = 1.0/(1.0\times10^{-6}) = 1.0\times10^{6}$ A/m².
3. **Solve $J = nev_d$ for $v_d$:** $v_d = \dfrac{1.0\times10^6}{(8.5\times10^{28})(1.60\times10^{-19})} = 7.4\times10^{-5}$ m/s.
4. **Find the travel time:** $t = 1.0/(7.4\times10^{-5}) \approx 1.4\times10^4$ s, which is almost **4 hours**.

The drift is under a tenth of a millimetre per second. The current is still large because $n$ is enormous.

#### Faded Example

> [!question] Your turn  
> A copper wire with $A = 2.5$ mm² carries 3.0 A toward the **east**. Use $n = 8.5\times10^{28}$ m⁻³.
>
> 1. $A$ in m² = ______
> 2. $J = I/A$ = ______
> 3. $v_d = J/(ne)$ = ______
> 4. Time to drift 0.50 m = ______
> 5. The electrons drift toward the ______ and the field inside points ______.

> [!check]- Answer & Why
>
> 1. $2.5\times10^{-6}$ m², since $1\text{ mm}^2 = (10^{-3}\text{ m})^2$.
> 2. $1.2\times10^{6}$ A/m², the charge per second through each square metre.
> 3. $v_d = 1.2\times10^6 / 1.36\times10^{10} = 8.8\times10^{-5}$ m/s.
> 4. About $5.7\times10^3$ s, roughly 1.6 hours.
> 5. Electrons drift **west** and the field points **east**. Electrons are negative, so the force $\vec F = q\vec E$ on them is opposite to $\vec E$.

---

### First-Principles Mechanism & Misconceptions

#### Why the charge drifts instead of speeding up forever

The field pushes each electron with force $eE$, opposite to the field. The electron accelerates briefly, then collides with the vibrating ion lattice and has its direction scrambled. It is pushed again, and collides again. The repeated push and reset give a small **steady average** velocity, not ever-increasing speed.

#### Why the field appears along the whole wire so quickly

A battery holds its two terminals at different potentials. When the switch closes, a change in the electric field spreads along and around the wire at a sizeable fraction of the speed of light. As it passes, tiny amounts of charge shift on the wire's **surface** until they shape a field that runs along the inside of the wire, following its bends.

```mermaid
flowchart LR
    A[Switch closes] --> B[Field change spreads along wire<br/>near light speed]
    B --> C[Small surface charges rearrange]
    C --> D[Nonzero E inside wire, everywhere along it]
    D --> E[All mobile electrons begin drifting<br/>almost together]
    E --> F[Current at switch, bulb and return wire]
```

For 2 m of wire this takes on the order of 10 ns. (An old-style filament bulb then needs a further fraction of a second to heat up and glow.)

#### Boundary conditions: when does each statement hold?

- **A current-carrying conductor is NOT in electrostatic equilibrium.** So "$E = 0$ inside a conductor" does not apply to it. In an ordinary wire carrying current, $E \neq 0$ inside. (A *superconductor* is a special exception: it can keep a current going with no field.)
- **Same current at every cross-section** holds for a single unbranched path when charge is not building up anywhere (a *steady* current).
- **It fails where charge accumulates.** A wire feeding a capacitor plate delivers charge that stays on the plate: $\frac{dQ}{dt} = I$ in, with no charge crossing the gap.
- **$I = n|q|Av_d$** assumes one kind of carrier and a uniform drift across the area. With several kinds, add their contributions.

#### Misconception 1: "Current is used up in the bulb"

**Predict.** Put an ammeter (a meter that reads current) just before the bulb and another just after. If the first reads 1.00 A, what does the second read?

**Refute.** It reads 1.00 A. Suppose it read 0.90 A instead. Then 0.10 C would pile up in the bulb every second, reaching 1 C in 10 s. The field 1 cm from a 1 C point charge is about $9\times10^{13}$ N/C. A pile-up like that would push back on incoming charge long before it could grow so large.

**Repair.** **Charge** passes through. **Energy** is what gets transferred: each coulomb leaves the bulb at a lower potential than it entered, and that lost potential energy becomes heat and light.

#### Misconception 2: "Electrons race from the switch to the bulb"

**Predict.** Does the bulb wait for electrons from the switch to arrive?

**Refute.** Worked Example B gave hours per metre at typical values. The bulb responds far sooner than that.

**Repair.** The wire is **already full** of mobile electrons. The *field change* travels fast, while each *electron* drifts slowly. Think of a tube packed with marbles: push one in and another leaves the far end almost at once. The analogy is limited, because marbles push by touching, whereas wire electrons are driven by the field set up along the wire.

---

### Contrasting Cases

A thick copper wire is joined end to end with a thin one, carrying a steady 2.0 A.

| Quantity | Thick part ($A = 4.0$ mm²) | Thin part ($A = 0.50$ mm²) |
| --- | --- | --- |
| $I$ | 2.0 A | 2.0 A |
| $J = I/A$ | $5.0\times10^5$ A/m² | $4.0\times10^6$ A/m² |
| $v_d = J/(ne)$ | $3.7\times10^{-5}$ m/s | $2.9\times10^{-4}$ m/s |

**What stays the same:** $I$, because charge is conserved and none accumulates. **What changes:** $J$ and $v_d$, both 8 times larger where the area is 8 times smaller.

| Situation | Are charges moving? | Net current? | Why |
| --- | --- | --- | --- |
| Copper wire across a battery | Yes | **Yes** | Random motion plus a shared drift |
| Salt water between battery terminals | Yes, both ion types | **Yes** | $+$ ions one way and $-$ ions the other **add** |
| Beam of protons in a vacuum | Yes | **Yes** | A current needs moving charge, not a wire |
| **Non-example:** unconnected copper wire | Yes, about $10^6$ m/s | **No** | Random motions cancel, so $v_d = 0$ |

---

### Exit Check (Unassisted Production)

Close the material above and answer in writing before opening each key.

> [!question] 1. Mechanism recall  
> Electrons drift at under 1 mm/s, yet a lamp responds almost instantly. Explain the causal chain. Also state whether $E$ inside the connecting wire is zero.

> [!check]- Answer & Why  
> Closing the switch sends a field change along the wire at a sizeable fraction of light speed. Surface charges rearrange and set up a field inside the whole wire. Mobile electrons **everywhere**, including those already in the bulb, start drifting almost together.
>
> $E$ is **not zero**. Charge is continually moving, so the wire is not in electrostatic equilibrium.

> [!question] 2. Discrimination  
> A wire's radius narrows to **half** along a single path carrying a steady current. By what factor does each of $I$, $J$ and $v_d$ change in the narrow part (same metal)?

> [!check]- Answer & Why
>
> - $I$: factor **1**. No charge builds up, so the same charge per second crosses every slice.
> - $J$: factor **4**. Area goes as radius squared, so it drops to one quarter, and $J = I/A$.
> - $v_d$: factor **4**. With $n$ and $e$ unchanged, $v_d$ is proportional to $J$.
>
> A factor of 2 means you scaled by radius instead of area.

> [!question] 3. Novel transfer: two carriers  
> In a tube of salt water with $A = 4.0$ cm², each second $2.0\times10^{18}$ positive ions cross a slice moving right and $3.0\times10^{18}$ negative ions cross it moving left. Each ion has charge of size $e$. Find $I$, its direction, and $J$.

> [!check]- Answer & Why  
> Negative charge moving left is equivalent to positive charge moving right, so the contributions **add**:
>
> $$
> I = (2.0+3.0)\times10^{18}\times1.60\times10^{-19} = 0.80\text{ A, to the right}
> $$
>
>
>
> $$
> J = \frac{0.80}{4.0\times10^{-4}} = 2.0\times10^{3}\text{ A/m}^2
> $$
>
> Subtracting the two counts would treat opposite charges moving in opposite directions as cancelling. They do not.

> [!question] 4. Novel transfer: changing current  
> A current is $I(t) = (3.0\text{ mA})\,e^{-t/(2.0\text{ s})}$. How much charge crosses a slice from $t = 0$ to $t = 2.0$ s? Why is $I(0)\times 2.0$ s wrong?

> [!check]- Answer & Why
>
> $$
> \Delta q = \int_0^{2} (3.0\times10^{-3})e^{-t/2}\,dt = (3.0\times10^{-3})(2.0)(1-e^{-1}) \approx 3.8\times10^{-3}\text{ C}
> $$
>
> $I(0)\times2.0$ s gives $6.0$ mC, which assumes the current stays at its starting value. It actually falls, so you must add up $I\,dt$ over time.

> [!question] 5. Spiral link: grounding  
> An isolated metal sphere holds $+8.0$ nC. You connect it to ground with a wire, and it becomes neutral in $2.0\ \mu$s. Find (a) the average current, (b) the direction of electron flow and of conventional current, (c) $E$ in the wire during and after, and (d) where the sphere's "positive charge" went in terms of conservation.

> [!check]- Answer & Why
>
> - (a) $I_{avg} = |\Delta q|/\Delta t = 8.0\times10^{-9}/2.0\times10^{-6} = 4.0$ mA.
> - (b) Electrons flow **from ground to sphere**. Conventional current points **from sphere to ground**.
> - (c) $E \neq 0$ while charge is flowing. $E = 0$ once equilibrium is restored.
> - (d) Nothing was destroyed. About $5.0\times10^{10}$ electrons arrived and balanced the sphere's excess positive charge. The ground lost those electrons, so the total charge of sphere plus ground is unchanged.

---

### Retention Anchors

**Primitives**

- **Current:** $I = dq/dt$, in amperes (C/s). Charge passed is $\int I\,dt$.
- **Conventional current:** the direction positive charge would flow, opposite to electron drift.
- **Drift velocity:** the small average velocity on top of fast random motion. $I = n|q|Av_d$.
- **Current density:** $J = I/A$ (uniform flow), $\vec J = nq\vec v_d$, and $I = \int\vec J\cdot d\vec A$.

**Causal edges**

- Potential difference → surface charges arrange → $E$ inside the wire → drift → current.
- Conservation of charge + no accumulation → same $I$ at every slice of one path.
- Smaller area at the same $I$ → larger $J$ → faster drift.

**Refuted**

- ~~Current is used up in a bulb.~~ Energy is transferred, while charge passes through.
- ~~Electrons race from switch to bulb.~~ The field change is fast, while the electrons are slow.
- ~~$E = 0$ in every conductor.~~ That holds in electrostatic equilibrium, not in an ordinary current-carrying wire.
