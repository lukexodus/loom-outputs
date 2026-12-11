## Chapter 17 Synthesis: Calculus On-Ramp and Readiness

This chapter built one idea in layers. You started with a quotient that measures change over a gap $h$, learned what it means to let a gap shrink (limits), learned how to evaluate those limits when substitution stalls (algebra), saw that the result is the tangent slope (the derivative), and then used the same limit idea in the other direction to turn sums of thin rectangles into exact area. The capstone habit running through all of it: read the structure, justify each move, and check by an independent route.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Difference quotient<br/>f(x+h) − f(x), all over h<br/>(secant slope, average rate)"] --> B["Structure decides the move:<br/>polynomial, denominator, or roots"]
  B --> C["Rewrite so h cancels<br/>(factor cancel, h ≠ 0)"]
  C --> D["Limits as approach<br/>(nearby inputs only, never f(a) itself)"]
  D --> E{"Substitute first:<br/>what comes out?"}
  E -->|"A number"| F["Done: that is the limit"]
  E -->|"Nonzero over 0"| G["No finite limit:<br/>check each side separately"]
  E -->|"0 over 0"| H["Rewrite for x ≠ a,<br/>then substitute again"]
  H --> D
  C --> I["Let h → 0 in the simplified quotient"]
  I --> J["Derivative f'(a) = tangent slope<br/>(instantaneous rate, units: output per input)"]
  D --> J
  D --> K["Rectangle sums with width Δx<br/>(left under, right over for rising f)"]
  K --> L["Refine: Δx → 0, gap R_n − L_n → 0"]
  L --> M["Area = the limit of the sums<br/>(exact, not any single sum)"]
  J --> N["Capstone habits:<br/>structure question, reason ledger,<br/>independent check"]
  M --> N
  F --> N
  G --> N
```

**How to read it:** the limit is the hub. The difference quotient feeds it from one side (rates of change), rectangle sums feed it from the other (accumulation), and the algebra rules decide whether it can be evaluated.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Typical failure mode |
| --- | --- | --- | --- |
| **Limit vs. value** | You ask what outputs approach as $x\to a$ (nearby inputs only). | You ask what the function outputs at $x=a$ itself. | Assuming the limit is $f(a)$, or that a hole at $a$ changes the limit. |
| **Limit vs. continuity** | You only need the approached number. | You need limit, value, and a match between them. | Calling a function continuous because the limit exists, even though $f(a)$ is missing or different. |
| **$\frac00$ vs. nonzero over $0$** | Form is $\frac00$: substitution stalled, so rewrite and substitute again. | Form is nonzero over $0$: no finite limit, so check each side. | Writing "$\frac00=0$" or "$=1$", or declaring "does not exist" just because of $\frac00$. |
| **Cancelling factors vs. terms** | The top and bottom share a *factor* (after factoring): cancel it. | Never cancel a piece of a sum. | Cancelling $h$ against one term of $x+h$, or $x$ against one term of $x^2+x$. |
| **Polynomial vs. denominator vs. roots (difference quotient)** | Polynomial: expand, subtract, factor out $h$. | Denominator: common denominator, then $\times\frac1h$. Roots: multiply by the conjugate on top and bottom. | Using the polynomial routine on a fraction, or conjugating the top but not the bottom. |
| **Secant vs. tangent slope** | A real window of width $h\neq0$: average rate. | The limit as $h\to0$: instantaneous rate, $f'(a)$. | Plugging in $h=0$ directly and getting $\frac00$. |
| **Left vs. right rectangle sums** | Rising $f$: left sums underestimate. | Rising $f$: right sums overestimate (labels swap for falling $f$). | Applying "left is under" to a function that rises then falls. |
| **Estimate vs. exact area** | Any single sum $R_n$ or $L_n$: an approximation. | The limit as $n\to\infty$: the exact area. | Believing area under a curve can only ever be approximate. |
| **Dependent check vs. independent check** | A second route: a table of values, geometry, a domain test. | (Avoid) rerunning your own arithmetic. | Re-doing the same steps and repeating the same mistake. |

### Interleaved Practice Set

> [!question] **Problem 1: Which move first?**  
> For each, say what you would do *first* and why. You do not need to finish.  
> (a) The difference quotient of $f(x)=\dfrac{1}{x}$.  
> (b) $\displaystyle\lim_{x\to 2}\frac{x^2-4}{x-2}$.  
> (c) $\displaystyle\lim_{x\to 5}\frac{3}{x-5}$.

> [!check]- Answer & Why  
> (a) $x$ is in a denominator, so form $\dfrac{\frac{1}{x+h}-\frac1x}{h}$, get a common denominator on top, then multiply by $\frac1h$.  
> (b) Substitute first. You get $\frac00$, so it stalled; rewrite by factoring: $\frac{(x-2)(x+2)}{x-2}=x+2$ for $x\neq2$, then substitute again to get $4$.  
> (c) Substitute first. You get $\frac30$, a nonzero number over $0$, so there is no finite limit. Look at each side separately: they head in opposite directions, so the two-sided limit does not exist.
>
> **Why:** the structure of the expression picks the move, and substitution is always the first test.

> [!question] **Problem 2: Spot the error**  
> A student simplifies the difference quotient of $f(x)=x^2$ like this:  
> $\dfrac{(x+h)^2-x^2}{h}=\dfrac{x^2+h^2-x^2}{h}=\dfrac{h^2}{h}=h$, and concludes $f'(x)=0$.  
> (a) Find the error. (b) Use $x=3$, $h=1$ to show it is wrong. (c) Give the correct result.

> [!check]- Answer & Why  
> (a) $(x+h)^2\neq x^2+h^2$. The whole $x+h$ goes in the input slot and must be expanded: $(x+h)^2=x^2+2xh+h^2$.  
> (b) With $x=3$, $h=1$: the true quotient is $\frac{16-9}{1}=7$, but the student's formula gives $h=1$. They disagree, so there is an error.  
> (c) $\dfrac{x^2+2xh+h^2-x^2}{h}=\dfrac{h(2x+h)}{h}=2x+h$ for $h\neq0$. Letting $h\to0$ gives $f'(x)=2x$.
>
> **Why:** a two-number check is an independent route, and it catches this slip immediately.

> [!question] **Problem 3: Tangent slope or area?**  
> A square tile has side $s$ metres and area $A(s)=s^2$.  
> (a) How fast is the area growing when $s=3$ m, and in what units?  
> (b) A right-edge rectangle sum is used to estimate the area under $y=x^2$ from $x=0$ to $x=3$ with $n=3$ rectangles. Is it an over- or underestimate, and why?

> [!check]- Answer & Why  
> (a) The derivative is $A'(s)=2s$, so $A'(3)=6$. The units are output per input: $6\ \text{m}^2/\text{m}$.  
> (b) The width is $\Delta x=\frac{3-0}{3}=1$, with right edges $x=1,2,3$: $1+4+9=14$. Since $x^2$ is rising on $[0,3]$, right sums are *over*estimates, so the true area is less than $14$.
>
> **Why:** (a) uses the limit as a rate (the derivative); (b) uses the limit as an accumulation (area). Both rely on the same idea: refine until the gap vanishes.

> [!question] **Problem 4: Hole, value, and continuity**  
> Let $g(x)=\dfrac{x^2-9}{x-3}$ for $x\neq3$, and suppose $g(3)=10$.  
> (a) Find $\displaystyle\lim_{x\to3}g(x)$.  
> (b) Is $g$ continuous at $x=3$? Justify with the three conditions.  
> (c) Give one independent check for (a).

> [!check]- Answer & Why  
> (a) Substitution gives $\frac00$, so rewrite: $\frac{(x-3)(x+3)}{x-3}=x+3$ for $x\neq3$ (the cancelled factor is nonzero when $x\neq3$). Then the limit is $6$.  
> (b) No. The value $g(3)=10$ exists and the limit $6$ exists, but they do not match, so continuity fails. The limit never used $g(3)$, so the stray value $10$ does not change it.  
> (c) A table: $g(2.9)=5.9$, $g(2.99)=5.99$, $g(3.1)=6.1$, $g(3.01)=6.01$. Both sides head toward $6$.
>
> **Why:** the limit comes from nearby inputs only; continuity additionally requires the value to match.

### Novel Transfer Challenge

> [!question] **A rolling data-storage cost**  
> A small cloud service charges according to the amount of data stored. The cost in dollars for storing $x$ gigabytes is $C(x)=\sqrt{x}$ (this is a made-up pricing rule).  
> (a) Write the difference quotient for $C$ at $x=4$, and find the limit as $h\to0$. State what the number means, with units.  
> (b) Check your answer with a small table of values for $h=1,\ 0.1,\ 0.01$.  
> (c) The company wants to estimate the *total* of the rate $\frac{1}{2\sqrt{x}}$ over the range from $x=1$ to $x=4$ using a left-edge sum with $n=3$ rectangles. Is the estimate high or low, and how do you know?

> [!check]- Answer & Why  
> (a) The difference quotient is $\dfrac{\sqrt{4+h}-\sqrt4}{h}=\dfrac{\sqrt{4+h}-2}{h}$. There is a difference of square roots on top, so multiply top and bottom by the conjugate $\sqrt{4+h}+2$:  
> $\dfrac{(4+h)-4}{h(\sqrt{4+h}+2)}=\dfrac{h}{h(\sqrt{4+h}+2)}=\dfrac{1}{\sqrt{4+h}+2}$ for $h\neq0$.  
> Now let $h\to0$: the limit is $\dfrac{1}{2+2}=\dfrac14$. So $C'(4)=\frac14$, meaning that at 4 GB the cost is increasing at **$0.25$ dollars per gigabyte**.  
> (b) $h=1$: $\sqrt5-2\approx0.236$. $h=0.1$: $\frac{\sqrt{4.1}-2}{0.1}\approx0.2485$. $h=0.01$: $\approx0.2498$. The values approach $0.25$ from below, matching $\frac14$. This is an independent route, since it uses actual numbers rather than the algebra.  
> (c) Here $\Delta x=\frac{4-1}{3}=1$, and the left edges are $x=1,2,3$. The function $\frac{1}{2\sqrt{x}}$ is **falling** (larger $x$ gives a smaller value), so for a falling function the labels swap: left sums are **over**estimates. The estimate is $\frac12+\frac{1}{2\sqrt2}+\frac{1}{2\sqrt3}\approx0.5+0.354+0.289=1.143$, which is high. (Here the exact total is $\sqrt4-\sqrt1=1$, consistent with the estimate being too high.)
>
> **Why:** the conjugate rule resolved the roots structure, the limit gave an instantaneous rate with units, a table provided an independent check, and the over/under rule had to be flipped for a falling function. Each unit's habit appears in one problem.
