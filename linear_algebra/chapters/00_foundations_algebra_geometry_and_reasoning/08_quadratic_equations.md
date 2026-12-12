## Quadratic Equations

### Advance Organizer

**Goal:** Solve equations such as $x^2 - 5x + 6 = 0$, where the unknown is multiplied by itself. You will find every real root and verify each one.

**Terms used in this unit:**

- A **quadratic equation** is one where the highest power of the unknown is $x^2$. Its standard form is $ax^2 + bx + c = 0$. Here $a$, $b$, $c$ are fixed numbers called **coefficients** (the number multiplying each piece), and $a \neq 0$. If $a$ were $0$, the $x^2$ piece would vanish and you would have a linear equation.
- A **root** is a value of $x$ that makes the equation true. It is another word for a solution.
- A number is **real** if it sits on the ordinary number line. Negatives, fractions, zero, and square roots of positive numbers are all real.

**Prerequisite refreshers:**

- *Solving one linear equation (ch00.it03):* you isolate $x$ by applying inverse operations to both sides, and you confirm by substituting back. Every quadratic here is reduced to linear equations of this kind or to a square root.
- *Area, square roots, and Pythagoras (ch00.it06):* $\sqrt{n}$ is the non-negative number whose square is $n$, so $\sqrt{25} = 5$. The same unit gave you rectangle area and $a^2 + b^2 = c^2$, both of which produce quadratic equations below.

**When this applies:** $x^2$ is the highest power and you want every $x$ that works.

> [!question] Entry Prediction  
> **Part A.** Solve $x(x-5) = 0$ by reasoning aloud. Which values of $x$ work?
>
> **Part B.** A student solves $(x-2)(x-3) = 6$ the same way: "One bracket must equal $6$, so $x - 2 = 6$, giving $x = 8$." Predict what happens when you substitute $x = 8$ into the original equation.
>
> > [!check]- Answer & Why  
> > **A.** $x = 0$ and $x = 5$. A product can be zero only when at least one factor is zero.
> >
> > **B.** Substituting gives $(8-2)(8-3) = 6 \cdot 5 = 30$, not $6$. The shortcut fails because many pairs multiply to $6$ ($1\cdot 6$, $2\cdot 3$, $(-1)(-6)$, and more), so knowing a product is $6$ tells you nothing about any single factor. Zero is the only target where this shortcut works.
> >
> > The fix is to get $0$ on one side first. $(x-2)(x-3) = 6$ becomes $x^2 - 5x + 6 = 6$, then $x^2 - 5x = 0$, which is $x(x-5) = 0$, the equation from Part A. The true roots are $0$ and $5$. Check $x = 0$: $(-2)(-3) = 6$ ✓. Check $x = 5$: $(3)(2) = 6$ ✓.

### Conceptual Why + Worked Example

#### Idea 1: The zero-product property

**Zero-product property:** when a product of numbers equals $0$, at least one of the numbers is $0$.

*Why it holds:* multiplying two nonzero numbers never gives zero. For example, $3 \times (-4) = -12$, and no signed-number combination of nonzero values lands on $0$. So if a product is $0$, a factor must be $0$.

This splits one hard equation into easy ones. $(x-2)(x-3) = 0$ means $x - 2 = 0$ or $x - 3 = 0$, and each is a linear equation from ch00.it03.

#### Idea 2: Factoring

**Factoring** means rewriting a sum of pieces as a product of brackets. It is the distributive property run backwards. First run it forward:

$$
(x+2)(x+3) = x\cdot x + 3x + 2x + 6 = x^2 + 5x + 6
$$

$$
(x-4)(x+1) = x\cdot x + x - 4x - 4 = x^2 - 3x - 4
$$

Compare the numbers in the brackets with the result:

| Brackets contain | Their sum | Their product | Result |
| --- | --- | --- | --- |
| $+2$ and $+3$ | $5$ | $6$ | $x^2 + \mathbf{5}x + \mathbf{6}$ |
| $-4$ and $+1$ | $-3$ | $-4$ | $x^2 \,\mathbf{-3}x\, \mathbf{-4}$ |

The pattern holds when the $x^2$ has no number in front of it. The middle coefficient is the **sum** of the two bracket numbers, and the last number is their **product**. To factor, you run the search backwards: find two numbers with the right product and sum.

#### Worked Example 1: $x^2 - 5x + 6 = 0$

1. **Zero on one side?** Yes. The zero-product property needs this, as the entry prediction showed.
2. **Find the pair.** We need product $6$ and sum $-5$.

| Pair | Product | Sum |
| --- | --- | --- |
| $1, 6$ | $6$ | $7$ |
| $2, 3$ | $6$ | $5$ |
| $-1, -6$ | $6$ | $-7$ |
| $-2, -3$ | $6$ | $-5$ ✓ |
3. **Factor:** $(x-2)(x-3) = 0$.
4. **Apply zero-product:** $x - 2 = 0$ or $x - 3 = 0$.
5. **Solve each:** $x = 2$ or $x = 3$.
6. **Check by substitution:** $2^2 - 5(2) + 6 = 4 - 10 + 6 = 0$ ✓ and $3^2 - 5(3) + 6 = 9 - 15 + 6 = 0$ ✓.

#### Worked Example 2: A garden (spiral link to rectangle area)

A rectangular garden is $3$ m longer than it is wide, and its area is $40$ m². Find the width $w$.

1. **Translate.** Area is width times length, so $w(w+3) = 40$.
2. **Distribute** (ch00.it02): $w^2 + 3w = 40$.
3. **Subtract $40$ from both sides** so one side is zero: $w^2 + 3w - 40 = 0$.
4. **Find the pair** with product $-40$ and sum $3$. A negative product means one number is positive and one is negative. The pair $-5$ and $8$ gives product $-40$ and sum $3$ ✓. (Others like $-4, 10$ give sum $6$, and $-8, 5$ gives $-3$.)
5. **Factor:** $(w-5)(w+8) = 0$, so $w = 5$ or $w = -8$.
6. **Check both in the equation:** $25 + 15 - 40 = 0$ ✓ and $64 - 24 - 40 = 0$ ✓.
7. **Check against the situation.** A width cannot be negative, so we reject $-8$. The width is $5$ m, the length is $8$ m, and $5 \times 8 = 40$ ✓.

Both numbers are roots of the equation. The situation, not the algebra, rules one out.

#### Idea 3: When no neat pair exists, the quadratic formula

Take $x^2 - 4x + 1 = 0$. Whole-number pairs with product $1$ are $(1,1)$ and $(-1,-1)$, with sums $2$ and $-2$, never $-4$. Factoring with whole numbers fails here. The **quadratic formula** works for every quadratic equation $ax^2 + bx + c = 0$:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

The symbol $\pm$ means "plus or minus": compute once with $+$ and once with $-$ to get the two roots. Deriving the formula needs a technique we have not met yet, so here we establish trust by testing. For $x^2 - 5x + 6 = 0$ we have $a = 1$, $b = -5$, $c = 6$:

$$
x = \frac{5 \pm \sqrt{25 - 24}}{2} = \frac{5 \pm 1}{2} = 3 \text{ or } 2
$$

This matches the factoring answer. Every root you get from the formula is also checked by substitution, which is the real guarantee.

#### Worked Example 3: $2x^2 - 7x + 3 = 0$

1. **Read the coefficients, keeping signs:** $a = 2$, $b = -7$, $c = 3$.
2. **Compute $b^2$:** $(-7)^2 = 49$. The brackets matter, because order of operations would otherwise make $-7^2 = -49$.
3. **Compute $4ac$:** $4 \cdot 2 \cdot 3 = 24$.
4. **Subtract:** $49 - 24 = 25$, and $\sqrt{25} = 5$.
5. **Fill in the formula:** $-b = -(-7) = 7$ and $2a = 4$, so $x = \dfrac{7 \pm 5}{4}$.
6. **Two roots:** $\dfrac{12}{4} = 3$ and $\dfrac{2}{4} = \dfrac{1}{2}$.
7. **Check:** $2(9) - 21 + 3 = 0$ ✓ and $2\left(\tfrac14\right) - \tfrac72 + 3 = \tfrac12 - \tfrac72 + 3 = 0$ ✓.

#### Idea 4: The discriminant predicts the number of real roots

The **discriminant** is the expression under the square root, $b^2 - 4ac$. Its sign decides how many real roots exist, before you finish solving.

| Discriminant | What the formula does | Real roots | Example |
| --- | --- | --- | --- |
| Positive | $\pm$ gives two different values | **Two** | $x^2 - 5x + 6$: $25 - 24 = 1$ |
| Zero | $\pm 0$ changes nothing | **One** | $x^2 - 6x + 9$: $36 - 36 = 0$, so $x = \frac{6}{2} = 3$ |
| Negative | $\sqrt{\text{negative}}$ is not real | **None** | $x^2 + 2x + 5$: $4 - 20 = -16$ |

*Why a negative discriminant means no real roots:* a square root asks for a number whose square is the value inside. A positive times a positive is positive, a negative times a negative is positive, and $0 \times 0 = 0$. So no real number squares to a negative.

*The spatial picture:* the set of all pairs $(x, y)$ satisfying $y = ax^2 + bx + c$ is a U-shaped curve, the same way a line was all solutions of a linear equation. A root of $ax^2 + bx + c = 0$ is an $x$ where $y = 0$, which is where the curve meets the horizontal axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 200" width="660" role="img" aria-labelledby="disc-title">  
<title id="disc-title">Three ways a U-shaped curve meets the x-axis: two crossings, one touch, no contact (svg_diagram)</title>  
<line x1="10" y1="110" x2="190" y2="110" stroke="currentColor" stroke-width="1" />  
<path d="M40 20 Q100 270 160 20" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="68" cy="110" r="4" fill="currentColor" />  
<circle cx="132" cy="110" r="4" fill="currentColor" />  
<text x="100" y="172" text-anchor="middle" font-size="13" fill="currentColor">b² − 4ac &gt; 0</text>  
<text x="100" y="190" text-anchor="middle" font-size="13" fill="currentColor">two real roots</text>  
<line x1="230" y1="110" x2="410" y2="110" stroke="currentColor" stroke-width="1" />  
<path d="M260 20 Q320 200 380 20" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="320" cy="110" r="4" fill="currentColor" />  
<text x="320" y="172" text-anchor="middle" font-size="13" fill="currentColor">b² − 4ac = 0</text>  
<text x="320" y="190" text-anchor="middle" font-size="13" fill="currentColor">one real root</text>  
<line x1="450" y1="110" x2="630" y2="110" stroke="currentColor" stroke-width="1" />  
<path d="M480 20 Q540 120 600 20" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="540" y="172" text-anchor="middle" font-size="13" fill="currentColor">b² − 4ac &lt; 0</text>  
<text x="540" y="190" text-anchor="middle" font-size="13" fill="currentColor">no real roots</text>  
</svg>

The horizontal line in each panel is the x-axis, and the dots mark the roots. The panels show a U that opens upward. If the U opens downward, the counts stay the same.

#### Worked Example 4: $x^2 - 4x + 1 = 0$

1. $a = 1$, $b = -4$, $c = 1$.
2. **Discriminant first:** $(-4)^2 - 4(1)(1) = 16 - 4 = 12$. It is positive, so expect **two** real roots.
3. $\sqrt{12} \approx 3.464$ (not a whole number, which is why factoring failed).
4. $x = \dfrac{4 \pm 3.464}{2}$, so $x \approx 3.732$ or $x \approx 0.268$.
5. **Check (approximately, since we rounded):** $3.732^2 - 4(3.732) + 1 \approx 13.928 - 14.928 + 1 = 0.000$ ✓. And $0.268^2 - 4(0.268) + 1 \approx 0.072 - 1.072 + 1 = 0.000$ ✓.

#### Procedure map

```mermaid
flowchart TD
    A["Highest power of x is 2"] --> B["Move all terms to one side so the other side is 0"]
    B --> C{"Leading number is 1 and a whole-number pair has product c and sum b?"}
    C -- "Yes" --> D["Factor into two brackets, set each bracket to 0, solve"]
    C -- "No or unsure" --> E["Compute discriminant b squared minus 4ac"]
    E --> F{"Sign of discriminant"}
    F -- "Negative" --> G["No real roots: stop"]
    F -- "Zero" --> H["One root: minus b over 2a"]
    F -- "Positive" --> I["Two roots from the formula"]
    D --> J["Check each root by substitution"]
    H --> J
    I --> J
```

### Faded Example

**Faded Example 1: factoring.** Solve $x^2 + 2x = 15$.

Step 1 (given): Move everything to one side: $x^2 + 2x - 15 = 0$.

Step 2: We need two numbers with product ____ and sum ____.

Step 3: Factor: $(x + \_\_)(x + \_\_) = 0$.

Step 4: Apply the zero-product property and solve for both roots.

Step 5: Check each root in the *original* equation $x^2 + 2x = 15$.

> [!question] Fill in Steps 2–5, then open the answer.
>
> > [!check]- Answer & Why  
> > **Step 2:** product $-15$, sum $2$. **Step 3:** the pair $5$ and $-3$ works ($5 \cdot (-3) = -15$ and $5 + (-3) = 2$), so $(x+5)(x-3) = 0$. **Step 4:** $x = -5$ or $x = 3$. **Step 5:** $(-5)^2 + 2(-5) = 25 - 10 = 15$ ✓ and $3^2 + 2(3) = 9 + 6 = 15$ ✓.
> >
> > *Why the negative product:* a negative last number forces the two bracket numbers to have opposite signs, and the larger one in size takes the sign of the middle coefficient.

**Faded Example 2: formula.** Solve $3x^2 + 2x - 1 = 0$.

Step 1 (given): $a = 3$, $b = 2$, $c = -1$.

Step 2: Discriminant: $b^2 - 4ac = 4 - 4(3)(-1) = 4 + \_\_ = \_\_$.

Step 3: $x = \dfrac{-2 \pm \sqrt{\_\_}}{\_\_}$.

Step 4: Compute both roots and check them.

> [!question] Fill in Steps 2–4, then open the answer.
>
> > [!check]- Answer & Why  
> > **Step 2:** $4 + 12 = 16$. The $-4ac$ term becomes positive because $c$ is negative, and a negative times a negative is positive. The discriminant is positive, so expect two roots. **Step 3:** $x = \dfrac{-2 \pm 4}{6}$, since $2a = 6$. **Step 4:** $x = \dfrac{2}{6} = \dfrac13$ or $x = \dfrac{-6}{6} = -1$. Check: $3\left(\tfrac19\right) + \tfrac23 - 1 = \tfrac13 + \tfrac23 - 1 = 0$ ✓ and $3(1) - 2 - 1 = 0$ ✓.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Correct move |
| --- | --- | --- |
| Product equals a nonzero number, as in $(x-2)(x-3) = 6$ | Zero-product reasoning gives false roots, like $x = 8$ | Expand and move terms until one side is $0$, then factor |
| $x^2 = 5x$ and you divide both sides by $x$ | You get $x = 5$ and silently lose the root $x = 0$ | Subtract: $x^2 - 5x = 0$, so $x(x-5) = 0$, giving $0$ and $5$ |
| $a = 0$, such as $0x^2 + 3x - 6 = 0$ | It is not quadratic, and the formula divides by $2a = 0$ | Solve it as a linear equation (ch00.it03) |
| Leading number is not $1$, such as $2x^2 - 7x + 3$ | The sum-and-product pair search no longer applies directly | Use the formula, as in Worked Example 3 |
| No whole-number pair found | This does **not** mean no solution | Compute the discriminant. If it is positive, roots exist (Worked Example 4) |
| Discriminant is negative | $\sqrt{\text{negative}}$ is not a real number | Stop and report no real roots |
| Sign slips in the formula | Writing $-7^2 = -49$ instead of $(-7)^2 = 49$, or $-b = -7$ when $b = -7$ | Put signed numbers in brackets, and note $-b = +7$ when $b = -7$ |
| Dividing only part of the numerator by $2a$ | Wrong roots | The whole top, $-b \pm \sqrt{\cdot}$, is divided by $2a$ |
| A real-world root is negative or meaningless | The equation accepts it, but the situation does not | Check each root against the context, as with $w = -8$ |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> **Part 1.** Solve $x^2 + 4x = 21$ and verify each root in the original equation.
>
> **Part 2.** Without solving, state how many real roots each equation has:  
> (i) $x^2 - 6x + 10 = 0$ (ii) $x^2 + 4x + 4 = 0$ (iii) $3x^2 + x - 2 = 0$
>
> > [!check]- Answer & Why  
> > **Part 1.** Move the terms: $x^2 + 4x - 21 = 0$. We need product $-21$ and sum $4$, which is $7$ and $-3$. So $(x+7)(x-3) = 0$ and $x = -7$ or $x = 3$. Check: $(-7)^2 + 4(-7) = 49 - 28 = 21$ ✓ and $3^2 + 4(3) = 9 + 12 = 21$ ✓. Moving to $0$ first was required, because the right side was $21$, not $0$.
> >
> > **Part 2.** (i) $36 - 40 = -4$ is negative, so **no** real roots. (ii) $16 - 16 = 0$, so **one** real root (it is $x = -2$). (iii) $1 - 4(3)(-2) = 1 + 24 = 25$ is positive, so **two** real roots. They are $\dfrac{-1 \pm 5}{6}$, which gives $\dfrac23$ and $-1$. The discriminant's sign alone is enough to count roots.

> [!question] Transfer Problem (spiral link to Pythagoras)  
> A right triangle has one leg $7$ cm longer than the other, and a hypotenuse of $13$ cm. Find both legs. Verify with the Pythagorean theorem.
>
> > [!check]- Answer & Why  
> > Let the shorter leg be $x$, so the longer is $x + 7$. The Pythagorean theorem gives $x^2 + (x+7)^2 = 13^2$.
> >
> > Expand with the distributive property: $(x+7)^2 = x^2 + 14x + 49$. So $2x^2 + 14x + 49 = 169$, and subtracting $169$ gives $2x^2 + 14x - 120 = 0$.
> >
> > Dividing both sides by $2$ (a safe inverse operation, since $2 \neq 0$) gives $x^2 + 7x - 60 = 0$. We need product $-60$ and sum $7$, which is $12$ and $-5$. So $(x+12)(x-5) = 0$, giving $x = -12$ or $x = 5$.
> >
> > A length cannot be negative, so reject $-12$. The legs are $5$ cm and $12$ cm. Check: $5^2 + 12^2 = 25 + 144 = 169 = 13^2$ ✓.
> >
> > Cross-check with the discriminant: $49 - 4(1)(-60) = 289$ and $\sqrt{289} = 17$, so $x = \dfrac{-7 \pm 17}{2} = 5$ or $-12$, the same two roots.

### Retention Anchors

**Decision triggers**

- See $x^2$ as the highest power: get $0$ on one side first.
- A whole-number pair has the right product and sum: factor, then use zero-product.
- Pair-hunting stalls or the leading number is not $1$: compute $b^2 - 4ac$ and read its sign.
- Always finish by substituting every root, and by testing each root against any real-world context.

**Invariants**

- Zero-product works **only** when the product equals $0$.
- Discriminant positive, zero, negative means two, one, no real roots.
- A quadratic equation has at most two real roots.

**Error traps**

- Treating $(x-2)(x-3) = 6$ as "a factor equals $6$".
- Dividing by $x$ and losing the root $x = 0$.
- Writing $-7^2$ when you mean $(-7)^2$, or forgetting that $-b$ flips the sign of $b$.
- Dividing only the square root by $2a$ instead of the whole numerator.
- Concluding "no solution" because factoring failed, rather than checking the discriminant.
