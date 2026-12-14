## Undoing Rates: The Antiderivatives You Need

### Advance Organizer

**Goal.** Given a rate with one of five common shapes, find the exact total change between two points, then check it numerically.

**What you bring:**

- **Derivative rules (ch00.it07):** differentiating turns a running quantity into its rate of change, for example $t^3$ into $3t^2$.
- **Accumulation (ch00.it08):** a definite integral $\int_a^b f(t)\,dt$ is the limit of adding thin slivers $f(t)\,\Delta t$ from $t=a$ to $t=b$.
- **Exponentials and logarithms (ch00.it09):** $e^x$ is its own rate of change, and $\ln$ undoes it.

**Three words used throughout:**

| Term | Meaning | In $\int_1^3 3t^2\,dt$ |
| --- | --- | --- |
| **Integrand** | the rate being added up | $3t^2$ |
| **Limits** | where adding starts and stops | $1$ and $3$ |
| **Antiderivative** | a function whose derivative is the integrand | $t^3$ |

**When this procedure applies:** you know a rate, you want the net change over an interval, and the rate has no break or blow-up anywhere in that interval.

---

> [!question] Entry Prediction  
> A student claims that $\displaystyle\int_1^2 \frac{1}{r^2}\,dr = \ln(2^2) - \ln(1^2) \approx 1.39$.
>
> Without using any new rule, decide whether 1.39 is possible. Think about how tall the curve $1/r^2$ is between $r=1$ and $r=2$.

> [!check]- Answer & Why  
> **It is impossible.** On this interval the curve falls from height $1$ to height $0.25$, and the interval is $1$ wide.
>
> The area must therefore be larger than $0.25 \times 1$ and smaller than $1 \times 1$. A value of $1.39$ does not fit inside that range.
>
> The true value is $0.5$. The logarithm was the wrong antiderivative, and this unit shows how to tell.

---

### Conceptual Why + Worked Example

#### Step 1: Recover distance from a speedometer log

A car's speed is $v(t) = 3t^2$ metres per second. How far does it travel from $t=1$ s to $t=3$ s?

Cut the two seconds into four slivers, read the speed at the middle of each, and multiply by the sliver's width of $0.5$ s.

Now suppose you also had a distance marker reading $F(t) = t^3$ metres. Its derivative is $3t^2$, which matches the speedometer. Compare the two methods:

| Sliver (s) | Speed at middle × width (m) | Change in $t^3$ (m) |
| --- | --- | --- |
| 1.0 to 1.5 | $4.6875 \times 0.5 = 2.344$ | $3.375 - 1 = 2.375$ |
| 1.5 to 2.0 | $9.1875 \times 0.5 = 4.594$ | $8 - 3.375 = 4.625$ |
| 2.0 to 2.5 | $15.1875 \times 0.5 = 7.594$ | $15.625 - 8 = 7.625$ |
| 2.5 to 3.0 | $22.6875 \times 0.5 = 11.344$ | $27 - 15.625 = 11.375$ |
| **Total** | **25.875** | **26** |

Look at the right-hand column. The $3.375$ is added in one row and subtracted in the next, and so are $8$ and $15.625$. Everything in the middle cancels, leaving only $27 - 1$.

#### Step 2: The general rule, integrated rate equals net change

```mermaid
flowchart LR
    F["Running total F<br/>example: t³"] -->|"differentiate"| R["Rate f<br/>example: 3t²"]
    R -->|"cut a to b into slivers,<br/>add f × Δt"| S["Net change<br/>F(b) − F(a)"]
    F -->|"subtract two readings"| S
```

If $F' = f$ (the prime means "derivative of"), then over one thin sliver the change in $F$ is close to $f\,\Delta t$. Adding the slivers adds up all the small changes in $F$, and the middle values cancel. As the slivers shrink, "close to" becomes exact:

$$
\int_a^b f(t)\,dt = F(b) - F(a) = \Big[F(t)\Big]_a^b
$$

The bracket is shorthand for "value at $b$ minus value at $a$."

> [!warning] Misconception: "Once I have the antiderivative, I can drop the limits"  
> $t^3$ alone is not the distance travelled. At $t=3$ it reads $27$, but the car covered $26$ m in the interval.
>
> $t^3 + 100$ also has derivative $3t^2$. So an antiderivative is only fixed up to an added constant, usually written $+C$. Subtracting the two readings cancels that constant: $127 - 101 = 26$.
>
> A speedometer log tells you how far you moved, not which distance marker you started at. **Keep the limits until you have subtracted.**

#### Step 3: Build the antiderivative table by differentiating

You find an antiderivative by asking, "What would I differentiate to get this?"

**Powers.** The power rule lowers an exponent by one, so undoing it raises the exponent by one and divides by the new exponent:

$$
\int r^n\,dr = \frac{r^{n+1}}{n+1} + C \qquad (n \neq -1)
$$

An integral written without limits, as here, means "the family of antiderivatives."

**Inverse square.** A negative exponent means "one over," so $1/r^2 = r^{-2}$. The rule gives $r^{-1}/(-1) = -1/r$. You can confirm it from the shrinking-interval limit:

$$
\frac{\frac{1}{r+h} - \frac{1}{r}}{h} = \frac{-1}{r(r+h)} \;\to\; -\frac{1}{r^2}
$$

So the derivative of $-1/r$ is $+1/r^2$.

**The exception, $1/r$.** Here $n=-1$, and the power formula would divide by zero. To find the right function, let $y = \ln r$, which means $r = e^y$. Then $dr/dy = e^y = r$. Swapping which quantity is on top flips the slope:

$$
\frac{dy}{dr} = \frac{1}{r}
$$

So $\ln r$ is the antiderivative of $1/r$ for $r>0$.

> [!warning] Misconception: "The integral of $1/r^2$ is $\ln(r^2)$"  
> Differentiate the claim. Because exponents add when you multiply, $\ln(r \cdot r) = \ln r + \ln r = 2\ln r$. Its derivative is $2/r$, which is not $1/r^2$.
>
> The logarithm belongs to **exactly the first power** in the denominator. For $1/r^2$, use $-1/r$.

**Sine, cosine and exponential.** For a constant $k \neq 0$, the chain rule multiplies by $k$ when differentiating, so undoing it divides by $k$.

| Rate $f$ | Antiderivative $F$ | Check: $F'$ |
| --- | --- | --- |
| $r^n,\ n\neq -1$ | $r^{n+1}/(n+1)$ | $r^n$ |
| $1/r^2$ | $-1/r$ | $1/r^2$ |
| $1/r$ | $\ln r$ | $1/r$ |
| $\cos(kt)$ | $\sin(kt)/k$ | $k\cos(kt)/k$ |
| $\sin(kt)$ | $-\cos(kt)/k$ | $k\sin(kt)/k$ |
| $e^{kt}$ | $e^{kt}/k$ | $k e^{kt}/k$ |

A constant multiplier stays in front, and a sum can be integrated one term at a time.

#### Step 4: Worked examples

**The procedure:** (1) check the interval is safe, (2) match the shape, (3) differentiate your $F$ to check it, (4) compute $F(b) - F(a)$, (5) check size, sign and units.

**Example A, inverse square.** A reading $H$ changes with distance at the rate $A/r^2$, where $A = 12$ units·m. Find its change from $r=2$ m to $r=6$ m.

| Step | Calculation | Why |
| --- | --- | --- |
| Safe? | $r$ runs from 2 to 6 | $r=0$ is not inside |
| Match | $F = -12/r$ | constant 12 stays in front |
| Check | $F' = 12/r^2$ | returns the rate |
| Subtract | $(-12/6) - (-12/2) = -2 + 6 = 4$ units | upper minus lower, keeping both signs |
| Sense | positive; (units·m)/m = units | a positive rate gives a positive change |

**Example B, first power.** Same limits, with rate $B/r$ and $B = 12$ units:

$$
\Big[12\ln r\Big]_2^6 = 12(\ln 6 - \ln 2) = 12\ln 3 \approx 13.18 \text{ units}
$$

The two logs combine into $\ln(6/2)$ because dividing numbers subtracts their exponents. The metres cancel inside the logarithm, leaving a pure number, as it should be.

**Example C, sine.** Here $t$ is in radians:

$$
\int_0^{\pi/2} \sin(2t)\,dt = \Big[-\tfrac{1}{2}\cos(2t)\Big]_0^{\pi/2} = -\tfrac12\cos\pi + \tfrac12\cos 0 = \tfrac12 + \tfrac12 = 1
$$

From the cosine graph, $\cos\pi = -1$ and $\cos 0 = 1$.

**Example D, exponential.** Here $k=-0.5$:

$$
\int_0^{2} e^{-0.5t}\,dt = \Big[-2e^{-0.5t}\Big]_0^{2} = -2e^{-1} + 2 \approx 1.264
$$

Note that $e^0 = 1$, so the lower limit does **not** contribute zero.

#### Step 5: Check all four with slivers

```python
from math import sin, exp, log

def midpoint(f, a, b, n=1000):
    width = (b - a) / n
    return sum(f(a + (i + 0.5) * width) for i in range(n)) * width

pi = 3.141592653589793
cases = [
    ("1/r^2",   lambda r: 1 / r**2,      1, 2,      0.5),
    ("1/r",     lambda r: 1 / r,         1, 2,      log(2)),
    ("sin(2t)", lambda t: sin(2 * t),    0, pi / 2, 1.0),
    ("e^-t/2",  lambda t: exp(-0.5 * t), 0, 2,      2 - 2 * exp(-1)),
]
for name, f, a, b, formula in cases:
    print(f"{name:8s} slivers={midpoint(f, a, b):.6f}  formula={formula:.6f}")
```

```plaintext
1/r^2    slivers=0.500000  formula=0.500000
1/r      slivers=0.693147  formula=0.693147
sin(2t)  slivers=1.000000  formula=1.000000
e^-t/2   slivers=1.264241  formula=1.264241
```

The sliver sum never uses your antiderivative, so agreement is real evidence that the formula is right.

---

### Faded Example

> [!question] Fill in the blanks: Part 1  
> Evaluate $\displaystyle\int_1^4 \frac{8}{r^2}\,dr$.
>
> 1. Is the interval safe? ______
> 2. $F(r) =$ ______
> 3. $F'(r) =$ ______
> 4. $F(4) - F(1) =$ ______ $-$ ______ $=$ ______

> [!check]- Answer & Why
>
> 1. Yes. $r=0$ lies outside the range from 1 to 4.
> 2. $F = -8/r$, because the inverse square undoes to a negative first power.
> 3. $F' = 8/r^2$, which matches the integrand.
> 4. $(-2) - (-8) = 6$.
>
> The minus sign in $F$ does not make the answer negative. $F$ climbs from $-8$ to $-2$, which is a rise of $6$.

> [!question] Fill in the blanks: Part 2  
> Water flows into a tank at $6e^{-0.5t}$ litres per second, with $t$ in seconds and $0.5$ per second in the exponent. How much enters from $t=0$ to $t=4$ s?
>
> 1. $k =$ ______
> 2. $F(t) =$ ______
> 3. $F(4) =$ ______ and $F(0) =$ ______
> 4. Volume added $=$ ______ L

> [!check]- Answer & Why
>
> 1. $k = -0.5$ per second. The minus sign is part of $k$.
> 2. $F = 6e^{-0.5t}/(-0.5) = -12e^{-0.5t}$.
> 3. $F(4) = -12e^{-2} \approx -1.624$ and $F(0) = -12$.
> 4. $-1.624 - (-12) \approx 10.38$ L.
>
> Sense check: the flow starts at 6 L/s and only falls, so the total must be less than $6 \times 4 = 24$ L.

---

### Boundary Conditions & Failure Modes

#### You cannot integrate $1/r$ or $1/r^2$ through $r=0$

Applying the formula blindly from $-1$ to $1$ gives:

$$
\Big[-\tfrac{1}{r}\Big]_{-1}^{1} = (-1) - (1) = -2
$$

The integrand $1/r^2$ is positive everywhere it exists, so a negative total is nonsense. The curve shoots up without limit at $r=0$, and $-1/r$ jumps there. The canceling argument from Step 2 breaks at that jump.

Watch what happens as the lower limit creeps toward zero, with the upper limit fixed at 1:

| Lower limit $a$ | $\int_a^1 dr/r^2 = 1/a - 1$ | $\int_a^1 dr/r = -\ln a$ |
| --- | --- | --- |
| 0.1 | 9 | 2.30 |
| 0.01 | 99 | 4.61 |
| 0.001 | 999 | 6.91 |

Neither column settles on a number. The $1/r$ column grows slowly, but it never stops. Splitting the interval at zero does not rescue either integral.

#### Other limits of the table

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $1/r$ with both limits negative | $\ln r$ is undefined there | use $\ln\lvert r\rvert$, the log of the size of $r$ |
| $k=0$ | dividing by $k$ is impossible | simplify first: $e^{0}=1$, $\cos 0 = 1$, $\sin 0 = 0$ |
| Angles in degrees | the sine and cosine derivative rules fail | convert to radians |
| Inside is not $kt$, such as $e^{t^2}$ | "divide by $k$" does not apply | use a sliver sum |

---

### Exit Check (Unassisted Problem & Transfer)

Close the table above before you start.

> [!question] Unassisted Problem  
> Evaluate each one. Then say how you would check any one of them numerically.
>
> - (a) $\displaystyle\int_1^5 \frac{20}{r^2}\,dr$
> - (b) $\displaystyle\int_2^8 \frac{10}{r}\,dr$
> - (c) $\displaystyle\int_0^{\pi/4} 6\sin(2t)\,dt$
> - (d) $\displaystyle\int_0^{\ln 3} e^{2t}\,dt$

> [!check]- Answer & Why
>
> - **(a) 16.** $[-20/r]_1^5 = -4 + 20$. The inverse square gives a negative first power.
> - **(b) $10\ln 4 \approx 13.86$.** $[10\ln r]_2^8 = 10\ln(8/2)$. A first power gives a logarithm.
> - **(c) 3.** $[-3\cos 2t]_0^{\pi/4} = 0 - (-3)$. Dividing by $k=2$ turns 6 into 3.
> - **(d) 4.** $[e^{2t}/2]_0^{\ln 3} = (9-1)/2$. Since $e^{\ln 3} = 3$, it follows that $e^{2\ln 3} = 3^2 = 9$.
>
> **Numeric check:** pass the integrand and limits to `midpoint`. For (b), `midpoint(lambda r: 10/r, 2, 8)` should print about 13.86.

> [!question] Transfer 1: A car that reverses  
> A car's velocity is $v(t) = 4\cos(2t)$ m/s, where positive means forward. From $t=0$ to $t=3\pi/4$ s, find (i) its net change in position and (ii) the total distance it drives.

> [!check]- Answer & Why  
> An antiderivative is $F = 2\sin(2t)$.
>
> **(i) Net change: $-2$ m.** $F(3\pi/4) - F(0) = 2\sin(3\pi/2) - 0 = -2$.
>
> **(ii) Total distance: $6$ m.** The velocity changes sign where $\cos(2t)=0$, at $t=\pi/4$. The car first moves forward $F(\pi/4) - F(0) = 2$ m. It then moves backward, since $F(3\pi/4) - F(\pi/4) = -4$ m. Add the sizes: $2+4=6$.
>
> A definite integral gives **signed** area. To get total distance, split where the rate changes sign.

> [!question] Transfer 2: Same ratio, different place  
> Compare the interval from 1 m to 2 m with the interval from 10 m to 20 m. Does $\int A/r\,dr$ give the same result on both? Does $\int A/r^2\,dr$? Take $A$ as a positive constant and explain why.

> [!check]- Answer & Why  
> **For $A/r$, yes.** Each result is $A\ln(b/a) = A\ln 2$. Only the ratio of the limits matters. The farther interval is 10 times wider, but the curve there is 10 times lower.
>
> **For $A/r^2$, no.** The results are $A(1 - 1/2) = A/2$ and $A(1/10 - 1/20) = A/20$. The farther interval is 10 times wider, but the curve is 100 times lower, so the total is 10 times smaller.
>
> The two $A$ constants carry different units in these two cases, so compare each shape only with itself.

---

### Retention Anchors

```mermaid
flowchart TD
    A["Rate and limits"] --> B{"Any break or blow-up<br/>between the limits?"}
    B -->|"yes"| X["Stop: the rule does not apply"]
    B -->|"no"| C{"What shape?"}
    C -->|"rⁿ, n ≠ −1"| P["Raise the power, divide by it"]
    C -->|"1/r"| L["ln r, for r > 0"]
    C -->|"sin, cos, exp of kt"| K["Match the function, divide by k"]
    P --> D["Differentiate F to check"]
    L --> D
    K --> D
    D --> E["F(b) − F(a)"]
    E --> G["Check sign, size, units"]
```

**Decision triggers**

- "I know the rate and want the change" means integrate between limits.
- "$1/r^2$" means $-1/r$.
- "$1/r$" means $\ln r$.
- "$kt$ inside" means divide by $k$.

**Invariants**

- The derivative of your $F$ must equal the integrand exactly.
- The answer is $F(\text{upper}) - F(\text{lower})$, and any added constant cancels.
- A positive rate over an increasing interval gives a positive change.

**Error traps**

- Writing $\ln(r^2)$ for the integral of $1/r^2$.
- Reporting $F(b)$ and forgetting $F(a)$.
- Assuming $F(0)=0$. For example, $e^0$ and $\cos 0$ both equal 1.
- Losing the minus sign in $-\cos(kt)/k$.
- Integrating across $r=0$.
