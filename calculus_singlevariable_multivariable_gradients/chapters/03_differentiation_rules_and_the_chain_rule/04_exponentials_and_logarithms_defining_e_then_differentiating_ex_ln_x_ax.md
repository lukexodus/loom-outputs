## Exponentials and logarithms: defining e, then differentiating e^x, ln x, a^x

### Advance Organizer

**Where you are.** You can differentiate expressions such as $x^3$, products, quotients and nested formulas. In all of those power-rule cases, the **exponent** (the raised number) stays fixed. This unit handles the reverse case, $2^x$, where the **base** (the number being raised) stays fixed and the exponent changes.

**Three refreshers:**

- A **logarithm** undoes an exponential: $\log_a y$ is the power you put on $a$ to get $y$.
- The **derivative** $f'(x)$ is the limit of the **difference quotient** $\frac{f(x+h)-f(x)}{h}$, the slope between two nearby points on the graph.
- The **chain rule** says $(f(g(x)))' = f'(g(x))\cdot g'(x)$: differentiate the outer layer, then multiply by the inner layer's rate.

**Problem solved.** Growth, decay, interest and many machine learning formulas have a changing exponent. You need their rates of change.

---

> [!question] Entry Prediction  
> A bacteria colony holds $2^t$ thousand cells after $t$ hours. How fast is it growing at exactly $t=3$, in thousands per hour? Commit to one choice and say why.
>
> - (A) $3\cdot 2^{2}=12$
> - (B) $2^3=8$
> - (C) 8 times whatever the growth rate was at $t=0$

> [!check]- Answer & Why  
> **(C).** Three hours in, there are 8 times as many cells, and each group of cells grows the same way the original group did. The rate at $t=0$ turns out to be about $0.693$, so the rate at $t=3$ is about $5.545$.
>
> (A) treats $2^t$ as if it were $t^n$. (B) assumes the starting rate is exactly 1, which you are about to test.

---

### Concrete-to-Abstract Model

#### Concrete: a speedometer for bacteria

As in the speedometer problem, take the average rate over a short interval and then shrink the interval. From $t=3$ to $t=3+h$:

$$
\frac{2^{3+h}-2^3}{h}=\frac{2^3\cdot 2^h-2^3}{h}=2^3\cdot\frac{2^h-1}{h}
$$

The first step uses the exponent law $2^{3+h}=2^3\cdot 2^h$. The second pulls out the common factor $2^3$.

So the rate splits into **how much there is now** ($2^3$) times **a number that does not depend on when you look**. Everything comes down to that second number.

#### Numeric experiment

Use a calculator to fill in $\frac{a^h-1}{h}$ for small $h$:

| $h$ | $a=2$ | $a=3$ |
| --- | --- | --- |
| $1$ | 1.0000 | 2.0000 |
| $0.1$ | 0.7177 | 1.1612 |
| $0.01$ | 0.6956 | 1.1047 |
| $0.001$ | 0.6934 | 1.0992 |
| $-0.001$ | 0.6929 | 1.0980 |

Both sides of zero point to about $0.693$ for base 2 and about $1.099$ for base 3. Call this limit $L(a)$:

$$
L(a)=\lim_{h\to 0}\frac{a^h-1}{h}
$$

$L(a)$ is the slope of the graph of $a^x$ at the point $(0,1)$. We accept **from this numerical evidence** that the limit exists. This unit does not prove it.

#### Picture

The **tangent line** is the line that the secants settle onto. All three curves pass through $(0,1)$, but with different slopes there.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 450 300" width="100%" role="img" aria-label="Exponential curves and tangent line (svg_diagram)">  
<title>Slopes at (0,1) for bases 2, e, 3 (svg_diagram)</title>  
<line x1="50" y1="270" x2="420" y2="270" stroke="#888" stroke-width="1" />  
<line x1="260" y1="280" x2="260" y2="15" stroke="#888" stroke-width="1" />  
<polyline fill="none" stroke="`#2b8cbe`" stroke-width="2" points="60,257.5 110,252.3 160,245 210,234.6 260,220 310,199.3 360,170 410,128.6" />  
<polyline fill="none" stroke="`#e6550d`" stroke-width="3" points="60,263.2 110,258.8 160,251.6 210,239.7 260,220 310,187.6 360,134.1 385,95.5 410,45.9" />  
<polyline fill="none" stroke="`#31a354`" stroke-width="2" points="60,264.4 110,260.4 160,253.3 210,241.1 260,220 310,183.4 360,120 385,72.6 400,37.2" />  
<line x1="160" y1="270" x2="410" y2="145" stroke="#888" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="260" cy="220" r="4" fill="#888" />  
<text x="225" y="212" font-size="13" fill="#888">(0,1)</text>  
<text x="380" y="30" font-size="14" fill="`#31a354`">3^x</text>  
<text x="415" y="50" font-size="14" fill="`#e6550d`">e^x</text>  
<text x="415" y="125" font-size="14" fill="`#2b8cbe`">2^x</text>  
<text x="330" y="220" font-size="13" fill="#888">tangent y = 1 + x</text>  
</svg>

#### Find the base with slope exactly 1

Base 2 is too flat ($0.693<1$) and base 3 is too steep ($1.099>1$). Try bases in between, using $h=\pm0.001$:

| base $a$ | $h=-0.001$ | $h=+0.001$ | compared with 1 |
| --- | --- | --- | --- |
| 2.5 | 0.9159 | 0.9167 | below |
| 2.71 | 0.9965 | 0.9974 | below |
| 2.72 | 1.0001 | 1.0011 | above |

The target base lies between $2.71$ and $2.72$. You can reproduce this with a short program (`**` means "to the power of"):

```python
h = 0.001
for a in [2.5, 2.71, 2.72]:
    print(a, (a**(-h) - 1)/(-h), (a**h - 1)/h)
```

**Definition.** The number $e\approx 2.71828$ is the base for which

$$
\lim_{h\to0}\frac{e^h-1}{h}=1
$$

**Why such a base must exist.** Write a new base as $a=2^c$, with $c\neq 0$. Then

$$
\frac{(2^c)^h-1}{h}=c\cdot\frac{2^{ch}-1}{ch}\;\longrightarrow\; c\cdot L(2)
$$

As $h\to0$, the quantity $ch$ also goes to 0, so the fraction approaches $L(2)$. To get slope 1, choose $c=1/L(2)\approx 1/0.693147\approx1.4427$. Then $2^{1.4427}\approx 2.718$, which is $e$.

#### The structure

```mermaid
flowchart TD
    A["Experiment: (a^h - 1)/h settles on L(a)"] --> B["Define e by L(e) = 1"]
    B --> C["Difference quotient gives (e^x)' = e^x"]
    C --> D["Chain rule on e^(x ln a) gives (a^x)' = a^x ln a"]
    C --> E["Chain rule on e^(ln x) = x gives (ln x)' = 1/x"]
    D --> F["Therefore L(a) = ln a"]
```

**Invariant (the thing that stays true):** for an exponential, the rate of change is a constant multiple of the current amount. Choosing base $e$ makes that constant 1.

---

### Worked -> Faded Practice + Misconception Repair

The **natural logarithm**, written $\ln x$, means $\log_e x$: the power you put on $e$ to get $x$. So $e^{\ln x}=x$ for $x>0$, and $\ln(e^x)=x$.

#### Derivation 1: $e^x$

| Step | Algebra | Why |
| --- | --- | --- |
| 1 | $\dfrac{e^{x+h}-e^x}{h}$ | Definition of the derivative |
| 2 | $\dfrac{e^x e^h-e^x}{h}$ | Exponent law |
| 3 | $e^x\cdot\dfrac{e^h-1}{h}$ | Factor out $e^x$ |
| 4 | $e^x\cdot 1$ | $e^x$ does not change as $h\to0$; the fraction tends to 1 by the definition of $e$ |

$$
\boxed{\frac{d}{dx}e^x=e^x}
$$

#### Derivation 2: $a^x$, for $a>0$

| Step | Algebra | Why |
| --- | --- | --- |
| 1 | $a=e^{\ln a}$ | $\ln a$ is the power on $e$ that produces $a$ |
| 2 | $a^x=(e^{\ln a})^x=e^{x\ln a}$ | Power of a power: multiply exponents |
| 3 | outer $e^u$, inner $u=x\ln a$ | Label the layers |
| 4 | outer rate $e^u$, inner rate $\ln a$ | $\ln a$ is a constant multiplying $x$ |
| 5 | $e^{x\ln a}\cdot\ln a=a^x\ln a$ | Chain rule, then return to base $a$ |

$$
\boxed{\frac{d}{dx}a^x=a^x\ln a}
$$

At $x=0$ this gives $L(a)=\ln a$. Your table values $0.693$ and $1.099$ were $\ln 2$ and $\ln 3$.

#### Derivation 3: $\ln x$, for $x>0$

The two sides of $e^{\ln x}=x$ are the same function, so they have the same derivative.

| Step | Algebra | Why |
| --- | --- | --- |
| 1 | $e^{\ln x}=x$ | Inverse functions undo each other |
| 2 | $e^{\ln x}\cdot(\ln x)'=1$ | Chain rule on the left; the derivative of $x$ is 1 |
| 3 | $x\cdot(\ln x)'=1$ | Replace $e^{\ln x}$ with $x$ |
| 4 | $(\ln x)'=1/x$ | Divide by $x$, which is positive |

$$
\boxed{\frac{d}{dx}\ln x=\frac1x}
$$

**A gap to close.** Step 2 assumes that $\ln x$ has a derivative. To check this from limits, let $k=\ln(x+h)-\ln x$. Then $x+h=xe^k$, so $h=x(e^k-1)$, and

$$
\frac{k}{h}=\frac1x\cdot\frac{1}{(e^k-1)/k}\;\longrightarrow\;\frac1x\cdot\frac11=\frac1x
$$

Here $h\ne0$ guarantees $k\ne0$. We assume $\ln$ is continuous, so that $k\to0$ as $h\to0$.

**Geometric view.** The graph of $\ln x$ is the mirror image of $e^x$ across the line $y=x$. Mirroring swaps rise with run, so a slope $m$ becomes $1/m$. The point $(x,\ln x)$ mirrors to $(\ln x, x)$, where $e^x$ has slope $x$. So $\ln$ has slope $1/x$.

#### Worked example: two layers

Differentiate $y=\ln(x^2+1)$ and evaluate at $x=2$.

1. **Layers:** outer $\ln u$, inner $u=x^2+1$. The inner value is always positive, so $\ln$ is defined.
2. **Outer rate:** $1/u$, because that is the derivative of $\ln u$ with respect to $u$.
3. **Inner rate:** $2x$, because $u$ itself changes as $x$ changes.
4. **Multiply:** $y'=\dfrac{2x}{x^2+1}$, so $y'(2)=4/5=0.8$.
5. **Check:** $\dfrac{\ln(2.001^2+1)-\ln 5}{0.001}\approx 0.7999$. ✓

The two general patterns are $(e^{g})'=e^{g}\,g'$ and $(\ln g)'=g'/g$ (the second needs $g>0$).

#### Faded example

> [!question] Fill in the blanks  
> Differentiate $y=4^{x^2}$ and evaluate at $x=1$.
>
> 1. Outer: $4^u$. Inner: $u=$ ____
> 2. Outer rate: ____
> 3. Inner rate: ____
> 4. $y'=$ ____ , so $y'(1)=$ ____

> [!check]- Answer & Why
>
> 1. $u=x^2$, the part sitting in the exponent.
> 2. $4^u\ln 4$. The base is fixed and the exponent varies, so use the exponential rule.
> 3. $2x$.
> 4. $y'=4^{x^2}(\ln 4)(2x)$, so $y'(1)=8\ln 4\approx 11.09$. The chain rule multiplies both rates.

#### Misconception 1: "$(e^x)'=x\,e^{x-1}$"

> [!question] Test it  
> What slope does this claim give at $x=0$? Does that agree with the experiment?

> [!check]- Answer & Why  
> It gives $0\cdot e^{-1}=0$, a flat tangent. The experiment and the picture show slope **1**.
>
> The power rule was derived by expanding $(x+h)^n$ with a **fixed** number of factors $n$. In $e^x$, the number of factors is what changes, so that derivation does not apply.

| Form | What varies | Rule |
| --- | --- | --- |
| $x^n$ (positive integer $n$) | base | $n x^{n-1}$ |
| $a^x$ (fixed $a>0$) | exponent | $a^x\ln a$ |

#### Misconception 2: "$(\ln g(x))'=1/g(x)$"

> [!question] Catch the error  
> By a log law, $\ln(x^3)=3\ln x$ for $x>0$. Differentiate the right side. Then compare with what the claim predicts for the left side at $x=2$.

> [!check]- Answer & Why  
> The right side gives $3/x$, which is $1.5$ at $x=2$. The claim gives $1/x^3=0.125$. One function cannot have two derivatives at a point.
>
> The claim drops the inner rate. Correctly, $(\ln x^3)'=\dfrac{3x^2}{x^3}=\dfrac3x$. The quantity $1/g$ is the rate per unit change of $g$, and you still need how fast $g$ changes per unit change of $x$.

#### Bridge: two inputs (preview for Physics 02 and Machine Learning)

Many formulas have several inputs. Take this **loss** (in machine learning, a score of how wrong a model is, where lower is better):

$$
F(w,b)=\ln(1+e^{z}),\qquad z=2w+b
$$

A **partial derivative**, written $\partial F/\partial w$, is the ordinary derivative in $w$ while every other input is held constant. Apply the chain rule through $\ln$, then $1+e^z$, then $z$. Let $s=\dfrac{e^z}{1+e^z}$:

$$
\frac{\partial F}{\partial w}=s\cdot 2,\qquad \frac{\partial F}{\partial b}=s\cdot 1
$$

The **gradient** $\nabla F$ is the vector that lists these partials. At $(w,b)=(0,0)$ we have $s=\tfrac12$, so $\nabla F=(1,\ 0.5)$.

Near that point, the change in $F$ is approximately a dot product:

$$
\Delta F\approx\nabla F\cdot(\Delta w,\Delta b)
$$

For $\Delta w=\Delta b=0.01$, this predicts $0.693147+0.015=0.708147$. The true value is about $0.708260$.

**Geometry:** a two-input function forms a surface, and this linear estimate is its flat **tangent plane**. With more inputs it is called a tangent hyperplane.

**Moving inputs:** if $w$ and $b$ both depend on time $t$, add the contribution from each path:

$$
\frac{dF}{dt}=\frac{\partial F}{\partial w}\frac{dw}{dt}+\frac{\partial F}{\partial b}\frac{db}{dt}
$$

This is a preview. The examples here illustrate it but do not prove it in general.

> [!question] One-step transfer  
> Change $z$ to $3w+b$. Find $\nabla F$ at $(0,0)$ and estimate $\Delta F$ for $\Delta w=\Delta b=-0.1$.

> [!check]- Answer & Why  
> $s=\tfrac12$ and the inner rates are $3$ and $1$, so $\nabla F=(1.5,\ 0.5)$. Then $\Delta F\approx -0.15-0.05=-0.2$.
>
> The true change is about $-0.18$. The estimate is less exact because this step is larger, and the tangent plane is only a local approximation.

---

### Exit Check (Production & Transfer)

Work on blank paper with the sections above hidden.

> [!question] 1. Derive all three  
> Starting from the definition of $e$, derive the derivatives of $e^x$, $a^x$ and $\ln x$. Give a reason for each step.

> [!check]- Answer & Why
>
> - $e^x$: the quotient factors as $e^x\cdot\frac{e^h-1}{h}\to e^x$, by the exponent law and the definition of $e$.
> - $a^x=e^{x\ln a}$: the chain rule gives $a^x\ln a$, since the inner rate is $\ln a$.
> - $e^{\ln x}=x$: differentiating gives $x(\ln x)'=1$, so $(\ln x)'=1/x$ for $x>0$.
>
> You pass if you can say why each step is allowed, not only state the results.

> [!question] 2. Experiment and explain  
> Compute $\frac{4^h-1}{h}$ for $h=\pm0.001$. How does $L(4)$ relate to $L(2)$, and why? For which $c$ does $(4^c)^x$ have slope 1 at $x=0$?

> [!check]- Answer & Why  
> The values are about $1.3853$ and $1.3873$, so $L(4)\approx1.386=2L(2)$. Since $4^x=2^{2x}$, the inner rate 2 doubles the slope.
>
> $(4^c)^x$ has slope $cL(4)$, so $c=1/L(4)\approx0.721$. That makes $4^c=e$.

> [!question] 3. Causal explanation  
> Why is the rate of change of $a^x$ always proportional to $a^x$ itself?

> [!check]- Answer & Why  
> Adding $h$ to the input **multiplies** the output by $a^h$. The change is therefore $a^x(a^h-1)$. The current amount factors out, leaving a limit that depends only on the base.

> [!question] 4. New setting: medicine leaving the blood  
> A model gives the drug amount as $C(t)=80e^{-0.2t}$ milligrams after $t$ hours. Find the rate of change at $t=5$, with units, and interpret its sign.

> [!check]- Answer & Why  
> $C'(t)=80e^{-0.2t}(-0.2)=-16e^{-0.2t}$. So $C'(5)=-16e^{-1}\approx-5.89$ mg per hour.
>
> The factor $-0.2$ is the inner rate. The negative sign means the amount is falling at that instant.

> [!question] 5. New structure: both parts vary  
> Differentiate $y=x^x$ for $x>0$. Neither rule in the Misconception 1 table applies directly. What can you rewrite first?

> [!check]- Answer & Why  
> Rewrite it as $x^x=e^{x\ln x}$, which has one fixed base. The inner rate comes from the product rule: $(x\ln x)'=\ln x+x\cdot\frac1x=\ln x+1$.
>
> So $y'=x^x(\ln x+1)$. At $x=2$ this is about $6.77$. The two terms account for both places where $x$ appears.

---

### Retention Anchors

**Core primitives**

- $e$ is the base with $\lim_{h\to0}\frac{e^h-1}{h}=1$.
- $(e^x)'=e^x$
- $(a^x)'=a^x\ln a$
- $(\ln x)'=1/x$

**Causal edges**

- Exponent law → the current amount factors out → rate is proportional to amount.
- Choosing base $e$ → the proportionality constant is 1.
- Rewriting $a$ as $e^{\ln a}$ → the chain rule produces $\ln a$.
- $\ln$ undoes $e^x$ → their slopes at mirrored points are reciprocals.

**Boundary conditions**

| Condition | What it means |
| --- | --- |
| $a>0$ | Needed for $a^x$ with all real $x$. If $a=1$, the derivative is 0, since $\ln 1=0$. |
| $x>0$ | Needed for $\ln x$. For $\ln g(x)$, require $g(x)>0$. |
| Variable exponent | Never apply the power rule. |
| What was assumed | $L(a)$ exists (numerical evidence), and $\ln$ is continuous. |

**Tomorrow, from memory:** rebuild the experiment for one base, then derive the three boxed results.
