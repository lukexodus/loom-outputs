## Optimization by modeling: objective, constraint, and endpoints

### Advance Organizer

**Goal.** Turn a word problem into a largest-or-smallest question, solve it, justify the answer, and check its units.

**When this applies.** Use it when a problem asks for the *largest*, *smallest*, *most* or *least* of some quantity while a rule limits your choices.

**Refreshers**

- A **critical point** is an input inside the domain where $f'(x)=0$ or $f'(x)$ does not exist.
- The **second-derivative test** says that if $f'(c)=0$, then $f''(c)<0$ indicates a local peak, $f''(c)>0$ a local valley, and $f''(c)=0$ decides nothing.
- A function is **continuous** at a point when its limit there equals its value, so its graph has no break at that point.
- To solve a **system**, solve one equation for a variable, substitute into the other, and check the results in the originals.

**New words**

| Term | Plain meaning | Fence example |
| --- | --- | --- |
| **Optimize** | Find the largest or smallest value | Find the largest area |
| **Objective** $f(x,y)$ | The quantity you want to make large or small. $f(x,y)$ is a rule taking *two* numbers and giving one output | $A(x,y)=xy$ |
| **Constraint** $g(x,y)=c$ | An equation the two numbers must obey | $2x+2y=40$ |
| **Endpoints** | The two ends of an interval $[a,b]$, both included | Narrowest and widest pen |
| **Absolute maximum** | The largest value on the whole domain, not only among near neighbors (which is a *local* maximum) | The best pen of all |

> [!question] Entry Prediction  
> You have 40 m of fence for a rectangular pen with width $x$ and height $y$. The area is $A=xy$.
>
> A classmate says: "Differentiate with respect to $x$, holding $y$ constant: $dA/dx=y$. This is zero only when $y=0$, so there is no sensible best pen."
>
> What is wrong? Which shape do you predict has the most area?

> [!check]- Answer & Why  
> The fence ties $y$ to $x$. Since $2x+2y=40$, we have $y=20-x$. Making the pen wider **forces** it to become shorter, so $y$ cannot be held constant.
>
> The classmate answered a different question: "How fast does area grow if I widen the pen and get extra fence for free?"
>
> The best rectangle is the $10\times10$ square, with area $100\ \text{m}^2$. The work below shows why.

### Conceptual Why + Worked Example

#### Start with numbers

Every pen here uses exactly 40 m of fence, so $y=20-x$.

| Width $x$ (m) | 0 | 2 | 5 | 8 | **10** | 12 | 15 | 18 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Height $y$ (m) | 20 | 18 | 15 | 12 | **10** | 8 | 5 | 2 | 0 |
| Area (m²) | 0 | 36 | 75 | 96 | **100** | 96 | 75 | 36 | 0 |

The area rises, levels off, then falls. A table only tests the widths you chose, so we need an argument that covers every width.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="100%" role="img" aria-label="Pen area against width (svg_diagram)">  
<title>Pen area A(x) = x(20 − x) on [0, 20] (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="320" fill="`#ffffff`" />  
<text x="260" y="20" text-anchor="middle" font-size="14" fill="`#111111`">Pen area against width (svg_diagram)</text>  
<line x1="60" y1="260" x2="485" y2="260" stroke="`#444444`" stroke-width="1.5" />  
<line x1="60" y1="260" x2="60" y2="35" stroke="`#444444`" stroke-width="1.5" />  
<path d="M60,260 Q260,-140 460,260" fill="none" stroke="`#1f6feb`" stroke-width="3" />  
<line x1="200" y1="60" x2="320" y2="60" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="135" y1="135" x2="185" y2="85" stroke="`#2e7d32`" stroke-width="2" />  
<line x1="335" y1="85" x2="385" y2="135" stroke="`#2e7d32`" stroke-width="2" />  
<circle cx="60" cy="260" r="5" fill="`#111111`" />  
<circle cx="160" cy="110" r="4" fill="`#2e7d32`" />  
<circle cx="260" cy="60" r="5" fill="`#c0392b`" />  
<circle cx="360" cy="110" r="4" fill="`#2e7d32`" />  
<circle cx="460" cy="260" r="5" fill="`#111111`" />  
<text x="260" y="48" text-anchor="middle" font-size="12" fill="`#c0392b`">slope 0, area 100 m²</text>  
<text x="142" y="103" text-anchor="end" font-size="12" fill="`#2e7d32`">slope +10: widen</text>  
<text x="378" y="103" font-size="12" fill="`#2e7d32`">slope −10: narrow</text>  
<text x="78" y="253" font-size="12" fill="`#111111`">endpoint: 0</text>  
<text x="442" y="253" text-anchor="end" font-size="12" fill="`#111111`">endpoint: 0</text>  
<text x="60" y="278" text-anchor="middle" font-size="12" fill="`#111111`">0</text>  
<text x="160" y="278" text-anchor="middle" font-size="12" fill="`#111111`">5</text>  
<text x="260" y="278" text-anchor="middle" font-size="12" fill="`#111111`">10</text>  
<text x="360" y="278" text-anchor="middle" font-size="12" fill="`#111111`">15</text>  
<text x="460" y="278" text-anchor="middle" font-size="12" fill="`#111111`">20</text>  
<text x="270" y="300" text-anchor="middle" font-size="12" fill="`#111111`">width x (m)</text>  
<text x="66" y="42" font-size="12" fill="`#111111`">area (m²)</text>  
</svg>

#### The procedure

```mermaid
flowchart TD
    A["1. Draw, then name variables with units"] --> B["2. Write objective f(x,y) and constraint g(x,y)=c"]
    B --> C["3. Solve the constraint, substitute, state the domain"]
    C --> D["4. Differentiate and find critical points in the domain"]
    D --> E{"Continuous on a closed bounded interval?"}
    E -- Yes --> F["5a. Compare critical points and both endpoints"]
    E -- No --> G["5b. Study the sign of f' and the open ends"]
    F --> H["6. Answer the question asked, with units"]
    G --> H
```

#### Worked Example 1: the fence

**1. Name.** Let $x$ be the width and $y$ the height, both in meters.  
*Why:* units let you catch wrong formulas later.

**2. Model.**

$$
\text{objective: } f(x,y)=xy \qquad \text{constraint: } g(x,y)=2x+2y=40
$$

*Why:* the objective says what "best" means. The constraint says which choices are allowed.

**3. Eliminate.** Solve the constraint to get $y=20-x$, then substitute:

$$
A(x)=x(20-x)=20x-x^2
$$

Lengths cannot be negative, so $x\ge0$ and $20-x\ge0$. The domain is $[0,20]$.  
*Why:* each allowed pen now matches exactly one number $x$ in this interval. The ends are flat pens of zero area, which we include as limiting cases.

**4. Differentiate.** $A'(x)=20-2x$. Setting $20-2x=0$ gives $x=10$.

**5. Compare.**

| Candidate | $x=0$ (endpoint) | $x=10$ (critical) | $x=20$ (endpoint) |
| --- | --- | --- | --- |
| $A(x)$ in m² | 0 | **100** | 0 |

**6. Answer.** The largest rectangular pen is **10 m × 10 m**, with area **100 m²**.  
**Check:** $2(10)+2(10)=40$ m, and m × m = m².

#### Why comparing a short list is enough

This is the **closed-interval method**. It rests on the **Extreme Value Theorem**, which we use without proof:

> A function that is continuous on a closed, bounded interval $[a,b]$ has a largest value and a smallest value somewhere on that interval. ("Bounded" means the interval does not run off to infinity.)

Now reason step by step:

1. $A$ is a polynomial, so it is continuous on $[0,20]$. Therefore a maximum **exists**. Call its location $c$.
2. Either $c$ is an endpoint, or $c$ is inside the interval.
3. If $c$ is inside, it is also a local maximum. Fermat's theorem then says $A'(c)=0$ or $A'(c)$ does not exist.
4. So $c$ **must** be an endpoint or a critical point. Comparing those values cannot miss it.

The same argument works for a minimum.

#### Bridge: rates when two inputs are tied

Widen the pen by $h$ meters. The height must shrink by $h$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 225" width="80%" role="img" aria-label="Area gained and lost when widening the pen (svg_diagram)">  
<title>Area gained and lost when widening at fixed fence length (svg_diagram)</title>  
<rect x="0" y="0" width="360" height="225" fill="`#ffffff`" />  
<rect x="60" y="80" width="200" height="100" fill="`#dbeafe`" stroke="`#1f6feb`" />  
<rect x="60" y="40" width="200" height="40" fill="`#fde2e2`" stroke="`#c0392b`" />  
<rect x="260" y="80" width="40" height="100" fill="`#dcf5dc`" stroke="`#2e7d32`" />  
<text x="160" y="65" text-anchor="middle" font-size="12" fill="`#111111`">lost: x · h</text>  
<text x="160" y="135" text-anchor="middle" font-size="12" fill="`#111111`">kept</text>  
<text x="306" y="135" font-size="12" fill="`#111111`">gained</text>  
<text x="160" y="197" text-anchor="middle" font-size="12" fill="`#111111`">x</text>  
<text x="280" y="197" text-anchor="middle" font-size="12" fill="`#111111`">h</text>  
<text x="48" y="64" text-anchor="end" font-size="12" fill="`#111111`">h</text>  
<text x="48" y="135" text-anchor="end" font-size="12" fill="`#111111`">y − h</text>  
<text x="180" y="217" text-anchor="middle" font-size="12" fill="`#111111`">(svg_diagram)</text>  
</svg>

$$
\Delta A = \underbrace{h(y-h)}_{\text{gained}}-\underbrace{xh}_{\text{lost}}
$$

Divide by $h$ to get $\Delta A/h = y-x-h$. Let $h\to0$:

$$
\frac{dA}{dx}=y-x
$$

So widening helps while $y>x$, hurts when $y<x$, and the balance point is the square.

The product rule gives the same result, with $y$ treated as a function of $x$:

$$
\frac{dA}{dx}=\underbrace{y\cdot 1}_{\text{change through }x}+\underbrace{x\cdot\frac{dy}{dx}}_{\text{change through }y}
$$

Differentiating $2x+2y=40$ gives $dy/dx=-1$, so $dA/dx=y-x$.

**Preview for physics and machine learning.** The two one-input-at-a-time rates of $A=xy$ are $y$ (with $y$ frozen) and $x$ (with $x$ frozen). Later units call the list $(y,x)$ the **gradient**. The total rate is then a dot product:

$$
\frac{dA}{dx}=(y,\;x)\cdot\left(1,\;\frac{dy}{dx}\right)
$$

This is a first instance of the **multivariable chain rule**: multiply each input's effect by how fast that input moves, then add.

#### Worked Example 2: the critical point is the wrong answer

Split 40 m of fence to build **two square pens**. How do you get the most total area?

**Model.** Let $p$ and $q$ be the fence lengths for the two squares. Each side is one quarter of its length.

$$
f(p,q)=\left(\tfrac p4\right)^2+\left(\tfrac q4\right)^2,\qquad p+q=40
$$

**Eliminate.** Since $q=40-p$, with $p$ in $[0,40]$:

$$
T(p)=\frac{p^2+(40-p)^2}{16}
$$

**Differentiate.** Use the chain rule. The outer layer is squaring. The inner layer $40-p$ has rate $-1$.

$$
T'(p)=\frac{2p+2(40-p)(-1)}{16}=\frac{p-20}{4}
$$

The only critical point is $p=20$.

**Compare.** $T(0)=100$, $T(20)=50$, $T(40)=100$ (all in m²).

The critical point is the **minimum**. The maximum, 100 m², occurs at the endpoints: put all the fence into one square. (If both squares must really exist, the domain is the open interval $(0,40)$. Then areas approach 100 but never reach it, so there is no maximum.)

> **Misconception refuted:** "The first critical point I find is the optimum." A critical point is only a **candidate**.

#### Worked Example 3: an open domain

A rectangular pen must have area $100\ \text{m}^2$. What is the least fence it can use?

**Model.** Minimize $f(x,y)=2x+2y$ subject to $xy=100$.

**Eliminate.** $y=100/x$, so $P(x)=2x+200/x$. The domain is $x>0$, written $(0,\infty)$. There are no endpoints to evaluate.

**Differentiate.** The reciprocal rule gives $\frac{d}{dx}\left(\frac1x\right)=-\frac1{x^2}$, so

$$
P'(x)=2-\frac{200}{x^2}=\frac{2(x^2-100)}{x^2}
$$

**Justify using signs.** We use this fact without proof: if $f'<0$ throughout an interval, $f$ decreases there, and if $f'>0$, it increases.

| Interval | $0<x<10$ | $x=10$ | $x>10$ |
| --- | --- | --- | --- |
| Sign of $P'$ | negative | 0 | positive |
| Behavior of $P$ | falling | bottom | rising |

$P$ falls all the way to $x=10$ and rises ever after. So $x=10$ gives the absolute minimum: a $10\times10$ square using **40 m**.

### Faded Example

> [!question] Fill in ① to ⑥: the cheapest can  
> A closed cylindrical can must hold $16\pi\ \text{cm}^3$. Find the radius $r$ and height $h$ that use the least metal.
>
> **Given.** Its surface is two circular lids plus the side. The side unrolls into a rectangle of width $2\pi r$ and height $h$:
>
> $$
> S(r,h)=2\pi r^2+2\pi rh
> $$
>
> ① Constraint: ______ $=16\pi$
>
> ② Solve for $h$, then write $S$ using only $r$: $S(r)=$ ______
>
> ③ Domain: ______
>
> ④ $S'(r)=$ ______
>
> ⑤ Critical point: $r=$ ______
>
> ⑥ Why is it an absolute minimum? ______
>
> Finish with $h$, $S$ and units.

> [!check]- Answer & Why  
> ① $\pi r^2h=16\pi$. Volume is base area times height.
>
> ② $h=16/r^2$, so
>
> $$
> S(r)=2\pi r^2+\frac{32\pi}{r}
> $$
>
> Substituting removes $h$ *before* differentiating, because $h$ changes when $r$ does.
>
> ③ $(0,\infty)$. A radius must be positive, and $r=0$ cannot hold any volume.
>
> ④ $S'(r)=4\pi r-\frac{32\pi}{r^2}=\frac{4\pi(r^3-8)}{r^2}$
>
> ⑤ $r^3=8$, so $r=2$ cm.
>
> ⑥ $S'<0$ for $0<r<2$ and $S'>0$ for $r>2$. The surface falls and then rises, so $r=2$ is the absolute minimum.
>
> **Result:** $h=16/4=4$ cm and $S=8\pi+16\pi=24\pi\ \text{cm}^2$.
>
> **Checks:** $\pi(2^2)(4)=16\pi\ \text{cm}^3$. The height equals the diameter. A very thin can needs a huge side, and a very wide can needs huge lids, so a middle shape makes sense.

### Boundary Conditions & Failure Modes

| What can go wrong | Concrete case | What to do |
| --- | --- | --- |
| **Open domain** | $f(x)=x$ on $(0,1)$ has no largest or smallest value | Do not assume an optimum exists |
| **Unbounded objective** | In Worked Example 3, $P(x)$ grows without limit, so there is no *maximum* perimeter | Check what happens toward the open ends |
| **Discontinuity** | On $[0,1]$, let $f(x)=x$ for $x<1$ and $f(1)=0$. Values approach 1 but never reach it | The Extreme Value Theorem does not apply |
| **Corner** | $f(x)=\lvert x-3\rvert$ has its minimum at 3, where $f'$ does not exist | Include points where $f'$ is undefined |
| **Critical point outside the domain** | A formula gives an impossible length | Discard it and examine the allowed domain |
| **Wrong model** | A *circle* made from 40 m of fence has area $400/\pi\approx127\ \text{m}^2$, which beats the square | State the allowed shapes. Our answer is the best **rectangle** |

The second-derivative test confirms the fence peak, since $A''(x)=-2<0$. By itself it reports only a *local* result. Use the endpoint comparison or the sign argument to justify an *absolute* one.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers. For each, give the objective, constraint, domain, derivative, justification and units.

> [!question] Exit A: the open box  
> A box with a square base and **no lid** must hold $32\ \text{cm}^3$. Let $x$ be the base side and $y$ the height. Which dimensions use the least material?

> [!check]- Answer & Why  
> **Model:** minimize $f(x,y)=x^2+4xy$ (one base and four sides) subject to $x^2y=32$.
>
> **Eliminate:** $y=32/x^2$, so
>
> $$
> S(x)=x^2+\frac{128}{x},\qquad x>0
> $$
>
> **Differentiate:**
>
> $$
> S'(x)=2x-\frac{128}{x^2}=\frac{2(x^3-64)}{x^2}
> $$
>
> The critical point is $x=4$.
>
> **Justify:** $S'<0$ for $0<x<4$ and $S'>0$ for $x>4$, so this is the absolute minimum.
>
> **Answer:** base $4\ \text{cm}\times4\ \text{cm}$, height $2\ \text{cm}$, material $48\ \text{cm}^2$.
>
> **Why no lid matters:** counting $2x^2$ would model a different box and give a different shape.

> [!question] Exit B (transfer): the short wall  
> You have 40 m of fence for a rectangular pen against a straight wall. The wall needs no fence and is only **16 m long**. The side of the pen along the wall cannot be longer than the wall. Find the largest area.

> [!check]- Answer & Why  
> **Model:** let $x$ be the depth (away from the wall) and $y$ the length along the wall. Maximize $xy$ subject to $2x+y=40$. Using all the fence is right, since extra length can always enlarge a pen that still has room to grow.
>
> **Domain:** $y=40-2x$ must satisfy $0\le y\le16$. Therefore $x$ lies in $[12,20]$.
>
> **Differentiate:** $A(x)=40x-2x^2$, so $A'(x)=40-4x$. This is zero at $x=10$, which is **outside the domain**.
>
> **Compare:** $A(12)=192$ and $A(20)=0$. Also, $A'<0$ on $[12,20]$.
>
> **Answer:** depth 12 m, length 16 m, area $192\ \text{m}^2$.
>
> **Why:** without the wall limit, the best pen would be 10 m deep and 20 m long. That needs more wall than you have, so the limit pushes the optimum to an endpoint.

**Ready to move on** if you solved both, including the domain and the justification, without looking back. If not, redo the fence and can problems from a blank page.

### Retention Anchors

**Decision triggers**

- "Largest," "smallest," "most" or "least" means: identify the **objective**.
- "Must," "has only" or "holds exactly" means: look for a **constraint**.
- A closed bounded interval and a continuous objective mean: compare **critical points and endpoints**.
- An open domain means: study **signs and ends**, and allow for "no optimum."

**Invariants**

- Every candidate must satisfy the constraint and lie in the domain.
- When inputs are tied, total change includes the change through **each** input.

**Error traps**

- Holding $y$ constant when the constraint makes it move.
- Stopping at $f'(x)=0$.
- Forgetting points where $f'$ does not exist.
- Writing the domain after solving, or not at all.
- Reporting $x$ when the question asked for dimensions or area.

**One-line recall:** *Name, model, eliminate, restrict, differentiate, justify, check units.*
