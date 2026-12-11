## Completing the Square

### Advance Organizer

**Goal.** Rewrite any quadratic as $a(x-h)^2+k$, use that form to solve equations, and give a reason for every line. A **quadratic** is an expression that can be written $ax^2+bx+c$ with $a\neq 0$, so its highest power of $x$ is 2. All solutions in this unit are real numbers.

**Two refreshers.**

- **Zero product property:** if $AB=0$, then $A=0$ or $B=0$.
- **Square roots:** for $d\ge 0$, the symbol $\sqrt d$ means the one *non-negative* number whose square is $d$.

**When to use this.** Use it on a quadratic equation, especially when you can't find a factorization with whole numbers. Also use it when you want to see the smallest or largest value an expression can reach.

> [!question] Entry Prediction
>
> 1. List **every** number $x$ with $x^2=16$.
> 2. The number $x=1$ solves $x^2+6x=7$. A student adds $9$ to the left side only and writes $x^2+6x+9=7$. Does $x=1$ still work?

> [!check]- Answer & Why
>
> 1. Both $4$ and $-4$, because $4\cdot4=16$ and $(-4)(-4)=16$. The symbol $\sqrt{16}$ means only $4$, but the *equation* $x^2=16$ asks for every number whose square is $16$.
> 2. No. The left side becomes $1+6+9=16$, which is not $7$. Adding to one side alone breaks the balance and changes the solution set.

### Conceptual Why + Worked Example

#### Idea 1: The square-root property

The **square-root property** says that for any expression $u$ and any number $d\ge0$:

$$
u^2=d \quad\text{if and only if}\quad u=\sqrt d \ \text{ or } \ u=-\sqrt d
$$

We often shorten the right side to $u=\pm\sqrt d$. The sign $\pm$ means "plus or minus", so it names **two** cases joined by "or".

| Line | Reason |
| --- | --- |
| $u^2=d$ | Starting equation, with $d\ge0$ |
| $u^2-d=0$ | Subtract $d$ from both sides |
| $u^2-(\sqrt d)^2=0$ | $(\sqrt d)^2=d$ by the meaning of square root |
| $(u-\sqrt d)(u+\sqrt d)=0$ | Difference of squares |
| $u-\sqrt d=0$ or $u+\sqrt d=0$ | Zero product property |
| $u=\sqrt d$ or $u=-\sqrt d$ | Undo the subtraction or addition |

Every line can be reversed, so no solutions are gained or lost.

**Link to distance.** $\sqrt{u^2}$ is never negative, so it equals $\lvert u\rvert$. This means $(x-2)^2=25$ says $\lvert x-2\rvert=5$: "$x$ is 5 units from 2." So $x=7$ or $x=-3$.

#### Idea 2: Completing the square

The square-root property needs the form (something)$^2$ = number. In $x^2+6x$, the letter $x$ appears in two separate terms, so we can't apply it yet.

**Concrete.** Try $x=10$. Then $x^2+6x=160$. Adding $9$ gives $169=13^2$, and $13$ is $10+3$.

**Picture.** Draw $x^2$ as a square. Split $6x$ into two equal strips of $3x$, and attach one to the right and one to the bottom. The shape is a bigger square with one corner missing.

**Figure: area model (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 350" width="360" role="img">  
<title>Area model for completing the square (svg_diagram)</title>  
<rect x="0" y="0" width="360" height="350" fill="`#ffffff`" />  
<rect x="60" y="50" width="180" height="180" fill="`#cfe2ff`" stroke="`#1f2937`" stroke-width="2" />  
<rect x="240" y="50" width="70" height="180" fill="`#d1f2d9`" stroke="`#1f2937`" stroke-width="2" />  
<rect x="60" y="230" width="180" height="70" fill="`#d1f2d9`" stroke="`#1f2937`" stroke-width="2" />  
<rect x="240" y="230" width="70" height="70" fill="`#fff3bf`" stroke="`#1f2937`" stroke-width="2" stroke-dasharray="6 4" />  
<g font-family="sans-serif" font-size="18" fill="`#111827`" text-anchor="middle">  
<text x="150" y="146">x²</text>  
<text x="275" y="146">3x</text>  
<text x="150" y="271">3x</text>  
<text x="275" y="261">9</text>  
<text x="275" y="283" font-size="12">missing</text>  
<text x="150" y="38">x</text>  
<text x="275" y="38">3</text>  
<text x="40" y="146">x</text>  
<text x="40" y="271">3</text>  
<text x="185" y="332" font-size="15">Completed square: side x + 3</text>  
</g>  
</svg>

The missing corner measures $3$ by $3$, so adding $9$ **completes** the square:

$$
x^2+6x+9=(x+3)^2
$$

**Abstract.** For $x^2+bx$, take **half** of $b$ and then **square** it. The square of a binomial shows why this works:

$$
\left(x+\tfrac b2\right)^2=x^2+bx+\left(\tfrac b2\right)^2
$$

The two middle pieces, $\tfrac b2x$ each, are the two strips. The picture needs positive lengths, but the algebra holds for every real $b$ and $x$. For example, $x^2-8x+16=(x-4)^2$.

**Keeping the value unchanged:**

- In an **equation**, add the new number to **both sides**.
- In an **expression** (no equals sign to balance), add it and subtract it, which adds zero.

#### Worked Example 1: solve $x^2+6x-7=0$

| Line | Why this step |
| --- | --- |
| $x^2+6x=7$ | Add $7$ to both sides to clear space for the new constant |
| $x^2+6x+9=7+9$ | Half of $6$ is $3$, and $3^2=9$; add it to **both** sides |
| $(x+3)^2=16$ | Factor the perfect square trinomial (a three-term expression equal to a binomial squared) |
| $x+3=4$ or $x+3=-4$ | Square-root property |
| $x=1$ or $x=-7$ | Subtract $3$ in each case |

**Check:** $1+6-7=0$ and $49-42-7=0$. Factoring gives $(x+7)(x-1)=0$, which agrees.

#### Worked Example 2: rewrite $2x^2-12x+7$

The picture starts with exactly one $x$-by-$x$ square, so first factor the $2$ out of the terms containing $x$.

| Line | Why this step |
| --- | --- |
| $2(x^2-6x)+7$ | Factor out $a=2$ |
| $2(x^2-6x+9-9)+7$ | Half of $-6$ is $-3$; add and subtract $(-3)^2=9$ |
| $2\big((x-3)^2-9\big)+7$ | Factor the first three terms |
| $2(x-3)^2-18+7$ | Distribute the $2$ to **both** parts |
| $2(x-3)^2-11$ | Combine constants |

So $a=2$, $h=3$, and $k=-11$. Expanding back gives $2(x^2-6x+9)-11=2x^2-12x+7$.

**Now solve** $2x^2-12x+7=0$:

| Line | Why this step |
| --- | --- |
| $2(x-3)^2-11=0$ | Use the rewritten form |
| $(x-3)^2=\dfrac{11}{2}$ | Add $11$, then divide by $2$ |
| $x-3=\pm\sqrt{\dfrac{11}{2}}$ | Square-root property |
| $x=3\pm\dfrac{\sqrt{22}}{2}$ | Add $3$ and rationalize the denominator |

#### The procedure at a glance

```mermaid
flowchart TD
    A["Quadratic equation"] --> B["Move the constant to the other side"]
    B --> C["Divide every term by the x-squared coefficient"]
    C --> D["Add (half the x coefficient) squared to BOTH sides"]
    D --> E["Factor into the form (x - h) squared = d"]
    E --> F{"What is d?"}
    F -->|"positive"| G["Two solutions: h plus or minus root d"]
    F -->|"zero"| H["One solution: h"]
    F -->|"negative"| I["No real solution"]
```

### Faded Example

> [!question] Part A: solve $x^2-10x+13=0$  
> Fill in each blank and say why.
>
> 1. $x^2-10x=\underline{\quad}$
> 2. $x^2-10x+\underline{\quad}=-13+\underline{\quad}$
> 3. $(x-\underline{\quad})^2=\underline{\quad}$
> 4. $x-\underline{\quad}=\underline{\quad}$
> 5. $x=\underline{\quad}$

> [!check]- Answer & Why
>
> 1. $x^2-10x=-13$, by subtracting $13$ from both sides.
> 2. Add $25$ to **both** sides, since half of $-10$ is $-5$ and $(-5)^2=25$.
> 3. $(x-5)^2=12$, by factoring the left and adding on the right.
> 4. $x-5=\pm\sqrt{12}=\pm2\sqrt3$, by the square-root property and extracting the perfect square $4$.
> 5. $x=5+2\sqrt3$ or $x=5-2\sqrt3$, by adding $5$.

> [!question] Part B: rewrite $-x^2+4x+1$
>
> 1. $-(x^2-\underline{\quad})+1$
> 2. $-(x^2-4x+\underline{\quad}-\underline{\quad})+1$
> 3. $-(x-\underline{\quad})^2+\underline{\quad}$

> [!check]- Answer & Why
>
> 1. $-(x^2-4x)+1$. Factoring out $-1$ changes the sign of both terms inside.
> 2. $-(x^2-4x+4-4)+1$. Adding and subtracting $4$ keeps the value the same.
> 3. $-(x-2)^2+5$. The $-4$ inside is multiplied by the outside negative, giving $+4$, and $4+1=5$.
>
> Test $x=0$: the original gives $1$, and the new form gives $-4+5=1$.

### Boundary Conditions & Failure Modes

| Situation | What happens | Example |
| --- | --- | --- |
| Right side is negative | No real solution, because a real square is never negative | $(x+2)^2=-5$ |
| Right side is zero | Exactly one solution | $(x-3)^2=0$ gives $x=3$ |
| $x$ coefficient is odd | The method still works, with fractions | $x^2+5x$ needs $\tfrac{25}{4}$ |
| No $x$ term | Already a square; use the property directly | $x^2=16$ gives $x=\pm4$ |
| $x^2$ coefficient is not 1 | Divide (equation) or factor it out (expression) first | $2x^2-12x$ becomes $2(x^2-6x)$ |
| $a=0$ | Not a quadratic, so the method doesn't apply | $6x+1=0$ |

**Two traps to refute.**

- "$x^2=16$ means $x=4$." This loses $-4$, which also makes the equation true.
- "I can add $9$ wherever I need it." Add it to both sides, or add and subtract it within one expression.

**Divide only in equations.** Dividing both sides of $2x^2-12x+7=0$ by $2$ keeps the same solutions. Dividing the *expression* $2x^2-12x+7$ by $2$ cuts its value in half, so it is no longer equal to what you started with.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Solve $3x^2+12x-6=0$ by completing the square. Write a reason beside every line.

> [!check]- Answer & Why
>
| Line | Reason |
| --- | --- |
| $x^2+4x-2=0$ | Divide both sides by $3$, which is not zero |
| $x^2+4x=2$ | Add $2$ to both sides |
| $x^2+4x+4=6$ | Half of $4$ is $2$; add $2^2$ to both sides |
| $(x+2)^2=6$ | Factor |
| $x+2=\pm\sqrt6$ | Square-root property |
| $x=-2\pm\sqrt6$ | Subtract $2$ |
>
> Both signs are required because both $\sqrt6$ and $-\sqrt6$ have square $6$.

> [!question] Transfer: a new use  
> Show that $x^2-6x+11$ is positive **for all** real $x$. Then decide whether $x^2-6x+11=0$ has a real solution.

> [!check]- Answer & Why  
> Let $x$ be any real number. Completing the square gives
>
> $$
> x^2-6x+11=(x-3)^2-9+11=(x-3)^2+2
> $$
>
> A real square is at least $0$, so the expression is at least $2$, and therefore positive. It can never equal $0$, so the equation has **no real solution**.
>
> Testing a few values of $x$ could not prove a "for all" claim. The rewritten form covers every $x$ at once, and it also shows that the value $2$ is reached when $x=3$.

### Retention Anchors

**Decision triggers**

- Already (something)$^2$ = number: use the square-root property.
- Easy to factor: factoring is quicker.
- Hard to factor, or you need the form $a(x-h)^2+k$: complete the square.

**Invariants (what must stay true)**

- An equation keeps the same solution set at every line.
- A rewritten expression has the same value for every $x$.
- The added number is $\left(\tfrac b2\right)^2$, used only once the $x^2$ coefficient inside is $1$.

**Common error traps**

- Forgetting the $\pm$.
- Adding to only one side.
- Squaring $b$ without halving it first.
- Forgetting to multiply the subtracted number by $a$.
- Reading $(x+3)^2$ as $h=3$. It is $(x-(-3))^2$, so $h=-3$.

**Picture to remember:** two equal strips and one missing corner.

**Next:** these same steps, carried out with letters in place of the numbers, lead into the quadratic formula.
