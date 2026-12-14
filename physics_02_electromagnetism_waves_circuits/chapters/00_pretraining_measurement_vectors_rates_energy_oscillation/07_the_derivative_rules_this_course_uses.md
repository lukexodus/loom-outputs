## The Derivative Rules This Course Uses

### Advance Organizer

**Goal.** By the end of this unit you can write down the derivative of $At^n$ and of $A\sin(kt)$ (and $A\cos(kt)$) without looking anything up, and you can check your answer with a short script.

**What you already have.**

- From *Rates of Change: Derivatives from a Stopwatch* (ch00.it04): the derivative of a quantity is its instantaneous rate of change, which is the slope of the tangent line, found by shrinking the time interval $\Delta t$ toward zero.
- From *Triangles, Radians & Round-Object Geometry* (ch00.it02): a radian is arc length divided by radius, so an angle measured in radians is a pure ratio of two lengths.

**Why this course needs it.** Later in this course, voltage across a capacitor, current through an inductor, and the wave fields of light will all be written as powers of $t$ or as sines and cosines of $t$. Their rates of change decide what a circuit does. This unit gives you four small rules so those rates become one-line calculations instead of a stopwatch experiment each time.

**When the procedure applies.** Use it when a quantity is written as a constant times a power of the variable, or as a constant times a sine or cosine of a scaled variable.

**Words used here, defined once.**

- *Derivative*: the instantaneous rate of change of a quantity. For $f(t)$ we write it $f'(t)$ or $\dfrac{df}{dt}$.
- *Finite difference*: the slope over a small but nonzero interval, $\dfrac{f(t+h)-f(t)}{h}$. It approximates the derivative when $h$ is small.
- *Argument*: whatever sits inside the parentheses of a function. In $\sin(3t)$, the argument is $3t$.

---

> [!question] Entry Prediction  
> A bead's position is $x(t) = \sin(3t)$, with $t$ in seconds and the angle in radians. Guess the velocity $x'(t)$. A student says "the derivative of sine is cosine, so it's $\cos(3t)$." Before reading on, decide: at $t = 0$, is the true slope of $\sin(3t)$ equal to $1$ (what $\cos(3\cdot 0)$ gives), or something else? Sketch the first bit of the curve to help.
>
> > [!check]- Answer & Why  
> > The true slope at $t=0$ is $3$, not $1$. The curve $\sin(3t)$ completes its wiggle three times faster than $\sin(t)$, so it climbs three times as steeply at the start. Near zero, $\sin(u) \approx u$ (this is the radian definition at work), so $\sin(3t) \approx 3t$, a line with slope $3$. The student dropped the factor $3$, which is exactly the first misconception this unit refutes.

---

### Conceptual Why + Worked Example

#### Concrete: let the computer measure the slopes

Instead of trusting rules, measure first. The script below computes finite-difference slopes at one point and prints them next to the slope each rule predicts. You do not need to understand the rules yet; read the output.

```python
import math

def slope(f, t, h=1e-6):
    """Finite-difference slope: change in f over a tiny interval h."""
    return (f(t + h) - f(t)) / h

t = 2.0

# Case 1: f = t^3        (guess: 3 t^2)
print("t^3     measured:", round(slope(lambda s: s**3, t), 4),
      " rule 3t^2:", 3 * t**2)

# Case 2: f = 5 t^2      (guess: 10 t)
print("5t^2    measured:", round(slope(lambda s: 5 * s**2, t), 4),
      " rule 10t:", 10 * t)

# Case 3: f = sin(t)     (guess: cos t)
print("sin(t)  measured:", round(slope(math.sin, t), 4),
      " rule cos t:", round(math.cos(t), 4))

# Case 4: f = sin(3t)    (guess A: cos(3t)   guess B: 3 cos(3t))
print("sin(3t) measured:", round(slope(lambda s: math.sin(3 * s), t), 4),
      " cos(3t):", round(math.cos(3 * t), 4),
      " 3cos(3t):", round(3 * math.cos(3 * t), 4))
```

Running it prints (to the rounding shown):

| Function | Measured slope at $t=2$ | Candidate rule | Rule's value |
| --- | --- | --- | --- |
| $t^3$ | $12.0000$ | $3t^2$ | $12.0$ |
| $5t^2$ | $20.0000$ | $10t$ | $20.0$ |
| $\sin(t)$ | $-0.4161$ | $\cos t$ | $-0.4161$ |
| $\sin(3t)$ | $2.9$ to $3.0$ range, specifically $\approx 2.88$ | $\cos(3t)$ | $0.9602$ |
|  |  | $3\cos(3t)$ | $2.8805$ |

The last row decides it: $3\cos(3t)$ matches the measurement and $\cos(3t)$ does not.

[Inference] The measured values may differ from yours in the last digit or two because a finite $h$ leaves a tiny error. Run it yourself; the pattern, not the last digit, is the point.

#### Representational: what each rule says in words

**Rule 1: Power rule.** For $f(t) = At^n$ with $n$ a whole number,

$$
\frac{d}{dt}\left(At^n\right) = nA\,t^{\,n-1}.
$$

Bring the exponent down as a multiplier, then lower the exponent by one. Check with the table: $t^3 \to 3t^2$, and at $t=2$ that is $12$.

**Rule 2: Constants drop out.** Adding a constant $C$ to a function shifts the whole graph up or down without changing how steep it is anywhere, so

$$
\frac{d}{dt}\left(f(t) + C\right) = f'(t).
$$

This is the second misconception to refute: "adding a constant changes the derivative." It does not. The $C$ is a vertical shift, and slopes are unaffected by vertical shifts. In the power rule, a constant is $At^0$, and $n=0$ gives $0\cdot A\,t^{-1} = 0$.

**Rule 3: Sine and cosine (radians only).**

$$
\frac{d}{dt}\sin t = \cos t, \qquad \frac{d}{dt}\cos t = -\sin t.
$$

**Rule 4: Chain rule for a scaled input.** If the argument is $kt$ with $k$ a constant, then

$$
\frac{d}{dt}\sin(kt) = k\cos(kt), \qquad \frac{d}{dt}\cos(kt) = -k\sin(kt).
$$

Why the factor $k$ appears: the argument $u = kt$ changes $k$ times as fast as $t$ does. The outer function's slope is $\cos u$ per unit of $u$, and $u$ moves $k$ units per unit of $t$, so the slope per unit of $t$ is $k\cos(kt)$. That is *rate of the outer function* times *rate of the inner argument*.

#### Why the sine rule is believable

Here is the picture behind Rule 3. A point moves around a circle of radius $1$, and its angle $\theta$ (in radians) grows steadily. The height of the point is $\sin\theta$. Because a radian is arc length over radius, a small angle change $\Delta\theta$ is a small arc length $\Delta\theta$ on a unit circle. Near the angle $\theta$ the point is moving along the tangent, and the share of that motion that is *vertical* is the cosine of the angle, so height changes by about $\cos\theta\,\Delta\theta$.

```mermaid
flowchart LR
    A["t (time)"] -->|"multiply by k"| B["u = k t  (argument)"]
    B -->|"sin"| C["y = sin(u)"]
    B -.->|"du/dt = k"| D["inner rate: k"]
    C -.->|"dy/du = cos(u)"| E["outer rate: cos(u)"]
    D --> F["dy/dt = k cos(kt)"]
    E --> F
```

The diagram encodes the chain rule: two rates are multiplied, and $k$ comes from the inner step.

#### Complete worked example

**Problem.** A charge's position along a wire is $x(t) = 4t^3 - 2t^2 + 7 + 5\sin(2t)$, with $x$ in meters, $t$ in seconds, and angles in radians. Find the velocity $v(t) = x'(t)$ and evaluate it at $t = 1\ \text{s}$.

**Step 1: Split into pieces.** The derivative of a sum is the sum of the derivatives, because the slope of a sum of curves is the sum of their slopes (each piece changes the height independently). So we handle four terms separately: $4t^3$, $-2t^2$, $7$, and $5\sin(2t)$.

**Step 2: Power rule on $4t^3$.** Here $A = 4$, $n = 3$. Multiply $A$ by $n$ and lower the exponent: $4\cdot 3\,t^{2} = 12t^2$.

**Step 3: Power rule on $-2t^2$.** $A=-2$, $n=2$. Result: $-2\cdot 2\,t^{1} = -4t$.

**Step 4: The constant $7$.** A constant has zero slope everywhere, so it contributes $0$. (Rule 2: this is the vertical shift.)

**Step 5: Chain rule on $5\sin(2t)$.** The constant multiplier $5$ stays in front. For $\sin(2t)$, apply $\sin(kt)\to k\cos(kt)$ with $k=2$: $5\cdot 2\cos(2t) = 10\cos(2t)$.

**Step 6: Combine.**

$$
v(t) = 12t^2 - 4t + 10\cos(2t).
$$

**Step 7: Evaluate at $t=1$.** $12(1)^2 = 12$, $-4(1) = -4$, and $10\cos(2)$. In radians, $\cos(2) \approx -0.4161$, so $10\cos(2)\approx -4.161$. Total: $12 - 4 - 4.161 \approx 3.84\ \text{m/s}$.

**Step 8: Unit check (dimensional consistency).** Each term of $x$ is in meters. Differentiating with respect to $t$ divides by seconds, so each term of $v$ is in m/s, and the numerical coefficients carry the leftover units ($12$ has units m/s³ times s² and so on). The result is in m/s, as a velocity should be.

**Step 9: Verify with the script.** Plug the original $x(t)$ into the `slope` function at $t=1$; it should print about $3.84$. If it does not, a rule was misapplied.

---

### Faded Example

**Problem.** A cart's position is $s(t) = 6t^4 - 3\cos(5t) + 9$ (meters, seconds, radians). Find $s'(t)$ and evaluate it at $t = 0$.

> [!question] Fill in the missing steps
>
> 1. Power rule on $6t^4$: the derivative is ______.
> 2. The constant $9$ contributes ______.
> 3. For $-3\cos(5t)$, use $\cos(kt)\to -k\sin(kt)$ with $k=5$. The derivative is ______ (watch the signs carefully).
> 4. Combine them into $s'(t)$ and evaluate at $t=0$.
>
> > [!check]- Answer & Why
> >
> > 1. $6\cdot 4\,t^3 = 24t^3$.
> > 2. $0$, since a constant is a vertical shift with no effect on slope.
> > 3. $-3\cdot\big(-5\sin(5t)\big) = +15\sin(5t)$. Two minus signs cancel: one from the $-3$ in front, one from the cosine rule.
> > 4. $s'(t) = 24t^3 + 15\sin(5t)$. At $t=0$: $24\cdot 0 + 15\sin(0) = 0$. The cart is momentarily at rest at $t=0$.
> >
> > Common slip: forgetting the $k=5$ factor (the dropped-$k$ misconception), which would give $3\sin(5t)$ instead of $15\sin(5t)$. The script check at any $t\neq 0$ exposes that error immediately.

---

### Boundary Conditions & Failure Modes

**1. Radians only.** The rules $\sin\to\cos$ and $\cos\to-\sin$ are true only when the angle is measured in radians. The reason is the unit-circle picture above: "arc length equals angle" holds only when the angle is arc length over radius. If the argument is in degrees, a small angle step is $\pi/180$ of the radian step, and the derivative picks up that extra factor. Python's `math.sin` expects radians, so scripts using it are safe, but a calculator set to degrees is not.

**Quick demonstration.** In degrees, the slope of $\sin$ at $0$ is about $0.01745$ per degree ($\pi/180$), not $1$.

**2. The power rule as stated is for whole-number exponents here.** This unit uses $n = 0, 1, 2, 3, \dots$. Other exponents appear later in the course; until they are introduced, do not extend the rule to them.

**3. The chain rule here is only for a constant scale $k$.** The argument must be $kt$ (a constant times $t$). Arguments that curve or bend are outside this unit.

**4. Product of two time-dependent factors.** Something like $t\sin(t)$ is not "derivative of each factor separately." This unit does not cover products, so keep each term a single power or single scaled sine or cosine.

**5. The "numerical slope" check has its own limit.** A finite difference with an extremely tiny $h$ (say $10^{-14}$) can give garbage because the computer rounds the numerator to nearly zero. Use $h$ around $10^{-6}$ or $10^{-5}$.

**Failure-mode table.**

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Answer is off by a factor of $k$ | Dropped chain-rule factor | Multiply by $k$ |
| Sign wrong on a cosine derivative | Forgot $\cos\to-\sin$ | Re-apply rule, track signs |
| Derivative changed after adding $+5$ | Treated constant as slope-affecting | Constants contribute $0$ |
| Answer off by $\approx 57.3$ or $0.01745$ | Degrees instead of radians | Switch to radians |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A signal is $q(t) = 2t^5 - 8t + 3 + 6\sin(4t)$, with $t$ in seconds and the angle in radians. Find $q'(t)$ unaided, then find the numerical value of $q'(0)$.
>
> > [!check]- Answer & Why  
> > Term by term: $2t^5\to 10t^4$; $-8t\to -8$; $+3\to 0$; $6\sin(4t)\to 6\cdot 4\cos(4t) = 24\cos(4t)$.
> >
> > $$
> > q'(t) = 10t^4 - 8 + 24\cos(4t).
> > $$
> >
> > At $t=0$: $10\cdot 0 - 8 + 24\cos(0) = -8 + 24 = 16$.
> >
> > The $+3$ vanished (misconception 2 refuted), and the $4$ inside the sine came out front as a multiplier (misconception 1 refuted). To verify, call `slope(lambda s: 2*s**5 - 8*s + 3 + 6*math.sin(4*s), 0.0)` and confirm it is about $16$.

> [!question] Transfer: a case you have not seen  
> A voltage across some component is $V(t) = V_0\cos(\omega t)$, where $V_0$ and $\omega$ (omega, a constant with units of radians per second) are fixed numbers. (a) Find $\dfrac{dV}{dt}$ in terms of $V_0$ and $\omega$. (b) At what moments is $\dfrac{dV}{dt}$ equal to zero, and what is $V$ doing at those moments? (c) Give the units of $\dfrac{dV}{dt}$ if $V_0$ is in volts.
>
> > [!check]- Answer & Why  
> > (a) The multiplier $V_0$ is a constant that stays in front, and $\omega$ plays the role of $k$: $\dfrac{dV}{dt} = -V_0\,\omega\sin(\omega t)$.
> >
> > (b) The derivative is zero when $\sin(\omega t)=0$, that is when $\omega t = 0, \pi, 2\pi,\dots$ At those moments $\cos(\omega t)=\pm 1$, so $V$ sits at its maximum $+V_0$ or minimum $-V_0$. A curve is flat (zero slope) at its peaks and troughs, which matches the tangent-slope picture.
> >
> > (c) Volts divided by seconds, so V/s. In the formula, $\omega$ has units rad/s, and since a radian is a ratio of lengths (dimensionless), the product $V_0\omega$ comes out in V/s. This is the dimensional check passing.

---

### Retention Anchors

**Decision triggers.**

- Seeing $At^n$: bring $n$ down to multiply, drop the exponent by one.
- Seeing a lone constant: its derivative is $0$.
- Seeing $\sin(kt)$ or $\cos(kt)$: the derivative gains a factor $k$, and $\sin\to\cos$, $\cos\to-\sin$.
- Seeing degrees anywhere: convert to radians before using these rules.

**Invariants.**

- Derivative of a sum is the sum of derivatives, and constant multipliers stay in front.
- Vertical shifts never change slopes.
- The factor $k$ in the chain rule is the inner rate, multiplied by the outer rate.

**Error traps.**

1. Dropping $k$ ("derivative of $\sin(kt)$ is $\cos(kt)$").
2. Letting an added constant alter the derivative.
3. Losing the minus sign on $\cos\to-\sin$.
4. Using degrees.

**Spiral link forward and back.** The radian idea from the geometry unit is what makes $\sin\to\cos$ true with no extra factor, and the stopwatch idea from the rates unit is what the `slope` script measures. The next unit (*Accumulation: Integrals as Sums of Slivers*) turns the question around: given a rate, how do you rebuild the total?
