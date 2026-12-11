## Factoring Quadratic Trinomials

### Advance Organizer

**Goal:** rewrite an expression such as $6x^2+7x-3$ as a product, and justify why your method works.

**Words you need**

| Term | Meaning | Example: $6x^2+7x-3$ |
| --- | --- | --- |
| Quadratic | A polynomial of degree 2 | The highest power is $x^2$ |
| Trinomial | A polynomial with three terms | $6x^2$, $7x$, $-3$ |
| $a, b, c$ | The numbers in $ax^2+bx+c$, with $a\neq 0$ | $a=6,\ b=7,\ c=-3$ |
| Leading coefficient | The number $a$ on the $x^2$ term | $6$ |
| Factor over the integers | Write as a product using only integer coefficients | $(2x+3)(3x-1)$ |

**When this applies:** one variable, degree 2, and integers for $a$, $b$ and $c$.

**Prerequisite refresher (ch07.it03):** grouping takes a common factor from each pair of terms and then takes out the shared parentheses, as in $2x^2+6x+x+3 = 2x(x+3)+1(x+3) = (x+3)(2x+1)$.

We need **expanding** first, because factoring is expanding run backwards. We also need **signed-number rules**, because the signs tell you which numbers to try.

> [!question] Prerequisite Checkpoint
>
> 1. Expand $(x+2)(x+3)$.
> 2. Factor $x^2+2x+3x+6$ by grouping.
> 3. Find $(-3)(-4)$ and $(-3)+(-4)$.

> [!check]- Answer & Why
>
> 1. $x^2+5x+6$. Distribution multiplies each term in one factor by each term in the other.
> 2. $x(x+2)+3(x+2)=(x+2)(x+3)$. The shared factor $(x+2)$ comes out.
> 3. $12$ and $-7$. Two negatives have a positive product and a negative sum.
>
> If any of these was unclear, review it before continuing.

**Your path:** leading coefficient 1, then any leading coefficient, then shortcuts for special shapes, then knowing when to stop.

> [!question] Entry Prediction  
> Someone writes $x^2+9=(x+3)(x+3)$ because $x\cdot x=x^2$ and $3\cdot 3=9$.
>
> 1. Is this right? Test it with $x=1$.
> 2. Do you think every quadratic factors over the integers? Try $x^2+x+1$.

> [!check]- Answer & Why
>
> 1. No. At $x=1$ the left side is $10$ and the right side is $16$. Expanding gives $(x+3)^2=x^2+6x+9$. The shortcut lost the two cross products, $3x$ and $3x$.
> 2. No. For $(x+p)(x+q)$ you would need $pq=1$ and $p+q=1$. The only integer pairs with product 1 are $1,1$ (sum $2$) and $-1,-1$ (sum $-2$). Neither works.

---

### Conceptual Why + Worked Example

#### Part 1: Start with a picture

Think of $x^2+5x+6$ as floor tiles: one $x$ by $x$ square, five $x$ by $1$ strips, and six $1$ by $1$ squares. Factoring means arranging them into one rectangle. Its two side lengths are the factors.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 270" width="340" role="img" aria-label="Area model of x squared plus 5x plus 6 (svg_diagram)">  
<title>Area model of (x+3)(x+2) (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5">  
<rect x="60" y="40" width="150" height="150" fill="`#4a90d9`" fill-opacity="0.30" />  
<rect x="210" y="40" width="90" height="150" fill="`#e8a33d`" fill-opacity="0.30" />  
<rect x="60" y="190" width="150" height="60" fill="`#e8a33d`" fill-opacity="0.30" />  
<rect x="210" y="190" width="90" height="60" fill="`#5cb85c`" fill-opacity="0.30" />  
</g>  
<g fill="currentColor" font-size="16" text-anchor="middle" font-family="sans-serif">  
<text x="135" y="28">x</text>  
<text x="255" y="28">3</text>  
<text x="40" y="120">x</text>  
<text x="40" y="225">2</text>  
<text x="135" y="120">x²</text>  
<text x="255" y="120">3x</text>  
<text x="135" y="225">2x</text>  
<text x="255" y="225">6</text>  
</g>  
</svg>

*Area model (svg_diagram): sides $x+3$ and $x+2$.*

The five strips split into groups of $3$ and $2$. The corner then needs exactly $3\times 2=6$ unit squares. A split of $4$ and $1$ also uses five strips, but its corner holds only $4$ unit squares, so two are left over.

So the two numbers must **add to 5** and **multiply to 6**.

#### Part 2: The sum-product pattern

The picture uses positive lengths. Distribution shows the same thing for all integers $p$ and $q$:

$$
(x+p)(x+q)=x^2+qx+px+pq=x^2+(p+q)x+pq
$$

**Sum-product pattern:** to factor $x^2+bx+c$, find integers $p$ and $q$ with

$$
p+q=b \qquad pq=c
$$

The sign rules for multiplication narrow the search:

| Sign of $c$ | Sign of $b$ | Signs of $p$ and $q$ |
| --- | --- | --- |
| Positive | Positive | Both positive |
| Positive | Negative | Both negative |
| Negative | Positive | Opposite; the one farther from zero is positive |
| Negative | Negative | Opposite; the one farther from zero is negative |
| Negative | Zero | Opposites of each other |

**Worked Example 1:** factor $x^2-2x-15$.

| Step | Work | Why |
| --- | --- | --- |
| 1 | $b=-2,\ c=-15$ | Name the targets: sum $-2$, product $-15$ |
| 2 | Opposite signs, negative one farther from zero | $c<0$ and $b<0$ |
| 3 | $1,-15$ has sum $-14$ | Reject |
| 4 | $3,-5$ has sum $-2$ | Accept |
| 5 | $(x+3)(x-5)$ | Put the pair into the pattern |
| 6 | $x^2-5x+3x-15=x^2-2x-15$ | Expanding verifies the result |

> [!question] Checkpoint 1  
> Factor $x^2-7x+12$ and $x^2+4x-12$. Say why you chose the signs.

> [!check]- Answer & Why
>
> - $(x-3)(x-4)$. The product is positive and the sum negative, so both numbers are negative.
> - $(x+6)(x-2)$. The product is negative, so the signs differ. The sum is positive, so $6$ takes the positive sign.

#### Part 3: When the leading coefficient is not 1

Look at $(2x+1)(x+3)=2x^2+6x+x+3=2x^2+7x+3$.

No integer pair multiplies to $3$ and adds to $7$. The middle pieces are $6$ and $1$: their sum is $7$, and their product is $6=2\cdot 3=a\cdot c$.

Now check that this always happens. Suppose the quadratic factors as $(px+q)(rx+s)$ with integers $p,q,r,s$.

| Line | Reason |
| --- | --- |
| $(px+q)(rx+s)=prx^2+(ps+qr)x+qs$ | Distribution |
| $a=pr,\ b=ps+qr,\ c=qs$ | Match the coefficients |
| Let $m=ps$ and $n=qr$ | Name the two middle pieces |
| $m+n=b$ | They make up the middle coefficient |
| $mn=psqr=(pr)(qs)=ac$ | Reorder the factors (commutative and associative properties) |

**The ac method:** find integers $m$ and $n$ with $m+n=b$ and $mn=ac$, split $bx$ into $mx+nx$, then group.

**Worked Example 2:** factor $6x^2+7x-3$.

| Step | Work | Why |
| --- | --- | --- |
| 1 | Common factor of $6, 7, -3$ is only $1$ | Always check this first |
| 2 | $ac=-18,\ b=7$ | Targets for $m$ and $n$ |
| 3 | $18,-1\to 17$; $9,-2\to 7$ | The pair is $9$ and $-2$ |
| 4 | $6x^2+9x-2x-3$ | $7x=9x-2x$, so the value is unchanged |
| 5 | $3x(2x+3)-1(2x+3)$ | Take a common factor from each pair |
| 6 | $(2x+3)(3x-1)$ | Take out the shared $(2x+3)$ |
| 7 | $6x^2-2x+9x-3=6x^2+7x-3$ | Verified by expanding |

#### Part 4: Why grouping always succeeds once you have the pair

Part 3 showed that **if factors exist, then the pair exists**. We also need the converse: **if the pair exists, then factors exist**.

Take any integers with $m+n=b$ and $mn=ac$. The middle column traces Worked Example 2.

| General step | In the example | Reason |
| --- | --- | --- |
| $a=gr,\ m=gs$, where $g$ is the GCF of $a$ and $m$ | $g=3,\ r=2,\ s=3$ | Remove everything $a$ and $m$ share |
| $gsn=grc$ | $9(-2)=6(-3)$ | Substitute into $mn=ac$ |
| $sn=rc$ | $3(-2)=2(-3)$ | Divide both sides by $g\neq 0$ |
| $n=rt$ for some integer $t$ | $-2=2(-1)$ | $r$ divides $sn$ but shares no prime factor with $s$, so $r$ divides $n$ |
| $c=st$ | $-3=3(-1)$ | Substitute $n=rt$, then divide by $r\neq 0$ |

Therefore:

$$
ax^2+mx+nx+c = grx^2+gsx+rtx+st
$$

$$
= gx(rx+s)+t(rx+s) = (rx+s)(gx+t)
$$

The shared parentheses are guaranteed. This also means that **if a complete search finds no pair, the quadratic does not split into two first-degree integer factors.**

> [!question] Checkpoint 2  
> In your own words, why do we multiply $a$ by $c$? Then factor $3x^2+10x+8$.

> [!check]- Answer & Why  
> The middle coefficient splits into $ps$ and $qr$. Their product uses the same four numbers as $(pr)(qs)$, which is $ac$.
>
> For $3x^2+10x+8$: $ac=24$ and $b=10$, so the pair is $6,4$. Then $3x^2+6x+4x+8 = 3x(x+2)+4(x+2)=(x+2)(3x+4)$.

#### Part 5: Special-product recognition

**Special-product recognition** means spotting a shape you already know from expanding, so you can skip the search.

| Shape | Factored form | Test |
| --- | --- | --- |
| $A^2+2AB+B^2$ | $(A+B)^2$ | Ends are squares; middle is $+2AB$ |
| $A^2-2AB+B^2$ | $(A-B)^2$ | Ends are squares; middle is $-2AB$ |
| $A^2-B^2$ | $(A-B)(A+B)$ | Two squares, **subtracted** |

- $9x^2-24x+16$: here $A=3x$ and $B=4$. Since $2AB=24x$, the result is $(3x-4)^2$.
- $4x^2-25$: here $A=2x$ and $B=5$. The result is $(2x-5)(2x+5)$.
- $x^2+10x+9$: the ends are squares, but $2\cdot x\cdot 3=6x$, not $10x$. Use sum-product instead: $(x+1)(x+9)$.

> [!question] Checkpoint 3  
> Factor $4x^2+20x+25$ and $x^2-49$. Show the test for each.

> [!check]- Answer & Why
>
> - $(2x+5)^2$, because $A=2x$, $B=5$ and $2AB=20x$ matches.
> - $(x-7)(x+7)$, because it is a difference of the squares $x^2$ and $7^2$. The cross terms $7x$ and $-7x$ add to zero.

#### The whole procedure

```mermaid
flowchart TD
    A["Quadratic with integer coefficients"] --> B["Factor out the greatest common factor"]
    B --> C{"Special product?"}
    C -- Yes --> D["Write the known factored form"]
    C -- No --> E["Find m and n: product ac, sum b"]
    E --> F{"Integer pair exists?"}
    F -- Yes --> G["Split the middle term and group"]
    F -- No --> H["Quadratic part does not factor over the integers"]
    D --> I["Expand to verify"]
    G --> I
```

When $a=1$, $ac=c$, so $m$ and $n$ are the $p$ and $q$ of the sum-product pattern.

---

### Faded Example

> [!question] Faded Example: factor $12x^2-2x-4$
>
> 1. Greatest common factor: ____, which leaves ____ inside.
> 2. For the inside quadratic: $ac=$ ____ and $b=$ ____.
> 3. The pair $m,n$ is ____.
> 4. Split the middle term: ____.
> 5. Group: ____.
> 6. Final answer, including the factor from step 1: ____.
> 7. Verify by expanding.

> [!check]- Answer & Why
>
> 1. $2$, leaving $6x^2-x-2$. Removing it first keeps the numbers small and makes the factoring complete.
> 2. $ac=-12$ and $b=-1$.
> 3. $3,-4$, since the product is $-12$ and the sum is $-1$.
> 4. $6x^2+3x-4x-2$. The value is unchanged because $3x-4x=-x$.
> 5. $3x(2x+1)-2(2x+1)$. Taking out $-2$ flips both signs inside.
> 6. $2(2x+1)(3x-2)$. The $2$ is still part of the expression.
> 7. $2(6x^2-4x+3x-2)=12x^2-2x-4$.

---

### Boundary Conditions & Failure Modes

**1. Not every quadratic factors over the integers.** For $x^2+9$, you need product $9$ and sum $0$.

| Pair | $1,9$ | $3,3$ | $-1,-9$ | $-3,-3$ |
| --- | --- | --- | --- | --- |
| Sum | $10$ | $6$ | $-10$ | $-6$ |

No pair works. A positive product forces matching signs, so the sum cannot be zero.

**2. $x^2+9$ is not $(x+3)^2$.** Compare the three look-alikes:

| Product | Expansion |
| --- | --- |
| $(x+3)^2$ | $x^2+6x+9$ |
| $(x-3)^2$ | $x^2-6x+9$ |
| $(x-3)(x+3)$ | $x^2-9$ |

**3. "Not over the integers" is a limited statement.** For example, $x^2-2$ has no integer factorization of this kind, yet $x^2-2=(x-\sqrt2)(x+\sqrt2)$ uses irrational numbers.

**4. Stopping too early.** $2x^2+8x+8=(2x+4)(x+2)$ is true but incomplete, because $2x+4$ still has a common factor. The complete form is $2(x+2)^2$.

**5. Negative leading coefficient.** Factor out $-1$ first:

$$
-x^2+x+6=-(x^2-x-6)=-(x-3)(x+2)
$$

**6. Using $c$ when you need $ac$.** The shortcut of placing $p$ and $q$ straight into $(x+p)(x+q)$ works when $a=1$. For other values of $a$, split the middle term and group.

---

### Exit Check (Unassisted Problem & Transfer)

Close the notes above before you start. Justify each step.

> [!question] Unassisted Problem
>
> 1. Factor $8x^2-10x-3$ and verify.
> 2. Decide whether $3x^2+4x+5$ factors over the integers. Explain why your search is enough.

> [!check]- Answer & Why
>
> 1. $ac=-24$ and $b=-10$, so the pair is $2,-12$.  
>    $8x^2+2x-12x-3 = 2x(4x+1)-3(4x+1)=(4x+1)(2x-3)$.  
>    Check: $8x^2-12x+2x-3=8x^2-10x-3$.
> 2. It does not. $ac=15$ and $b=4$. All integer pairs with product $15$ have sums $16, 8, -16, -8$. The search is enough because any integer factorization $(px+q)(rx+s)$ would produce a pair $ps, qr$ with product $ac$ and sum $b$. The common factor of $3,4,5$ is only $1$, so there is nothing to take out either.

> [!question] Transfer
>
> 1. Find **every** integer $k$ for which $x^2+kx+12$ factors over the integers.
> 2. Factor $x^2+5xy+6y^2$, treating $y$ as a fixed number.

> [!check]- Answer & Why
>
> 1. $k=\pm13,\ \pm8,\ \pm7$. Here the pattern runs in reverse: list every integer pair with product $12$ ($1,12$; $2,6$; $3,4$; and both-negative versions). Each sum is a possible $k$.
> 2. $(x+2y)(x+3y)$. You need product $6y^2$ and sum $5y$, which $2y$ and $3y$ give. Check: $x^2+3xy+2xy+6y^2$.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Any factoring task | Take out the greatest common factor first |
| $x^2+bx+c$ | Find a pair: product $c$, sum $b$ |
| $ax^2+bx+c$ | Find a pair: product $ac$, sum $b$, then group |
| Square end terms | Test whether the middle term is $\pm 2AB$ |
| Square minus square | Use $(A-B)(A+B)$ |

**Invariants (always true)**

- Factoring changes the form and keeps the value.
- Expanding your answer must return the original expression.
- Integer factors of the form $(px+q)(rx+s)$ exist exactly when the integer pair $m,n$ exists.

**Error traps**

- Writing $x^2+9$ as $(x+3)^2$.
- Dropping the common factor from the final answer.
- Forgetting to flip signs when factoring out a negative.
- Declaring "does not factor" before listing every pair, including negative ones.

**Your learning arc:** you started with expanding, reversed it with a picture, turned the picture into the sum-product pattern, extended that to the ac method, and showed why the method succeeds or fails.
