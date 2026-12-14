## The derivative as a function: notation, power rule, and linearity

### Advance Organizer

**Goal.** You already know how to find the slope of a curve at one point. Now you will find **one formula that gives the slope at every point**, and build that formula quickly for any polynomial.

**Three refreshers:**

- The derivative at a point, $f'(a)$, is the limit of secant slopes $\dfrac{f(a+h)-f(a)}{h}$ as $h \to 0$.
- Limit laws let you take the limit of a sum or product piece by piece, provided each piece has a limit.
- Expanding a binomial (a two-term expression such as $x+h$) means multiplying it out, for example $(x+h)^2 = x^2+2xh+h^2$.

**Words used in this unit:**

| Word | Meaning | In $3x^4 - 5x + 2$ |
| --- | --- | --- |
| Term | A piece separated by $+$ or $-$ | $3x^4$, $-5x$, $2$ |
| Coefficient | The number multiplying a power | $3$ and $-5$ |
| Constant | A value that does not change when $x$ changes | $2$ |
| Positive integer | A counting number $1, 2, 3, \dots$ | the exponent $4$ |
| Polynomial | A sum of constants times whole-number powers of $x$ | the whole expression |

**When the procedure applies:** polynomials, and anything you can first expand into a polynomial.

> [!question] Entry Prediction  
> You know that the slope of $x^2$ at $x$ is $2x$. A classmate spots the pattern "bring the exponent down, lower it by one" and also claims:
>
> 1. The derivative of the constant $5$ is $5$.
> 2. The derivative of $2^x$ is $x\cdot 2^{x-1}$.
>
> Before reading on, predict the true slope of $y=5$ anywhere, and of $y=2^x$ at $x=0$.

> [!check]- Answer & Why  
> **Both claims are false.**
>
> 1. $y=5$ is a flat line. Its difference quotient is $\dfrac{5-5}{h} = 0$ for every $h \neq 0$, so the slope is $0$. The number $5$ is the line's **height**, while the derivative measures its **change in height**.
> 2. The claim gives $0\cdot 2^{-1}=0$ at $x=0$. Test it with the difference quotient $\dfrac{2^h-1}{h}$:
>
| $h$ | $0.1$ | $0.01$ | $0.001$ |
| --- | --- | --- | --- |
| quotient | $0.7177$ | $0.6956$ | $0.6934$ |
>
> The slopes settle near $0.69$, not $0$. A pattern found for one kind of expression does not automatically carry to another.

### Conceptual Why + Worked Example

#### Step A: from one slope to a slope machine

Take $f(x)=x^2$. At a point $a$, the quotient is $\dfrac{(a+h)^2-a^2}{h} = 2a+h$, which tends to $2a$. Now feed in several points:

| Point $a$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
| --- | --- | --- | --- | --- | --- |
| Slope $f'(a)$ | $-4$ | $-2$ | $0$ | $2$ | $4$ |

Each input gives exactly one slope. That makes the slopes **a new function**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" width="100%" role="img" aria-label="Slopes of f become heights of f prime (svg_diagram)" fill="none" stroke="currentColor" font-family="sans-serif" font-size="13">  
<title>Slopes of f become heights of f prime (svg_diagram)</title>  
<text x="40" y="22" fill="currentColor" stroke="none">f(x) = x²: read the slopes</text>  
<text x="370" y="22" fill="currentColor" stroke="none">f′(x) = 2x: plot the slopes</text>  
<path d="M30 260H295M160 45V295M350 170H615M480 45V295" stroke-width="1" opacity="0.4" />  
<path d="M35 60Q160 460 285 60" stroke-width="2" />  
<path d="M75 183L145 273M120 260H200M235 196L285 68" stroke-width="3" stroke-dasharray="6 4" />  
<g fill="currentColor" stroke="none">  
<circle cx="110" cy="228" r="4" /><circle cx="160" cy="260" r="4" /><circle cx="260" cy="132" r="4" />  
<text x="50" y="235">slope −2</text><text x="145" y="280">slope 0</text><text x="205" y="128">slope 4</text>  
<circle cx="430" cy="214" r="4" /><circle cx="480" cy="170" r="4" /><circle cx="580" cy="82" r="4" />  
<text x="438" y="228">height −2</text><text x="490" y="187">height 0</text><text x="515" y="80">height 4</text>  
</g>  
<path d="M355 280L605 60" stroke-width="2" />  
</svg>

**Read the picture:** the **steepness** of the left graph at $x$ equals the **height** of the right graph at the same $x$.

#### The definition and its names

The **derivative function** of $f$ is

$$
f'(x) = \lim_{h\to 0}\frac{f(x+h)-f(x)}{h}
$$

While taking the limit, $x$ stays fixed and only $h$ moves. Afterward $h$ is gone, and $x$ can be any input where the limit exists. So $f'$ can have a smaller domain than $f$: $\sqrt{x}$ accepts $x=0$, but its derivative formula $\dfrac{1}{2\sqrt x}$ does not.

Three notations say the same thing. If $y=f(x)$:

| Notation | Read aloud | Best thought of as |
| --- | --- | --- |
| $f'(x)$ | "f prime of x" | the new function |
| $\dfrac{dy}{dx}$ | "dee y dee x" | the limit of $\dfrac{\Delta y}{\Delta x}$, where $\Delta$ means "change in" |
| $\dfrac{d}{dx}\big[\ \cdot\ \big]$ | "dee dee x of" | a command: differentiate what follows, with $x$ as the input |

Treat $\dfrac{dy}{dx}$ as **one symbol**; do not cancel the $d$'s. To evaluate at a point, write $f'(3)$ or $\dfrac{dy}{dx}\Big|_{x=3}$. Units are output units per input unit: if $s(t)$ is in meters and $t$ in seconds, $\dfrac{ds}{dt}$ is in meters per second.

#### Step B: why the exponent comes down

Picture $x^2$ as the area of a square with side $x$. Lengthen each side by $h$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 260" width="55%" role="img" aria-label="A growing square gains two strips and one corner (svg_diagram)" fill="none" stroke="currentColor" font-family="sans-serif" font-size="14">  
<title>A growing square gains two strips and one corner (svg_diagram)</title>  
<rect x="40" y="40" width="160" height="160" />  
<rect x="200" y="40" width="40" height="160" fill="currentColor" fill-opacity="0.15" />  
<rect x="40" y="200" width="160" height="40" fill="currentColor" fill-opacity="0.15" />  
<rect x="200" y="200" width="40" height="40" fill="currentColor" fill-opacity="0.35" />  
<g fill="currentColor" stroke="none" text-anchor="middle">  
<text x="120" y="28">x</text><text x="220" y="28">h</text><text x="120" y="125">x²</text><text x="220" y="125">xh</text><text x="120" y="225">xh</text><text x="220" y="225">h²</text>  
</g>  
</svg>

The new area is two strips ($2xh$) plus a corner ($h^2$). Divide by $h$ to get $2x+h$. The strips give $2x$; the corner leaves an $h$, which goes to $0$. A cube works the same way: three face slabs of volume $x^2h$ give $3x^2$, and every other added piece keeps at least one $h$ after division.

The algebra shows the same count. In $(x+h)(x+h)(x+h)$, each term takes $x$ or $h$ from each bracket. The terms with **exactly one** $h$ are:

| $h$ comes from | Bracket 1 | Bracket 2 | Bracket 3 |
| --- | --- | --- | --- |
| Term produced | $h\cdot x\cdot x$ | $x\cdot h\cdot x$ | $x\cdot x\cdot h$ |

There are three choices, so the total is $3x^2h$. With $n$ brackets there are $n$ choices, giving $nx^{n-1}h$.

#### Worked Example 1: derive $\dfrac{d}{dx}x^4$

| Step | Algebra | Why |
| --- | --- | --- |
| 1. Set up | $\dfrac{(x+h)^4-x^4}{h}$ | This is the definition of the derivative. |
| 2. Expand | $\dfrac{x^4+4x^3h+6x^2h^2+4xh^3+h^4-x^4}{h}$ | The $h$ is trapped inside the bracket, and expanding frees it. |
| 3. Subtract | $\dfrac{4x^3h+6x^2h^2+4xh^3+h^4}{h}$ | The old value $x^4$ cancels, leaving only the **change**. |
| 4. Divide | $4x^3+6x^2h+4xh^2+h^3$ | Every term has a factor $h$, and $h\neq 0$ inside a limit. |
| 5. Take $h\to0$ | $4x^3$ | Each term still containing $h$ goes to $0$. |

**Check the expansion with numbers:** at $x=1, h=1$, both $(1+1)^4$ and $1+4+6+4+1$ equal $16$. This can catch a mistake, although one passing test is not a proof.

**Check the slope:** at $x=1$ and $h=0.001$, the quotient is $\dfrac{1.001^4-1}{0.001}\approx 4.006$, close to $4\cdot1^3=4$.

#### The power rule

The same five steps work for any positive integer $n$:

$$
(x+h)^n = x^n + nx^{n-1}h + (\text{terms containing at least } h^2)
$$

Subtract $x^n$ and divide by $h$:

$$
\frac{(x+h)^n-x^n}{h} = nx^{n-1} + (\text{terms still containing } h)
$$

There are finitely many leftover terms and each goes to $0$, so by the sum law:

$$
\boxed{\frac{d}{dx}x^n = n\,x^{n-1}}\qquad (n=1,2,3,\dots)
$$

For $n=1$, read this directly as $\dfrac{d}{dx}x = 1$: the line $y=x$ has slope $1$ everywhere.

#### Linearity: handling coefficients and sums

**Concrete case first.** For $f(x)=3x^2+5x$:

$$
\frac{f(x+h)-f(x)}{h} = 3\cdot\frac{(x+h)^2-x^2}{h} + 5\cdot\frac{(x+h)-x}{h} \;\to\; 3(2x)+5(1) = 6x+5
$$

The coefficients waited outside, and each term was handled separately.

**In general**, suppose $f'(x)$ and $g'(x)$ exist and $c$ is a constant.

**Constant-multiple rule.** Factor out $c$, then use the constant-multiple limit law:

$$
\frac{cf(x+h)-cf(x)}{h} = c\cdot\frac{f(x+h)-f(x)}{h}\ \to\ c\,f'(x)
$$

Geometrically, stretching a graph vertically by $c$ multiplies every rise by $c$ and leaves every run unchanged.

**Sum rule.** Regroup, then use the sum limit law:

$$
\frac{[f(x+h)+g(x+h)]-[f(x)+g(x)]}{h} = \frac{f(x+h)-f(x)}{h}+\frac{g(x+h)-g(x)}{h}\ \to\ f'(x)+g'(x)
$$

The rise of a sum is the sum of the rises. Differences follow by using $c=-1$. Together these two rules are called **linearity**.

#### Worked Example 2: a whole polynomial

Differentiate $p(x)=3x^4-5x^2+8x-6$.

| Term | Rule and reason | Derivative |
| --- | --- | --- |
| $3x^4$ | Keep $3$, apply power rule: $3\cdot4x^3$ | $12x^3$ |
| $-5x^2$ | Keep $-5$ with its sign: $-5\cdot 2x$ | $-10x$ |
| $+8x$ | $8\cdot 1$, a line of slope $8$ | $8$ |
| $-6$ | A constant does not change | $0$ |

The sum rule joins them: $p'(x)=12x^3-10x+8$. So $p'(1)=10$: near $x=1$, the output rises at about $10$ units per unit of input.

### Faded Example

> [!question] Part A: finish the derivation of $\dfrac{d}{dx}x^5$
>
> $$
> (x+h)^5 = x^5 + \underline{\ (1)\ }\,x^4h + 10x^3h^2+10x^2h^3+5xh^4+h^5
> $$
>
> After subtracting $x^5$ and dividing by $h$: $\underline{\ (2)\ }$
>
> Letting $h\to0$: $\underline{\ (3)\ }$

> [!check]- Answer & Why
>
> 1. $5$, because any one of the five brackets can supply the single $h$.
> 2. $5x^4+10x^3h+10x^2h^2+5xh^3+h^4$, because each term loses one factor of $h$.
> 3. $5x^4$, because every other term still contains $h$.

> [!question] Part B: differentiate $q(x)=2x^3-5x^2+7x-4$
>
| Term | $2x^3$ | $-5x^2$ | $7x$ | $-4$ |
| --- | --- | --- | --- | --- |
| Derivative | $2\cdot\underline{\ \ }$ | $\underline{\ \ }$ | $\underline{\ \ }$ | $\underline{\ \ }$ |
>
> Then find $q'(2)$.

> [!check]- Answer & Why  
> The entries are $2\cdot 3x^2=6x^2$, then $-10x$, $7$, and $0$. So $q'(x)=6x^2-10x+7$ and $q'(2)=24-20+7=11$.
>
> Differentiate **first**, then substitute. If you substitute $x=2$ first, you get the single number $q(2)$, and differentiating that constant gives $0$.

### Boundary Conditions & Failure Modes

#### The variable is in the exponent

In $x^3$, the base changes and the exponent is fixed. In $2^x$, the base is fixed and the exponent changes. The binomial derivation does not apply to $2^x$. Exponent laws show what happens instead:

$$
\frac{2^{x+h}-2^x}{h} = 2^x\cdot\frac{2^h-1}{h}
$$

At $x=3$, the quotient with $h=0.001$ is about $5.55$. The misused power rule predicts $3\cdot2^2=12$. A later unit finds the exact derivative.

#### Products and powers of brackets

Linearity covers sums and constant multiples. It does **not** let you differentiate factors separately:

- $x^2\cdot x^3=x^5$ has derivative $5x^4$.
- Multiplying the separate derivatives gives $(2x)(3x^2)=6x^3$, which is wrong.

Likewise, the derivative of $(x^2+1)^2$ is **not** $2(x^2+1)$. Expand first: $x^4+2x^2+1$, so the derivative is $4x^3+4x$.

#### Which exponents are proved?

| Expression | Status | Derivative |
| --- | --- | --- |
| $x^n$, $n=1,2,3,\dots$ | Proved above | $nx^{n-1}$ |
| $1/x = x^{-1}$, $x\neq0$ | Derived by hand earlier | $-x^{-2}$ |
| $\sqrt x = x^{1/2}$, $x>0$ | Derived by hand earlier | $\tfrac12x^{-1/2}$ |
| General exponent | Not yet proved | A later unit settles it |

The two hand results match the pattern. Matching examples are encouraging, but they do not prove the general rule.

#### Which letter is changing?

$\dfrac{d}{dt}(5t^3)=15t^2$. But if $a$ is a fixed number, $\dfrac{d}{dx}a^3=0$: it contains a power, yet nothing in it changes with $x$.

### Bridge Preview: two inputs and the gradient

This short preview is for later physics and machine learning. Some quantities depend on two inputs, such as $f(x,y)=x^2+3y^2$. **Freeze one input** and differentiate with respect to the other:

| Nudge | Treat as constant | Rate | At $(1,1)$ |
| --- | --- | --- | --- |
| $x$ only | $y$ | $\dfrac{\partial f}{\partial x}=2x$ | $2$ |
| $y$ only | $x$ | $\dfrac{\partial f}{\partial y}=6y$ | $6$ |

These are **partial derivatives**, and the curly $\partial$ signals that other inputs are held fixed. Listed as a vector, they form the **gradient**, written $\nabla f$:

$$
\nabla f(1,1) = (2,\ 6)
$$

At this point, $f$ responds three times as fast to a nudge in $y$ as to one in $x$. Machine learning uses such lists to decide how to adjust many numbers to reduce an error score. Handling functions that feed into other functions requires the chain rule, which has its own later unit and is not needed here.

> [!question] Quick bridge check  
> For $g(x,y)=x^2y+4y^3$, find $\nabla g$ at $(2,1)$.

> [!check]- Answer & Why  
> With $y$ frozen, $y$ is a coefficient of $x^2$ and $4y^3$ is a constant, so $\dfrac{\partial g}{\partial x}=2xy$.
>
> With $x$ frozen, $x^2$ is a coefficient of $y$, so $\dfrac{\partial g}{\partial y}=x^2+12y^2$.
>
> Therefore $\nabla g(2,1)=(4,\ 16)$.

### Exit Check (Unassisted Problem & Transfer)

Work on blank paper without looking back.

> [!question] 1. Derive from the limit  
> Using only the difference quotient and expansion, find the derivative of $f(x)=2x^4-3x$.

> [!check]- Answer & Why
>
> $$
> \frac{2(x+h)^4-3(x+h)-2x^4+3x}{h} = \frac{8x^3h+12x^2h^2+8xh^3+2h^4-3h}{h}
> $$
>
>
>
> $$
> =8x^3+12x^2h+8xh^2+2h^3-3\ \to\ 8x^3-3
> $$
>
> The original values cancel, so every remaining term has a factor $h$. A leftover $2x^4$ or $3x$ usually signals a sign error when subtracting $f(x)$.

> [!question] 2. Differentiate term by term  
> For $g(x)=\dfrac{x^6}{3}-4x^3+\dfrac{x^2}{2}-9$, find $g'(x)$ and $g'(1)$. Is $g$ rising or falling at $x=1$?

> [!check]- Answer & Why  
> $g'(x)=2x^5-12x^2+x$, using coefficients $\tfrac13$, $-4$, and $\tfrac12$. The constant contributes $0$. Then $g'(1)=-9$. The slope is negative, so $g$ is falling there.

> [!question] 3. Diagnose the errors  
> A student writes $\dfrac{d}{dt}\left(4t^2+3^2+2^t\right) = 8t+6+t\cdot2^{t-1}$. Which parts are wrong, and why?

> [!check]- Answer & Why
>
> - $8t$ is correct.
> - $6$ is wrong: $3^2=9$ is a constant, so its derivative is $0$.
> - $t\cdot 2^{t-1}$ is wrong: the variable is in the exponent, so the power rule does not apply.
>
> The most you can write now is $8t+\dfrac{d}{dt}2^t$.

> [!question] 4. Transfer: a thrown ball  
> A ball's height in meters is $s(t)=30+20t-5t^2$, with $t$ in seconds, until it lands. Find its velocity (rate of change of height). When is it highest, and how high is it? Justify "highest."

> [!check]- Answer & Why  
> $v(t)=\dfrac{ds}{dt}=20-10t$ meters per second. It is zero at $t=2$.
>
> Before $t=2$, velocity is positive, so the ball rises. After $t=2$, it is negative, so the ball falls. That change makes $t=2$ the highest point, with $s(2)=50$ m. A zero slope alone would not show whether a point is high, low, or neither.

> [!question] 5. Transfer: a disguised polynomial  
> Differentiate $r(x)=(x^2+1)(x-2)$.

> [!check]- Answer & Why  
> Expand first: $r(x)=x^3-2x^2+x-2$. Then $r'(x)=3x^2-4x+1$.
>
> Differentiating each bracket and multiplying would give $2x$, which is wrong: at $x=0$ the true slope is $1$, not $0$.

### Retention Anchors

```mermaid
flowchart TD
    A["Expression to differentiate"] --> B{"Product or power of a bracket?"}
    B -- "yes, polynomial" --> C["Expand into terms"]
    B -- "no" --> D["Take one term at a time and keep its coefficient"]
    C --> D
    D --> E{"Where is the input variable?"}
    E -- "nowhere" --> F["Derivative is 0"]
    E -- "base, exponent 1, 2, 3, ..." --> G["Coefficient times n x^(n-1)"]
    E -- "exponent" --> H["Power rule does not apply"]
```

**Decision triggers**

- "Slope or rate at **any** input" means find the derivative function.
- "Polynomial" means differentiate term by term.
- "Derive" or "prove" means use the difference quotient.

**Invariants**

- The sequence is: set up, expand, subtract, divide by $h$, then take the limit.
- Constant **multipliers** stay; constant **terms** become $0$.
- The final derivative contains no $h$.

**Error traps**

| Trap | Correction |
| --- | --- |
| $\dfrac{d}{dx}5=5$ | It is $0$, since the height never changes. |
| $\dfrac{d}{dx}2^x=x\,2^{x-1}$ | The power rule needs a fixed exponent. |
| Differentiating factors separately | Expand first for polynomials. |
| $(x+h)^4=x^4+h^4$ | The middle terms matter, especially $4x^3h$. |
