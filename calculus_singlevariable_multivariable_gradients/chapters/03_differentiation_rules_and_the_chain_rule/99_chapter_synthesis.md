## Chapter 3 Synthesis: Differentiation rules and the chain rule

This chapter built a toolkit in layers. The product and quotient rules handle two pieces combined by multiplication or division. The chain rule handles one piece fed into another. The limits $\frac{\sin\theta}{\theta}\to1$ and $\frac{e^h-1}{h}\to1$ supplied the raw facts that make the exponential, logarithm, and trig derivatives possible. Now the job is to recognize which tool a problem calls for, and to combine tools in a single problem.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A[Difference quotient: change in output over change in input] --> B[Product rule: two factors change, two strips, two terms]
  A --> C[Chain rule: local linear approximations multiply]
  B --> D[Reciprocal rule: derivative of 1 over g is minus g prime over g squared]
  D --> E[Quotient rule: f prime g minus f g prime over g squared]
  B --> E
  F[Squeeze theorem with area nesting] --> G[Limit: sin θ over θ tends to 1]
  G --> H[Limit: cos θ minus 1 over θ tends to 0]
  G --> I[Derivative of sin x is cos x]
  H --> I
  I --> J[Derivative of cos x is minus sin x]
  I --> K[Derivative of tan x via quotient rule: 1 over cos squared x]
  E --> K
  L[Defining e: limit of e^h minus 1 over h equals 1] --> M[Derivative of e^x is e^x]
  M --> N[Derivative of a^x: rewrite as e^(x ln a), chain rule gives a^x ln a]
  C --> N
  M --> O[Derivative of ln x is 1 over x, from inverse slopes]
  C --> P[Composite forms: sin of u, e^u, ln of u, each times u prime]
  I --> P
  M --> P
  O --> P
  B --> Q[Mixed problems: rules nest layer by layer]
  E --> Q
  P --> Q
```

### Side-by-Side Discrimination Table

|  | **Product rule** | **Quotient rule** | **Chain rule** |
| --- | --- | --- | --- |
| **Trigger** | Two differentiable pieces **multiplied**: $f\cdot g$ | Two differentiable pieces **divided**: $f/g$ with $g\neq0$ | One function **inside** another: $f(g(x))$ |
| **Formula** | $f'g+fg'$ | $\dfrac{f'g-fg'}{g^2}$ | $f'(g(x))\cdot g'(x)$ |
| **Core idea** | Two strips of a rectangle add | Product rule plus the shrinking effect of a growing bottom | Rates multiply through the layers |
| **Classic failure** | Writing $f'g'$ | Wrong order (sign flip), or squaring only part of $g$ | Forgetting the inner derivative, or evaluating $f'$ at $x$ instead of $g(x)$ |
| **Quick check** | Test on $x\cdot x=x^2$ | Test on $x^5/x^2$ or $1/x$ | Test on $\sin(3x)$ (should gain a factor of 3) |

|  | **Power rule** $(x^n)'=nx^{n-1}$ | **Exponential rule** $(a^x)'=a^x\ln a$ |
| --- | --- | --- |
| **Where the variable sits** | In the **base**, with a constant exponent | In the **exponent**, with a constant base |
| **Example** | $x^3\to3x^2$ | $3^x\to3^x\ln3$ |
| **Classic failure** | Applying it to $x^x$ or $2^x$ (variable exponent) | Applying it to $x^3$ |
| **Special case** | None | $a=e$ gives $\ln e=1$, so $(e^x)'=e^x$ |

|  | **Derivative of $\sin x,\cos x,\tan x$** | **Derivative of $e^x,\ln x$** |
| --- | --- | --- |
| **Foundational limit** | $\frac{\sin\theta}{\theta}\to1$ and $\frac{\cos\theta-1}{\theta}\to0$ | $\frac{e^h-1}{h}\to1$ |
| **Unit requirement** | **Radians only**; degrees add a factor $\frac{\pi}{180}$ | None, but $\ln g(x)$ needs $g(x)>0$ |
| **Domain caveat** | $\tan x$ needs $\cos x\neq0$ | $\ln x$ needs $x>0$ |
| **Sign trap** | $(\cos x)'=-\sin x$, with a minus | No sign surprises, but $(\ln x)'=1/x$ is easy to misremember as $\ln$ of something |

**Common threads in the failures:** most errors come from applying the rule for the *outer* structure and forgetting what is *inside*. Naming $f, g, f', g'$ in a column before doing any algebra prevents most of them.

### Interleaved Practice Set

> [!question] **Problem 1: Which rule first?**  
> Differentiate $y = x^2 e^{3x}$. Before computing, state the outermost structure (is the top-level operation a product, quotient, or composition?) and identify any hidden chain rule.

> [!check]- Answer & Why  
> **Outermost structure: a product** of $f=x^2$ and $g=e^{3x}$. The factor $e^{3x}$ is itself a composition, so it needs the chain rule.
>
> - $f=x^2,\ f'=2x$
> - $g=e^{3x},\ g'=e^{3x}\cdot3$ (chain rule: outer $e^u$ gives $e^u$, inner $3x$ gives $3$)
>
> $$
> y'=f'g+fg'=2x\,e^{3x}+x^2\cdot3e^{3x}=e^{3x}(2x+3x^2)=x\,e^{3x}(2+3x).
> $$
>
> **Why:** the top-level operation is multiplication, so the product rule goes first. The chain rule appears only inside one factor. A common slip is to forget the $3$ from the inner layer, which reduces $g'$ to $e^{3x}$.

> [!question] **Problem 2: Quotient or simplify?**  
> Differentiate $y=\dfrac{\sin x}{x^2}$, and then separately differentiate $y=\dfrac{x^5}{x^2}$. For which one is the quotient rule the best first choice, and what should you do with the other?

> [!check]- Answer & Why  
> **For $\dfrac{\sin x}{x^2}$:** no simplification is possible, so use the quotient rule.
>
> - $f=\sin x,\ f'=\cos x,\ g=x^2,\ g'=2x$
>
>
>   $$
>   y'=\frac{x^2\cos x-2x\sin x}{x^4}=\frac{x\cos x-2\sin x}{x^3}\quad(x\neq0).
>   $$
>
> **For $\dfrac{x^5}{x^2}$:** simplify first to $x^3$, so $y'=3x^2$. Use the quotient rule only as a check: $\dfrac{5x^4\cdot x^2-x^5\cdot2x}{x^4}=\dfrac{3x^6}{x^4}=3x^2$. ✓
>
> **Why:** the decision trigger is whether the fraction simplifies. Note also that the valid domain comes from the **original** expression, so $x=0$ is excluded for $\dfrac{x^5}{x^2}$ even though $x^3$ is defined there.

> [!question] **Problem 3: Nested layers with a log and a trig function**  
> Differentiate $y=\ln\bigl(\cos(x^2)\bigr)$. Where is this function defined, near $x=0$ and in general?

> [!check]- Answer & Why  
> Three layers: outer $\ln u$, middle $\cos v$, inner $v=x^2$.
>
> - $\dfrac{d}{du}\ln u=\dfrac1u=\dfrac{1}{\cos(x^2)}$
> - $\dfrac{d}{dv}\cos v=-\sin v=-\sin(x^2)$
> - $\dfrac{d}{dx}x^2=2x$
>
> Multiply the rates:
>
> $$
> y'=\frac{1}{\cos(x^2)}\cdot\bigl(-\sin(x^2)\bigr)\cdot2x=-2x\tan(x^2).
> $$
>
> **Domain:** $\ln$ requires $\cos(x^2)>0$. This holds near $x=0$ (where $\cos 0=1$), and fails once $x^2$ reaches $\frac\pi2$, that is $|x|\ge\sqrt{\pi/2}$ (and in later intervals where $\cos(x^2)\le0$).
>
> **Why:** each layer contributes its own rate, evaluated at what *it* receives, and the rates multiply. The result happening to look like a $\tan$ is the quotient $\frac{\sin}{\cos}$ appearing, not a use of the $\tan$ derivative.

> [!question] **Problem 4: Spot the error**  
> A student writes: $\dfrac{d}{dx}\bigl(x^x\bigr)=x\cdot x^{x-1}=x^x$, and also $\dfrac{d}{dx}\sin(5x)=\cos(x)$. Explain what went wrong in each, and give a correct derivative for $2^x\sin x$ to show the right approach for a variable exponent combined with a trig function.

> [!check]- Answer & Why  
> **First error:** the power rule requires a *constant* exponent. Here the exponent is the variable $x$, so the power rule does not apply (this is the "variable exponent" boundary condition).
>
> **Second error:** the student swapped $\sin\to\cos$ for the outer layer but dropped both the inner argument and the inner derivative. Correct: $\dfrac{d}{dx}\sin(5x)=\cos(5x)\cdot5$.
>
> **Correct derivative of $2^x\sin x$:** this is a product, with $f=2^x,\ f'=2^x\ln2$ and $g=\sin x,\ g'=\cos x$:
>
> $$
> (2^x\sin x)'=2^x\ln2\cdot\sin x+2^x\cos x=2^x(\ln2\,\sin x+\cos x).
> $$
>
> **Why:** "which variable is in the exponent, and what is inside the function?" are the two questions that catch both errors. (The derivative of $x^x$ does exist; it needs the rewrite $x^x=e^{x\ln x}$ followed by the chain and product rules.)

### Novel Transfer Challenge

> [!question] **A cooling beaker and a rotating sensor**  
> The temperature of a liquid (in °C above room temperature) in a beaker follows $T(t)=\dfrac{80\,e^{-0.1t}}{1+t}$ where $t$ is time in minutes, $t\ge0$.
>
> **(a)** Find $T'(t)$ and decide whether the temperature is rising or falling for all $t\ge0$.
>
> **(b)** A sensor measures the beaker's temperature reading as $R(t)=\sin\bigl(T(t)/40\bigr)$ (an angle in radians). Using your answer from (a), write $R'(t)$ and compute its value at $t=0$.
>
> **(c)** If the sensor's angle were mistakenly programmed in degrees, but you used the formula from (b) anyway, what correction factor would the true rate of change need?

> [!check]- Answer & Why  
> **(a)** The top-level structure is a **quotient** with $f=80e^{-0.1t}$ and $g=1+t$. The numerator itself needs the **chain rule**.
>
> - $f=80e^{-0.1t},\ f'=80e^{-0.1t}\cdot(-0.1)=-8e^{-0.1t}$
> - $g=1+t,\ g'=1$
>
> $$
> T'(t)=\frac{f'g-fg'}{g^2}=\frac{-8e^{-0.1t}(1+t)-80e^{-0.1t}}{(1+t)^2}=\frac{-8e^{-0.1t}(11+t)}{(1+t)^2}.
> $$
>
> For all $t\ge0$, the numerator is negative ($e^{-0.1t}>0$ and $11+t>0$) and the denominator is positive, so $T'(t)<0$: the temperature is **always falling**. This matches intuition, since a growing bottom ($1+t$) and a decaying top both shrink the fraction.
>
> **(b)** $R=\sin(u)$ with inner $u=T/40$, so by the chain rule:
>
> $$
> R'(t)=\cos\!\Bigl(\frac{T(t)}{40}\Bigr)\cdot\frac{T'(t)}{40}.
> $$
>
> At $t=0$: $T(0)=80$, so $T/40=2$, and $T'(0)=\dfrac{-8\cdot1\cdot11}{1}=-88$. Therefore
>
> $$
> R'(0)=\cos(2)\cdot\frac{-88}{40}=-2.2\cos(2)\approx-2.2\times(-0.416)\approx0.916.
> $$
>
> Note the sign: although the temperature is falling, $\cos(2)<0$ makes the sensor reading *rise*. This is the chain rule's multiplication of rates at work, where a negative rate times a negative outer slope gives a positive result.
>
> **(c)** The formula $\frac{d}{d\theta}\sin\theta=\cos\theta$ holds only in radians. If the argument were measured in degrees, the true derivative with respect to the degree-valued angle picks up an extra factor of $\frac{\pi}{180}$. So the actual rate of change would be $\frac{\pi}{180}\cdot R'(t)$ computed with the formula from (b).
>
> **Why this works:** the problem needs a quotient rule (cooling model), a chain rule through an exponential (inside the numerator), a chain rule through a trig layer (sensor), a sign check using the cosine, and the radians-only boundary condition. Each rule was used where its structural trigger appeared, exactly as in the discrimination tables.
