## Polynomial Graphs

### Advance Organizer

**Where this fits.** In earlier units you factored polynomials, solved equations with the zero product property, and used sign charts to solve inequalities. This unit turns that skill into a picture. From a polynomial written as a product of factors, you will sketch its whole graph without plotting dozens of points.

**The problem it solves.** Plotting many points is slow, and it can miss a key feature, such as a spot where the graph only touches the axis. Three facts about a factored polynomial give you the shape directly.

**New terms, defined as we go:**

- A **zero** of a polynomial is an input $r$ that makes the output $0$. On the graph, it is an $x$-intercept.
- **Multiplicity** is how many times a factor appears in the product.
- **End behavior** is what the graph does far to the left and far to the right.

**Quick refreshers from earlier units:**

- *Domain (ch11.it02):* a polynomial accepts every real input, so its graph runs across the whole $x$-axis.
- *Factor theorem (ch07.it06):* $x-r$ divides $p(x)$ with no remainder exactly when $p(r)=0$.
- *Sign analysis (ch09.it04):* a product's sign can change only at a point where one of its factors is $0$. We reuse this idea heavily below.

We also use one accepted fact without proving it: a polynomial's graph is a smooth, unbroken curve with no jumps and no corners.

---

> [!question] Entry Prediction  
> The three polynomials $y=x-2$, $y=(x-2)^2$, and $y=(x-2)^3$ all have a zero at $x=2$. Before reading further, predict:
>
> 1. At $x=2$, which graphs **cross** the $x$-axis, and which only **touch** it and turn back?
> 2. Which way does each graph head at the far left and far right: up or down?
>
> Use what you know about lines and parabolas (vertex form).

> [!check]- Answer & Why
>
> 1. $y=x-2$ **crosses**: it is a line with nonzero slope. $y=(x-2)^2$ **touches**: it is a parabola whose vertex sits on the axis, and a square is never negative, so the graph cannot dip below. $y=(x-2)^3$ **crosses**, but flatter than the line.
> 2. Line: left down, right up. Square: both up. Cube: left down, right up.
>
> **Why:** the sign of $(x-2)^m$ to the left of $2$ is the sign of a negative number raised to the power $m$. An even $m$ gives positive and an odd $m$ gives negative. So the exponent's parity decides whether the sign flips at the zero. The rest of the unit builds on this one idea.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: compute and look

Take $p(x)=(x+2)(x-1)^2(x-3)$. Here are some actual outputs:

| $x$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $p(x)$ | $96$ | $0$ | $-16$ | $-6$ | $0$ | $-4$ | $0$ | $54$ |

Look at the signs: positive, then zero, then negative through $x=1$ (where it hits $0$ but stays negative on both sides), then zero at $3$, then positive.

By the zero product property, the zeros are $-2$, $1$, and $3$. At $-2$ and $3$ the sign flips. At $1$ it does not.

#### Stage 2 — Representational: sign chart and picture

Each factor changes sign only at its own zero. So we can record the sign of each factor on each interval:

| Interval | $x+2$ | $(x-1)^2$ | $x-3$ | $p(x)$ |
| --- | --- | --- | --- | --- |
| $x<-2$ | $-$ | $+$ | $-$ | $+$ |
| $-2<x<1$ | $+$ | $+$ | $-$ | $-$ |
| $1<x<3$ | $+$ | $+$ | $-$ | $-$ |
| $x>3$ | $+$ | $+$ | $+$ | $+$ |

The column for $(x-1)^2$ is always $+$, so it never flips the product. Here is the graph those signs force, with the table's points plotted:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 290" role="img" aria-labelledby="gt" style="max-width:100%;height:auto">  
<title id="gt">Graph of p(x) = (x+2)(x-1)^2(x-3), with crossings at -2 and 3 and a touch at 1 (svg_diagram)</title>  
<line x1="30" y1="210" x2="455" y2="210" stroke="currentColor" stroke-width="1.2" />  
<line x1="215" y1="8" x2="215" y2="262" stroke="currentColor" stroke-width="1.2" />  
<line x1="115" y1="210" x2="115" y2="262" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.6" />  
<line x1="265" y1="210" x2="265" y2="262" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.6" />  
<line x1="365" y1="210" x2="365" y2="262" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.6" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.4" stroke-linejoin="round" stroke-linecap="round" points="65,56.4 77.5,113 90,156.1 102.5,187.8 115,210 127.5,224.4 140,232.5 152.5,235.8 165,235.6 190,228.9 215,219.6 240,212.5 252.5,210.6 265,210 277.5,210.6 290,212.1 302.5,214.2 315,216.4 327.5,218 340,218.1 352.5,215.8 365,210 377.5,199.4 390,182.5 402.5,157.8 415,123.6 427.5,78 440,19" />  
<circle cx="115" cy="210" r="4" fill="currentColor" />  
<circle cx="265" cy="210" r="4" fill="currentColor" />  
<circle cx="365" cy="210" r="4" fill="currentColor" />  
<text x="115" y="278" font-size="12" text-anchor="middle" fill="currentColor">−2: cross</text>  
<text x="265" y="278" font-size="12" text-anchor="middle" fill="currentColor">1: touch</text>  
<text x="365" y="278" font-size="12" text-anchor="middle" fill="currentColor">3: cross</text>  
<text x="222" y="236" font-size="12" fill="currentColor">(0, −6)</text>  
<text x="300" y="30" font-size="12" fill="currentColor">both ends up</text>  
</svg>

The vertical scale is compressed so the whole curve fits. A sketch needs the right pattern of crossings and touches, not exact heights.

#### Stage 3 — Abstract: the three rules

For a polynomial written as $p(x)=a\,(x-r_1)^{m_1}(x-r_2)^{m_2}\cdots$ with leading coefficient $a$:

1. **Zeros and factors.** $r$ is a zero if and only if $(x-r)$ is a factor. The zeros are read directly from the factors.
2. **Multiplicity.** At a zero with multiplicity $m$, the graph **crosses** if $m$ is odd and **touches and turns back** if $m$ is even. A larger $m$ flattens the graph near the axis.
3. **End behavior.** The degree is $m_1+m_2+\cdots$ (when all factors are linear), and the leading term is $a\,x^{n}$. Only the leading term decides the ends.

| Degree | Leading coefficient | Left end | Right end |
| --- | --- | --- | --- |
| even | positive | up | up |
| even | negative | down | down |
| odd | positive | down | up |
| odd | negative | up | down |

For $p$ above, the degree is $1+2+1=4$ and the leading term is $x\cdot x^2\cdot x=x^4$. The ends are both up, matching the picture.

#### Faded Example

Sketch the story of $r(x)=-(x+3)(x-1)^2$. Steps 1 and 2 are done for you.

> [!question] Complete steps 3–5  
> **Step 1 (done).** Zeros: $-3$ with multiplicity $1$ (cross), and $1$ with multiplicity $2$ (touch).  
> **Step 2 (done).** Degree $=1+2=3$ (odd). Leading coefficient $=-1$.  
> **Step 3.** Use the table to name the left and right ends.  
> **Step 4.** Fill in the sign of $r$ on $x<-3$, on $-3<x<1$, and on $x>1$.  
> **Step 5.** Describe the path from left to right, and find the $y$-intercept.

> [!check]- Answer & Why  
> **Step 3.** Odd degree with a negative leading coefficient means left end **up**, right end **down**. Check: the leading term is $-x^3$, which is positive for very negative $x$ and negative for very positive $x$.  
> **Step 4.** $x<-3$: $-(-)(+)=+$. For $-3<x<1$: $-(+)(+)=-$. For $x>1$: $-(+)(+)=-$.  
> **Step 5.** Start high on the left. Come down and cross the axis at $-3$. Stay below the axis. Rise to touch the axis at $1$ from below, then turn back down and continue to the right end. The $y$-intercept is $r(0)=-(3)(1)=-3$.
>
> **Why it works:** the signs from Step 4 agree with the ends from Step 3, which is a built-in consistency check. The sign stays negative on both sides of $1$ because $(x-1)^2$ never changes sign.

---

### First-Principles Mechanism & Misconceptions

#### Why multiplicity decides cross versus touch

The factor $x-r$ is negative left of $r$ and positive right of $r$, so it flips sign at $r$. Raising it to a power $m$ gives these cases:

- **Odd $m$:** a negative number to an odd power stays negative, and a positive one stays positive. The flip survives.
- **Even $m$:** a negative number to an even power becomes positive. Both sides are positive, so the flip is erased.

All other factors keep a constant sign near $r$, so the product flips at $r$ exactly when $m$ is odd.

**Why higher multiplicity flattens.** Take a point $0.1$ away from the zero. The factor's size is $0.1$ for $m=1$, $0.01$ for $m=2$, and $0.001$ for $m=3$. The output hugs zero longer when $m$ is larger.

#### Why only the leading term controls the ends

Factor out the highest power. For $x^3-5x^2+7$:

$$
x^3-5x^2+7=x^3\left(1-\frac{5}{x}+\frac{7}{x^3}\right).
$$

At $x=1000$ the bracket is $1-0.005+0.000000007\approx 0.995$. It is positive and very near $1$, so the polynomial's sign is just the sign of $x^3$. The same factoring works for any polynomial, and the bracket always approaches $1$ for large $|x|$ because every other term is divided by a growing power of $x$.

```mermaid
flowchart TD
    A["Factored polynomial a(x-r1)^m1 ... "] --> B["Zeros: set each factor to 0"]
    A --> C["Degree: add the multiplicities"]
    A --> D["Leading term: a times x to the degree"]
    B --> E{"Multiplicity at each zero"}
    E -->|"odd"| F["Cross the axis"]
    E -->|"even"| G["Touch and turn back"]
    C --> H["Parity of degree"]
    D --> I["Sign of a"]
    H --> J["End behavior"]
    I --> J
    F --> K["Sketch: ends, then zeros, then intercept"]
    G --> K
    J --> K
```

#### Misconception 1: "The graph crosses the axis at every zero"

> [!question] Predict → Refute  
> A learner claims: "A zero means the graph goes from one side of the axis to the other." Test this claim on $y=(x-1)^2$ using inputs $0.9$ and $1.1$. Is the claim true?

> [!check]- Answer & Why  
> $(0.9-1)^2=0.01$ and $(1.1-1)^2=0.01$. Both outputs are positive, so the graph is above the axis on **both** sides of the zero at $1$. It touched the axis and turned back.
>
> **Why one example is enough:** the claim is a "for all zeros" statement, so a single counterexample defeats it.

**Repair:** a zero only guarantees that the output is $0$ there. Whether the sign changes depends on the multiplicity's parity.

#### Misconception 2: "The constant term controls end behavior"

> [!question] Predict → Refute  
> Compare $f(x)=x^3+1{,}000{,}000$ and $g(x)=x^3-1{,}000{,}000$. They differ hugely in their constant term. Predict their outputs at $x=1000$ and $x=-1000$, and say whether their ends differ.

> [!check]- Answer & Why  
> At $x=1000$: $f=1{,}001{,}000{,}000$ and $g=999{,}000{,}000$. Both are huge and positive.  
> At $x=-1000$: $f=-999{,}000{,}000$ and $g=-1{,}001{,}000{,}000$. Both are huge and negative.
>
> Both graphs go down on the left and up on the right. **Why:** $x^3$ is $10^9$ here, while the constant is only $10^6$, so the constant is a thousand times smaller and cannot overturn the sign.

**Repair:** the constant term is $p(0)$, because substituting $0$ kills every other term. It is the $y$-intercept, a single point on the graph. In $p(x)=(x+2)(x-1)^2(x-3)$ it is $-6$, yet both ends go up.

---

### Contrasting Cases

|  | **A:** $f(x)=x(x-2)^2$ | **B:** $g(x)=-(x+1)^3(x-2)$ | **Non-example C:** $h(x)=x^2+1$ |
| --- | --- | --- | --- |
| Degree | $1+2=3$ | $3+1=4$ | $2$ |
| Leading term | $x^3$ | $-x^4$ | $x^2$ |
| Zeros and multiplicity | $0$ (1), $2$ (2) | $-1$ (3), $2$ (1) | none in the real numbers |
| Behavior at zeros | cross at $0$; touch at $2$ | cross flatly at $-1$; cross at $2$ | never meets the axis |
| Left end, right end | down, up | down, down | up, up |
| $y$-intercept | $f(0)=0$ | $g(0)=2$ | $h(0)=1$ |

**What the cases show:**

- **A vs. B.** Both have a zero where the graph crosses, but one has odd total degree and one has even. Odd/even degree plus the sign of $a$ fixes the ends independently of the zeros.
- **B** has the *positive* $y$-intercept $2$, yet both ends go down. The constant term does not set the ends.
- **C** is a non-example for the habit "every polynomial factors into linear pieces whose zeros I can mark." Since $x^2\ge 0$, we get $h\ge 1$ and the graph never reaches the axis. Its ends still follow the table. The multiplicities of the real zeros add up to *at most* the degree, so a degree-$n$ polynomial has at most $n$ zeros counted with multiplicity.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain (a) why a zero of even multiplicity makes the graph touch and turn back, and (b) why only the leading term matters at the far ends.

> [!check]- Answer & Why  
> (a) The factor $(x-r)^m$ with even $m$ is positive on both sides of $r$, because an even power erases the negative sign. No other factor changes sign at $r$, so the product does not change sign there either. The graph reaches $0$ and returns to the side it came from.  
> (b) Factoring out $x^n$ leaves a bracket $1+\frac{c_1}{x}+\frac{c_2}{x^2}+\cdots$. For large $|x|$ the fractions are tiny, so the bracket is close to $1$ and $p(x)$ has the sign and rough size of $a\,x^n$.

> [!question] 2. Discrimination  
> For $q(x)=(x-1)^2(x+3)^3(x-5)^4$: (a) list each zero and say whether it crosses or touches, (b) give the degree and the end behavior. A classmate notes that the constant term $q(0)=16{,}875$ is positive and concludes both ends go up. Is the classmate right?

> [!check]- Answer & Why  
> (a) $1$: multiplicity $2$, touch. $-3$: multiplicity $3$, cross (flat). $5$: multiplicity $4$, touch.  
> (b) Degree $2+3+4=9$ (odd), leading coefficient $+1$, so the left end is **down** and the right end is **up**. The classmate is wrong: $16{,}875$ is just the $y$-intercept. Check with signs: for $x<-3$, $(x+3)^3$ is negative and the other factors are positive, so $q<0$, matching a left end that is down.

> [!question] 3. Novel transfer  
> Write a formula for a polynomial of least degree whose graph crosses the axis at $-1$, touches it at $2$, falls to the left, and rises to the right.

> [!check]- Answer & Why  
> $p(x)=(x+1)(x-2)^2$, or any positive constant multiple. The crossing at $-1$ needs an odd multiplicity (least: $1$). The touch at $2$ needs an even multiplicity (least: $2$). The degree is $3$ (odd) with a positive leading coefficient, which gives left down and right up. Using a negative leading coefficient would flip the ends and violate the description.

> [!question] 4. Spiral link (zero product property and sign chart)  
> Solve $(x+3)(x-1)^2\ge 0$. First use the zero product property to find the zeros. Then use a sign chart. What does the double zero do to the solution?

> [!check]- Answer & Why  
> Zeros: $x+3=0$ or $(x-1)^2=0$, so $x=-3$ or $x=1$. Signs: for $x<-3$, $(-)(+)=-$. For $-3<x<1$, $(+)(+)=+$. For $x>1$, $(+)(+)=+$. The inequality is non-strict ($\ge$), so both zeros are included.
>
> The solution is $[-3,\infty)$. The double zero at $1$ does not split the solution into two pieces because the sign does not change there. The graph only touches the axis and returns above it.

---

### Retention Anchors

- **Zero ⇔ factor.** $r$ is a zero exactly when $(x-r)$ is a factor, so a factored form lists the zeros directly.
- **Multiplicity parity → cross or touch.** Odd multiplicity flips the sign and crosses. Even multiplicity erases the flip and touches. Higher multiplicity flattens the graph near the zero.
- **Leading term → ends.** Degree parity and the sign of $a$ give the four end-behavior patterns. The reason is that $a\,x^n$ dominates the other terms when $|x|$ is large.
- **Degree = sum of multiplicities** when all factors are linear. The count of real zeros with multiplicity can be *less* than the degree, as in $x^2+1$.
- **Constant term = $y$-intercept $=p(0)$.** It is one point, not the ends.
- **Refuted:** "The graph crosses at every zero." Counterexample: $(x-1)^2$ touches at $1$.
- **Refuted:** "The constant term controls end behavior." Counterexample: $x^3\pm 10^6$ share the same ends.
- **Sketch order:** ends from the leading term, then zeros with cross or touch, then the $y$-intercept, then check that the signs agree.
