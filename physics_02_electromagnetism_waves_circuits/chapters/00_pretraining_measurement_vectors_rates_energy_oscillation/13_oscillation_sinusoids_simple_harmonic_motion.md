## Oscillation: Sinusoids & Simple Harmonic Motion

### Advance Organizer

**Where this fits.** This is the last pre-training unit about *change over time*. You already know that velocity is the derivative of position, that acceleration is the derivative of velocity, and that energy bookkeeping (work, kinetic and potential energy) tracks motion. Here those tools meet on one system, a mass on a spring, whose motion repeats forever.

**The problem it solves.** Later in this course, many different systems (circuits with alternating current, waves, light) will be pulled back toward a resting state in proportion to how far they have been pushed from it. They all obey one equation. If you can read that equation on a spring, where you can watch a mass move, you can read it anywhere.

**Defaults taken in this unit:** the motion runs along one horizontal line. Friction is zero. The spring's own mass is negligible. $x$ is measured from the **equilibrium** position (where the spring is neither stretched nor squeezed and the mass would sit still), with $x>0$ to the right.

**Refresher on prerequisites.**

- (it05) Newton's second law says $F_{\text{net}} = ma$.
- (it07) The derivative of $\cos$ is $-\sin$ and the derivative of $\sin$ is $\cos$, and the chain rule says that when the input is scaled, as in $\cos(\omega t)$, each derivative picks up a factor $\omega$.
- (it12) Work is the signed area under a force-versus-position graph, and for a conservative force it is stored as potential energy.

> [!question] Entry Prediction  
> A mass rests on a frictionless table, attached to a spring. You pull it 5 cm to the right and release it from rest. (1) At what position is it moving **fastest**: at the far right end, at the middle, or at the far left end? (2) If you repeat the experiment but pull it 10 cm instead, will one full back-and-forth trip take **longer, shorter, or the same time**? Commit to both answers before reading on.

> [!check]- Answer & Why  
> (1) **The middle** (equilibrium). At the two ends the mass momentarily stops to turn around, so its speed there is zero. (2) **The same time.** A bigger pull means a bigger force and a faster mass, but also a longer path, and for a spring these effects cancel exactly. The sections below show how.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

Take a 0.50 kg cart on a frictionless track, attached to a spring of stiffness $k = 20$ N/m. Stiffness means the spring pulls back with 20 N for every metre of stretch. Pull the cart 0.05 m to the right and let go. Watching it, you would see this:

1. At release it is at the right end, momentarily at rest, with the spring pulling it leftward as hard as it ever will.
2. It speeds up leftward, but the pull weakens as the spring relaxes.
3. At the middle the pull is zero, but the cart is already moving at its top speed, so it sails through.
4. On the left side the spring now pushes rightward, braking the cart until it stops at 0.05 m left of centre.
5. It turns around and repeats, taking about 1 s per round trip.

The spring's pull always points **toward equilibrium**, which is why we call it a **restoring force**, and it grows in proportion to the distance from equilibrium. Using $x$ for the position, this is $F = -kx$. The minus sign says the push opposes the displacement.

#### Stage 2: Representational

Here is the same story as a table. One full cycle is split into quarters, and each row shows the state at that moment. The numbers use the cart above; where $\omega = 6.32$ rad/s comes from is step 1 of the worked example below.

| Moment | $x$ | $v$ | $a$ | Kinetic energy | Spring energy |
| --- | --- | --- | --- | --- | --- |
| start ($t=0$) | $+A$ = +0.050 m | 0 | $-A\omega^2$ = −2.00 m/s² | 0 | 0.025 J |
| quarter way ($t=0.248$ s) | 0 | $-A\omega$ = −0.316 m/s | 0 | 0.025 J | 0 |
| half way ($t=0.497$ s) | $-A$ = −0.050 m | 0 | $+A\omega^2$ = +2.00 m/s² | 0 | 0.025 J |
| three quarters ($t=0.745$ s) | 0 | $+A\omega$ = +0.316 m/s | 0 | 0.025 J | 0 |
| full cycle ($t=0.993$ s) | $+A$ | 0 | $-A\omega^2$ | 0 | 0.025 J |

The pattern: when $x$ is at an extreme, $v$ is zero. When $x$ is zero, $v$ is at an extreme. The acceleration $a$ always has the opposite sign to $x$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 215" role="img" aria-labelledby="svgt1" font-family="sans-serif" font-size="11">  
 <title id="svgt1">(svg_diagram) Position x(t) and velocity v(t) over one period. The velocity curve reaches its positive peak a quarter cycle before the position curve does.</title>  
 <line x1="20" y1="100" x2="385" y2="100" stroke="currentColor" stroke-width="1" />  
 <g stroke="currentColor" stroke-width="1">  
 <line x1="20" y1="96" x2="20" y2="104" /><line x1="110" y1="96" x2="110" y2="104" />  
 <line x1="200" y1="96" x2="200" y2="104" /><line x1="290" y1="96" x2="290" y2="104" />  
 <line x1="380" y1="96" x2="380" y2="104" />  
 </g>  
 <g fill="currentColor" text-anchor="middle">  
 <text x="20" y="118">0</text><text x="110" y="118">T/4</text><text x="200" y="118">T/2</text>  
 <text x="290" y="118">3T/4</text><text x="380" y="118">T</text>  
 </g>  
 <polyline fill="none" stroke="`#1f5fbf`" stroke-width="2.5" points="20,30 50,39.4 80,65 110,100 140,135 170,160.6 200,170 230,160.6 260,135 290,100 320,65 350,39.4 380,30" />  
 <polyline fill="none" stroke="`#c4570a`" stroke-width="2.5" points="20,100 50,135 80,160.6 110,170 140,160.6 170,135 200,100 230,65 260,39.4 290,30 320,39.4 350,65 380,100" />  
 <g stroke="currentColor" stroke-width="1" stroke-dasharray="3,3">  
 <line x1="290" y1="18" x2="290" y2="30" /><line x1="380" y1="18" x2="380" y2="30" />  
 </g>  
 <line x1="290" y1="18" x2="380" y2="18" stroke="currentColor" stroke-width="1" />  
 <text x="335" y="13" text-anchor="middle" fill="currentColor">quarter cycle</text>  
 <line x1="30" y1="200" x2="50" y2="200" stroke="`#1f5fbf`" stroke-width="2.5" />  
 <text x="55" y="204" fill="currentColor">x (position)</text>  
 <line x1="150" y1="200" x2="170" y2="200" stroke="`#c4570a`" stroke-width="2.5" />  
 <text x="175" y="204" fill="currentColor">v (velocity, drawn to same height)</text>  
</svg>

The orange curve is the blue curve slid a quarter cycle to the left in time. That slide is the "lead" idea formalised next.

#### Stage 3: Abstract

Apply Newton's second law to the cart: $ma = -kx$. Acceleration is the second derivative of position, written $x''$ (the rate at which the rate of $x$ changes). Dividing by $m$ gives

$$
x'' = -\frac{k}{m}\,x.
$$

Define $\omega^2 = k/m$ (the symbol $\omega$ is explained below). The equation becomes

$$
\boxed{x'' = -\omega^2 x}
$$

In words: **the acceleration is proportional to the displacement and opposite to it.** Motion obeying this is called **simple harmonic motion** (SHM).

Now test a guess. Let $x(t) = A\cos(\omega t + \varphi)$ and differentiate twice with the chain rule:

$$
v = x' = -A\omega\sin(\omega t+\varphi), \qquad a = x'' = -A\omega^2\cos(\omega t+\varphi) = -\omega^2 x.
$$

The guess satisfies the equation for **any** values of $A$ and $\varphi$. The three symbols mean:

- **Amplitude $A$** (metres): the largest displacement from equilibrium. Pulling farther back sets a bigger $A$.
- **Angular frequency $\omega$** (radians per second): how fast the angle $\omega t+\varphi$ grows. One full cycle is $2\pi$ radians, so the **period** $T$ (seconds per cycle) is $T = 2\pi/\omega$. The **frequency** $f = 1/T$ (cycles per second, called hertz, Hz) is $f = \omega/2\pi$. Everything about the speed of the oscillation lives in $\omega$, and the equation tells us $\omega=\sqrt{k/m}$.
- **Phase $\varphi$** (radians): the starting offset of the angle, which sets where in the cycle the motion is at $t=0$.

**The quarter-cycle lead.** Since $-\sin\theta = \cos(\theta+\pi/2)$, we can write $v = A\omega\cos(\omega t+\varphi+\pi/2)$. This is the same wave as $x$ with the angle shifted forward by $\pi/2$, a quarter of $2\pi$. A wave "**leads**" another if it hits each of its features (peaks, zero crossings) earlier in time. So **velocity leads position by a quarter cycle**, and likewise acceleration leads velocity by a quarter cycle. That is why the speed peaks while $x$ passes zero.

### Worked Example (complete)

**Problem.** The cart above ($m = 0.50$ kg, $k = 20$ N/m) is pulled to $x = +0.050$ m and released from rest at $t=0$. Find $\omega$, $T$, $f$, $\varphi$, $x(t)$, the maximum speed, and the total energy.

**Step 1: read $\omega$ from the equation of motion.** $x'' = -(k/m)x$, so $\omega^2 = 20/0.50 = 40\ \text{s}^{-2}$ and $\omega = \sqrt{40} = 6.32$ rad/s. *Why:* $\omega$ is whatever number multiplies $-x$ in the acceleration, and that number comes only from the spring and the mass.

**Step 2: period and frequency.** $T = 2\pi/6.32 = 0.993$ s and $f = 1/T = 1.01$ Hz. *Why:* the angle must grow by $2\pi$ for the motion to repeat, at a rate of 6.32 rad each second.

**Step 3: find the phase.** At $t=0$ the cart is at $x=A$, so $A\cos\varphi = A$ and $\cos\varphi=1$, giving $\varphi = 0$. Check with the velocity: $v(0) = -A\omega\sin 0 = 0$, which matches "released from rest". *Why:* the starting conditions pick $\varphi$; the check confirms we have not violated the second one.

**Step 4: write the motion.** $x(t) = 0.050\cos(6.32\,t)$ m and $v(t) = -0.316\sin(6.32\,t)$ m/s, using $A\omega = 0.050\times6.32=0.316$ m/s.

**Step 5: maximum speed.** $|v|_{\max} = A\omega = 0.316$ m/s, reached when $\sin = \pm1$, that is when $\omega t = \pi/2$, where $x = 0$. *Why:* the sine in $v$ is largest where the cosine in $x$ is zero.

**Step 6: energy.** The spring's stored energy comes from the signed area under the force graph, as in it12. Stretching to $x$ means the force grows from 0 to $kx$, so the area is a triangle: $\tfrac12\cdot x\cdot kx = \tfrac12 kx^2$. At the start, $E = \tfrac12 (20)(0.050)^2 = 0.025$ J, all stored in the spring. At the centre, $\tfrac12 m v^2 = \tfrac12(0.50)(0.316)^2 = 0.025$ J. *Why:* these agree, as conservation of energy demands, because with no friction nothing leaves the system.

### Faded Examples

> [!question] Faded Example 1: unknown start  
> Same cart, same $\omega = 6.32$ rad/s (Step 1 done for you). This time the cart sits at equilibrium and is struck at $t=0$ so that it moves **rightward at 0.60 m/s**. Find (a) the amplitude $A$, and (b) the phase $\varphi$ in $x = A\cos(\omega t+\varphi)$. *Hint for (a): where in the cycle is the speed equal to $A\omega$?*

> [!check]- Answer & Why  
> (a) At equilibrium the speed is the maximum, $A\omega$. So $A = 0.60/6.32 = 0.095$ m. (b) $x(0) = 0$ needs $\cos\varphi = 0$, so $\varphi = \pm\pi/2$. For rightward (positive) velocity we need $v(0) = -A\omega\sin\varphi > 0$, so $\sin\varphi = -1$ and $\varphi = -\pi/2$. Then $x = A\cos(\omega t - \pi/2) = A\sin(\omega t)$, which starts at zero and heads rightward. The starting conditions (position and velocity) fixed both $A$ and $\varphi$, while $\omega$ stayed the same, because it depends only on $k$ and $m$.

> [!question] Faded Example 2: speed at a given position  
> The cart oscillates with $A = 0.050$ m. Total energy is $\tfrac12 kA^2 = 0.025$ J. Use energy conservation to find its speed when it passes $x = 0.030$ m. Set up the energy balance yourself first, then solve.

> [!check]- Answer & Why  
> Total energy = kinetic + spring: $\tfrac12 mv^2 + \tfrac12 kx^2 = \tfrac12 kA^2$. Solve for $v$: $v^2 = \tfrac{k}{m}(A^2 - x^2) = 40\,(0.0025 - 0.0009) = 0.064$, so $v = 0.253$ m/s. This is less than the maximum 0.316 m/s because at $x=0.030$ m, some energy (0.009 J) is still stored in the spring. Generally $v = \omega\sqrt{A^2-x^2}$: zero at $x=\pm A$ and largest at $x=0$.

### First-Principles Mechanism & Misconceptions

#### The causal loop

```mermaid
flowchart LR
  X["displacement x from equilibrium"] -->|"spring pulls opposite: F = -kx"| F["restoring force"]
  F -->|"a = F/m"| A["acceleration"]
  A -->|"builds up over time"| V["velocity"]
  V -->|"builds up over time"| X
```

Each arrow is a cause: displacement causes a restoring force, which causes acceleration, which *changes* the velocity, which *changes* the position. The last two arrows are accumulations over time. That is why the velocity is not simply proportional to the force at the same instant. Velocity is the history of the push so far, and that delay is the quarter-cycle lead.

**Boundary conditions.** SHM needs (1) a restoring effect **proportional** to displacement, and (2) **no damping** (no friction or air drag draining energy). Real springs stay proportional only within their elastic range, and a heavily stretched spring or a large-angle pendulum has a period that does depend on amplitude. With friction, the amplitude shrinks cycle by cycle and the equation $x''=-\omega^2x$ is incomplete.

#### Misconception 1: "Speed is greatest where displacement is greatest"

> [!question] Predict  
> At the instant the cart is farthest from equilibrium, the spring is stretched the most and pulling the hardest. Using the table and graph above, what is the cart's velocity at that instant? Then: at which point is the **acceleration** zero, and what is the speed there?

> [!check]- Answer & Why (Refute)  
> At the far end $v = 0$: the cart has stopped to reverse direction (the tangent slope of $x(t)$ is flat at its peak, and slope is velocity). The force and acceleration are largest there, but they have had no time yet to build up speed. At the centre $a = 0$ but $v = \pm A\omega$, the maximum. Reason: speed changes at the rate $a$, which stays the same sign during the whole approach to the centre, so speed keeps climbing until $a$ crosses zero, precisely at $x=0$.

**Repair.** Keep two ideas separate. *Displacement* decides the **force and acceleration** (large at the ends). *Velocity* is the accumulated effect of that acceleration (largest in the middle). The mix-up arises because "strongest pull" and "fastest motion" feel like the same thing, but a force controls how quickly the speed *changes*, not the speed itself.

#### Misconception 2: "A larger amplitude gives a higher frequency"

> [!question] Predict  
> Spring $k=20$ N/m, mass 0.50 kg. Experiment A: pull 0.05 m. Experiment B: pull 0.10 m. Predict the period of each. Then run this script and compare. It steps time forward in tiny slices (Euler time-stepping, updating velocity first so energy stays steady):
>
> 
>
```python
import math
k, m = 20.0, 0.50
dt = 0.0001

def period(A):
    x, v, t = A, 0.0, 0.0
    down_crossings = []
    prev_x = x
    while len(down_crossings) < 2:
        a = -(k / m) * x
        v += a * dt
        x += v * dt
        t += dt
        if prev_x > 0 >= x:          # x crossed zero heading downward
            down_crossings.append(t)
        prev_x = x
    return down_crossings[1] - down_crossings[0]

print("A=0.05 ->", period(0.05))
print("A=0.10 ->", period(0.10))
print("2*pi/omega =", 2 * math.pi / math.sqrt(k / m))
```

> [!check]- Answer & Why (Refute)  
> Both periods come out at about 0.993 s, matching $2\pi/\omega$ (tiny differences are stepping error from $\Delta t$). Doubling the amplitude doubles the maximum force and also the distance to travel; the larger force makes the cart faster (max speed $A\omega$ goes from 0.316 to 0.632 m/s), so it covers the doubled distance in the same time. The symbol $A$ never appears in $\omega^2 = k/m$, so $A$ cannot change $\omega$.

**Repair.** $\omega$ is set by the *equation* (stiffness and mass), while $A$ and $\varphi$ are set by the *starting conditions*. Bigger amplitude means bigger speeds and more energy ($E = \tfrac12 kA^2$), but not a faster rhythm.

### Contrasting Cases

| Case | Setup | $\omega$ | $T$ | Effect of amplitude on $T$ | SHM? |
| --- | --- | --- | --- | --- | --- |
| Baseline | $m=0.50$ kg, $k=20$ N/m | 6.32 rad/s | 0.993 s | none | Yes |
| Larger pull | same, $A$ doubled | 6.32 rad/s | 0.993 s | none; max speed doubles | Yes |
| Heavier mass | $m=2.0$ kg, $k=20$ N/m | 3.16 rad/s | 1.99 s | none | Yes: $\omega$ halves because $m$ is 4×, so $\omega\propto 1/\sqrt{m}$ |
| Stiffer spring | $m=0.50$ kg, $k=80$ N/m | 12.6 rad/s | 0.497 s | none | Yes: $\omega$ doubles because $k$ is 4×, so $\omega\propto\sqrt{k}$ |
| Vertical spring | same spring and mass hung vertically | 6.32 rad/s | 0.993 s | none | Yes, with $x$ measured from the new, lower equilibrium where the spring's pull balances the weight |
| **Non-example:** ball bouncing on a hard floor | dropped from height $h$ | none | grows with $h$ | yes: a higher drop takes longer per bounce | **No** |

**What the cases teach.** In every SHM row, only $k$ and $m$ move $\omega$. The vertical spring shows that gravity only relocates the equilibrium and leaves the rhythm alone. The bouncing ball repeats but fails the test twice: its force (gravity) is constant rather than proportional to displacement, and its position-time graph is a chain of parabolas with sharp reversals, not a smooth sinusoid. "Repeating" is not the same as "simple harmonic".

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from $ma=-kx$, derive the equation $x'' = -\omega^2 x$ and say what $\omega$ equals. Then state, in terms of leading, how $x$, $v$, and $a$ are related in time. Finally, explain in one sentence why doubling the amplitude does not change the period.

> [!check]- Answer & Why  
> Divide by $m$: $x'' = -(k/m)x$, so $\omega^2=k/m$ and $\omega=\sqrt{k/m}$. Velocity leads position by a quarter cycle ($\pi/2$ rad), and acceleration leads velocity by a quarter cycle; acceleration is exactly opposite to position (half a cycle apart). The period is $2\pi/\omega$ and $\omega$ depends only on $k$ and $m$, not on $A$: the bigger force at larger amplitude is offset by the longer path.

> [!question] 2. Discrimination  
> For each equation, say whether it describes oscillation, and if so give $\omega$: (a) $x'' = -9x$; (b) $x'' = +9x$; (c) $x'' = -9$ (a constant). *Hint: try $x = e^{3t}$ in (b), using the derivative of $e^{kt}$ from earlier.*

> [!check]- Answer & Why  
> (a) Yes, $\omega^2=9$ so $\omega = 3$ rad/s. The acceleration opposes the displacement. (b) No. With $x=e^{3t}$, $x''=9e^{3t}=9x$, so the solution runs away exponentially. The sign is wrong: the push is *away* from equilibrium, not back toward it. (c) No: constant acceleration gives a parabola in time, like free fall. Oscillation needs the restoring effect to depend on $x$ itself and to carry a minus sign.

> [!question] 3. Novel transfer  
> A 0.20 kg block on a frictionless spring is observed to take 0.50 s per full cycle, and its maximum speed (at the centre) is 0.80 m/s. Find $\omega$, the amplitude $A$, the spring stiffness $k$, and the total energy. Check the energy two ways.

> [!check]- Answer & Why  
> $\omega = 2\pi/T = 2\pi/0.50 = 12.6$ rad/s. Since $v_{\max}=A\omega$, $A = 0.80/12.6 = 0.064$ m. From $\omega^2 = k/m$: $k = m\omega^2 = 0.20\times158 = 31.6$ N/m. Energy: all kinetic at the centre, $\tfrac12 m v_{\max}^2 = \tfrac12(0.20)(0.64) = 0.064$ J. Second way: $\tfrac12 kA^2 = \tfrac12(31.6)(0.064)^2 = 0.064$ J. They agree, which confirms the chain of reasoning, and the period alone fixed $\omega$ (and then $k$), while the top speed fixed $A$.

> [!question] 4. Spiral link (derivatives and energy)  
> (a) Using the area-under-the-force-graph idea from it12, find the energy stored when a spring with $k=20$ N/m is stretched 0.040 m. (b) Using the derivative rules from it07, show that the total energy $E = \tfrac12 mv^2 + \tfrac12 kx^2$ does not change with time, given $ma=-kx$. *Hint: differentiate each term with respect to $t$, remembering $x'=v$ and $v'=a$.*

> [!check]- Answer & Why  
> (a) The force rises from 0 to $kx = 0.80$ N, forming a triangle with area $\tfrac12(0.040)(0.80)=0.016$ J, which equals $\tfrac12kx^2$. (b) By the chain rule, $\dfrac{dE}{dt} = mv\,a + kx\,v = v\,(ma + kx)$. Since $ma=-kx$, the bracket is zero, so $dE/dt = 0$. The energy bookkeeping is therefore a *consequence* of the equation of motion: the kinetic energy lost is exactly the spring energy gained.

### Retention Anchors

**Lean primitives**

- SHM equation: $x'' = -\omega^2 x$, with $\omega^2 = k/m$ for a spring and mass.
- Solution: $x = A\cos(\omega t+\varphi)$, $v = -A\omega\sin(\omega t+\varphi)$, $a = -A\omega^2\cos(\omega t+\varphi)$.
- $T = 2\pi/\omega$, $f = 1/T = \omega/2\pi$; $v_{\max}=A\omega$; $E=\tfrac12kA^2$.
- $A$ and $\varphi$ come from the starting conditions; $\omega$ comes from the equation.

**Causal edges**

- Displacement → opposite restoring force → acceleration → builds velocity → changes displacement (a loop).
- Velocity leads position by a quarter cycle; acceleration is opposite to position.
- The restoring effect is proportional to displacement and there is no damping → the motion is exactly sinusoidal and its period is independent of amplitude.

**Refuted misconceptions**

- ~~Speed is greatest at maximum displacement.~~ At the ends $v=0$ and $a$ is largest; at the centre $a=0$ and $v$ is largest.
- ~~Larger amplitude means higher frequency.~~ $A$ does not appear in $\omega^2=k/m$; bigger amplitude brings bigger speed, not a faster rhythm.

**Boundary:** valid for a restoring effect proportional to displacement with no damping. A constant-force bounce, large-amplitude pendulum swings, over-stretched springs, and frictional loss break it.

**Next:** ch00.it14 adds a method for finding two unknowns that are tied together by two relationships.
