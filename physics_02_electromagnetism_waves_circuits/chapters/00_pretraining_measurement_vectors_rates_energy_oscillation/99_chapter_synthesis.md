## Chapter 0 Synthesis: Pre-training: Measurement, Vectors, Rates, Energy & Oscillation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    UNITS["Units, prefixes, scaling<br/>(check every result)"]
    TRI["Triangles and radians"]
    VEC["Vector components"]
    RATE["Rates and derivatives"]
    RULES["Derivative rules"]
    INT["Integral: sum of slivers"]
    ANTI["Antiderivatives"]
    EXP["Exponentials and logs"]
    FIRST["First-order approach<br/>x heads to x_final"]
    FORCE["Net force = mass × acceleration"]
    PROD["Dot and cross products"]
    TORQ["Torque: turning effect"]
    ENERGY["Work and energy balance"]
    SHM["Simple harmonic motion<br/>x'' = −ω²x"]
    SIM["Simultaneous equations"]

    TRI -->|"sin and cos split arrows"| VEC
    TRI -->|"radians keep trig rules clean"| RULES
    RATE -->|"shortcuts"| RULES
    RATE -->|"position to velocity to acceleration"| FORCE
    VEC -->|"add forces by component"| FORCE
    VEC --> PROD
    RATE -->|"reverse question"| INT
    RULES -->|"run backward"| ANTI
    INT -->|"often evaluated by"| ANTI
    PROD -->|"cross"| TORQ
    PROD -->|"dot: aligned part of force"| ENERGY
    INT -->|"add F·dl along a path"| ENERGY
    FORCE --> ENERGY
    EXP -->|"solution shape"| FIRST
    RATE -->|"gap sets the rate"| FIRST
    FORCE -->|"restoring force"| SHM
    RULES -->|"verify the sinusoid"| SHM
    ENERGY <-->|"U and K trade"| SHM
    FORCE -->|"one equation per fact"| SIM
    ENERGY --> SIM
    UNITS -.-> FORCE
    UNITS -.-> ENERGY
    UNITS -.-> SIM
```

**The thread to hold on to:** first ask *what sets the rate of change*. The answer picks the shape of the behaviour.

| What the rule says | Shape you get |
| --- | --- |
| Acceleration is constant | Velocity is a straight line, position is a parabola |
| Rate is proportional to the value, $x' = kx$ | Exponential growth or decay |
| Rate is proportional to the gap, $x' = (x_f - x)/\tau$ | Exponential approach to $x_f$ |
| Acceleration opposes displacement, $x'' = -\omega^2 x$ | Sinusoidal oscillation |

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if swapped |
| --- | --- | --- | --- |
| $\cos$ vs $\sin$ component | You want the side **adjacent** to the angle | You want the side **opposite** the angle | $x$ and $y$ parts are exchanged |
| Adding magnitudes vs adding components | Arrows point the same way | Arrows point in any directions | Total comes out too big |
| Average rate vs derivative | You want the change across a finite interval | You want the rate at one instant | A secant slope is reported as a tangent slope |
| Derivative vs integral | You know the amount and want its rate | You know the rate and want the change | Units are off by a factor of time (or length) squared |
| Dot vs cross product | "How much lies along?" gives a number | "What turns?" gives a vector | Work and torque get mixed up |
| Power rule vs exponential rule | The variable is the base, $t^n$ | The variable is in the exponent, $e^{kt}$ | Writing $kt\,e^{kt-1}$, which is wrong |
| $\int r^{-2}\,dr$ vs $\int r^{-1}\,dr$ | The integrand is $1/r^2$, giving $-1/r$ | The integrand is $1/r$, giving $\ln r$ | The distance dependence is wrong |
| Exponential approach vs SHM | The first derivative is set by the gap | The second derivative opposes displacement | You predict oscillation where there is none, or the reverse |
| Force method vs energy method | You need acceleration or direction | You need speed at a given position | Energy alone gives neither time nor direction |
| Unit check vs correctness | You want to reject a bad formula | You need to confirm numbers and signs by other means | A missing $\tfrac12$ or $2\pi$ slips through |

$N\cdot m$ note: torque and work share the unit combination $\text{N·m}$, but torque is a vector turning effect and work is a scalar energy transfer (written in J).

### Interleaved Practice Set

Decide which tool each part needs before you calculate.

> [!question] Problem 1: The door  
> Looking down on a door, put the hinge at the origin. The handle is at $\vec r = (0.80,\ 0)\ \text{m}$. You push with $\vec F = (40,\ 30)\ \text{N}$.
>
> 1. How hard are you pushing, and at what angle to the door?
> 2. What is the turning effect about the hinge, including its direction?
> 3. The door swings through $0.050\ \text{rad}$ while the force stays essentially the same. How much work do you do?

> [!check]- Answer & Why
>
> 1. $F=\sqrt{40^2+30^2}=50\ \text{N}$, at $\arctan(30/40)\approx 36.9^\circ$ from the door's outward direction.
> 2. $\tau_z = r_xF_y - r_yF_x = (0.80)(30) - 0 = 24\ \text{N·m}$. It is positive, so it points out of the page (counterclockwise). The $40\ \text{N}$ part pulls straight along the door and turns nothing.
> 3. The handle moves along an arc $s=r\theta=(0.80)(0.050)=0.040\ \text{m}$, almost exactly in $+y$. So $W=\vec F\cdot\vec d \approx (40)(0)+(30)(0.040)=1.2\ \text{J}$.
>
> **Why it hangs together:** $W=\tau\theta=(24)(0.050)=1.2\ \text{J}$ agrees. The same sideways component produces both the torque and the work.

> [!question] Problem 2: The probe  
> A temperature probe at $20\,^\circ\text{C}$ is dropped into $80\,^\circ\text{C}$ water. Its reading obeys $dT/dt=(80-T)/\tau$ with $\tau=4.0\ \text{s}$.
>
> 1. How fast is the reading rising at the start?
> 2. When does it read $74\,^\circ\text{C}$?
> 3. Take one Euler step of $1.0\ \text{s}$ and compare it with the exact value.
> 4. What happens with one step of $10\ \text{s}$?

> [!check]- Answer & Why
>
> 1. $(80-20)/4.0 = 15\ ^\circ\text{C/s}$.
> 2. The gap must shrink from $60$ to $6$: $t=\tau\ln(60/6)=4.0\ln 10\approx 9.2\ \text{s}$.
> 3. Euler gives $20+15(1.0)=35\,^\circ\text{C}$. Exact is $80-60e^{-0.25}\approx 33.3\,^\circ\text{C}$. Euler overshoots because it holds the steep starting rate for the whole step, while the real rate is falling.
> 4. Euler gives $20+15(10)=170\,^\circ\text{C}$, hotter than the water. This is impossible, and it happens because $\Delta t$ is not much smaller than $\tau$.

> [!question] Problem 3: The released block  
> A $0.50\ \text{kg}$ block on a frictionless table is attached to a spring with $k=200\ \text{N/m}$. It is pulled to $x=0.10\ \text{m}$ and released from rest.
>
> 1. How fast is it moving at $x=0.060\ \text{m}$?
> 2. When does it first get there?
> 3. What is its acceleration there?

> [!check]- Answer & Why
>
> 1. Use energy: $\tfrac12(200)(0.10)^2 = 1.0\ \text{J}$ in total. At $x=0.060$, $U=0.36\ \text{J}$, so $K=0.64\ \text{J}$ and $v=\sqrt{2(0.64)/0.50}=1.6\ \text{m/s}$. The velocity is $-1.6\ \text{m/s}$, because the block is heading inward.
> 2. Energy does not give time, so use the motion: $\omega=\sqrt{200/0.50}=20\ \text{rad/s}$ and $x=0.10\cos(20t)$. Then $\cos(20t)=0.60$, so $20t\approx0.927\ \text{rad}$ and $t\approx0.046\ \text{s}$.
> 3. $a=-\omega^2x=-(400)(0.060)=-24\ \text{m/s}^2$.
>
> **Trap:** constant-acceleration formulas fail here, because the acceleration changes with position.

> [!question] Problem 4: The mystery track  
> A $2.0\ \text{kg}$ cart has position $x(t)=pt^2+qt$ (SI units). It is at $x=5.0\ \text{m}$ when $t=1.0\ \text{s}$, and at $x=16\ \text{m}$ when $t=2.0\ \text{s}$.
>
> 1. Find $p$ and $q$, with units.
> 2. Find the net force on the cart.
> 3. Find the work done on it from $t=0$ to $t=2.0\ \text{s}$ in two independent ways.

> [!check]- Answer & Why
>
> 1. The two facts give $p+q=5$ and $4p+2q=16$. Halving the second gives $2p+q=8$. Subtracting the first gives $p=3.0\ \text{m/s}^2$, so $q=2.0\ \text{m/s}$.
> 2. $v=6t+2$ and $a=6.0\ \text{m/s}^2$, so $F_{\text{net}}=(2.0)(6.0)=12\ \text{N}$.
> 3. **Force along the path:** $\Delta x=\int_0^2(6t+2)\,dt=16\ \text{m}$, so $W=(12)(16)=192\ \text{J}$.  
>    **Kinetic energy change:** $v(0)=2$ and $v(2)=14\ \text{m/s}$, so $\Delta K=\tfrac12(2.0)(14^2-2^2)=192\ \text{J}$.
>
> **Why check twice:** two routes that share few steps are a strong test for errors.

### Novel Transfer Challenge

> [!question] The sideways-only push  
> In a certain region, a moving charged speck feels a force given by $\vec F = q\,\vec v\times\vec B$. Treat this as a given rule; you need no other knowledge of it. Ignore all other forces.
>
> The speck has mass $m=4.0\ \text{ng}=4.0\times10^{-12}\ \text{kg}$ and charge $q=+2.0\ \text{nC}$. The field $\vec B$ has size $0.50$ units and points along $+z$, where $1\ \text{unit}=1\ \text{kg/(C·s)}$. The speck starts at the origin moving along $+x$ at $v=300\ \text{m/s}$.
>
> 1. Find the size and direction of the force at the start.
> 2. Does the speck's speed change? Justify your answer.
> 3. What path does it follow? Find the size of that path and the time for one repeat.
> 4. What changes if you launch it twice as fast?
> 5. Show that its $x$-coordinate performs simple harmonic motion.

> [!check]- Answer & Why
>
> 1. $\hat x\times\hat z=-\hat y$, so the force points along $-y$. Its size is $qvB=(2.0\times10^{-9})(300)(0.50)=3.0\times10^{-7}\ \text{N}$.
> 2. No. A cross product is perpendicular to $\vec v$, so $\vec F\cdot\vec v=0$. No work is done and $K$ stays constant. Only the direction of $\vec v$ changes.
> 3. A force of constant size that stays perpendicular to the velocity, in a plane, gives a **circle**.
>    - $a=F/m=7.5\times10^4\ \text{m/s}^2$
>    - $r=v^2/a=1.2\ \text{m}$
>    - $\omega=v/r=250\ \text{rad/s}$
>    - $T=2\pi/\omega\approx 0.025\ \text{s}$
> 4. From $mv^2/r=qvB$ you get $r=mv/(qB)$, so the radius doubles to $2.4\ \text{m}$. Also $\omega=qB/m$ does not contain $v$, so the repeat time is **unchanged**.
> 5. The circle's centre is at $(0,-r)$, so $x=r\sin(\omega t)$. Differentiating twice gives $x''=-r\omega^2\sin(\omega t)=-\omega^2x$, which is the SHM equation. There is no spring: this is one coordinate of uniform circular motion.
>
> **Synthesis:** prefixes set the numbers, the cross product sets the direction, the dot product settles the energy question, circular motion sets the radius, and the derivative rules reveal the oscillation.
