## Chapter 5 Synthesis: Induction, Inductance & RL/LC Transients

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Conductor moves: magnetic force v x B pushes charges"] --> C["EMF"]
    B["B changes in time: circling E field appears"] --> C
    F["Flux through a loop changes: size is N times dPhi/dt"] --> C
    Z["Energy conservation"] --> D["Lenz: effects oppose the change"]
    D --> C
    C --> G{"Closed conducting path?"}
    G -->|No| H["EMF but no sustained current"]
    G -->|Yes| I["Current, leading to heat and drag"]
    J["A coil's current changes"] --> F
    F --> K["Same coil: v = L di/dt"]
    F --> M["Neighbor coil: v = M di/dt"]
    K --> N["Energy stored in field: half L i squared"]
    N --> O["Coil + resistor: RL transient, tau = L/R"]
    N --> P["Coil + capacitor: LC oscillation"]
    P --> Q["Add resistance: decaying swing, or no swing"]
```

**The one-sentence story:** a change produces an EMF, the EMF pushes back against that change, and when the changing thing is a coil's own current, this pushback gives circuits a kind of "inertia."

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| Flux $\Phi$ vs. rate $d\Phi/dt$ | You ask how much field passes through the loop | You ask for the EMF | Assuming maximum flux means maximum EMF |
| Motional EMF vs. induced $\vec E$ field | A conductor moves through a magnetic field | The loop is at rest and $\vec B$ changes | Using $B\ell v$ when nothing moves |
| Opposing the field vs. opposing the change | Flux is growing (the two happen to agree) | Flux is shrinking (induced field points *along* the original) | Always drawing $\vec B_{ind}$ against $\vec B$ |
| EMF vs. current | The path is open or closed | The path is closed, so current can be sustained | "No current, so no EMF" |
| Simple loop rule vs. Faraday's law | No changing flux threads the loop (or it is included as an EMF term) | Changing flux is enclosed | Expecting one unique $V_A-V_B$ for every route |
| Self-inductance $L$ vs. mutual inductance $M$ | A coil responds to its own current | A coil responds to another coil's current | Using the wrong current in $di/dt$ |
| Resistor vs. inductor | Voltage depends on current: $v=Ri$ | Voltage depends on *change* in current: $v=L\,di/dt$ | "Steady current means a voltage across an ideal coil" |
| RL transient vs. LC oscillation | One energy store (coil) drains through $R$ | Two stores (coil and capacitor) trade energy | Using $\tau=L/R$ as an oscillation period |
| Current decay vs. ringing amplitude decay | RL: current $\propto e^{-Rt/L}$ | Lightly damped RLC: amplitude $\propto e^{-Rt/2L}$ | Dropping or adding the factor of 2 |
| Weak opposition vs. near cancellation | Change is slow and the loop is resistive, so the induced field is small | Change is fast or resistance is very low, so the induced field can nearly cancel the change | Assuming the induced field is *always* tiny |

### Interleaved Practice Set

> [!question] Problem 1: The rod and the switch  
> Two horizontal rails, $0.40\ \text{m}$ apart, are joined at the **left** end by a $2.0\ \Omega$ resistor and a closed switch. A rod slides **right** at a steady $3.0\ \text{m/s}$. A uniform $0.50\ \text{T}$ field points **into the page**. Ignore friction and other resistance.
>
> (a) Find the current and its direction.  
> (b) What force keeps the speed steady, and does the energy balance?  
> (c) The switch is opened. What happens to the EMF, current and force?

> [!check]- Answer & Why  
> **(a)** $\mathcal{E}=B\ell v=(0.50)(0.40)(3.0)=0.60\ \text{V}$, so $I=\mathcal{E}/R=0.30\ \text{A}$.  
> The into-page flux is growing, so the induced field points out of the page. The current is therefore **counterclockwise** (up through the rod). Check: $\vec v\times\vec B$ also points up the rod.
>
> **(b)** $F=I\ell B=(0.30)(0.40)(0.50)=0.060\ \text{N}$, applied to the right.  
> Mechanical power in is $Fv=0.18\ \text{W}$. Heating is $I^2R=0.18\ \text{W}$. They match.
>
> **(c)** The EMF stays $0.60\ \text{V}$. The current and magnetic drag drop to zero, so no applied force is needed.

> [!question] Problem 2: Two honest voltmeters  
> A ring made of a $100\ \Omega$ resistor and a $200\ \Omega$ resistor surrounds a long solenoid. The resistors join at points A and B. The solenoid's changing current produces a steady $0.90\ \text{V}$ EMF around the ring.
>
> One voltmeter has its leads running alongside the $100\ \Omega$ side. A second has its leads alongside the $200\ \Omega$ side. Both connect their red lead to A and black lead to B. The current flows from A to B through the $100\ \Omega$ resistor. What does each read?

> [!check]- Answer & Why  
> $I=0.90/300=3.0\ \text{mA}$.
>
> - **Meter beside $100\ \Omega$:** $+IR=+0.30\ \text{V}$.
> - **Meter beside $200\ \Omega$:** the current runs from B to A on this side, so it reads $-0.60\ \text{V}$.
>
> Neither meter is broken. The readings differ by $0.90\ \text{V}$, the EMF of the loop formed by the two routes, which encloses the changing flux. Here "the potential difference between A and B" is incomplete until you name the route.

> [!question] Problem 3: Taming the kick  
> A $12\ \text{V}$ supply drives a coil ($L=0.20\ \text{H}$, internal resistance $4.0\ \Omega$) through a switch on the low side. Across the coil is a path containing an ideal diode, correctly oriented, in series with a $16\ \Omega$ resistor. The switch has been closed a long time and is then opened.
>
> Find: (a) the current just after opening, (b) the new time constant, (c) the voltage across the switch just after opening, and (d) the heat produced in the $16\ \Omega$ resistor.

> [!check]- Answer & Why  
> **(a)** Before opening, $I_0=12/4.0=3.0\ \text{A}$. The coil current cannot jump, so it is still $3.0\ \text{A}$.
>
> **(b)** The loop around the coil now has $4+16=20\ \Omega$, so $\tau=0.20/20=10\ \text{ms}$. (While charging it was $50\ \text{ms}$.)
>
> **(c)** The $16\ \Omega$ resistor has $(3.0)(16)=48\ \text{V}$ across it. The switch sees supply plus kick: $12+48=60\ \text{V}$.
>
> **(d)** Stored energy is $\tfrac12(0.20)(3.0)^2=0.90\ \text{J}$. The external resistor takes $16/20$ of it, which is $0.72\ \text{J}$.
>
> **The trade-off:** more resistance empties the coil faster but puts more voltage on the switch.

> [!question] Problem 4: The eavesdropping coil  
> A $100\ \mu\text{F}$ capacitor charged to $10\ \text{V}$ is connected across a $10\ \text{mH}$ coil. Resistance is negligible at first. A second, open-circuit coil sits nearby with $M=2.0\ \text{mH}$.
>
> (a) Find $\omega_0$ and the peak current.  
> (b) Find the peak voltage across the second coil. What is the capacitor doing at that instant?  
> (c) How much series resistance would stop the first circuit from oscillating?

> [!check]- Answer & Why  
> **(a)** $\omega_0=1/\sqrt{LC}=1000\ \text{rad/s}$. Energy conservation gives $\tfrac12CV^2=\tfrac12LI^2$, so $I_{\max}=1.0\ \text{A}$.
>
> **(b)** $(di/dt)_{\max}=V_0/L=1000\ \text{A/s}$, so $v_2=M\,di/dt=2.0\ \text{V}$.  
> This happens when the capacitor is **fully charged** and the current is momentarily zero. The second coil responds to how fast the current changes, not how large it is.
>
> **(c)** $R\ge 2\sqrt{L/C}=20\ \Omega$.

### Novel Transfer Challenge

> [!question] The traffic light that notices a parked car  
> A wire loop buried in the road has $L=100\ \mu\text{H}$ and is connected to a $0.10\ \mu\text{F}$ capacitor. An electronic driver replaces lost energy so the circuit keeps oscillating. When a car stops above the loop, currents are induced in its metal underside. Assume this eddy-current effect dominates any magnetic effect of the steel, and that it lowers $L$ by $4\%$.
>
> (a) Why can the loop detect a car that is **not moving**?  
> (b) Why does $L$ go down?  
> (c) Find the frequency before and after.  
> (d) What happens to the power the driver must supply?

> [!check]- Answer & Why  
> **(a)** The car need not move because the loop's *current* is always changing. That makes a changing magnetic field, which induces an electric field in the car's metal. Metal gives charges a path to flow.
>
> **(b)** By Lenz's law, the eddy currents create a field opposing the change in the loop's field. The loop now gets **less flux linkage per amp**, and that ratio is $L$. At this fast rate of change, the opposing effect can be noticeable.
>
> **(c)** $f=\dfrac{1}{2\pi\sqrt{LC}}$.  
> Before: $f\approx 50.3\ \text{kHz}$.  
> After ($L=96\ \mu\text{H}$): $f\approx 51.4\ \text{kHz}$, a rise of about $2\%$. The electronics detect this shift.
>
> **(d)** It goes **up**, for the same oscillation amplitude. The eddy currents heat the car's metal, and that energy comes from the LC circuit. To the loop, it looks like added resistance.
>
> **The chain:** changing current → induced $\vec E$ field → eddy currents → Lenz opposition → smaller $L$ → higher $\omega_0$, plus extra damping.
