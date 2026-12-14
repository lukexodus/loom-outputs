## Chapter 5 Synthesis: Accumulation: the integral and the Fundamental Theorem of Calculus

This chapter is one story told in five steps. You started by adding up *rate × time*, learned to make that exact with a limit, and learned the rules for combining integrals. Then the Fundamental Theorem showed that accumulation and differentiation undo each other, which turns hard limit calculations into quick antiderivative evaluations. Substitution extends that shortcut to composite functions.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Constant rate x time = rectangle area"] --> B["Varying rate: slice into constant-rate pieces"]
    B --> C["Left and right sums bracket the answer (rate moves one way)"]
    C --> D["Gap = height difference x width, shrinks as n grows"]
    D --> E["Definite integral = limit of Riemann sums"]
    E --> F["Properties: signed area, swapping limits, additivity, linearity, bounds, average value"]
    F -->|"additivity isolates a sliver, bounds squeeze it"| G["FTC part 1: A'(x) = f(x)"]
    G -->|"zero derivative means constant"| H["Accumulation function = antiderivative + C"]
    H -->|"C cancels in F(b) - F(a)"| I["FTC part 2: integral from a to b = F(b) - F(a)"]
    I -.->|"confirms the limit calculation, e.g. integral of x squared on 0 to 3 = 9"| E
    J["Chain rule: rates multiply along a pipeline"] --> K["Substitution: chain rule run backward"]
    K -->|"turns hard integrands into table entries"| I
    J -->|"moving upper edge g(x) adds a factor g'(x)"| G
    L["Derivative: approximate with a finite object, then take a limit"] -.->|"same move"| E
```

**How to read it:** the top chain is *meaning* (what an integral is). The bottom half is *computation* (how to get its value). The dotted arrow from FTC part 2 back to the limit definition is the chapter's central check: two very different routes give the same number.

### Side-by-Side Discrimination Table

| Pair | Use the first when… | Use the second when… | Failure mode to watch |
| --- | --- | --- | --- |
| **Left sum vs. right sum vs. midpoint sum** | Left uses the start-of-slice height and right uses the end-of-slice height. Together they bracket the answer *if the rate moves in one direction*. | Midpoint uses the middle height, which is a good single estimate. | "Left always underestimates" is false. It underestimates for increasing rates and overestimates for decreasing ones. If the rate rises *and* falls, the bracket can fail. |
| **Riemann sum $R_n$ vs. definite integral** | $R_n$ is the $n$-th approximation, a finite sum of rectangle areas. | $\int_a^b f\,dx=\lim_{n\to\infty}R_n$ is the exact value. | Treating a finite $n$ as exact. Left and right sums agree only in the limit. |
| **Net (signed) area vs. total area** | Net area is what $\int_a^b f$ computes. Below the axis counts negative. | Total area needs $\lvert f\rvert$ and splitting at the zeros of $f$. | Reading $\int=0$ as "no area." For example, $\int_0^4(x-2)\,dx=0$ but the total area is $4$. |
| **Linearity vs. a fake product rule** | $\int(f+g)=\int f+\int g$ and $\int cf=c\int f$. | There is no rule splitting $\int fg$. | $\int_0^3 x\cdot x\,dx=9$, but $\int_0^3 x\,dx\cdot\int_0^3 x\,dx=20.25$. |
| **Definite integral vs. antiderivative vs. accumulation function** | A definite integral $\int_a^b f$ is a *number*. | An antiderivative $F$ is a *function* (with a $+C$ family). $A(x)=\int_a^x f(t)\,dt$ is a *function* that starts at $0$ when $x=a$. | Keeping $+C$ inside $F(b)-F(a)$ (it cancels), or dropping $C$ when a starting value is given (it matters). |
| **FTC part 1 vs. FTC part 2** | Part 1 *differentiates* an accumulation: $\frac{d}{dx}\int_a^x f=f(x)$. Use it when the variable is in a limit. | Part 2 *evaluates* an integral: $\int_a^b f=F(b)-F(a)$. Use it when you need a number. | Forgetting the chain factor in part 1: $\frac{d}{dx}\int_a^{g(x)}f=f(g(x))\,g'(x)$. Also needs $f$ continuous at the point. |
| **Power rule vs. the $n=-1$ case** | $x^n\to\frac{x^{n+1}}{n+1}$ for $n\ne-1$. | $\frac1x\to\ln\lvert x\rvert$, only on intervals avoiding $0$. | Dividing by zero in the power rule, or integrating $1/x^2$ across $0$ as if it were continuous. |
| **Substitution with $u$-limits vs. $x$-limits** | In the $u$-integral, use $u(a)$ and $u(b)$. | If you back-substitute to $x$ first, use $a$ and $b$. | Mixing them. It is hidden when $u(a)=a$ and $u(b)=b$, as with $x^2$ on $[0,1]$. |
| **Repairable vs. unrepairable substitution** | Only a *constant* is missing from $du$ (e.g. $\tfrac12$ or $\tfrac13$): fix it and go. | A *variable* factor is missing (e.g. $\tfrac1{2x}$): stop, because it can't cross the integral sign. | Pulling a variable out front. |

### Interleaved Practice Set

> [!question] **Problem 1: Bracket, then evaluate**  
> Water flows into a tank at $r(t)=3t^2$ liters per minute for $0\le t\le2$ minutes.  
> (a) Use $n=2$ slices to compute the left and right sums.  
> (b) Compute the exact amount using an antiderivative.  
> (c) Does the exact value lie inside your bracket? Verify that the gap between the sums equals $\lvert r_{\text{end}}-r_{\text{start}}\rvert\times\text{width}$.

> [!check]- Answer & Why  
> (a) With $\Delta t=1$: left $=r(0)\cdot1+r(1)\cdot1=0+3=3$ L. Right $=r(1)\cdot1+r(2)\cdot1=3+12=15$ L.  
> (b) An antiderivative of $3t^2$ is $t^3$, so $\int_0^2 3t^2\,dt=2^3-0^3=8$ L.  
> (c) $3\le8\le15$, so the bracket holds. This works because $r$ only increases on $[0,2]$. The gap is $15-3=12$, and $\lvert r(2)-r(0)\rvert\times\Delta t=12\times1=12$. ✓  
> **Why:** it combines the rate × time idea (units: L/min × min = L), the bracketing logic, and FTC part 2. The exact value agrees with what the sums are closing in on.

> [!question] **Problem 2: Differentiate an accumulation**  
> Let $H(x)=\int_{x^2}^{5}\cos t\,dt$.  
> (a) Find $H'(x)$ using FTC part 1 and the rules for swapping limits.  
> (b) A classmate answers $-\cos(x^2)$. What did they forget?  
> (c) Check your answer by evaluating the integral with FTC part 2 first and then differentiating.

> [!check]- Answer & Why  
> (a) Swap limits to put the moving edge on top: $H(x)=-\int_5^{x^2}\cos t\,dt$. Then $H'(x)=-\cos(x^2)\cdot 2x=-2x\cos(x^2)$.  
> (b) They forgot the chain factor $g'(x)=2x$. Quick test: if $f(t)=1$, then $\int_5^{x^2}1\,dt=x^2-5$, whose derivative is $2x$, not $1$.  
> (c) $H(x)=\sin 5-\sin(x^2)$, so $H'(x)=-\cos(x^2)\cdot2x$. ✓  
> **Why:** the moving edge is a pipeline of two rates (area per unit of $g$, then $g$ per unit of $x$), so they multiply. The lower limit and the constant $\sin5$ never affect the derivative.

> [!question] **Problem 3: Substitution, average value, and a sanity bound**  
> Let $f(x)=x\,e^{x^2}$ on $[0,2]$.  
> (a) Compute $\int_0^2 x\,e^{x^2}\,dx$ with substitution, converting the limits.  
> (b) Find the average value of $f$ on $[0,2]$.  
> (c) A student gets $\tfrac12\int_0^2 e^u\,du=\tfrac12(e^2-1)$. Where did it go wrong?  
> (d) Use the bounds property with $0\le f\le 2e^4$ to confirm your answer to (a) is plausible.

> [!check]- Answer & Why  
> (a) Let $u=x^2$, so $du=2x\,dx$ and $x\,dx=\tfrac12du$. Limits: $u(0)=0$, $u(2)=4$. Then $\tfrac12\int_0^4 e^u\,du=\tfrac12(e^4-1)\approx26.8$.  
> (b) $f_{\text{avg}}=\frac{1}{2-0}\cdot\frac{e^4-1}{2}=\frac{e^4-1}{4}\approx13.4$.  
> (c) They kept the $x$-limits ($0$ to $2$) on a $u$-integral. The $u$-limits must be $0$ to $4$.  
> (d) The bounds give $0\le\int_0^2 f\le 2e^4\cdot2=4e^4\approx218$, and $26.8$ sits comfortably inside. (It is a loose bound, which is fine for a sanity check. Splitting the interval would tighten it.)  
> **Why:** the inner function $x^2$ has its derivative $2x$ present up to a constant, so the substitution is repairable. The average value is just the integral divided by the width.

> [!question] **Problem 4: Net vs. total area, and the fake product rule**  
> Let $f(x)=2x-3$ on $[0,3]$.  
> (a) Find the net area $\int_0^3(2x-3)\,dx$.  
> (b) Find the total area between the graph and the axis.  
> (c) A student claims $\int_0^3 x\cdot x\,dx=\left(\int_0^3x\,dx\right)\left(\int_0^3x\,dx\right)$. Test it numerically.

> [!check]- Answer & Why  
> (a) An antiderivative is $x^2-3x$, so $[x^2-3x]_0^3=(9-9)-0=0$.  
> (b) The zero is at $x=1.5$. On $[0,1.5]$: $(2.25-4.5)-0=-2.25$, which is below the axis. On $[1.5,3]$: $0-(-2.25)=+2.25$. Using additivity and absolute values per region, total area $=2.25+2.25=4.5$.  
> (c) $\int_0^3x^2\,dx=9$, but $\int_0^3 x\,dx=4.5$ and $4.5\times4.5=20.25\ne9$. Claim refuted.  
> **Why:** net area can cancel to $0$ while the total area is positive. Linearity covers sums and constant multiples only, so products need their own method.

### Novel Transfer Challenge

> [!question] **The filling tank**  
> A tank holds $10$ liters at time $t=0$. Water flows in at $r(t)=\dfrac{6t}{t^2+1}$ liters per minute for $0\le t\le3$ minutes.  
> (a) Find a formula for the volume $V(t)$ in the tank at time $t$.  
> (b) How much water is in the tank at $t=3$?  
> (c) How fast is the volume changing at $t=2$?  
> (d) Show that the amount added during $[0,3]$ is consistent with the bounds property, given that $0\le r(t)\le3$.  
> (e) Compute a one-slice left sum and a one-slice right sum for the amount added. Does the true amount lie between them? Explain.

> [!check]- Answer & Why  
> (a) The amount added by time $t$ is $\int_0^t\frac{6s}{s^2+1}\,ds$. Let $u=s^2+1$, so $du=2s\,ds$ and $6s\,ds=3\,du$. The limits become $u(0)=1$ and $u(t)=t^2+1$, giving $3\ln u\Big|_1^{t^2+1}=3\ln(t^2+1)$. Keep the starting value (the constant matters here): $V(t)=10+3\ln(t^2+1)$.  
> (b) $V(3)=10+3\ln10\approx10+6.908=16.908$ L.  
> (c) By FTC part 1, $V'(t)=r(t)$, so $V'(2)=\frac{12}{5}=2.4$ L/min. (Check by differentiating: $3\cdot\frac{2t}{t^2+1}=\frac{6t}{t^2+1}$. ✓)  
> (d) The bounds property gives $0\cdot3\le\text{added}\le3\cdot3$, so $0\le\text{added}\le9$. The actual amount is $3\ln10\approx6.908$, which is inside.  
> (e) Left: $r(0)\cdot3=0$. Right: $r(3)\cdot3=\frac{18}{10}\cdot3=5.4$. The true amount, $6.908$, is **outside** the bracket $[0,\,5.4]$. The rate rises from $0$ to $3$ (at $t=1$) and then falls to $1.8$, so it does not move in one direction. The end-point heights miss the peak, and the bracketing argument fails.  
> **Why:** this uses the accumulation idea (units: L/min × min = L), FTC part 1 (the rate of change of volume *is* the inflow rate), substitution with converted limits, FTC part 2, the bounds property, and the boundary condition on bracketing. It also shows why you keep $+C$ when a starting value is given. For a rate that rises and falls, add more samples before trusting any bracket.
