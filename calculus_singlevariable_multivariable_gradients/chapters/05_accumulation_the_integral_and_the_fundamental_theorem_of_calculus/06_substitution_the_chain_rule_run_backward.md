## Substitution: the chain rule run backward

### Advance Organizer

**Goal.** Evaluate integrals like $\int 2x\cos(x^2)\,dx$ and $\int_0^1 x\,e^{x^2}\,dx$ by hand, and prove each answer correct by differentiating it.

**Two ideas you already own:**

- **Chain rule.** If $F$ is a function and $u(x)$ is a function inside it, then $\dfrac{d}{dx}F(u(x)) = F'(u(x))\cdot u'(x)$. Rates multiply along a pipeline.
- **Evaluation theorem.** If $F' = f$ (we say $F$ is an *antiderivative* of $f$), then $\int_a^b f(x)\,dx = F(b) - F(a)$.

**Vocabulary.** The *integrand* is everything between the $\int$ sign and the $dx$. An *inner function* is the piece sitting inside another function, like $x^2$ inside $\cos(x^2)$.

**When this procedure applies.** The integrand contains an inner function $u(x)$, and the derivative $u'(x)$ also appears as a factor, up to a constant multiple. If it doesn't, the procedure does not apply (see Boundary Conditions).

### Entry Prediction

> [!question] Entry Prediction  
> Two students want antiderivatives of (a) $2x\cos(x^2)$ and (b) $\cos(x^2)$. Both reason: "cosine becomes sine, and the inside stays," so both answer $\sin(x^2)$.
>
> Predict: is the answer correct for (a) only, (b) only, both, or neither? Test it by differentiating $\sin(x^2)$ with the chain rule.
>
> > [!check]- Answer & Why  
> > The chain rule gives $\dfrac{d}{dx}\sin(x^2) = \cos(x^2)\cdot 2x$.
> >
> > - **(a) is correct.** The derivative is exactly $2x\cos(x^2)$.
> > - **(b) is wrong.** The derivative carries an extra factor $2x$ that (b) never had.
> >
> > The guess "swap the outer function, keep the inside" works only when the inner function's derivative is already sitting in the integrand. Substitution turns that observation into a procedure.

### Conceptual Why + Worked Example

#### Why the rule works

Let $F$ be any antiderivative of $f$, so $F'(u) = f(u)$. Build the pipeline function $G(x) = F(u(x))$ and differentiate it with the chain rule:

$$
G'(x) = F'(u(x))\cdot u'(x) = f(u(x))\cdot u'(x).
$$

So $G(x) = F(u(x))$ is an antiderivative of $f(u(x))\,u'(x)$:

$$
\int f(u(x))\,u'(x)\,dx = F(u(x)) + C \quad\text{where } F' = f.
$$

Nothing else is being claimed. The rule is the chain rule read right to left.

```mermaid
flowchart LR
  X["x"] -->|"inner: u(x)"| U["u"]
  U -->|"outer: F"| G["G(x) = F(u(x))"]
  G -->|"differentiate: chain rule"| D["f(u(x)) times u'(x)"]
  D -->|"integrate: substitution undoes it"| G
```

#### The bookkeeping $du = u'(x)\,dx$

Writing $du = u'(x)\,dx$ is a labeling device. It lets you hide the inner function and its derivative inside one symbol, so the integrand looks like the simple integral $\int f(u)\,du$. The justification is the derivation above. The final check, differentiating your answer, is the real proof.

#### Worked Example A: $\int 2x\cos(x^2)\,dx$

1. **Find the inner function.** The $x^2$ sits inside $\cos$. Set $u = x^2$.
2. **Look for its derivative.** $u'(x) = 2x$, and the integrand has a factor $2x$. That factor is the license to substitute.
3. **Bookkeeping.** $du = 2x\,dx$. The whole piece $2x\,dx$ becomes $du$, and $\cos(x^2)$ becomes $\cos u$.
4. **Integrate in $u$.** $\int \cos u\,du = \sin u + C$, which is the table entry for cosine.
5. **Back-substitute.** Replace $u$ by $x^2$, giving $\sin(x^2) + C$. The answer must be written in the variable the question used.
6. **Verify.** $\dfrac{d}{dx}\sin(x^2) = 2x\cos(x^2)$, which matches the original integrand. ✓

#### Worked Example A, definite: $\int_0^1 2x\cos(x^2)\,dx$

The limits $0$ and $1$ are values of $x$. Once the integral is written in $u$, the limits must be $u$-values.

| Limit | $x$-value | $u = x^2$ |
| --- | --- | --- |
| lower | $0$ | $0$ |
| upper | $1$ | $1$ |

$$
\int_0^1 2x\cos(x^2)\,dx = \int_{u=0}^{u=1}\cos u\,du = \sin 1 - \sin 0 = \sin 1 \approx 0.8415.
$$

**Why change the limits?** The evaluation theorem applied to $G(x) = F(u(x))$ gives $G(1) - G(0) = F(u(1)) - F(u(0))$. The numbers that go into $F$ are $u(1)$ and $u(0)$, not $1$ and $0$.

**Alternative.** Keep the $x$-limits, but only on the back-substituted answer: $\sin(x^2)\big|_0^1 = \sin 1 - \sin 0$. Both routes agree. Mixing them is the error.

#### Worked Example B: a constant is missing, $\int x^2(x^3+1)^4\,dx$

1. **Inner function.** $(x^3+1)$ sits inside a fourth power. Set $u = x^3 + 1$.
2. **Its derivative.** $u'(x) = 3x^2$, so $du = 3x^2\,dx$. The integrand has $x^2\,dx$ but not $3x^2\,dx$.
3. **Fix the constant.** A *constant* can be moved across the integral sign, so $x^2\,dx = \tfrac13\,du$. This repair is legal only because $3$ does not depend on $x$.
4. **Integrate.** $\tfrac13\int u^4\,du = \tfrac13\cdot\tfrac{u^5}{5} + C = \tfrac{u^5}{15} + C$.
5. **Back-substitute.** $\dfrac{(x^3+1)^5}{15} + C$.
6. **Verify.** $\dfrac{d}{dx}\dfrac{(x^3+1)^5}{15} = \dfrac{5(x^3+1)^4\cdot 3x^2}{15} = x^2(x^3+1)^4$. ✓

### Faded Example

> [!question] Faded Example: evaluate $\displaystyle\int_0^1 x\,e^{x^2}\,dx$  
> Fill in each blank before opening the key.
>
> 1. Inner function: $u = $ ____.
> 2. $du = $ ____ $dx$. The integrand has $x\,dx$, so $x,dx = $ ____ $\,du$.
> 3. New limits: $u(0) = $ ____, $u(1) = $ ____.
> 4. Rewritten integral: ____ $\displaystyle\int_{\,\_}^{\,\_} e^{u}\,du$.
> 5. Evaluate it and give a decimal.
> 6. Verify by differentiating a full antiderivative in $x$.
>
> > [!check]- Answer & Why
> >
> > 1. $u = x^2$. It is the inner function of the exponential, and its derivative is present up to a constant.
> > 2. $du = 2x\,dx$, so $x\,dx = \tfrac12\,du$. The $2$ is a constant, so moving it across is legal, as in Example B.
> > 3. $u(0) = 0$ and $u(1) = 1$.
> > 4. $\tfrac12\displaystyle\int_0^1 e^u\,du$.
> > 5. $\tfrac12\,[e^u]_0^1 = \tfrac12(e - 1) \approx \tfrac12(1.71828) \approx 0.8591$. This uses the table fact $\frac{d}{du}e^u = e^u$ from the exponentials unit.
> > 6. $\dfrac{d}{dx}\left(\tfrac12 e^{x^2}\right) = \tfrac12 e^{x^2}\cdot 2x = x\,e^{x^2}$. ✓
> >
> > The same answer comes from $\tfrac12 e^{x^2}\big|_0^1 = \tfrac12(e - 0\text{'s partner } 1)$, that is, $\tfrac12(e^1 - e^0)$, if you keep $x$-limits on the back-substituted antiderivative.

### Boundary Conditions & Failure Modes

#### Misconception 1: "Any inner function works as $u$"

The inner function is only useful if its derivative is present in the integrand. Try $\int \cos(x^2)\,dx$ with $u = x^2$. Then $du = 2x\,dx$, but there is no $x$ to supply the $2x$. A tempting repair is to pull the missing factor out front:

$$
\int \cos(x^2)\,dx \;\overset{?}{=}\; \frac{1}{2x}\int\cos u\,du = \frac{\sin(x^2)}{2x}.
$$

Test it by differentiating with the product rule:

$$
\frac{d}{dx}\frac{\sin(x^2)}{2x} = \cos(x^2) - \frac{\sin(x^2)}{2x^2}.
$$

This is not $\cos(x^2)$, because of the extra term $-\dfrac{\sin(x^2)}{2x^2}$. **Rule:** a missing *constant* can be repaired, but a missing *variable* factor cannot. $\frac{1}{2x}$ changes as $x$ changes, so it cannot leave the integral. It is a known result, not proved here, that $\int e^{x^2}\,dx$ and $\int\cos(x^2)\,dx$ have no antiderivative made from the functions in our table.

#### Misconception 2: "Keep the original $x$-limits after substituting"

Use $\int_0^2 2x\cos(x^2)\,dx$. Here the limits do **not** coincide, unlike the $0$-to-$1$ problems, where $0^2 = 0$ and $1^2 = 1$ hid the error.

| Approach | Computation | Result |
| --- | --- | --- |
| Wrong: $x$-limits on a $u$-integral | $\int_0^2\cos u\,du = \sin 2$ | $\approx 0.909$ |
| Right: $u$-limits $u(0) = 0$, $u(2) = 4$ | $\int_0^4\cos u\,du = \sin 4$ | $\approx -0.757$ |
| Cross-check: $\sin(x^2)\big|_0^2$ | $\sin 4 - \sin 0$ | $\approx -0.757$ ✓ |

The wrong version integrates over the wrong stretch of $u$-values, so it lands on a different number.

#### The exact boundary

The leftover integrand, after pulling out $u'(x)$ and constants, must be a function of $u$ alone. For example, $x^3\,dx = x^2\cdot x\,dx = u\cdot\tfrac12\,du$ works with $u = x^2$, because the leftover $x^2$ is $u$. A leftover that still mentions $x$ in a way $u$ cannot absorb means the procedure has not finished. Also, $u$ must be a function you can differentiate, and the final check by differentiation is never optional.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problems. Work each by hand, then open the key.  
> **P1.** Evaluate $\displaystyle\int_0^1 \frac{2x}{x^2+1}\,dx$. (Hint for the table: $\int \frac1u\,du = \ln|u| + C$.)
>
> **P2.** Evaluate $\displaystyle\int_0^{\sqrt{\pi}} x\sin(x^2)\,dx$. Pay attention to the limits.
>
> > [!check]- Answer & Why  
> > **P1.** Set $u = x^2 + 1$, so $du = 2x\,dx$ and the numerator is exactly $du$. The limits become $u(0) = 1$ and $u(1) = 2$. Then
> >
> > $$
> > \int_1^2 \frac{du}{u} = \ln 2 - \ln 1 = \ln 2 \approx 0.693.
> > $$
> >
> > Verify: $\dfrac{d}{dx}\ln(x^2+1) = \dfrac{1}{x^2+1}\cdot 2x$. ✓ Here the limits do change ($0, 1 \to 1, 2$), unlike in the earlier examples.
> >
> > **P2.** Set $u = x^2$, so $x\,dx = \tfrac12\,du$. The limits become $u(0) = 0$ and $u(\sqrt\pi) = \pi$. Then
> >
> > $$
> > \tfrac12\int_0^\pi \sin u\,du = \tfrac12\,[-\cos u]_0^\pi = \tfrac12\big(1 - (-1)\big) = 1.
> > $$
> >
> > Verify: $\dfrac{d}{dx}\left(-\tfrac12\cos(x^2)\right) = \tfrac12\sin(x^2)\cdot 2x = x\sin(x^2)$. ✓ Keeping the $x$-limits would give $\tfrac12\int_0^{\sqrt\pi}\sin u\,du \ne 1$, so the limit change matters.

> [!question] Transfer problem (new setting)  
> Evaluate $\displaystyle\int_0^{\pi/2}\cos x\;e^{\sin x}\,dx$. First decide which function is the inner function and where its derivative appears.
>
> > [!check]- Answer & Why  
> > The exponential's input is $\sin x$, so $u = \sin x$ and $du = \cos x\,dx$. That is exactly the leftover factor, with no constant needed. The limits become $u(0) = 0$ and $u(\pi/2) = 1$. Then
> >
> > $$
> > \int_0^1 e^u\,du = e - 1 \approx 1.718.
> > $$
> >
> > Verify: $\dfrac{d}{dx}e^{\sin x} = e^{\sin x}\cos x$. ✓ The setting is new (a trig inner function), but the same test works: is the inner function's derivative present in the integrand?

### Retention Anchors

**Decision triggers**

- Look for a function inside a function, then check whether its derivative is also a factor. If both are present, substitute.
- If only a constant is missing, repair it. If a variable factor is missing, stop.
- Definite integral: convert limits with $u(a)$ and $u(b)$, or keep $x$-limits only on the back-substituted answer. Never mix.

**Invariants**

- $\int f(u(x))\,u'(x)\,dx = F(u(x)) + C$, where $F' = f$.
- Every substitution answer must differentiate back to the original integrand.

**Common error traps**

- Using $x$-limits on a $u$-integral. This is hidden when $u(a) = a$ and $u(b) = b$, as with $x^2$ on $[0, 1]$.
- Forgetting the repair factor ($\tfrac12$, $\tfrac13$) after $du = 2x\,dx$ or $du = 3x^2\,dx$.
- Pulling a variable factor, like $\tfrac1{2x}$, across the integral sign.
- Leaving the answer in $u$ for an indefinite integral.

**Spiral link (ch03.it04).** The $e^x$, $\ln x$ and $1/x$ results make this unit work. They give the integrals $\int e^u\,du = e^u$ and $\int \frac{du}{u} = \ln|u|$, and $\ln$ is why P1 was possible.

**Bridge forward.** The "rates multiply along a pipeline" idea behind this unit is the core of the multivariable chain rule you will meet in later chapters. There, when an output depends on several intermediate quantities, you add one product of rates per pipeline. This is the engine behind computing derivatives through many layers in machine learning and through changing quantities in physics. In ML practice, a hand-derived derivative is routinely checked against the difference quotient $\frac{f(a+h)-f(a)}{h}$ for small $h$. That is the same spirit as verifying a substitution answer by differentiating it.
