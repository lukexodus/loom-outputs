## Local linearity: the derivative as the best linear approximation

### Advance Organizer

**Where you are.** You can already compute a derivative $f'(a)$, the slope of a curve at one input $a$. This unit puts that number to work: **predicting nearby values** of a function without computing the function there.

**Refresher (ch02.it02).** $f'(x)$ is itself a function that gives the slope at each input, and the power rule says $\frac{d}{dx}x^n = n x^{n-1}$ for positive integers $n$.

**Terms for this unit**

| Term | Plain meaning |
| --- | --- |
| Linear | Graphs as a straight line |
| Approximation | A deliberately close stand-in for the true value |
| Error | True value minus the approximation |
| Local | Near one chosen input $a$ |
| Tangent line | The line through $(a, f(a))$ with slope $f'(a)$ |

> [!question] Entry Prediction  
> A cart's position is $s(t) = t^2$ meters. At $t = 2$ s it is at 4 m, moving at 4 m/s. You predict its position 0.03 s later by pretending the speed stays at 4 m/s, and your prediction misses by some amount.
>
> If you predict only **half as far ahead** (0.015 s), is the miss (a) about the same, (b) half as big, or (c) a quarter as big? Commit before reading on.

> [!check]- Answer & Why  
> **(c), a quarter as big.** Halving the time gives the speed only half as long to drift from 4 m/s, *and* the amount it drifts is also only half as large. Half times half is a quarter. The numbers below confirm it.

### Intuition to Formalism

#### Concrete: the cart

Distance is approximately starting position plus speed times elapsed time:

$$
s(2.03) \approx 4 \text{ m} + (4 \text{ m/s})(0.03 \text{ s}) = 4.12 \text{ m}
$$

Now expand the true value:

$$
(2 + 0.03)^2 = 4 + 2(2)(0.03) + 0.03^2 = 4 + 0.12 + 0.0009 = 4.1209
$$

The pieces are **starting value** (4), **slope × step** (0.12), and **leftover** (0.0009). So $(2.03)^2 \approx 4.12$, and the leftover is the error.

#### Representational: the gap between curve and tangent

The picture uses large steps so the gap is visible.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 390" role="img" font-family="sans-serif" font-size="13">  
<title>Tangent-line error quarters when the step halves (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="390" fill="`#ffffff`" />  
<line x1="60" y1="340" x2="490" y2="340" stroke="`#444444`" />  
<line x1="60" y1="340" x2="60" y2="30" stroke="`#444444`" />  
<path d="M83 300 Q278.5 218.4 474 44.3" fill="none" stroke="`#1f5fbf`" stroke-width="2.5" />  
<line x1="83" y1="308" x2="474" y2="90.4" stroke="`#c45a00`" stroke-width="2" />  
<line x1="198" y1="244" x2="198" y2="340" stroke="`#888888`" stroke-dasharray="4 4" />  
<line x1="313" y1="180" x2="313" y2="340" stroke="`#888888`" stroke-dasharray="4 4" />  
<line x1="428" y1="116" x2="428" y2="340" stroke="`#888888`" stroke-dasharray="4 4" />  
<line x1="313" y1="172" x2="313" y2="180" stroke="`#c00000`" stroke-width="5" />  
<line x1="428" y1="84" x2="428" y2="116" stroke="`#c00000`" stroke-width="5" />  
<circle cx="198" cy="244" r="4" fill="`#000000`" />  
<text x="190" y="232" text-anchor="end" fill="`#000000`">(2, 4)</text>  
<text x="303" y="160" text-anchor="end" fill="`#c00000`">gap 0.25 at h = 0.5</text>  
<text x="416" y="76" text-anchor="end" fill="`#c00000`">gap 1 at h = 1</text>  
<text x="480" y="40" fill="`#1f5fbf`">curve</text>  
<text x="434" y="134" fill="`#c45a00`">tangent</text>  
<text x="198" y="357" text-anchor="middle" fill="`#000000`">2</text>  
<text x="313" y="357" text-anchor="middle" fill="`#000000`">2.5</text>  
<text x="428" y="357" text-anchor="middle" fill="`#000000`">3</text>  
<text x="260" y="380" text-anchor="middle" fill="`#000000`">Curve y = x², tangent y = 4x − 4 (svg_diagram)</text>  
</svg>

The same pattern holds with small steps:

| Step $h$ | True $(2+h)^2$ | Tangent estimate $4+4h$ | Error | Error ÷ $h$ |
| --- | --- | --- | --- | --- |
| 0.1 | 4.41 | 4.4 | 0.01 | 0.1 |
| 0.05 | 4.2025 | 4.2 | 0.0025 | 0.05 |
| 0.025 | 4.100625 | 4.1 | 0.000625 | 0.025 |
| −0.1 | 3.61 | 3.6 | 0.01 | −0.1 |

Each halving of $h$ divides the error by **4**. The last column shows something stronger than "the error gets small": the error becomes small **even when compared with the step**.

#### Abstract: the invariant rule

Write $h$ for the step away from $a$, and $E(h)$ for the error:

$$
f(a+h) = f(a) + f'(a)\,h + E(h), \qquad \frac{E(h)}{h} \to 0 \text{ as } h \to 0
$$

Dropping $E(h)$ gives the **linear approximation**:

$$
f(a+h) \approx f(a) + f'(a)\,h
$$

With $x = a + h$, this is the point-slope form of the tangent line: $L(x) = f(a) + f'(a)(x-a)$.

### First-Principles Mechanism & Misconceptions

#### Why the error beats the step

**1. Define the error** as what the tangent line misses:

$$
E(h) = f(a+h) - f(a) - f'(a)h
$$

**2. Divide by $h$**, where $h \neq 0$:

$$
\frac{E(h)}{h} = \frac{f(a+h)-f(a)}{h} - f'(a)
$$

The first term is the secant slope, the average rate of change from $a$ to $a+h$.

**3. Take the limit.** By the definition of the derivative, the secant slope approaches $f'(a)$, so

$$
\frac{E(h)}{h} \to f'(a) - f'(a) = 0
$$

**The causal picture:** $E(h) = (\text{secant slope} - \text{tangent slope}) \times h$. You are multiplying two things that both shrink: the step, and the mismatch in slopes.

#### "Differentiable" means locally linear

A function is **differentiable at $a$** when the limit $f'(a)$ exists. Steps 1–3 show that such a function has a line whose error divided by $h$ goes to 0.

The reverse also works. Suppose some slope $m$ gives $f(a+h) = f(a) + mh + E(h)$ with $E(h)/h \to 0$. Subtract $f(a)$ and divide by $h$:

$$
\frac{f(a+h)-f(a)}{h} = m + \frac{E(h)}{h} \to m
$$

So $f'(a)$ exists and equals $m$. **Exactly one slope passes this test**, which is why the tangent line is called the *best* linear approximation near $a$.

#### Worked Example: estimate $\sqrt{4.1}$

**Step 1. Choose $f$ and $a$.** Take $f(x) = \sqrt{x}$ and $a = 4$, because 4 is close to 4.1 and its square root is known. Then $h = 0.1$.

**Step 2. Find the slope function.** Multiply by the conjugate to remove the $0/0$:

$$
\frac{\sqrt{x+h}-\sqrt{x}}{h} = \frac{(x+h)-x}{h\left(\sqrt{x+h}+\sqrt{x}\right)} = \frac{1}{\sqrt{x+h}+\sqrt{x}} \to \frac{1}{2\sqrt{x}}
$$

**Step 3. Evaluate at $a$,** where both numbers are easy: $f(4) = 2$ and $f'(4) = \tfrac14$.

**Step 4. Assemble** starting value plus slope times step:

$$
\sqrt{4.1} \approx 2 + \tfrac14(0.1) = 2.025
$$

**Step 5. Check.** The true value is $2.024846\ldots$, so the estimate is too high by about $0.000154$.

#### How big is that error, exactly?

Let $s = \sqrt{a}$ and $t = \sqrt{a+h}$, so $h = t^2 - s^2$. Then:

$$
\text{estimate} - \text{true} = s + \frac{t^2-s^2}{2s} - t = \frac{t^2 - 2st + s^2}{2s} = \frac{(t-s)^2}{2s}
$$

The conjugate gives $t - s = \dfrac{h}{t+s}$, so

$$
\text{estimate} - \text{true} = \frac{h^2}{2s\,(t+s)^2}
$$

At $a = 4$ and small $h$, $t$ is near 2, so the error is about $h^2/64$. For $h = 0.1$ that predicts $0.000156$, close to the actual $0.000154$. Halving $h$ therefore divides this error by *about* 4.

#### Misconception 1: "The tangent estimate is equally good far away"

> [!question] Predict  
> Using the same tangent line at $a = 4$, how far off is the estimate of $\sqrt{25}$?

> [!check]- Answer & Why  
> **Refute:** $h = 21$, so the estimate is $2 + 21/4 = 7.25$. The true value is 5, an error of 2.25.
>
> **Repair:** "$E(h)/h \to 0$" is a statement about $h$ approaching 0. It promises nothing about large $h$. The line keeps slope $\tfrac14$, while the curve keeps flattening.

**Boundary condition.** How near is "near enough" depends on the function and on the error you can tolerate. For $x^2$ at $a=2$, keeping the error below 0.01 requires $h^2 < 0.01$, which means $\lvert x - 2\rvert < 0.1$.

#### Misconception 2: "Halving $h$ halves the error"

> [!question] Predict  
> For $x^2$, the error at step $h$ is $h^2$. What is it at step $h/2$?

> [!check]- Answer & Why  
> **Refute:** $(h/2)^2 = h^2/4$, a quarter.
>
> **Repair:** Halving applies to the *predicted change* $f'(a)h$. The *leftover* behaves differently. It is exactly a quarter for $x^2$, about a quarter for $\sqrt{x}$ at 4, and other ratios are possible for other functions. Differentiability alone guarantees only that $E(h)/h \to 0$.

#### Differentials: bookkeeping for small changes

For $y = f(x)$, these three quantities have different jobs:

| Symbol | Meaning |
| --- | --- |
| $dx$ | The input change you choose (the same as $h$) |
| $\Delta y = f(x+dx) - f(x)$ | The **true** change along the curve |
| $dy = f'(x)\,dx$ | The change along the **tangent line** |

**Convention, stated explicitly:** you may see "$dy \approx f'(x)\,dx$", where $dy$ informally means the true change. This unit uses the standard definitions: $dy = f'(x)\,dx$ exactly, and $\Delta y \approx dy$.

**Worked example.** A square's side is 5 cm and grows by 0.02 cm. Its area is $A = x^2$.

1. The slope function is $A'(x) = 2x$, so $A'(5) = 10$ cm² per cm.
2. The estimated change is $dA = 10 \times 0.02 = 0.2$ cm².
3. The true change is $\Delta A = 5.02^2 - 25 = 0.2004$ cm².
4. The leftover is $0.0004 = 0.02^2$.

**About $dy/dx$.** The derivative is *defined* as the limit of $\Delta y / \Delta x$, not as one tiny number divided by another. For $x^2$, any actual nonzero $\Delta x$ gives $\Delta y/\Delta x = 2x + \Delta x$, which is not quite $f'(x)$. Dividing the differentials does give $f'(x)$, but only because $dy$ was defined using the already-computed derivative.

#### Faded Example

> [!question] Estimate $\sqrt{8.8}$  
> Fill in each blank.
>
> 1. $f(x) = \sqrt{x}$, $a =$ ___ , $h =$ ___
> 2. $f(a) =$ ___ , $f'(a) =$ ___
> 3. $\sqrt{8.8} \approx$ ___
> 4. Is the estimate too high or too low?

> [!check]- Answer & Why
>
> 1. $a = 9$, the nearby perfect square, and $h = -0.2$. A step may be negative.
> 2. $f(9) = 3$ and $f'(9) = \dfrac{1}{2\sqrt9} = \dfrac16$.
> 3. $3 + \tfrac16(-0.2) \approx 2.96667$.
> 4. **Too high.** The error formula $(t-s)^2/(2s)$ is a square over a positive number, so it is positive on either side of $a$. The true value is about $2.96648$.

### Contrasting Cases

| Case | Line used | Size of error | Effect of halving a small $h$ |
| --- | --- | --- | --- |
| $x^2$ at 2 | Tangent $4+4h$ | $h^2$ | Exactly ¼ |
| $\sqrt{x}$ at 4 | Tangent $2+h/4$ | About $h^2/64$ | About ¼ |
| $x^3$ at 0 | Tangent $0$ | $\lvert h\rvert^3$ | Exactly ⅛ |
| $3x+1$ anywhere | The line itself | 0 | Stays 0 |
| **Non-example:** $x^2$ at 2 | Secant $4+5h$ | $\lvert h^2-h\rvert$ | About ½ |

The $x^3$ row comes from $(0+h)^3 = h^3$ with slope $3(0)^2 = 0$.

**Why the secant fails.** It passes through $(2,4)$ and $(3,9)$, so it is perfect at $h = 1$. Near $a$, however:

$$
(4+4h+h^2) - (4+5h) = h^2 - h, \qquad \frac{h^2-h}{h} = h - 1 \to -1
$$

The ratio does not go to 0. At $h = 0.01$, the secant misses by 0.0099 and the tangent by only 0.0001. Passing through the right point is not enough; the slope must be right too.

### Bridge for Physics 02 and Machine Learning: two inputs

This is a preview and is not part of the exit check.

Take $f(x,y) = x^2 + y^2$ at $(1,2)$, where $f = 5$. Step by $h$ in $x$ and $k$ in $y$:

$$
(1+h)^2 + (2+k)^2 = 5 + \underbrace{2h + 4k}_{\text{linear part}} + \underbrace{h^2 + k^2}_{\text{error}}
$$

- The **2** is the rate when only $x$ changes, and the **4** is the rate when only $y$ changes. These are called **partial derivatives**.
- Listed together, $(2,4)$ is called the **gradient**, written $\nabla f$.
- The linear part is a dot product: $(2,4)\cdot(h,k)$.

For $h = 0.03$ and $k = -0.01$, the estimate is $5 + 0.06 - 0.04 = 5.02$. The true value is $5.021$.

The idea carries over directly: **new value ≈ old value + gradient · step**. In machine learning, this predicts how a small change in a model's settings changes its measured error.

### Exit Check (Unassisted Production)

Close the material above and work on paper.

> [!question] 1. Mechanism recall  
> Starting from the definition of $E(h)$, show why $E(h)/h \to 0$ when $f'(a)$ exists.

> [!check]- Answer & Why  
> $E(h) = f(a+h) - f(a) - f'(a)h$. Dividing by $h \neq 0$:
>
> $$
> \frac{E(h)}{h} = \frac{f(a+h)-f(a)}{h} - f'(a) \to f'(a) - f'(a) = 0
> $$
>
> The secant slope approaches the tangent slope, so their mismatch vanishes.

> [!question] 2. Production  
> Estimate $(3.04)^2$ and $\sqrt{24.5}$ using tangent lines. Then predict what happens to each error if the step is halved.

> [!check]- Answer & Why  
> **$(3.04)^2$:** $a=3$, $h=0.04$, slope $6$. The estimate is $9 + 6(0.04) = 9.24$. The error is $h^2 = 0.0016$, and halving $h$ gives exactly $0.0004$.
>
> **$\sqrt{24.5}$:** $a=25$, $h=-0.5$, slope $\tfrac{1}{10}$. The estimate is $5 - 0.05 = 4.95$. The error is about $0.00025$, and halving $h$ divides it by about 4, because the square-root error is approximately a constant times $h^2$ near $a$.

> [!question] 3. Discrimination  
> Two lines pass through $(3,9)$ on $y = x^2$. Their errors (true minus line) are:
>
| $h$ | Line P | Line Q |
| --- | --- | --- |
| 0.1 | 0.11 | 0.01 |
| 0.05 | 0.0525 | 0.0025 |
>
> Which is the tangent? What is the other line's slope?

> [!check]- Answer & Why  
> **Q is the tangent:** its error divided by $h$ is $0.1$, then $0.05$, heading to 0.
>
> **P has slope 5.** Its error divided by $h$ is $1.1$, then $1.05$, heading to 1. That limit is the slope mismatch, so P's slope is $6 - 1 = 5$.

> [!question] 4. Novel transfer  
> A cube has side 10 cm, and the side may be 0.1 cm longer than measured. Use a differential to estimate the extra volume. Then find the true extra volume and explain the difference.

> [!check]- Answer & Why  
> $V = x^3$, so $dV = 3x^2\,dx = 3(100)(0.1) = 30$ cm³.
>
> The true change is $\Delta V = 10.1^3 - 10^3 = 30.301$ cm³.
>
> The difference, $0.301$, is what the expansion leaves out: $3(10)(0.1)^2 + (0.1)^3$. Every leftover term has at least two factors of the step.

> [!question] 5. Spiral link: secants and tangents  
> For $x^2$, find the average rate of change from 2 to $2+h$. Use it to explain why the tangent estimate at 2 has error $h^2$.

> [!check]- Answer & Why
>
> $$
> \frac{(2+h)^2 - 4}{h} = 4 + h
> $$
>
> The secant slope exceeds the tangent slope, 4, by exactly $h$. Over a step of length $h$, that mismatch produces an error of $h \times h = h^2$.

### Retention Anchors

**Primitives**

- Linear approximation: $f(a+h) \approx f(a) + f'(a)h$
- Error test: $E(h)/h \to 0$
- Differentials: $dy = f'(x)\,dx$, and $\Delta y \approx dy$

**Causal edges**

- Secant slope approaches tangent slope → error shrinks faster than the step
- Slope mismatch × step → error
- Error ratio goes to 0 ⇔ differentiable, with that line's slope equal to $f'(a)$

**Refuted**

- ✗ "Equally accurate everywhere." The guarantee is local, near $a$.
- ✗ "Half the step, half the error." For $x^2$, the error becomes a quarter.
- ✗ "$dy/dx$ is just tiny ÷ tiny." The derivative is a limit.
