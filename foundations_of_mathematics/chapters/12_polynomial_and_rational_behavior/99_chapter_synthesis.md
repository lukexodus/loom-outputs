## Chapter 12 Synthesis: Polynomial and Rational Behavior

This chapter had one big idea in three forms: **factors tell you where a graph does something special, and the highest-power terms tell you what it does far away.** Quadratics, polynomials, and rational functions all follow that rule.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Quadratic: f(x) = a(x-h)^2 + k"] -->|"(x-h)^2 is never negative"| B["Sign of a: floor or ceiling"]
    B --> C["Vertex (h,k) is the minimum or maximum"]
    A -->|"equal distance from h gives equal output"| D["Mirror symmetry about x = h"]
    C --> E{"Is h inside the allowed domain?"}
    E -->|"yes"| F["Answer is k"]
    E -->|"no"| G["Check the nearest allowed endpoint"]

    H["Zero r  <=>  factor (x-r)"] --> I["Multiplicity parity"]
    I -->|"odd"| J["Graph crosses the axis"]
    I -->|"even"| K["Graph touches the axis and turns back"]
    L["Leading term a x^n dominates for large |x|"] --> M["End behavior from degree parity and sign of a"]
    N["Constant term = p(0)"] --> O["y-intercept: one point only"]
    J --> P["Polynomial sketch: ends, zeros, y-intercept, check signs"]
    K --> P
    M --> P
    O --> P

    A -.->|"a quadratic is a degree-2 polynomial"| H
    D -.->|"zeros sit equally far from the axis"| H

    Q["Rational function = polynomial / polynomial"] --> R["Factor top and bottom"]
    H -.-> R
    R --> S{"Does a factor cancel completely?"}
    S -->|"yes"| T["Hole: height from the simplified expression"]
    S -->|"no, it survives"| U["Vertical asymptote: outputs grow without bound"]
    U --> V["Odd surviving multiplicity: sides go opposite ways. Even: same way"]
    Q --> W["Compare degrees n (top) and m (bottom)"]
    L -.->|"divide by x^m: leading terms decide"| W
    W --> X["n<m: y=0. n=m: ratio of leading coefficients. n>m: none"]
    X --> Y["Governs only large |x|, so the graph may cross it"]
    Q --> Z["Solve r(x) = c: crossings of y = c"]
    T -.->|"an extraneous root may mark a hole"| Z
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Typical failure mode |
| --- | --- | --- | --- |
| **Vertex form vs. standard form** | A: you need the extreme value or axis quickly. Read $(h,k)$ directly. | B: you are given $ax^2+bx+c$. Use $h=-\frac{b}{2a}$, then $k=f(h)$, or complete the square. | Reading $(x+3)^2$ as $h=3$ (it is $h=-3$). Forgetting to multiply the added constant by $a$ when bringing it out of the bracket. |
| **Vertex vs. endpoint** | A: the vertex $h$ lies inside the allowed domain. | B: $h$ is outside the domain. Compare the nearest allowed endpoint. | Reporting the vertex value even when the situation forbids that input. |
| **Cross vs. touch** | A: the factor has odd multiplicity. The sign flips. | B: the factor has even multiplicity. The sign does not flip. | "The graph crosses at every zero." Counterexample: $(x-1)^2$ touches at 1. |
| **Ends vs. intercept** | A: for end behavior, use the leading term (degree parity and sign of $a$). | B: for the $y$-intercept, use $p(0)$, the constant term. | "The constant term controls the ends." Counterexample: $x^3\pm10^6$ have the same ends. |
| **Degree vs. count of real zeros** | A: all factors are linear, so degree = sum of multiplicities. | B: some factors have no real zero (like $x^2+1$), so real zeros counted with multiplicity can be fewer than the degree. | Expecting a degree-4 graph to always hit the axis 4 times. |
| **Hole vs. vertical asymptote** | A: the factor cancels completely, so there is one missing point. | B: the factor survives cancellation, so the graph blows up near that input. | "Every excluded value gives a vertical asymptote." Counterexample: $\frac{x^2-4}{x-2}$ has a hole at $(2,4)$. |
| **Horizontal asymptote vs. "never touched"** | A: the asymptote describes large $\lvert x\rvert$ only. | B: to know whether the graph meets the line $y=c$, solve $r(x)=c$. | "Graphs never cross a horizontal asymptote." Counterexample: $\frac{2x^2+x}{x^2+1}$ passes through $(2,2)$. |

**Quick decision rule:** *Question about one input* (a hole, an intercept, a zero)? Use factors. *Question about far away* (ends, horizontal asymptote)? Use leading terms. *Question about the best value*? Use the vertex, then check the domain.

### Interleaved Practice Set

> [!question] **Problem 1: Rational features and a crossing claim**  
> (a) For $r(x)=\dfrac{x^2-9}{x^2-x-6}$, find the excluded values, any hole (with its height), any vertical asymptote, and any horizontal asymptote.  
> (b) A classmate says: "$s(x)=\dfrac{2x^2+x}{x^2+1}$ has horizontal asymptote $y=2$, so it can never output 2." Test the claim.

> [!check]- Answer & Why  
> **(a)** Factor: $r(x)=\dfrac{(x-3)(x+3)}{(x-3)(x+2)}$. The original denominator is 0 at $x=3$ and $x=-2$, so those are the excluded values.
>
> - $(x-3)$ cancels completely, so there is a **hole** at $x=3$. The simplified expression is $\frac{x+3}{x+2}$, which gives height $\frac{6}{5}$. Hole at $\left(3,\frac65\right)$.
> - $(x+2)$ survives, so there is a **vertical asymptote** at $x=-2$.
> - Degrees are equal (2 and 2), so the **horizontal asymptote** is the ratio of leading coefficients: $y=1$.
>
> **(b)** The claim is false. Set $s(x)=2$: $2x^2+x=2(x^2+1)=2x^2+2$, so $x=2$. Check: $s(2)=\frac{8+2}{4+1}=2$. ✓ The horizontal asymptote ($y=2$, from $\frac21$) describes only what happens when $\lvert x\rvert$ is large. It does not forbid the graph from meeting that line in the middle.

> [!question] **Problem 2: One parabola, three readings**  
> Let $p(x)=-(x+1)(x-3)$. (a) Find the zeros and say whether each crosses or touches. (b) Find the axis of symmetry and the vertex. (c) Is the vertex's output a maximum or a minimum? (d) Describe the end behavior and find the $y$-intercept. Verify using standard form.

> [!check]- Answer & Why  
> **(a)** Zeros at $x=-1$ and $x=3$. Each factor appears once (odd multiplicity), so the graph **crosses** at both.  
> **(b)** Mirror symmetry puts the axis halfway between the zeros: $x=\frac{-1+3}{2}=1$. Vertex: $p(1)=-(2)(-2)=4$, so $(1,4)$.  
> **(c)** The leading coefficient is $a=-1<0$, so $(x-h)^2$ is subtracted from $k$ and $k=4$ is a **maximum** (a ceiling).  
> **(d)** Degree 2 (even) with negative $a$: both ends point down. $y$-intercept: $p(0)=-(1)(-3)=3$.
>
> **Verify:** $p(x)=-x^2+2x+3$. Then $h=-\frac{2}{2(-1)}=1$ ✓, $k=p(1)=-1+2+3=4$ ✓, and the constant term 3 matches $p(0)$ ✓.

> [!question] **Problem 3: A polynomial numerator inside a rational function**  
> Let $q(x)=-(x+1)^2(x-2)$.  
> (a) Sketch-plan $q$: ends, zeros with cross or touch, and $y$-intercept, then check that the signs agree.  
> (b) Now let $R(x)=\dfrac{(x+1)^2(x-2)}{(x+1)(x-4)}$. Find the excluded values, the hole, the vertical asymptote, and whether there is a horizontal asymptote. Where does the graph of $R$ actually meet the $x$-axis?

> [!check]- Answer & Why  
> **(a)** Degree $3$ (odd) with $a=-1<0$: the left end goes up and the right end goes down. Zeros: $x=-1$ (even multiplicity, **touches**) and $x=2$ (odd, **crosses**). $y$-intercept: $q(0)=-(1)(-2)=2$. Signs agree: positive on the left, touches the axis at $-1$ and stays positive (at $x=0$ the output is $2$), crosses at $2$, ends negative. ✓
>
> **(b)** The original denominator is 0 at $x=-1$ and $x=4$, so those are excluded. Cancel one $(x+1)$: $R(x)=\dfrac{(x+1)(x-2)}{x-4}$.
>
> - **Hole** at $x=-1$, with height $\frac{(0)(-3)}{-5}=0$, so the hole is $(-1,0)$.
> - $(x-4)$ survives, so there is a **vertical asymptote** at $x=4$.
> - The original degrees are 3 over 2, so $n>m$ and there is **no horizontal asymptote**.
> - **$x$-axis:** the graph crosses at $x=2$. Near $x=-1$ it also passes through the axis, but the point itself is missing (open circle). The numerator's *double* factor would have predicted a touch, but after cancelling, only one copy of $(x+1)$ remains, which has odd multiplicity. Cancellation changes cross-or-touch behavior.

> [!question] **Problem 4: Fence, domain, and a polynomial reading**  
> A farmer has 60 m of fence and builds a rectangular pen against a long barn wall. The wall forms one side, so only three sides need fence. Let $x$ be the length of each of the two sides *perpendicular* to the wall.  
> (a) Write the area as a function of $x$, factor it, and read its zeros, shape, and axis.  
> (b) Find the maximum area if the wall is long enough for any pen.  
> (c) Now the wall is only 20 m long, so the side along the wall can be at most 20 m. Find the best pen.

> [!check]- Answer & Why  
> **(a)** Side along the wall: $60-2x$. Area $A(x)=x(60-2x)=-2x^2+60x=-2x(x-30)$. Zeros at $x=0$ and $x=30$ (both cross). Degree 2 with $a=-2<0$, so the graph opens down. The axis is halfway between the zeros: $x=15$.  
> **(b)** $h=-\frac{60}{2(-2)}=15$, which is in the allowed domain $0<x<30$. $k=A(15)=15\cdot30=450$. Maximum area is $450\text{ m}^2$ (pen $15\times30$).  
> **(c)** Requirement: $60-2x\le 20$, so $x\ge 20$. The vertex $h=15$ is **outside** the allowed domain. The parabola is falling for all $x>15$, so the best allowed input is the smallest one, $x=20$. $A(20)=20\cdot20=400$, a $20\times20$ pen.
>
> **Verify:** fence used is $20+20+20=60$ m ✓. Using more of the wall's limit than allowed would break the rule, so $400\text{ m}^2$ is the answer, not 450.

### Novel Transfer Challenge

> [!question] A workshop makes $x$ thousand mugs per day, where $0<x\le 3$ (that is its capacity). Money is measured in thousands of dollars.
>
> - Revenue is $R(x)=-x^2+11x$.
> - Total cost is $C(x)=2x+8$.
>
> (a) Write the profit $P(x)=R(x)-C(x)$ in factored form. Read its zeros, shape, and where its vertex is.  
> (b) With the capacity limit, what daily output gives the greatest profit, and how large is it?  
> (c) The *average cost per mug* is $A(x)=\dfrac{C(x)}{x}=\dfrac{2x+8}{x}$ (in dollars per mug). Find its vertical asymptote and horizontal asymptote and say what each means for the workshop. Can the average cost ever be exactly $2? Can it be exactly $5 within capacity?

> [!check]- Answer & Why  
> **(a)** $P(x)=-x^2+11x-2x-8=-x^2+9x-8=-(x-1)(x-8)$. Zeros: $x=1$ and $x=8$ (both cross). Opens down ($a=-1$). The axis is halfway between the zeros: $x=4.5$, with $P(4.5)=-(3.5)(-3.5)=12.25$ as the unrestricted maximum.
>
> **(b)** The vertex $h=4.5$ is **outside** the allowed domain $0<x\le3$. On that domain the parabola is still rising, so the best allowed input is the endpoint $x=3$: $P(3)=-(2)(-5)=10$. Check with standard form: $-9+27-8=10$ ✓. Best output is 3 thousand mugs per day, for a profit of $10 thousand. Profit is positive for $1<x\le3$, and negative below $x=1$.
>
> **(c)** $A(x)=\dfrac{2x+8}{x}$. The factor $x$ in the denominator does not cancel (the numerator is $8\ne0$ at $x=0$), so there is a **vertical asymptote** at $x=0$: making almost no mugs spreads the fixed $8 thousand cost over almost nothing, so average cost per mug explodes. Degrees are equal (1 and 1), so the **horizontal asymptote** is $y=\frac21=2$: as output grows, average cost settles toward $2 per mug (the per-mug part of the cost).
>
> - Is $2 reachable? Solve $\frac{2x+8}{x}=2$: $2x+8=2x$, which gives $8=0$, impossible. So the average cost never equals $2. Here the graph never meets its horizontal asymptote, unlike the $s(x)$ in Problem 1, so you have to solve each case rather than assume.
> - Is $5 reachable? Solve $\frac{2x+8}{x}=5$: $2x+8=5x$, so $x=\frac83\approx2.67$, which is within capacity. Check: $C=2\cdot\frac83+8=\frac{40}{3}$, and $\frac{40/3}{8/3}=5$ ✓.
>
> **Why it synthesizes the chapter:** (a) and (b) use factored form, symmetry, the vertex, and the domain check from the quadratic and polynomial units. (c) uses the survives-or-cancels test and the degree comparison from the rational unit, and solving $r(x)=c$ to decide what the asymptote does and does not rule out.
