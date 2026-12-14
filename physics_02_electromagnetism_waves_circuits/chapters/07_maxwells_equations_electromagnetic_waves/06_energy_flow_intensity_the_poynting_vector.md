## Energy Flow: Intensity & the Poynting Vector

### Advance Organizer

**Goal.** Given electric and magnetic fields, or a source of known power, find:

- where the energy is going,
- how much crosses a surface each second,
- how hard light pushes on what it hits.

**When this procedure applies.** Use it for light and radio waves, and for any circuit or component where you know $\vec E$ and $\vec B$ in the surrounding space.

**Prerequisite refreshers**

- **Field energy (ch02.it06):** an electric field stores $u_E=\tfrac12\varepsilon_0E^2$ joules in each cubic metre.
- **Magnetic energy (ch05.it05):** a magnetic field stores $u_B=B^2/2\mu_0$ joules per cubic metre.
- **RMS (ch06.it01):** for a sinusoid with peak $E_0$, the root-mean-square value is $E_{rms}=E_0/\sqrt2$.
- **Light (ch07.it04):** in an electromagnetic wave in vacuum, $\vec E\perp\vec B$, both are perpendicular to the travel direction, they rise and fall in step, and $E=cB$ with $c=1/\sqrt{\mu_0\varepsilon_0}$.

**Four new ideas**

| Idea | Plain meaning | Unit |
| --- | --- | --- |
| Poynting vector $\vec S$ | Direction of energy flow, and power crossing each square metre right now | W/m² |
| Intensity $I$ | Size of $\vec S$ averaged over whole cycles | W/m² |
| Radiation pressure | Push per square metre from a wave | Pa = N/m² |
| Inverse-square spreading | The same power shared over a growing sphere | $I\propto 1/r^2$ |

In this unit, $I$ means **intensity** in wave problems and **current** in circuit problems. Each problem says which.

```mermaid
flowchart TD
    A["What is given?"] --> B["Fields E and B"]
    A --> C["Source power P"]
    B --> D["S = E cross B / mu0 (direction and size)"]
    C --> E["Point source, all directions equal: I = P / 4 pi r^2"]
    D --> F["Sinusoidal wave: average over a cycle to get I"]
    E --> F
    F --> G["Power on a surface: I A cos theta"]
    F --> H["Head-on push: I/c absorbed, 2I/c reflected"]
    D --> I["Circuit: add up S over a surface, compare with VI"]
```

> [!question] Entry Prediction  
> Commit to an answer for both before reading on.
>
> 1. A light wave's electric field amplitude is doubled. By what factor does the power hitting a panel change?
> 2. A battery lights a lamp through two long wires. Does the energy travel to the lamp **inside** the metal, carried by the moving electrons, or somewhere else?

> [!check]- Answer & Why
>
> 1. **Factor of 4.** Field energy depends on $E^2$ and $B^2$, and both fields double together. "Twice the field, twice the power" is the common error.
> 2. **Through the space around the wires**, in the electric and magnetic fields. The electrons drift far too slowly to deliver it: in a $1\ \text{mm}^2$ copper wire carrying 1 A, they move about $0.07$ mm/s and would need roughly 11 hours to travel 3 m. The lamp lights almost at once. Worked Example B shows where the energy goes.

### Conceptual Why + Worked Example

#### Step 1: Count the energy that crosses a window

Picture a wave moving to the right toward an open window of area $A$. In a time $\Delta t$, the wave advances a distance $c\,\Delta t$. So all the energy in a box of volume $A\,c\,\Delta t$ passes through the window.

If each cubic metre holds energy $u$, the power per square metre is

$$
S=\frac{u\,(A\,c\,\Delta t)}{A\,\Delta t}=uc
$$

For a wave, $B=E/c$ and $c^2=1/\mu_0\varepsilon_0$, so the magnetic share is

$$
u_B=\frac{B^2}{2\mu_0}=\frac{E^2}{2\mu_0c^2}=\tfrac12\varepsilon_0E^2=u_E
$$

The two fields carry **equal halves**. Therefore $u=\varepsilon_0E^2$ and $S=\varepsilon_0cE^2$. Using $E=cB$, this is the same as $S=EB/\mu_0$.

The direction of travel is the direction of $\vec E\times\vec B$. Size and direction combine into the **Poynting vector**:

$$
\boxed{\vec S=\frac{1}{\mu_0}\,\vec E\times\vec B}
$$

**Unit check:** $E$ is in V/m and $B/\mu_0$ is in A/m. Their product is $\text{V·A/m}^2=\text{W/m}^2$. ✔

The power through a surface is the flux of $\vec S$ (flux means "how much goes through", added patch by patch):

$$
P=\int\vec S\cdot d\vec A
$$

#### Step 2: Average over a cycle

Visible light oscillates about $10^{14}$ times each second, so a panel responds only to the average. Take $E=E_0\sin(kx-\omega t)$.

The average of $\sin^2$ over a full cycle is $\tfrac12$. The reason: $\sin^2+\cos^2=1$, and $\cos^2$ is the same curve shifted by a quarter cycle, so the two have equal averages.

$$
\boxed{I=\langle S\rangle=\tfrac12\varepsilon_0cE_0^2=\varepsilon_0cE_{rms}^2=\frac{E_{rms}^2}{\mu_0c}}
$$

Here $\mu_0c\approx 377\ \Omega$. The angle brackets $\langle\ \rangle$ mean "time average".

**Run it** to test the "intensity is proportional to amplitude" idea:

```python
import math
eps0, c = 8.854e-12, 2.998e8

def intensity(E0, N=10000):
    total = 0.0
    for n in range(N):                      # N instants across one cycle
        E = E0 * math.sin(2 * math.pi * n / N)
        total += eps0 * c * E**2            # S at this instant
    return total / N                        # time average

for E0 in (100, 200):
    print(E0, round(intensity(E0), 2))
# 100 13.27
# 200 53.09   -> doubling E0 multiplies I by 4
```

#### Step 3: Spreading from a point

An **isotropic** source sends equal power in every direction. With no absorption along the way, all of its power $P$ crosses every sphere centred on it. A sphere has area $4\pi r^2$, so

$$
\boxed{I=\frac{P}{4\pi r^2}}
$$

Tripling the distance gives $1/9$ the intensity. Since $I\propto E_0^2$, the field amplitude falls only as $1/r$, to $1/3$.

#### Step 4: Why light pushes

Let the wave enter a thin, weakly absorbing sheet. Its $\vec E$ drives a charge $q$ at drift speed $v_d$, so the power given to that charge is $|q|Ev_d$.

The charge is now moving through the wave's $\vec B$, so it also feels a magnetic force $q\vec v_d\times\vec B$. That force points **forward**, along the wave, for either sign of charge. Its size is

$$
F=|q|v_dB=\frac{|q|v_dE}{c}=\frac{\text{power absorbed}}{c}
$$

Adding up all the charges, and enough sheets to absorb the whole wave, gives $F=IA/c$ for a head-on beam.

A mirror does more. **Momentum** is mass times velocity, and force is the rate at which momentum changes. The wave brings momentum at the rate $IA/c$. An absorber only stops it, while a mirror stops it and sends it back, doubling the change.

$$
\boxed{p_{\text{absorb}}=\frac{I}{c}\qquad p_{\text{reflect}}=\frac{2I}{c}}
$$

Here $p$ is pressure. **Unit check:** $(\text{W/m}^2)/(\text{m/s})=\text{N/m}^2$. ✔

#### Worked Example A: Sunlight on a panel

The Sun radiates $3.83\times10^{26}$ W and is $1.50\times10^{11}$ m away. A $1.7\ \text{m}^2$ panel on the ground receives $1000\ \text{W/m}^2$ head-on and converts 20% of it to electricity.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Intensity above the air | $I=\dfrac{3.83\times10^{26}}{4\pi(1.50\times10^{11})^2}\approx1.35\times10^3\ \text{W/m}^2$ | The Sun is nearly isotropic and space barely absorbs |
| 2. RMS and peak field at ground | $E_{rms}=\sqrt{1000\times377}=614$ V/m, so $E_0=\sqrt2E_{rms}=868$ V/m | Invert $I=E_{rms}^2/\mu_0c$ |
| 3. Peak magnetic field | $B_0=E_0/c=2.9\ \mu\text{T}$ | Valid because this is a wave |
| 4. Electrical output | $0.20\times1000\times1.7=340$ W | $P=IA$, then efficiency |
| 5. Push, treating the panel as fully absorbing | $F=IA/c=5.7\times10^{-6}$ N | Head-on absorber |

The drop from 1350 to 1000 W/m² is absorption and scattering in the atmosphere, which the spreading law does not include. Sunlight mixes many frequencies, so $E_0$ here is the amplitude of a single-frequency wave with the same intensity.

**Tilt:** if the rays make $60^\circ$ with the line perpendicular to the panel, the incoming power is $IA\cos60^\circ=850$ W instead of 1700 W. This is the dot product $\vec S\cdot\vec A$.

#### Worked Example B: Where a resistor's energy comes from

A battery feeds a cylindrical resistor of length $L=2.0$ cm and radius $a=2.0$ mm. It has $V=6.0$ V across it and carries current $I=0.50$ A.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" style="width:100%;max-width:640px;color:inherit">  
<title>Energy flow from battery to resistor through the surrounding fields (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2.5" fill="none">  
<path d="M90 150 V80 H540 V120" />  
<path d="M540 200 V240 H90 V170" />  
<path d="M68 150 H112" />  
<path d="M78 170 H102" />  
<rect x="524" y="120" width="32" height="80" />  
</g>  
<g stroke="`#e8590c`" stroke-width="3" fill="none">  
<path d="M130 135 H235" marker-end="url(#pv-s)" />  
<path d="M130 190 H235" marker-end="url(#pv-s)" />  
<path d="M400 135 H515" marker-end="url(#pv-s)" />  
<path d="M400 190 H515" marker-end="url(#pv-s)" />  
<path d="M170 50 H290" marker-end="url(#pv-s)" />  
<path d="M170 270 H290" marker-end="url(#pv-s)" />  
</g>  
<path d="M270 95 V225" stroke="`#1c7ed6`" stroke-width="2.5" fill="none" marker-end="url(#pv-e)" />  
<g stroke="currentColor" stroke-width="2" fill="none">  
<circle cx="350" cy="160" r="12" />  
<path d="M342 152 L358 168 M358 152 L342 168" />  
<circle cx="350" cy="50" r="12" />  
</g>  
<circle cx="350" cy="50" r="3" fill="currentColor" />  
<g fill="currentColor" font-size="14" font-family="sans-serif">  
<text x="280" y="120">E</text>  
<text x="370" y="165">B into page</text>  
<text x="370" y="55">B out of page</text>  
<text x="175" y="38">S</text>  
<text x="175" y="125">S</text>  
<text x="300" y="72">current →</text>  
<text x="96" y="140">+</text>  
<text x="96" y="192">−</text>  
<text x="55" y="310">battery: energy leaves</text>  
<text x="450" y="310">resistor: energy enters</text>  
</g>  
</svg>

A thin layer of charge on the wire surfaces shapes $\vec E$: it points from the $+$ wire toward the $-$ wire. The current makes $\vec B$. Everywhere in the diagram, $\vec E\times\vec B$ points **from battery to resistor**.

Now check the arrival. Take the current along $+z$.

| Step | Result | Why |
| --- | --- | --- |
| 1. $\vec E$ at the resistor surface | $E=V/L=300$ V/m, along $+z$ | Uniform field along the resistor |
| 2. $\vec B$ at the surface | $B=\mu_0I/2\pi a=5.0\times10^{-5}$ T, circling the axis | Long-wire field, ignoring end effects |
| 3. Direction of $\vec E\times\vec B$ | **Radially inward** | Right-hand rule |
| 4. Size | $S=EB/\mu_0=1.19\times10^4\ \text{W/m}^2$ | $\vec E\perp\vec B$ |
| 5. Total power in through the side | $S\,(2\pi aL)=3.0$ W | $S$ is uniform on the surface |
| 6. Compare | $VI=6.0\times0.50=3.0$ W ✔ | Matches the circuit result |

The algebra shows this is no coincidence:

$$
\frac{1}{\mu_0}\cdot\frac{V}{L}\cdot\frac{\mu_0I}{2\pi a}\cdot 2\pi aL=VI
$$

**The resistor is fed through its sides from the surrounding space.** In an ideal wire, $E=0$ inside the metal, so $\vec S=0$ inside it. The electrons maintain the current, and the current and surface charges set up the fields that carry the energy.

**Spiral link:** $P=VI$ (ch03.it03) still gives the right number. $\vec S$ adds the route the energy takes. The rule joining them is energy conservation for any closed surface (**Poynting's theorem**):

$$
\text{net power flowing in}=\text{rate of rise of field energy inside}+\text{power given to charges inside}
$$

In Example B the fields are steady, so the first term on the right is zero and all 3.0 W goes to the charges, which pass it on as heat.

### Faded Example

#### Faded A: Lamp and black card

An isotropic lamp emits $100$ W of light. A black (fully absorbing) card of area $0.10\ \text{m}^2$ faces it from $2.0$ m away.

> [!question] Fill the blanks
>
> 1. Sphere area at the card: $4\pi r^2=50.3\ \text{m}^2$ (given).
> 2. $I=$ ______
> 3. $E_{rms}=$ ______ and $E_0=$ ______
> 4. $B_0=$ ______
> 5. Force on the card $=$ ______

> [!check]- Answer & Why  
> 2. $I=100/50.3=1.99\ \text{W/m}^2$. The full power is shared over the sphere.  
> 3. $E_{rms}=\sqrt{1.99\times377}=27.4$ V/m and $E_0=38.7$ V/m. Intensity fixes the RMS value, and the peak is $\sqrt2$ times larger.  
> 4. $B_0=E_0/c=1.29\times10^{-7}$ T.  
> 5. $F=IA/c=6.6\times10^{-10}$ N. There is no factor of 2 because a black card does not reflect.

#### Faded B: Energy in the gap of a coaxial cable

A **coaxial cable** is a central wire of radius $a=1.0$ mm inside a metal tube of inner radius $b=4.0$ mm. Both are ideal conductors. There is $V=12$ V between them, and current $I=2.0$ A goes out on one and back on the other.

Given: Gauss's law makes $E\propto1/r$ in the gap. Requiring $\int_a^bE\,dr=V$ gives

$$
E(r)=\frac{V}{r\ln(b/a)}
$$

> [!question] Fill the blanks
>
> 1. $B(r)$ in the gap $=$ ______
> 2. $S(r)=$ ______ and its direction is ______
> 3. Total power $=\int_a^bS(r)\,2\pi r\,dr=$ ______

> [!check]- Answer & Why
>
> 1. $B=\mu_0I/2\pi r$. A circle of radius $r$ in the gap encloses only the central current.
> 2. $S=EB/\mu_0=\dfrac{VI}{2\pi r^2\ln(b/a)}$, along the cable from source to load. $\vec E$ is radial and $\vec B$ circles, so their cross product runs along the axis. At $r=2.0$ mm, $S\approx6.9\times10^5\ \text{W/m}^2$.
> 3. $\dfrac{VI}{\ln(b/a)}\displaystyle\int_a^b\frac{dr}{r}=VI=24$ W. **All** the delivered power passes through the gap. None passes through the ideal metal, where $E=0$.

### Boundary Conditions & Failure Modes

| Formula | Valid when | Breaks when |
| --- | --- | --- |
| $\vec S=\vec E\times\vec B/\mu_0$ | Fields in vacuum (air is very close), at each instant | Inside magnetic or dielectric materials, where the bookkeeping needs changes |
| $I=\tfrac12\varepsilon_0cE_0^2$ | One sinusoidal wave travelling one way | Circuits and capacitors, where $E\neq cB$. Other waveforms have a different average of $E^2$ |
| $I=P/4\pi r^2$ | Isotropic point source, no absorption | Laser beams, which spread very little; long line sources, which go as $1/r$; dipole antennas, which favor some directions; fog or water, which absorb |
| $p=I/c$ or $2I/c$ | Head-on arrival, full absorption or full reflection | Tilted surfaces. For head-on partial reflection with reflected fraction $R$, use $p=(1+R)I/c$ |

**A subtle limit.** A charged object sitting beside a magnet has nonzero $\vec E\times\vec B$ although nothing is changing. That energy flow circulates, with zero net power through any closed surface. The measurable balance is the **closed-surface total** in Poynting's theorem.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Transmitter  
> A transmitter radiates $50$ W equally in all directions.  
> (a) Find $I$, $E_0$ and $B_0$ at $10$ m.  
> (b) Find the force on a $0.50\ \text{m}^2$ perfect reflector facing it there.  
> (c) Find $I$ and $E_0$ at $30$ m.

> [!check]- Answer & Why  
> (a) $I=50/(4\pi\times10^2)=0.0398\ \text{W/m}^2$. $E_0=\sqrt{2\mu_0cI}=5.48$ V/m. $B_0=E_0/c=1.83\times10^{-8}$ T.  
> (b) $F=2IA/c=1.33\times10^{-10}$ N. Reflection reverses the momentum, giving twice the absorbing value.  
> (c) $I=0.0398/9=4.4\times10^{-3}\ \text{W/m}^2$ and $E_0=5.48/3=1.83$ V/m. Intensity follows $1/r^2$, while amplitude follows $1/r$ because $I\propto E_0^2$.

> [!question] Problem 2: A real battery  
> A battery with EMF $12$ V and internal resistance $0.50\ \Omega$ drives a $5.5\ \Omega$ resistor through ideal wires. What is the net Poynting power leaving a closed surface around the battery? Where does the rest of the chemical power go?

> [!check]- Answer & Why  
> The current is $12/6.0=2.0$ A and the terminal voltage is $12-2.0\times0.50=11$ V. Net power leaving through the fields is $11\times2.0=22$ W, exactly what the resistor absorbs. The source converts $12\times2.0=24$ W of chemical power. The other $2.0$ W heats the battery inside the surface, so it never crosses it.

> [!question] Problem 3 (Transfer): A charging capacitor  
> Circular plates of radius $R=5.0$ cm are separated by $d=2.0$ mm. At one instant $V=100$ V and the charging current is $0.30$ A. Ignore edge effects. Find the direction and size of $\vec S$ at the rim of the gap, and the total power through the gap's side surface. What does that power do?

> [!check]- Answer & Why  
> $E=V/d=5.0\times10^4$ V/m. There are no moving charges in the gap, but the changing $E$ acts as a displacement current equal to $0.30$ A. So $B=\mu_0I/2\pi R=1.2\times10^{-6}$ T.
>
> $\vec E\times\vec B$ points **radially inward**, and $S=EB/\mu_0=4.8\times10^4\ \text{W/m}^2$.
>
> Power $=S\,(2\pi Rd)=30$ W, which equals $VI=100\times0.30$. It raises the stored electric energy: $\dfrac{d}{dt}\left(\tfrac12CV^2\right)=VI$. The capacitor fills **from the side of the gap**, with no charge crossing it. This ties back to stored field energy (ch02.it06). An inductor whose current is rising fills its $\tfrac12LI^2$ the same way, through fields flowing in.

### Retention Anchors

**Decision triggers**

| You see | Do this |
| --- | --- |
| "Which way does energy flow?" | Right-hand rule on $\vec E\times\vec B$ |
| Source power and a distance | $P/4\pi r^2$, after checking it is isotropic and unabsorbed |
| Intensity, asked for fields | $E_{rms}=\sqrt{\mu_0cI}$, then $E_0=\sqrt2E_{rms}$, then $B_0=E_0/c$ |
| "Force from light" | $IA/c$ if absorbed, $2IA/c$ if reflected |
| Circuit or capacitor energy | Find $E$ and $B$ separately. Do **not** use $E=cB$ |

**Invariants**

- Energy is conserved: what flows into a closed surface is either stored there or handed to charges there.
- $I\propto E_0^2$.
- With no absorption, an isotropic source sends the same total power through every enclosing sphere.

**Error traps**

- Doubling $E_0$ gives **4×** the intensity.
- Using $E_0$ where $E_{rms}$ belongs gives a factor-of-2 error.
- Electrons do not ferry the energy to the load. The fields around the conductors do.
- Amplitude falls as $1/r$, intensity as $1/r^2$.
