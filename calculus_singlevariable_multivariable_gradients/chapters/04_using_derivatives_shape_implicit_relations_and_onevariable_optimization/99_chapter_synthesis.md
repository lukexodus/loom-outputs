## Chapter 4 Synthesis: Using derivatives: shape, implicit relations, and one-variable optimization

### Cross-Unit Mental Model Map

Start with one concrete picture. A rectangle has a fixed perimeter of 40 m, so widening it forces it to get shorter. That one link lets you ask how fast the area changes and when the area is largest. The map shows the general version.

```mermaid
flowchart TD
    S["Situation with linked quantities"] --> R["Write the relation or constraint"]
    R --> Q{"What is asked?"}

    Q -->|"slope on a curve"| IX["Differentiate both sides in x"]
    Q -->|"how fast"| IT["Differentiate both sides in t"]
    Q -->|"largest or smallest"| OBJ["Name the objective and domain"]

    IX --> D1["First derivative: slope or rate"]
    IT --> D1
    OBJ -->|"eliminate a variable or differentiate implicitly"| D1

    D1 --> CP["Critical points: derivative is 0 or does not exist"]
    CP --> SC["Sign chart of first derivative"]
    CP -->|"where first derivative is 0"| D2["Second derivative: curvature"]
    D2 -->|"positive or negative"| LOC["Local min or local max"]
    D2 -->|"zero: inconclusive"| SC
    SC --> LOC
    D2 --> QA["Quadratic approximation near the point"]

    LOC --> G["Check endpoints, open ends, and domain gaps"]
    G --> ANS["State the absolute result, or that none exists, with units"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** first-derivative sign test **B:** second-derivative test | $f'$ signs are easy to find, $f''(c)=0$, or $f'(c)$ does not exist (with $f$ continuous at $c$) | $f'(c)=0$ and $f''(c)$ is nonzero and easy to compute | Reading $f''(c)=0$ as "no extremum" |
| **A:** critical point **B:** inflection point | You want candidates for a max or min ($f'=0$ or undefined) | You want where concavity changes ($f''$ changes sign) | Declaring an inflection from $f''=0$ alone |
| **A:** local extremum **B:** absolute extremum | You compare only with nearby inputs | You compare with every allowed input | Stopping at $f'(x)=0$ |
| **A:** differentiate in $x$ **B:** differentiate in $t$ | You want a slope on a curve | You want a rate over time | Writing $\frac{d}{dt}y^2=2y$ instead of $2y\frac{dy}{dt}$ |
| **A:** related rates **B:** optimization | "How fast is it changing at this moment?" | "Which value is best?" | Setting a rate to 0 when no optimum was asked for |
| **A:** eliminate a variable **B:** differentiate the constraint implicitly | Solving for one variable is easy | Solving is messy or gives several branches | Treating a tied variable as constant |
| **A:** quadratic approximation **B:** exact function | You need a nearby estimate and small $\lvert h\rvert$ | You need exact values or behavior far away | Trusting the local parabola everywhere |

### Interleaved Practice Set

Before each problem, say aloud what is being asked: a slope, a rate, or a best value. Then try it before opening the answer.

> [!question] Problem 1: The stretching rectangle  
> A rectangle keeps a perimeter of 40 m. Its width $x$ grows at 2 m/s.  
> (a) How fast is the area changing when $x=6$?  
> (b) At what width does the area stop increasing, and what happens there?

> [!check]- Answer & Why  
> **Relation:** $2x+2y=40$, so $y=20-x$ and $A=x(20-x)$, with $0<x<20$.
>
> **(a)** Differentiate in $t$: $\dfrac{dA}{dt}=(20-2x)\dfrac{dx}{dt}$. At $x=6$: $(8)(2)=16$ m²/s.
>
> **(b)** Since $\frac{dx}{dt}>0$, the sign of $\frac{dA}{dt}$ matches the sign of $20-2x$. It changes from $+$ to $-$ at $x=10$, so the area reaches its maximum of $100$ m².
>
> **Why:** One relation answers both the rate question and the best-value question.
>
> **If stuck:** Review differentiating a linked quantity before substituting numbers.

> [!question] Problem 2: The top of a tilted oval  
> Find the highest point on $x^2+xy+y^2=12$ and justify that it is a local maximum.

> [!check]- Answer & Why  
> **Differentiate in $x$:** $2x+y+xy'+2yy'=0$, so $y'=-\dfrac{2x+y}{x+2y}$ when $x+2y\ne0$.
>
> **Horizontal tangent:** $y=-2x$. Substituting gives $3x^2=12$, so the candidates are $(2,-4)$ and $(-2,4)$. The higher one is $(-2,4)$.
>
> **Curvature:** Differentiate again: $2+2y'+2(y')^2+(x+2y)y''=0$. At $(-2,4)$, $y'=0$ and $x+2y=6$, so $y''=-\frac13<0$. It is a local maximum.
>
> **Why it is the highest overall:** Treat the equation as a quadratic in $x$. Real solutions require $y^2-4(y^2-12)\ge0$, so $\lvert y\rvert\le4$.

> [!question] Problem 3: When the shortcut goes silent  
> For $f(x)=x^4-4x^3$ on $[-1,4]$, classify the critical points, find the absolute maximum and minimum, and locate the inflection points.

> [!check]- Answer & Why  
> $f'(x)=4x^2(x-3)$, so the critical points are $0$ and $3$. $f''(x)=12x(x-2)$.
>
> - At $x=3$: $f''(3)=36>0$, so it is a local minimum.
> - At $x=0$: $f''(0)=0$, which is inconclusive. $f'$ is negative on both sides, so it is not an extremum.
>
> **Compare values:** $f(-1)=5$, $f(0)=0$, $f(3)=-27$, $f(4)=0$. The absolute maximum is $5$ at $x=-1$, and the absolute minimum is $-27$ at $x=3$.
>
> **Inflections:** $f''$ changes sign at $x=0$ and $x=2$, at the points $(0,0)$ and $(2,-16)$.
>
> **Why:** $x=0$ is an inflection point with a flat tangent, and the maximum hides at an endpoint.

> [!question] Problem 4: Cheapest batch size  
> The cost per item is modeled by $C(x)=x+\dfrac9x$ for $x>0$. Find the minimum, say whether a maximum exists, and estimate $C(3.3)$ with a quadratic approximation.

> [!check]- Answer & Why  
> $C'(x)=1-\dfrac{9}{x^2}$ is negative for $0<x<3$ and positive for $x>3$. So $x=3$ gives the absolute minimum, $C(3)=6$.
>
> **No maximum:** $C$ grows without bound as $x\to0^+$ and as $x\to\infty$.
>
> **Estimate:** $C''(x)=\dfrac{18}{x^3}$, so $C''(3)=\frac23$. With $h=0.3$:
>
> $$
> C(3.3)\approx6+0+\tfrac12\left(\tfrac23\right)(0.3)^2=6.03
> $$
>
> The exact value is about $6.027$.
>
> **Why:** At a minimum the linear term vanishes, so curvature gives the first estimate of the extra cost.

### Novel Transfer Challenge

> [!question] The two-dial cooling system (hypothetical)  
> A machine stays at a safe temperature only if pump setting $x>0$ and fan setting $y>0$ satisfy $xy^2=32$. Its power use is $P=x+y$.
>
> 1. Find $\dfrac{dy}{dx}$ without solving for $y$.
> 2. Find the settings that minimize power, and justify your answer.
> 3. Estimate $P$ when $x=2.2$ using a quadratic approximation.
> 4. At $x=8$, the pump setting rises at $0.3$ units per minute. How fast is $P$ changing?
> 5. A new rule requires $x\ge3$. What is the best setting now?

> [!check]- Answer & Why  
> **1. Implicit relation:** $y^2+2xy\,y'=0$, so $y'=-\dfrac{y}{2x}$.
>
> **2. Optimization:** $\dfrac{dP}{dx}=1-\dfrac{y}{2x}$. It is zero when $y=2x$. Then $4x^3=32$, so $x=2$, $y=4$, and $P=6$.  
> As $x$ increases, $y$ decreases, so $\frac{y}{2x}$ decreases. Therefore $\frac{dP}{dx}$ is negative before $2$ and positive after it. This is the absolute minimum.
>
> **3. Curvature:** Differentiate $y'=-\frac{y}{2x}$ to get $y''=\dfrac{y-xy'}{2x^2}$. At $x=2$, $y'=-1$, so $y''=\frac34$. Since $P''=y''$:
>
> $$
> P(2.2)\approx6+\tfrac12\left(\tfrac34\right)(0.2)^2=6.015
> $$
>
> The exact value is about $6.014$.
>
> **4. Related rate:** At $x=8$, $y=2$, so $\dfrac{dP}{dx}=\dfrac78$. Then $\dfrac{dP}{dt}=\dfrac78(0.3)=0.2625$ power units per minute.
>
> **5. New domain:** $P$ increases for all $x\ge3$, so the minimum is at the endpoint $x=3$. There $y=\sqrt{32/3}\approx3.27$ and $P\approx6.27$.
>
> **Why:** The constraint ties the dials together, the first derivative gives direction, the second gives nearby cost, and the domain decides which candidate is allowed.

**Final checkpoint:** Without looking, explain why part 5 has a best setting even though $\frac{dP}{dx}\ne0$ there. If that is hard, revisit endpoints in the optimization unit before moving on.
