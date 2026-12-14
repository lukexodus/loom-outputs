## Chapter 2 Synthesis: The derivative from first principles

This chapter has one engine, the **difference quotient** $\dfrac{f(a+h)-f(a)}{h}$, and four views of what it produces:

- A number: the slope at one point.
- A function: the slope at every point.
- A tool: the best straight-line estimate near a point.
- A warning: some points have no slope at all.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Two points on a graph"] --> B["Secant slope: rise over run"]
    B --> C["Shrink h toward 0: secant pivots"]
    C --> D{"Does the two-sided limit exist and is it finite?"}
    D -- "yes" --> E["f prime at a: one slope number"]
    D -- "no" --> K["No derivative at a: corner, cusp, vertical tangent, or jump"]
    E --> F["Tangent line through the point"]
    E --> G["Repeat at every input: derivative function f prime of x"]
    G --> H["Shortcuts: power rule and linearity, term by term"]
    F --> I["Local linearity: f of a+h is about f of a plus f prime of a times h"]
    I --> J["Error divided by h goes to 0, so the line is the best fit"]
    E --> L["Differentiable implies continuous"]
    K --> M["Continuous but not differentiable is possible, as with absolute value"]
    L --> M
    H --> N["Next chapter: rules for combining functions, which need f prime to exist"]
    E --> O["Bridge: freeze one input at a time, giving partial slopes and the gradient"]
```

### Side-by-Side Discrimination Table

| Pair of ideas | Use **A** when… | Use **B** when… | Failure mode to avoid |
| --- | --- | --- | --- |
| **Secant slope** vs **derivative at a point** | A: you have two separate points, or a finite step $h$. | B: you want the slope at one point, so $h \to 0$. | Calling a secant slope "the derivative". It only approximates it. |
| **$f'(a)$ (a number)** vs **$f'(x)$ (a function)** | A: the question names one input ("at $x=2$"). | B: the question says "at any input" or "the rate everywhere". | Plugging a number in before differentiating, which turns the function into a constant and gives $0$. |
| **Difference quotient** vs **power rule** | A: the question says "derive" or "prove", or the function is $1/x$ or $\sqrt{x}$. | B: you have a polynomial and want speed. Differentiate term by term. | Using the power rule on $2^x$ (the exponent is the variable), or on a product of brackets without expanding. |
| **Linear approximation** vs **exact value** | A: you want a quick estimate close to $a$. | B: you need the true value, so evaluate $f$ directly. | Trusting the line far from $a$, or expecting half the step to give half the error (it gives about a quarter for $x^2$). |
| **$dy$** vs **$\Delta y$** | $dy = f'(x)\,dx$ is the rise *along the tangent line*. | $\Delta y$ is the rise *along the curve*. | Treating $dy/dx$ as "tiny ÷ tiny". It is a limit. |
| **Continuous** vs **differentiable** | Continuous: the rise vanishes as the run vanishes. | Differentiable: the rise vanishes at a steady proportional rate (a finite slope). | "Continuous means differentiable". $|x|$ at $0$ is a counterexample. Differentiable *does* imply continuous. |
| **Corner** vs **vertical tangent** vs **cusp** vs **jump** | Corner: two different finite one-sided slopes. Vertical tangent: both sides go to the same infinity. | Cusp: the sides go to opposite infinities. Jump: the graph itself breaks. | Using "looks smooth" as the test. $x^{1/3}$ looks smooth at $0$ but has an infinite slope. |

### Interleaved Practice Set

> [!question] Problem 1: Slope, line, and estimate  
> Let $f(x) = x^3 - 4x + 5$.  
> (a) Find $f'(x)$.  
> (b) Write the tangent line at $a=2$.  
> (c) Use the line to estimate $f(2.01)$, then compare with the true value.

> [!check]- Answer & Why  
> (a) The question asks for the derivative at any input, and $f$ is a polynomial, so differentiate term by term: $x^3 \to 3x^2$, $-4x \to -4$, and the constant $5 \to 0$. So $f'(x) = 3x^2 - 4$.
>
> (b) $f(2) = 8 - 8 + 5 = 5$ and $f'(2) = 12 - 4 = 8$. The tangent line is $y = 5 + 8(x-2)$, or $y = 8x - 11$.
>
> (c) Estimate: $f(2.01) \approx 5 + 8(0.01) = 5.08$. True value: $2.01^3 - 4(2.01) + 5 = 5.080601$. The error is about $0.0006$, tiny compared with the step $h = 0.01$. This is the local-linearity test, error$/h \to 0$. Halving the step to $0.005$ gives an estimate of $5.04$, a true value of about $5.04015$, and an error of about $0.00015$. That is roughly a quarter of the earlier error, not half.

> [!question] Problem 2: Matching two pieces  
> Let $g(x) = x^2$ for $x \le 1$ and $g(x) = mx + b$ for $x > 1$. Find $m$ and $b$ so that $g$ is differentiable at $x = 1$. Then say what $g'(1)$ is.

> [!check]- Answer & Why  
> Two separate conditions must hold at $x = 1$:
>
> - **Matching values (continuity).** The left piece gives $1^2 = 1$, so $m + b = 1$.
> - **Matching slopes.** The left piece has slope $2x = 2$ at $x=1$, so $m = 2$.
>
> Then $b = 1 - 2 = -1$, and $g'(1) = 2$.
>
> Both conditions are needed. With $m=2$ but $b=0$, the slopes agree but the graph jumps from $1$ to $2$, so no derivative exists. With matching values but $m \ne 2$, you get a corner. Differentiability forces continuity, but you must still check the slopes separately.

> [!question] Problem 3: Spot the errors  
> Three students each made a mistake:
>
> - A: "$\dfrac{d}{dx}(7) = 7$."
> - B: "$\dfrac{d}{dx}\big[(x+1)(x+3)\big]$: the first factor gives $1$ and the second gives $1$, so the answer is $1$."
> - C: "The slope of $1/x$ at $x=2$ is the secant slope from $x=2$ to $x=3$, which is $-\tfrac16$."
>
> Correct each one, and for C show what the secant slopes do as $h$ shrinks.

> [!check]- Answer & Why  
> **A.** A constant never changes, so its graph is a flat line and its slope is $0$. Constant *multipliers* stay in a derivative, but constant *terms* become $0$.
>
> **B.** Differentiating factors separately is a trap. For a polynomial, expand first: $(x+1)(x+3) = x^2 + 4x + 3$, so the derivative is $2x + 4$.
>
> **C.** A secant slope over a finite step is not the derivative. For $1/x$ starting at $x=2$,
>
> $$
> \frac{\frac{1}{2+h} - \frac12}{h} = \frac{-1}{2(2+h)}.
> $$
>
> This gives $-0.1667$ for $h=1$, $-0.2$ for $h=0.5$, and $-0.2381$ for $h=0.1$. The values approach $-\tfrac14$, which is the true slope $-1/a^2$ at $a=2$. The condition $a \neq 0$ matters because $1/x$ is not even defined at $0$, so no derivative exists there.

> [!question] Problem 4: A square root up close and at the edge  
> (a) Use the slope of $\sqrt{x}$ at $a=4$ to estimate $\sqrt{4.2}$.  
> (b) Why can't the same method be used to estimate $\sqrt{0.01}$ starting from $a=0$?

> [!check]- Answer & Why  
> (a) The conjugate trick gives $f'(a) = \dfrac{1}{2\sqrt{a}}$ for $a>0$, so $f'(4) = \tfrac14$. Then $\sqrt{4.2} \approx 2 + \tfrac14(0.2) = 2.05$. The true value is about $2.0494$, so the error is about $0.0006$, which is small and local.
>
> (b) At $a=0$ the difference quotient from the right is $\dfrac{\sqrt{h}}{h} = \dfrac{1}{\sqrt{h}}$, which grows without bound as $h \to 0$. There is no finite limit, so the graph has a vertical tangent and no finite derivative. The formula $1/(2\sqrt{a})$ requires $a > 0$. With no slope to plug in, the approximation $f(a+h) \approx f(a) + f'(a)h$ has nothing to use.

### Novel Transfer Challenge

> [!question] The tilted roof  
> A roof's height above the ground, in metres, is $z(x,y) = x^2 y$, where $x$ and $y$ are positions in metres. You stand at $(x,y) = (2,3)$.
>
> (a) Freeze $y=3$ and use the difference quotient to find the slope in the $x$-direction. Freeze $x=2$ and find the slope in the $y$-direction.  
> (b) Use the $x$-slope to estimate the height at $(2.1,\,3)$, then compute the exact height and the error.  
> (c) A different roof has height $w(x,y) = y\,|x|$. At $(0,3)$, does the $x$-direction slope exist? Does the $y$-direction slope exist?

> [!check]- Answer & Why  
> (a) **$x$-direction** ($y=3$ frozen): the height is $3x^2$, and
>
> $$
> \frac{3(2+h)^2 - 12}{h} = \frac{12h + 3h^2}{h} = 12 + 3h \to 12.
> $$
>
> **$y$-direction** ($x=2$ frozen): the height is $4y$, and
>
> $$
> \frac{4(3+h) - 12}{h} = 4.
> $$
>
> The slopes are $(12, 4)$, the list that later chapters will call the gradient. The engine is the same difference quotient with one input frozen.
>
> (b) The estimate is $z(2,3) + 12(0.1) = 12 + 1.2 = 13.2$. The exact height is $2.1^2 \times 3 = 13.23$, so the error is $0.03$. This matches $3h^2 = 0.03$, which is small compared with the step, as local linearity predicts. The guarantee is local, so the estimate gets worse for larger steps.
>
> (c) **$x$-direction:** freeze $y=3$ to get $3|x|$. At $0$ the quotient is $\dfrac{3|h|}{h}$, which is $+3$ from the right and $-3$ from the left. This is a corner, so the $x$-slope does not exist. **$y$-direction:** freeze $x=0$ to get $y\cdot 0 = 0$, a flat line, so that slope exists and equals $0$. The lesson is that differentiability is a point-by-point, direction-by-direction question. A slope can exist along one direction and fail along another, and every rule in the next chapter assumes the slope exists where it is applied.
