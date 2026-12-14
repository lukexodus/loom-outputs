## The Fundamental Theorem, part 2: antiderivatives and evaluating integrals

### Advance Organizer

**Where you are.** You have built the definite integral $\int_a^b f(x)\,dx$ as the limit of Riemann sums, which are sums of thin rectangles. That worked, but it was slow. Computing $\int_0^b x^2\,dx$ needed the sum-of-squares formula and a limit as $n \to \infty$. This unit gives you a shortcut that replaces the limit with two function evaluations.

**What you already hold (one-line refreshers).**

- *FTC part 1 (ch05.it04):* the accumulation function $A(x) = \int_a^x f(t)\,dt$ has derivative $A'(x) = f(x)$.
- *Derivative rules (ch02.it02):* the power rule $\frac{d}{dx}x^n = n x^{n-1}$ and linearity (constants pull out, sums split).
- *Exponentials and logs (ch03.it04):* $\frac{d}{dx}e^x = e^x$ and $\frac{d}{dx}\ln x = \frac{1}{x}$.
- *Trig derivatives (ch03.it06):* $\frac{d}{dx}\sin x = \cos x$ and $\frac{d}{dx}\cos x = -\sin x$.

**The problem this unit solves.** Part 1 says that the derivative of accumulated area is the original function. This unit runs that backward: if you can find a function whose derivative is $f$, you can read off the area directly. Three ideas are introduced:

1. **Antiderivative:** a function $F$ with $F' = f$. Any two antiderivatives of $f$ differ by a constant $C$.
2. **Evaluation theorem:** $\int_a^b f(x)\,dx = F(b) - F(a)$.
3. **Reversing the derivative table:** $x^n$ (for $n \neq -1$), $e^x$, $\frac{1}{x}$ (which gives $\ln|x|$), $\sin x$, and $\cos x$.

**Scope note.** Later units extend "derivative = local linear approximation" to functions of several inputs. Nothing here needs that, so this unit stays single-variable. The facts that carry forward are in the last section.

> [!question] Entry Prediction  
> You know from the limit definition that $\int_0^b x^2\,dx$ comes out to a clean expression in $b$ (it is a cubic). Without computing any sums, predict two things.
>
> 1. Name a function $F(x)$ whose derivative is exactly $x^2$.
> 2. Using only that $F$, guess the area under $y = x^2$ from $x = 0$ to $x = 3$.
>
> Commit to both before opening the answer.

> [!check]- Answer & Why  
> **1.** $F(x) = \frac{x^3}{3}$. The power rule turns $x^3$ into $3x^2$, which is three times too big, so divide by 3. Then $\left(\frac{x^3}{3}\right)' = \frac{3x^2}{3} = x^2$.
>
> **2.** The area is $F(3) - F(0) = \frac{27}{3} - 0 = 9$. The reason is the subject of this unit. If your guess was "9", the pattern you noticed is exactly the theorem. If you guessed only $F(3) = 9$, that happened to work because $F(0) = 0$. The general rule subtracts the starting value.

### Concrete-to-Abstract Model

#### Concrete case: a car's position and speed

A car's position (in meters from a start marker) is $s(t) = t^2$, with $t$ in seconds. Its velocity is the derivative of position, $v(t) = s'(t) = 2t$ m/s. The table shows position and velocity at a few times.

| $t$ (s) | $s(t) = t^2$ (m) | $v(t) = 2t$ (m/s) |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | 1 | 2 |
| 2 | 4 | 4 |
| 3 | 9 | 6 |

Two ways to find how far the car moves between $t = 1$ and $t = 3$:

- **By position:** $s(3) - s(1) = 9 - 1 = 8$ m.
- **By area under the velocity graph:** the shape under $v = 2t$ over $[1, 3]$ is a rectangle of width 2 and height 2 (area 4) topped by a triangle of base 2 and height 4 (area $\tfrac12 \cdot 2 \cdot 4 = 4$). The total is 8 (m/s × s = m).

Both give 8. This is not a coincidence, and the next section explains why. Here $s$ is a function whose derivative is $v$. Subtracting its values at the two ends gives the accumulated area under $v$.

#### Structural picture: the area under $y = x^2$

Below, the shaded region is the area we want. The recipe says its value is $F(3) - F(0)$ for any $F$ with $F' = x^2$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 330 240" width="330" height="240" role="img" aria-labelledby="t1 d1">  
 <title id="t1">Area under y = x^2 from 0 to 3 equals F(3) - F(0) (svg_diagram)</title>  
 <desc id="d1">Graph of y = x squared on the interval from x = 0 to x = 3, with the region under the curve shaded. Its area is 9.</desc>  
 <line x1="40" y1="200" x2="310" y2="200" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="200" x2="40" y2="10" stroke="currentColor" stroke-width="1.5" />  
 <path d="M40,200 L80,195 L120,180 L160,155 L200,120 L240,75 L280,20 L280,200 Z" fill="currentColor" fill-opacity="0.15" stroke="none" />  
 <polyline points="40,200 80,195 120,180 160,155 200,120 240,75 280,20" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="280" y1="200" x2="280" y2="20" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
 <text x="36" y="216" font-size="12" fill="currentColor">0</text>  
 <text x="276" y="216" font-size="12" fill="currentColor">3</text>  
 <text x="305" y="216" font-size="12" fill="currentColor">x</text>  
 <text x="14" y="24" font-size="12" fill="currentColor">9</text>  
 <text x="140" y="190" font-size="12" fill="currentColor">area = F(3) − F(0) = 9</text>  
 <text x="190" y="70" font-size="12" fill="currentColor">y = x²</text>  
</svg>

#### Antiderivative, defined and pinned down

An **antiderivative** of $f$ on an interval (a stretch of the number line with no gaps) is any function $F$ with $F'(x) = f(x)$ on that whole interval. Since constants have derivative 0, there is never just one antiderivative. $\frac{x^3}{3}$, $\frac{x^3}{3} + 5$, and $\frac{x^3}{3} - 100$ all have derivative $x^2$.

**Claim: any two antiderivatives of $f$ differ by a constant.**

*Step 1: a zero-slope fact.* Suppose $G'(x) = 0$ at every point of an interval. You know the sign of the derivative tells whether a function rises or falls. A slope that is zero everywhere never rises and never falls, so the graph is a horizontal line and $G$ is constant. (A fully rigorous proof uses the Mean Value Theorem, which comes later. The slope-sign link you already have is enough for our purposes.)

*Step 2: apply it to a difference.* Let $F$ and $G$ both satisfy $F' = f$ and $G' = f$. Then

$$
(F - G)' = F' - G' = f - f = 0.
$$

By Step 1, $F - G$ is a constant, so $G = F + C$.

The family $F(x) + C$ is therefore *all* the antiderivatives. Writing $\int f(x)\,dx = F(x) + C$ is the standard notation for "the whole family". It is called the **indefinite integral** because it has no limits $a$ and $b$.

### Deriving the Evaluation Theorem

Let $f$ be continuous on $[a, b]$, and let $A(x) = \int_a^x f(t)\,dt$ be the accumulation function. Let $F$ be *any* antiderivative of $f$.

**Step 1.** FTC part 1 says $A'(x) = f(x)$. So $A$ is itself an antiderivative of $f$.

**Step 2.** $F$ is also an antiderivative of $f$. By the claim above, the two differ by a constant:

$$
A(x) = F(x) + C.
$$

**Step 3: find $C$ using the easiest input.** At $x = a$, the accumulated area from $a$ to $a$ has zero width, so $A(a) = 0$. Plug in:

$$
0 = F(a) + C \quad\Longrightarrow\quad C = -F(a).
$$

**Step 4.** So $A(x) = F(x) - F(a)$. Set $x = b$ and recall that $A(b) = \int_a^b f(t)\,dt$:

$$
\boxed{\int_a^b f(x)\,dx = F(b) - F(a)}
$$

The shorthand $\big[F(x)\big]_a^b$ means "$F(b) - F(a)$".

```mermaid
graph TD
  A["A(x) = integral of f(t) from a to x"] -->|"part 1: A' = f"| B["A is an antiderivative of f"]
  C["F is any antiderivative: F' = f"] --> D["(A - F)' = f - f = 0"]
  B --> D
  D --> E["A - F is constant: A(x) = F(x) + C"]
  E -->|"A(a) = 0 (zero-width area)"| F2["C = -F(a)"]
  F2 --> G["integral from a to b of f = F(b) - F(a)"]
```

**Why the constant cannot hurt a definite integral.** If you use $F + C$ instead of $F$, you get $(F(b) + C) - (F(a) + C) = F(b) - F(a)$. The $C$ cancels, so any antiderivative gives the same answer.

**The invariant (the idea to hold on to).** The total change in a function $F$ over $[a, b]$ equals the accumulated rate $F'$ over that interval:

$$
F(b) - F(a) = \int_a^b F'(x)\,dx.
$$

The car example is exactly this, with position $s$ and velocity $v = s'$.

### Reversing the Derivative Table

Reading each derivative rule backward gives an antiderivative table. Each row below is verified by differentiating the right-hand side, which is the only check you ever need.

| Function $f(x)$ | An antiderivative $F(x)$ | Check: $F'(x)$ |
| --- | --- | --- |
| $x^n$, $n \neq -1$ | $\dfrac{x^{n+1}}{n+1}$ | $\dfrac{(n+1)x^n}{n+1} = x^n$ |
| $e^x$ | $e^x$ | $e^x$ |
| $\dfrac{1}{x}$ | $\ln\lvert x\rvert$ | $\dfrac{1}{x}$ (see below) |
| $\cos x$ | $\sin x$ | $\cos x$ |
| $\sin x$ | $-\cos x$ | $-(-\sin x) = \sin x$ |

**Two details that need justification.**

*Why $n = -1$ is excluded.* The formula $\frac{x^{n+1}}{n+1}$ would put $0$ in the denominator, and $x^{0}/0$ is meaningless. The function $\frac{1}{x} = x^{-1}$ needs a different antiderivative, and the logarithm supplies it.

*Why $\ln|x|$ and not just $\ln x$.* For $x > 0$, $|x| = x$ and $\frac{d}{dx}\ln x = \frac{1}{x}$. For $x < 0$, $|x| = -x$, so $\ln|x| = \ln(-x)$. The chain rule (outer $\ln$, inner $-x$) gives

$$
\frac{d}{dx}\ln(-x) = \frac{1}{-x}\cdot(-1) = \frac{1}{x}.
$$

So $\ln|x|$ has derivative $\frac{1}{x}$ on *both* sides of zero. It is valid on any interval that does not contain $x = 0$.

**Linearity carries over.** If $F' = f$ and $G' = g$, then $(cF + dG)' = cf + dg$. So you can pull constants out and split sums when finding antiderivatives, exactly as with derivatives.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: $\int_0^3 x^2\,dx$, then confirmed from the definition

**Step 1: check the conditions.** $f(x) = x^2$ is a polynomial, so it is continuous everywhere, including on $[0, 3]$. The theorem applies.

**Step 2: find an antiderivative.** We need $F' = x^2$. The power rule multiplies by the old exponent and lowers it by 1. To end at exponent 2, start at exponent 3. But $(x^3)' = 3x^2$ is three times too large, so scale by $\frac13$:

$$
F(x) = \frac{x^3}{3}, \qquad F'(x) = \frac{3x^2}{3} = x^2 \;\checkmark
$$

**Step 3: evaluate the ends and subtract.**

$$
\int_0^3 x^2\,dx = F(3) - F(0) = \frac{3^3}{3} - \frac{0^3}{3} = 9 - 0 = 9.
$$

**Step 4: confirm against the limit definition (spiral back to Riemann sums).** Use $n$ right-endpoint rectangles with $\Delta x = \frac{3 - 0}{n} = \frac{3}{n}$ and $x_i = \frac{3i}{n}$:

$$
\sum_{i=1}^{n}\left(\frac{3i}{n}\right)^2\frac{3}{n} = \frac{27}{n^3}\sum_{i=1}^{n} i^2 = \frac{27}{n^3}\cdot\frac{n(n+1)(2n+1)}{6}.
$$

Cancel one factor of $n$ from top and bottom:

$$
\frac{27}{6}\cdot\frac{(n+1)(2n+1)}{n^2} = \frac{9}{2}\left(2 + \frac{3}{n} + \frac{1}{n^2}\right).
$$

As $n \to \infty$, $\frac{3}{n} \to 0$ and $\frac{1}{n^2} \to 0$, so the sum approaches $\frac92 \cdot 2 = 9$. ✓

*Why this matters:* the long road (limit of sums) and the short road ($F(3) - F(0)$) land on the same number. The short road works because of the derivation above.

#### Worked Example 2: a sign trap, $\int_0^{\pi}\sin x\,dx$

**Step 1.** $\sin x$ is continuous everywhere, so the theorem applies.

**Step 2.** The table says an antiderivative of $\sin x$ is $-\cos x$. The sign is where mistakes happen. Differentiate to be sure: $(-\cos x)' = -(-\sin x) = \sin x$ ✓. Using $+\cos x$ would give $-\sin x$, which is wrong.

**Step 3.**

$$
\Big[-\cos x\Big]_0^{\pi} = (-\cos\pi) - (-\cos 0) = (-(-1)) - (-1) = 1 + 1 = 2.
$$

*Sense check:* on $[0, \pi]$, $\sin x \ge 0$, so the signed area should be positive. The arch is about 1 tall and about 3.14 wide, and an area of 2 is plausible. ✓

#### Faded Practice 1 (one step removed)

We want $\int_1^4 \sqrt{x}\,dx$. Fill in the missing pieces.

- **Step 1:** Rewrite $\sqrt{x} = x^{1/2}$, so $n = \tfrac12 \neq -1$ and the power-reversal row applies. $f$ is continuous on $[1, 4]$ ✓.
- **Step 2:** The antiderivative is $F(x) = \dfrac{x^{\,?}}{?}$ (use the table row for $x^n$).
- **Step 3:** Compute $F(4) - F(1)$.

> [!question] Faded Step  
> Complete Steps 2 and 3. What are $F(x)$ and the value of the integral?

> [!check]- Answer & Why  
> **Step 2.** With $n = \frac12$, $n + 1 = \frac32$, so
>
> $$
> F(x) = \frac{x^{3/2}}{3/2} = \frac23 x^{3/2}.
> $$
>
> Check by differentiating: $\frac23\cdot\frac32 x^{1/2} = x^{1/2}$ ✓.
>
> **Step 3.** $4^{3/2} = (\sqrt4)^3 = 8$ and $1^{3/2} = 1$, so
>
> $$
> F(4) - F(1) = \frac23(8) - \frac23(1) = \frac{16}{3} - \frac{2}{3} = \frac{14}{3}.
> $$
>
> Sense check: over an interval of width 3, $\sqrt{x}$ runs from 1 to 2, so the area should lie between $3\cdot 1 = 3$ and $3\cdot 2 = 6$. $\frac{14}{3} \approx 4.67$ fits ✓.

#### Faded Practice 2 (mostly unassisted)

> [!question] Faded Step  
> Evaluate $\displaystyle\int_0^1 \left(e^x + 4x^3\right)dx$. Find an antiderivative of each piece, verify by differentiating, then subtract.

> [!check]- Answer & Why  
> Linearity lets you treat each term separately. An antiderivative of $e^x$ is $e^x$. For $4x^3$, the table gives $4\cdot\frac{x^4}{4} = x^4$. So
>
> $$
> F(x) = e^x + x^4, \qquad F'(x) = e^x + 4x^3 \;\checkmark
> $$
>
>
>
> $$
> F(1) - F(0) = (e + 1) - (e^0 + 0) = (e + 1) - 1 = e.
> $$
>
> The answer is $e \approx 2.718$. Sense check: on $[0,1]$ the integrand runs from $1$ (at $x=0$) to $e + 4$ (at $x=1$), and an area of about 2.7 sits comfortably between those extremes ✓.

#### Misconception Repair 1: "$\int x^n\,dx = \frac{x^{n+1}}{n+1}$ for every $n$, including $-1$"

The rule is true only when $n \neq -1$.

*Counterexample to the rule.* Put $n = -1$ into the formula: you get $\frac{x^0}{0}$, which is not a number. The rule does not even produce an answer. The missing antiderivative comes from a different family, namely $\ln|x|$, as verified above.

*A test of the repaired rule.* Evaluate $\displaystyle\int_{-2}^{-1}\frac{1}{x}\,dx$. The interval $[-2, -1]$ does not contain 0, and $\frac1x$ is continuous there, so the theorem applies:

$$
\Big[\ln|x|\Big]_{-2}^{-1} = \ln 1 - \ln 2 = -\ln 2 \approx -0.693.
$$

The answer is negative because $\frac{1}{x} < 0$ on that interval, so this is *signed* area, with the region below the axis counting negatively. Writing $\ln x$ instead of $\ln|x|$ would ask for the logarithm of a negative number, which is undefined. That is why the absolute value matters.

#### Misconception Repair 2: "The constant $C$ can always be dropped"

*Where it is safe, and why.* In a **definite** integral, $F(b) - F(a)$ makes $C$ cancel, so any single antiderivative will do.

*Where it is not safe.* In an **indefinite** integral you are naming the *whole family*, and $C$ is what encodes which member you mean. Back to the car, where $v(t) = 2t$:

$$
s(t) = \int 2t\,dt = t^2 + C.
$$

If the car starts at the 5 m mark, $s(0) = 5$ forces $0 + C = 5$, so $s(t) = t^2 + 5$. Dropping $C$ would put the car at $t^2$, which is 5 m away from where it actually is at every moment. Whenever a starting value is given, $C$ is how you use it.

#### Boundary Condition: continuity on $[a, b]$ is required

Try the theorem on $\displaystyle\int_{-1}^{1}\frac{1}{x^2}\,dx$. An antiderivative is $F(x) = -\frac1x$ (check: $\left(-x^{-1}\right)' = x^{-2}$ ✓). A careless evaluation gives

$$
F(1) - F(-1) = (-1) - (1) = -2.
$$

This answer cannot be right. The integrand $\frac{1}{x^2}$ is positive everywhere, so any area under it must be positive. Two things went wrong:

- $\frac{1}{x^2}$ is not defined at $x = 0$, and it shoots upward without limit nearby (an *infinite discontinuity*). The function is not continuous on $[-1, 1]$, so the theorem's condition fails.
- $F(x) = -\frac1x$ is not defined at $0$ either, so it is not an antiderivative on the whole interval.

*What the area actually does.* On $[0.01, 1]$ the function is continuous, so the theorem is valid there: $F(1) - F(0.01) = -1 + 100 = 99$. On $[0.001, 1]$ it is $999$. The area grows without bound as the left end approaches $0$. The Riemann sums do not settle to a finite number, so no finite value exists.

### Bridge for Later Units (Physics and Machine Learning)

Later chapters work with functions that have several inputs. Two facts from this unit carry over unchanged, and the default I have taken is to state them only in single-variable terms here.

- **Total change = accumulated rate.** $F(b) - F(a) = \int_a^b F'$. A quantity's change over a long stretch is the sum of (rate × small step) pieces. Physics uses this for displacement, work, and energy. Training a model uses the same idea: a total change in a score is the sum of many small changes.
- **Verify a candidate by differentiating it.** To check whether $F$ is an antiderivative of $f$, compute $F'$ and compare. This test is cheap, mechanical, and always available.

The new objects needed for several inputs are introduced in later units. Nothing in this unit depends on them.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why $\int_a^b f(x)\,dx = F(b) - F(a)$ for any antiderivative $F$. Your explanation should name (i) the role of $A'(x) = f(x)$, (ii) why $A$ and $F$ differ only by a constant, (iii) why $A(a) = 0$, and (iv) why it does not matter which antiderivative you pick.

> [!check]- Answer & Why  
> (i) FTC part 1 says the accumulation function $A(x) = \int_a^x f(t)\,dt$ has $A' = f$, so $A$ is an antiderivative of $f$.
>
> (ii) $F$ is also an antiderivative, so $(A - F)' = f - f = 0$. A function with zero slope everywhere is constant, so $A(x) = F(x) + C$.
>
> (iii) $A(a)$ is the accumulated area from $a$ to $a$, a region of zero width, so $A(a) = 0$. This gives $0 = F(a) + C$, so $C = -F(a)$.
>
> (iv) Then $A(b) = F(b) - F(a)$. If you replaced $F$ with $F + K$, both terms gain $K$ and the $K$ cancels, so every antiderivative gives the same answer.
>
> The logical order matters: the antiderivative property comes from part 1, and the constant is pinned by the zero-width starting point.

> [!question] Exit Check 2: Novel application (rate to total, with a starting value)  
> A tank is being filled. At time $t$ minutes the *rate* of water flowing in is $r(t) = 3t^2$ liters per minute, and the tank holds 4 liters at $t = 0$.
>
> 1. How many liters flow in between $t = 1$ and $t = 2$?
> 2. Find $V(t)$, the amount of water in the tank at time $t$.
> 3. Use $V$ to confirm your answer to part 1.

> [!check]- Answer & Why  
> **1.** $r$ is continuous, so use $F(t) = t^3$ (check: $(t^3)' = 3t^2$ ✓):
>
> $$
> \int_1^2 3t^2\,dt = 2^3 - 1^3 = 8 - 1 = 7 \text{ liters}.
> $$
>
> **2.** The amount in the tank is an antiderivative of the rate, so $V(t) = t^3 + C$. The starting value $V(0) = 4$ gives $C = 4$, so $V(t) = t^3 + 4$. This is the case where $C$ must *not* be dropped.
>
> **3.** $V(2) - V(1) = (8 + 4) - (1 + 4) = 12 - 5 = 7$ ✓. The 4 liters cancel in the difference, which is why part 1 did not need the starting amount.

> [!question] Exit Check 3: Transfer (guess-and-check and boundaries)  
> (a) Evaluate $\displaystyle\int_0^1 e^{2x}\,dx$. Start by guessing $e^{2x}$ as an antiderivative, differentiate it with the chain rule, and repair the guess.
>
> (b) Show that $F(x) = x\ln x - x$ is an antiderivative of $\ln x$ on $x > 0$ by differentiating it.
>
> (c) A classmate computes $\displaystyle\int_{-1}^{2}\frac1x\,dx$ as $\ln 2 - \ln 1 = \ln 2$. Identify the error.

> [!check]- Answer & Why  
> **(a)** The guess $e^{2x}$ has derivative $e^{2x}\cdot 2 = 2e^{2x}$, which is twice the target, so halve it: $F(x) = \tfrac12 e^{2x}$. Check: $F'(x) = \tfrac12\cdot 2e^{2x} = e^{2x}$ ✓. Then
>
> $$
> \Big[\tfrac12 e^{2x}\Big]_0^1 = \tfrac12 e^{2} - \tfrac12 e^{0} = \frac{e^2 - 1}{2} \approx 3.19.
> $$
>
> **(b)** Use the product rule on $x\ln x$: $(x\ln x)' = 1\cdot\ln x + x\cdot\frac1x = \ln x + 1$. Subtract the derivative of $x$, which is 1: $F'(x) = \ln x + 1 - 1 = \ln x$ ✓.
>
> **(c)** Two errors. First, the interval $[-1, 2]$ contains $0$, where $\frac1x$ has an infinite discontinuity, so the continuity condition fails and the theorem does not apply. Second, the answer uses $\ln|x|$ incorrectly: $\ln|2| - \ln|-1| = \ln 2 - 0$ matches the number they got only by accident, because they treated $\ln|x|$ as an antiderivative across the break at 0. No finite value exists, since the area on each side of 0 grows without bound.

### Retention Anchors

**Core primitives**

- **Antiderivative:** $F$ is an antiderivative of $f$ when $F' = f$. Any two differ by a constant: $G = F + C$.
- **Evaluation theorem:** $\displaystyle\int_a^b f(x)\,dx = F(b) - F(a) = \big[F(x)\big]_a^b$.
- **Reversed table:**
  - $x^n \to \frac{x^{n+1}}{n+1}$ for $n \neq -1$
  - $e^x \to e^x$
  - $\frac1x \to \ln|x|$
  - $\cos x \to \sin x$
  - $\sin x \to -\cos x$

**Causal edges (why each step is true)**

- Part 1 ($A' = f$) makes the accumulation function an antiderivative.
- Zero derivative on an interval means constant, so $A = F + C$.
- Zero-width area gives $A(a) = 0$, which fixes $C = -F(a)$.
- In $F(b) - F(a)$ the constants cancel, so any antiderivative works for a definite integral.
- Every table row is verified by differentiating the answer, never by trusting memory.

**Boundary conditions**

- **$n = -1$:** $\frac{x^{n+1}}{n+1}$ fails because it divides by zero. Use $\ln|x|$, valid only on intervals that avoid $0$.
- **Continuity on $[a, b]$ is required.** $\int_{-1}^{1}\frac{1}{x^2}\,dx \neq -2$, because the integrand has an infinite discontinuity at $0$ and the area is unbounded.
- **Keep $C$ when a starting value is given** (position, volume, initial condition). Drop it only inside $F(b) - F(a)$, where it cancels.
- **Signed area:** a negative result means more of the region lies below the axis than above it.

**Spiral link and next step.** The Riemann-sum calculation of $\int_0^3 x^2\,dx = 9$ is now confirmed by two independent methods. The next unit (ch05.it06) runs the chain rule backward to handle integrals whose integrand is a composition.
