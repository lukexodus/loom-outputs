## Factoring and completing the square

### Advance Organizer

**Goal.** Rewrite a quadratic in the form that answers your question: a product, or "a square plus a leftover number".

**Refresher (ch00.it03).** Expanding multiplies brackets out term by term, and testing a number in both sides can expose a false identity.

$$
(x+2)(x+3)=x^2+3x+2x+6=x^2+5x+6
$$

This unit runs that process **backwards**.

| Word | Meaning | Example |
| --- | --- | --- |
| **Term** | A piece being added or subtracted | $x^2$, $5x$ and $6$ |
| **Factor** (noun) | A piece being multiplied | $(x+2)$ |
| **Factor** (verb) | Rewrite a sum as a product | $x^2+5x+6=(x+2)(x+3)$ |
| **Quadratic** | $ax^2+bx+c$ with $a \neq 0$ | $2x^2-12x+23$ |
| **Coefficients** | The fixed numbers $a$, $b$, $c$ | $a=2$, $b=-12$, $c=23$ |
| **Real numbers** | All numbers on the number line | $-3$, $0.5$, $\sqrt2$ |
| **Square root** $\sqrt d$ | The non-negative number whose square is $d$ (for $d\ge0$) | $\sqrt9=3$ |

**When to use this.** Use it when you need to know when an expression is zero, whether it stays positive, or how small it can get. Later optimization problems ask these questions.

> [!question] Entry Prediction  
> Which of these hold for **every** $x$? Decide first, then test with $x=5$ and $x=0$.
>
> - (A) $x^2-9=(x-3)^2$
> - (B) $x^2-9=(x+3)(x-3)$
> - (C) $x^2+9=(x+3)(x-3)$

> [!check]- Answer & Why  
> Only **(B)** holds.
>
> - **(A) is false.** At $x=5$ the left side is $16$ and the right side is $4$. Expanding gives $(x-3)^2=x^2-6x+9$, which has a middle term and ends in $+9$.
> - **(B) is true.** Expanding gives $x^2-3x+3x-9=x^2-9$. The middle terms cancel to zero.
> - **(C) is false.** At $x=0$ the left side is $9$ and the right side is $-9$. The right side is the expansion of $x^2-9$.
>
> Note that (A) passes at $x=3$, where both sides are $0$. One failing number disproves an identity, but one passing number does not prove it.

### Conceptual Why + Worked Example

#### 1. Common factors and the difference of squares

A **common factor** is something every term contains. Pulling it out is the distributive law read from right to left:

$$
6x^2+15x=3x\cdot 2x+3x\cdot 5=3x(2x+5)
$$

A **difference of squares** is one square minus another. Here is why it factors, for any $u$ and $v$:

$$
(u+v)(u-v)=u^2-uv+vu-v^2=u^2-v^2
$$

**Worked example:** factor $2x^2-18$.

| Step | Why |
| --- | --- |
| $2x^2-18=2(x^2-9)$ | Both terms contain $2$. Removing it first exposes the pattern. |
| $=2(x^2-3^2)$ | Name the two squares: $u=x$ and $v=3$. |
| $=2(x+3)(x-3)$ | Apply $u^2-v^2=(u+v)(u-v)$. |
| At $x=5$: $32$ and $2\cdot8\cdot2=32$ | A number check catches sign slips. |

#### 2. Factoring by reversing expansion

Expand a general pair of brackets:

$$
(x+m)(x+n)=x^2+nx+mx+mn=x^2+(m+n)x+mn
$$

So to factor $x^2+bx+c$, find two numbers that **multiply to $c$** and **add to $b$**.

**Worked example:** factor $x^2+5x+6$. List the integer (whole-number, possibly negative) pairs that multiply to $6$.

| Pair | Sum | Is the sum $5$? |
| --- | --- | --- |
| $1,\ 6$ | $7$ | no |
| $2,\ 3$ | $5$ | **yes** |
| $-1,\ -6$ | $-7$ | no |
| $-2,\ -3$ | $-5$ | no |

So $x^2+5x+6=(x+2)(x+3)$. Check at $x=1$: the left side is $12$ and the right side is $3\cdot4=12$.

Signs narrow the search. If $c>0$, both numbers take the sign of $b$. If $c<0$, the two numbers have opposite signs.

#### 3. Completing the square: the picture

Take $x^2+6x$. Draw $x^2$ as a square, then split $6x$ into two strips of area $3x$ and attach them to two sides.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 290" width="100%" style="max-width:440px" role="img" aria-labelledby="cts-title">  
<title id="cts-title">Completing the square for x squared plus 6x (svg_diagram)</title>  
<rect x="50" y="40" width="160" height="160" fill="`#4a90d9`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="210" y="40" width="60" height="160" fill="`#e8a33d`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="50" y="200" width="160" height="60" fill="`#e8a33d`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="210" y="200" width="60" height="60" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<g fill="currentColor" font-size="15" text-anchor="middle">  
<text x="130" y="125">x²</text>  
<text x="240" y="125">3x</text>  
<text x="130" y="235">3x</text>  
<text x="240" y="228">9</text>  
<text x="240" y="248" font-size="11">missing</text>  
<text x="130" y="30">x</text>  
<text x="240" y="30">3</text>  
<text x="35" y="125">x</text>  
<text x="35" y="235">3</text>  
<text x="360" y="140">Full square:</text>  
<text x="360" y="162">side x + 3</text>  
<text x="360" y="280" font-size="11">(svg_diagram)</text>  
</g>  
</svg>

The shape is a square of side $x+3$ with one corner missing. The corner has area $9$, so:

$$
x^2+6x=(x+3)^2-9
$$

The picture assumes $x>0$ because lengths are positive. The algebra works for every real $x$: $(x+p)^2=x^2+2px+p^2$, so

$$
x^2+2px=(x+p)^2-p^2
$$

**Rule:** take **half** the $x$-coefficient, put it inside the square, then subtract its square.

#### 4. Worked example with a leading coefficient

Rewrite $2x^2-12x+23$.

| Step | Why |
| --- | --- |
| $=2(x^2-6x)+23$ | Factor $2$ out of the $x$ terms so the square starts with plain $x^2$. |
| $=2\big[(x-3)^2-9\big]+23$ | Half of $-6$ is $-3$. Subtract $(-3)^2=9$. |
| $=2(x-3)^2-18+23$ | The $2$ multiplies **everything** in the bracket, including $-9$. |
| $=2(x-3)^2+5$ | Combine the plain numbers. |

Check at $x=0$: $2\cdot9+5=23$, which matches.

**What this reveals.** A real number squared is never negative. So $2(x-3)^2$ is at least $0$, and the whole expression is at least $5$. It reaches $5$ exactly at $x=3$.

#### 5. The same steps with letters

Start with $ax^2+bx+c$, where $a\neq0$.

1. Factor $a$ from the $x$ terms: $a\left(x^2+\frac{b}{a}x\right)+c$.
2. Half of $\frac{b}{a}$ is $\frac{b}{2a}$. Complete the square: $a\left[\left(x+\frac{b}{2a}\right)^2-\frac{b^2}{4a^2}\right]+c$.
3. Distribute $a$. Multiplying by $a$ undoes one of the two divisions by $a$ in $\frac{b^2}{4a^2}$:

$$
ax^2+bx+c=a\left(x+\frac{b}{2a}\right)^2+\left(c-\frac{b^2}{4a}\right)
$$

#### 6. The quadratic formula and the discriminant

Multiply that result by $4a$ to clear the divisions:

$$
4a(ax^2+bx+c)=4a^2\left(x+\frac{b}{2a}\right)^2+4ac-b^2
$$

Now $4a^2=(2a)(2a)$, so one $2a$ can go into each copy of the bracket. Since $2a\left(x+\frac{b}{2a}\right)=2ax+b$:

$$
4a(ax^2+bx+c)=(2ax+b)^2-(b^2-4ac)
$$

The number $D=b^2-4ac$ is the **discriminant**. To solve $ax^2+bx+c=0$, the left side above is $0$, so:

$$
(2ax+b)^2=D
$$

| Case | Why | Real solutions |
| --- | --- | --- |
| $D>0$ | Two numbers, $\sqrt D$ and $-\sqrt D$, square to $D$ | two |
| $D=0$ | Only $0$ squares to $0$ | one |
| $D<0$ | No real square is negative | none |

When $D\ge0$, this gives $2ax+b=\pm\sqrt D$, where $\pm$ means "take plus, and separately take minus". Subtract $b$ and divide by $2a$:

$$
x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}
$$

#### 7. When does a quadratic stay positive?

Look again at $4a(ax^2+bx+c)=(2ax+b)^2-D$.

- **If $a>0$ and $D<0$:** the right side is a square plus the positive number $-D$, so it is positive. Because $4a$ is positive, the quadratic is positive for every $x$.
- **If $a>0$ and $D\ge0$:** at $x=-\frac{b}{2a}$ the square is zero, so the right side is $-D\le0$. The quadratic is not always positive.
- **If $a<0$:** $a\left(x+\frac{b}{2a}\right)^2$ becomes hugely negative for $x$ far from $-\frac{b}{2a}$. The quadratic cannot stay positive.

So a quadratic is positive for every real $x$ exactly when **$a>0$ and $b^2-4ac<0$**.

### Faded Example

> [!question] Fill the blanks  
> Factor $3x^2-3x-18$, then complete its square.
>
> 1. $3x^2-3x-18=\_\_\,(x^2-\_\_-\_\_)$
> 2. Find $m,n$ with $mn=\_\_$ and $m+n=\_\_$. They are $\_\_$ and $\_\_$.
> 3. Factored form: $\_\_\_\_$
> 4. $3(x^2-x)-18=3\big[(x-\_\_)^2-\_\_\big]-18$
> 5. $=3(x-\_\_)^2-\_\_$
> 6. Is the expression positive for every $x$? Why?

> [!check]- Answer & Why
>
> 1. $3(x^2-x-6)$. All three terms contain $3$.
> 2. $mn=-6$ and $m+n=-1$, giving $-3$ and $2$. The product is negative, so the signs differ.
> 3. $3(x-3)(x+2)$. Keep the $3$, because dropping it changes the expression.
> 4. $3\big[(x-0.5)^2-0.25\big]-18$. Half of $-1$ is $-0.5$, and its square is $0.25$.
> 5. $3(x-0.5)^2-18.75$. The $3$ also multiplies $-0.25$, giving $-0.75$.
> 6. No. At $x=0.5$ its value is $-18.75$. Also, $D=(-3)^2-4(3)(-18)=225$, which is not negative.
>
> Cross-check at $x=3$: $3(2.5)^2-18.75=0$, matching the factor $(x-3)$.

### Boundary Conditions & Failure Modes

**Not every quadratic factors over the integers, but completing the square always works.** Consider $x^2+5x+1$. The only integer pairs with product $1$ have sums $2$ and $-2$, never $5$. Completing the square still works, and then the difference of squares applies:

$$
x^2+5x+1=\left(x+\tfrac52\right)^2-\tfrac{21}{4}=\left(x+\tfrac52-\tfrac{\sqrt{21}}{2}\right)\left(x+\tfrac52+\tfrac{\sqrt{21}}{2}\right)
$$

**A sum of squares such as $x^2+9$ does not factor over the reals.** A factorization would use two brackets that each contain $x$. Some real $x$ would make one bracket $0$, which would make the whole product $0$. But $x^2+9$ is always at least $9$, so no such factorization exists.

| Expression | $D$ | Factors using |
| --- | --- | --- |
| $x^2+5x+6$ | $1$ | integers |
| $x^2+5x+1$ | $21$ | real numbers, with a square root |
| $x^2+9$ | $-36$ | no real linear brackets |

**Common failures:**

- **Forgetting the outside multiplier.** In $2\big[(x-3)^2-9\big]$, the constant becomes $-18$, not $-9$.
- **Dividing an expression by $a$.** You may divide both sides of an equation by a nonzero $a$. An expression has no second side, so factor $a$ out and keep it.
- **Using the formula when $a=0$.** The expression is then not quadratic, and the formula would divide by zero.

**Bridge to several inputs (preview).** A function can take two inputs. If no term multiplies $x$ by $y$, complete each square separately:

$$
x^2+y^2-6x+4y=(x-3)^2+(y+2)^2-13
$$

The smallest output is $-13$, at $(x,y)=(3,-2)$. A term such as $xy$ links the inputs, so this separate treatment is no longer enough. Later chapters build the **gradient**, a tool for locating low points in such cases.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Work without looking back.
>
> 1. Factor $5x^2-45$.
> 2. Factor $x^2-7x+12$.
> 3. For $2x^2+8x+3$: complete the square, give the smallest value and where it occurs, then solve $2x^2+8x+3=0$.

> [!check]- Answer & Why
>
> 1. $5(x^2-9)=5(x-3)(x+3)$. Remove the common factor first, then use the difference of squares.
> 2. $(x-3)(x-4)$. The numbers $-3$ and $-4$ multiply to $12$ and add to $-7$.
> 3. $2(x^2+4x)+3=2\big[(x+2)^2-4\big]+3=2(x+2)^2-5$. The smallest value is $-5$ at $x=-2$, since the squared part is smallest when it is $0$.
>
> Setting it to zero gives $(x+2)^2=2.5$, so $x=-2\pm\sqrt{2.5}$. The formula gives $\frac{-8\pm\sqrt{40}}{4}$, which is the same pair of numbers (about $-0.42$ and $-3.58$).

> [!question] Transfer: new situations  
> **A. Fitting a model.** A model predicts `w * input`. You have two data points: input $1$ with target $2$, and input $2$ with target $3$. The total squared error is
>
> $$
> L(w)=(w-2)^2+(2w-3)^2
> $$
>
> Which $w$ makes the error smallest? Can any $w$ make it zero?
>
> **B. Design a constraint.** For which values of $k$ is $x^2+kx+9$ positive for every real $x$?

> [!check]- Answer & Why  
> **A.** Expand first: $(w^2-4w+4)+(4w^2-12w+9)=5w^2-16w+13$.
>
> Complete the square: $5(w^2-3.2w)+13=5\big[(w-1.6)^2-2.56\big]+13=5(w-1.6)^2+0.2$.
>
> The best weight is $w=1.6$, with error $0.2$. The error can never be zero, because it is at least $0.2$. In model terms, no single weight fits both points exactly. As a check, $D=256-260=-4<0$.
>
> **B.** Here $a=1>0$, so we need $D=k^2-36<0$, which means $k^2<36$. So $k$ must be strictly between $-6$ and $6$. At $k=6$ the expression is $(x+3)^2$, which touches zero at $x=-3$ and so is not positive there.

### Retention Anchors

**Decision path**

```mermaid
flowchart TD
    A["Expression to factor or analyze"] --> B["Pull out any common factor"]
    B --> C{"Square minus square?"}
    C -- "yes" --> D["Write (u - v)(u + v)"]
    C -- "no" --> E{"Leading coefficient 1 and integers with mn = c, m + n = b?"}
    E -- "yes" --> F["Write (x + m)(x + n)"]
    E -- "no" --> G["Complete the square"]
    G --> H{"Sign of b^2 - 4ac"}
    H -- "zero or positive" --> I["Factors over the reals"]
    H -- "negative" --> J["Never zero: no real factors"]
```

| Trigger | Action |
| --- | --- |
| Every term shares something | Pull it out first |
| $u^2-v^2$ | $(u-v)(u+v)$ |
| $x^2+bx+c$ | Seek product $c$, sum $b$ |
| "Smallest value" or "stays positive" | Complete the square |

**Invariant.** Every rewrite must give the same output for every $x$. Test one or two easy numbers to catch slips.

**Traps.** $x^2-9\neq(x-3)^2$. Also, $x^2+9\neq(x+3)(x-3)$.

**Connection to composition.** The completed form is an inner function $u=x+\frac{b}{2a}$ fed into an outer function $au^2+k$, where $k$ is the leftover number. The same inside-out reading will be central to the chain rule later.
