## Sign Analysis for Nonlinear Inequalities

### Advance Organizer

**Goal.** Solve inequalities such as $x^2 - x - 6 \ge 0$ or $\dfrac{x+1}{x-2} \le 3$ by finding where an expression is positive, negative, or zero. You will write the answer as intervals and justify every step.

**What you already have.**

- *Zero product property:* a product is zero only if at least one factor is zero.
- *Linear inequalities and intervals:* adding a number to both sides keeps the direction, multiplying by a negative number reverses it, and solution sets are written as intervals joined by "or."
- *Simplifying rational expressions:* factor, find the excluded values (inputs that make a denominator zero), and cancel only factors.

**Three new ideas** (each defined where it first appears):

1. **Critical points**
2. **Sign chart**
3. **Endpoint inclusion**

**When to use this procedure.** Use it whenever one side of an inequality is a product or quotient of expressions you can factor and the other side is $0$ (or can be made $0$). That covers quadratics, higher-degree factored expressions, and fractions with variables in them.

---

> [!question] Entry Prediction  
> A student reads $x^2 > 4$ and writes "so $x > \pm 2$." Before reading on, test the numbers $x = 3$, $x = 0$, and $x = -5$ in $x^2 > 4$. Which ones work? Does the student's rule agree with what you found?

> [!check]- Answer & Why
>
> - $x = 3$: $9 > 4$, true.
> - $x = 0$: $0 > 4$, false.
> - $x = -5$: $25 > 4$, **true**.
>
> The rule "$x > \pm 2$" is unclear, and neither reading handles $-5$. Read as "$x > 2$ or $x > -2$," it says $-5$ fails, but $-5$ works. Read as "$x > 2$ and $x > -2$," it also says $-5$ fails. Squaring erases the sign of $x$, so large negative numbers also give big squares. The true solution set is $x < -2$ or $x > 2$. Sign analysis finds this reliably, as the rest of the unit shows.

---

### Conceptual Why + Worked Example

#### Why the method works

An inequality like $A > 0$ asks about the *sign* of $A$. For a product, the sign is decided by the signs of its factors, using the sign rules you already know (two negatives give a positive, and so on).

Now look at one factor, such as $x - 3$. Adding $3$ to both sides keeps the direction, so:

$$
x - 3 > 0 \iff x > 3, \qquad x - 3 < 0 \iff x < 3, \qquad x - 3 = 0 \iff x = 3.
$$

So each factor changes sign **at one place only**, at its own zero. It is negative on one side and positive on the other.

Here is the key consequence. Pick two numbers with no zero of any factor between them. Every factor then has the same sign at both numbers, so the whole product has the same sign at both. The sign can only change at a zero of a factor.

**Critical points** are the numbers where an expression is zero (a factor is zero) or is not allowed (a denominator is zero). They cut the number line into pieces. On each piece the sign is constant, so **one test number per piece** tells you the sign of the whole piece.

A **sign chart** is the number line cut at the critical points, with the sign of each factor and of the whole expression recorded on each piece.

#### Concrete first: testing numbers

Take $(x+2)(x-3)$, which equals $x^2 - x - 6$.

| $x$ | $x+2$ | $x-3$ | product |
| --- | --- | --- | --- |
| $-3$ | $-1$ | $-6$ | $+6$ |
| $0$ | $+2$ | $-3$ | $-6$ |
| $4$ | $+6$ | $+1$ | $+6$ |

The sign flips between $-3$ and $0$ (where $x+2$ passes through zero at $-2$) and again between $0$ and $4$ (where $x - 3$ passes through zero at $3$). The next steps put this pattern into a general procedure.

#### Worked Example 1: $x^2 - x - 6 \ge 0$

**Step 1. Make one side zero.** It is already $x^2 - x - 6 \ge 0$.  
*Why:* a sign question needs a comparison with $0$. Zero is the only number that separates positive from negative.

**Step 2. Factor.** $(x+2)(x-3) \ge 0$.  
*Why:* factoring turns "the sign of a quadratic" into "the signs of two linear pieces," each of which flips at one known place.

**Step 3. Find the critical points.** $x + 2 = 0$ gives $x = -2$, and $x - 3 = 0$ gives $x = 3$.  
*Why:* by the zero product property, these are the only places where the product can be zero. By the argument above, they are the only places where its sign can change.

**Step 4. Build the sign chart.** The two critical points cut the line into three pieces.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Sign chart for (x+2)(x-3) &gt;= 0 (svg_diagram)">  
 <title>Sign chart for (x+2)(x-3) ≥ 0 (svg_diagram)</title>  
 <rect x="110" y="30" width="140" height="125" fill="currentColor" opacity="0.08" />  
 <rect x="470" y="30" width="190" height="125" fill="currentColor" opacity="0.08" />  
 <line x1="250" y1="30" x2="250" y2="190" stroke="currentColor" stroke-dasharray="4 4" />  
 <line x1="470" y1="30" x2="470" y2="190" stroke="currentColor" stroke-dasharray="4 4" />  
 <text x="10" y="70" fill="currentColor" font-size="16">x + 2</text>  
 <text x="10" y="105" fill="currentColor" font-size="16">x − 3</text>  
 <text x="10" y="140" fill="currentColor" font-size="16" font-weight="bold">product</text>  
 <g fill="currentColor" font-size="20" text-anchor="middle">  
 <text x="180" y="72">−</text><text x="360" y="72">+</text><text x="565" y="72">+</text>  
 <text x="180" y="107">−</text><text x="360" y="107">−</text><text x="565" y="107">+</text>  
 <text x="180" y="142" font-weight="bold">+</text><text x="360" y="142" font-weight="bold">−</text><text x="565" y="142" font-weight="bold">+</text>  
 </g>  
 <line x1="110" y1="190" x2="660" y2="190" stroke="currentColor" stroke-width="2" />  
 <circle cx="250" cy="190" r="6" fill="currentColor" />  
 <circle cx="470" cy="190" r="6" fill="currentColor" />  
 <g fill="currentColor" font-size="16" text-anchor="middle">  
 <text x="250" y="218">−2</text>  
 <text x="470" y="218">3</text>  
 </g>  
</svg>

*Reading the chart:* shaded pieces are where the product is positive. The filled dots show that both critical points are included in the answer (Step 6).

**Step 5. Test one number per piece.**

- Piece $x < -2$: use $x = -3$. $(−1)(−6) = 6 > 0$ ✓
- Piece $-2 < x < 3$: use $x = 0$. $(2)(−3) = −6 < 0$ ✗
- Piece $x > 3$: use $x = 4$. $(6)(1) = 6 > 0$ ✓

*Why one number is enough:* the sign cannot change inside a piece, because no factor passes through zero there.

**Step 6. Decide on endpoint inclusion.** **Endpoint inclusion** means deciding whether each critical point belongs to the solution set. The inequality is $\ge 0$, and at $x = -2$ and $x = 3$ the product equals exactly $0$, which satisfies "$\ge 0$." So **both endpoints are included**. With a strict inequality ($>$ or $<$), zeros would be excluded.

**Step 7. Write the answer.**

$$
x \le -2 \quad\text{or}\quad x \ge 3, \qquad\text{i.e.}\quad (-\infty, -2] \cup [3, \infty).
$$

*Why a union:* the two good pieces are separate, and "or" joins them.

*Connection to graphs:* if you graph $y = x^2 - x - 6$, the solution set is exactly the $x$-values where the graph is on or above the $x$-axis.

#### Worked Example 2: a fraction, and why we do not multiply

Solve $\dfrac{x+1}{x-2} \le 3$.

**The tempting move (and why it fails).** Multiply both sides by $x - 2$ to clear the fraction. But the direction of the inequality depends on the sign of $x - 2$. It stays if $x - 2 > 0$ and reverses if $x - 2 < 0$, and we do not know which case holds. Multiplying without splitting into cases is the error. **Sign analysis avoids it by never multiplying by an unknown-sign expression.**

**Step 1. Make one side zero by subtracting.** Subtracting $3$ from both sides is safe because $3$ has a known, fixed effect:

$$
\frac{x+1}{x-2} - 3 \le 0.
$$

**Step 2. Combine over a common denominator.**

$$
\frac{x+1 - 3(x-2)}{x-2} = \frac{-2x + 7}{x-2} \le 0.
$$

*Why:* we need a single fraction whose numerator and denominator are factored pieces.

**Step 3. Critical points.**

- Numerator zero: $-2x + 7 = 0$ gives $x = \tfrac72$.
- Denominator zero (excluded): $x = 2$.

**Step 4. Sign chart with test numbers.** The pieces are $x < 2$, $2 < x < \tfrac72$, and $x > \tfrac72$.

| piece | test $x$ | $-2x+7$ | $x-2$ | quotient |
| --- | --- | --- | --- | --- |
| $x<2$ | $0$ | $+7$ | $-2$ | $-$ |
| $2<x<\tfrac72$ | $3$ | $+1$ | $+1$ | $+$ |
| $x>\tfrac72$ | $4$ | $-1$ | $+2$ | $-$ |

*Why the numerator's sign looks "backwards":* $-2x + 7 > 0$ means $-2x > -7$. Dividing by the negative $-2$ reverses the direction, giving $x < \tfrac72$. So this factor is positive on the *left* of its zero.

**Step 5. Endpoint inclusion.** We want "$\le 0$," so we keep the pieces marked $-$.

- $x = \tfrac72$ makes the numerator $0$, so the quotient is $0$ and $0 \le 0$ is true. **Include it.**
- $x = 2$ makes the denominator $0$. Division by zero is undefined, so $2$ is **never** included, whatever the inequality symbol.

**Step 6. Answer.**

$$
(-\infty, 2) \cup \left[\tfrac72, \infty\right).
$$

**Check:** at $x = \tfrac72$ the original left side is $\frac{4.5}{1.5} = 3 \le 3$ ✓. At $x = 3$ it is $\frac{4}{1} = 4 \le 3$ ✗, which agrees with the chart.

---

### Faded Example

Solve $\dfrac{x}{x-4} \ge 2$. Fill in each blank, then open the answer.

> [!question] Complete the solution  
> **Step 1 (make one side zero).** $\dfrac{x}{x-4} - 2 \ge 0$.
>
> **Step 2 (single fraction).** $\dfrac{x - 2(x-4)}{x-4} = \dfrac{\;\_\_\_\;}{x-4} \ge 0$.
>
> **Step 3 (critical points).** Numerator zero at $x = \_\_\_$. Denominator zero (excluded) at $x = \_\_\_$.
>
> **Step 4 (test numbers).** Test $x = 0$, $x = 5$, and $x = 9$. Find the sign of the quotient on each piece: $\_\_\_,\ \_\_\_,\ \_\_\_$.
>
> **Step 5 (endpoint inclusion).** Is the numerator's zero included? Is the excluded value included? Why?
>
> **Step 6 (answer).** $\_\_\_$

> [!check]- Answer & Why  
> **Step 2.** $x - 2x + 8 = 8 - x$, so the inequality is $\dfrac{8-x}{x-4} \ge 0$.
>
> **Step 3.** Numerator zero at $x = 8$. Excluded value at $x = 4$.
>
> **Step 4.**
>
> - $x = 0$: $\frac{8}{-4} = -2$, negative.
> - $x = 5$: $\frac{3}{1} = 3$, positive.
> - $x = 9$: $\frac{-1}{5}$, negative.
>
> Signs: $-,\ +,\ -$.
>
> **Step 5.** $x = 8$ makes the quotient $0$, and $0 \ge 0$ is true, so include it. $x = 4$ makes the denominator zero, so the expression has no value there, and it is excluded.
>
> **Step 6.** $(4, 8]$.
>
> *Why this is right:* the only piece with a "+" is between $4$ and $8$. Check $x = 8$ in the original: $\frac{8}{4} = 2 \ge 2$ ✓. Check $x = 6$: $\frac{6}{2} = 3 \ge 2$ ✓. Check $x = 10$: $\frac{10}{6} \approx 1.67 \ge 2$ ✗.

---

### Boundary Conditions & Failure Modes

The procedure is reliable, but it breaks in predictable ways.

**1. The other side is not zero.** If you factor $x^2 - x \ge 6$ as $x(x-1) \ge 6$ and test the signs of $x$ and $x - 1$, you learn nothing, because a product being above $6$ is not decided by signs. Always move everything to one side first.

**2. Multiplying by an expression of unknown sign.** This is the most common mistake with fractions. If you must multiply, split into cases ($x - 2 > 0$ or $x - 2 < 0$) and reverse the direction in the negative case. Subtracting and combining into one fraction is simpler and safer.

**3. The "$x > \pm 2$" shortcut.** For $x^2 > 4$, rewrite as $(x-2)(x+2) > 0$ and use the chart. The answer is $x < -2$ or $x > 2$. The same idea shows that $x^2 < 4$ has the single-piece answer $-2 < x < 2$.

**4. Repeated factors do not flip the sign.** In $(x-1)^2(x+2)$, the factor $(x-1)^2$ is never negative. A squared factor is $\ge 0$ on both sides of its zero, so $x = 1$ is a critical point where the sign does **not** change. Still test every piece, and remember that $x = 1$ makes the whole expression $0$.

**5. No real critical points.** For $x^2 + 1 > 0$, the expression never equals zero, because $x^2 \ge 0$ means $x^2 + 1 \ge 1$. There is no sign change, so the inequality holds for **all** numbers. Likewise $x^2 + 1 < 0$ has **no** solutions. If a quadratic does not factor easily, use the quadratic formula to find its zeros, and use the discriminant to tell you when there are none.

**6. Excluded values never join the answer.** For a quotient, a zero of the denominator is excluded even when the symbol is $\ge$ or $\le$. A zero of the numerator is included only when the symbol allows equality.

**7. Mixed-up endpoint brackets.** Use square brackets for included numbers and parentheses for excluded ones, and always parentheses next to $\pm\infty$.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Solve $2x^2 \ge 5x + 3$. Show: (a) the one-sided form, (b) the factored form, (c) the critical points, (d) a sign chart with test numbers, (e) the endpoint decision, and (f) the answer in interval notation. Then verify with one number from a good piece and one from a bad piece.

> [!check]- Answer & Why  
> **(a)** $2x^2 - 5x - 3 \ge 0$.
>
> **(b)** $(2x+1)(x-3) \ge 0$.
>
> **(c)** $2x + 1 = 0$ gives $x = -\tfrac12$. $x - 3 = 0$ gives $x = 3$.
>
> **(d)**
>
> - $x = -1$: $(−1)(−4) = +4$.
> - $x = 0$: $(1)(−3) = −3$.
> - $x = 4$: $(9)(1) = +9$.
>
> Signs: $+,\ -,\ +$.
>
> **(e)** The symbol is $\ge$ and both critical points make the product $0$, so include both.
>
> **(f)** $\left(-\infty, -\tfrac12\right] \cup [3, \infty)$.
>
> **Verification.**
>
> - $x = 4$ (good piece): $2(16) = 32 \ge 5(4) + 3 = 23$ ✓.
> - $x = 0$ (bad piece): $0 \ge 3$ ✗.
>
> *Why:* the factor $2x + 1$ is positive when $x > -\tfrac12$. That follows from subtracting $1$ and dividing by the positive $2$, which does not reverse the direction. The chart is built entirely on such single-factor facts.

> [!question] Transfer (a case with a repeated factor)  
> Solve $\dfrac{(x-1)^2}{x+3} \le 0$. Pay special attention to the factor $(x-1)^2$ and to which critical points belong in the answer.

> [!check]- Answer & Why  
> **Critical points.** $x = 1$ (numerator zero) and $x = -3$ (excluded).
>
> **Signs.** $(x-1)^2 \ge 0$ always, and it equals $0$ only at $x = 1$. So the sign of the quotient comes from $x + 3$, except at $x = 1$.
>
> - $x = -4$: $\frac{25}{-1} = -25$, negative ✓.
> - $x = 0$: $\frac{1}{3}$, positive ✗.
> - $x = 2$: $\frac{1}{5}$, positive ✗.
>
> **Endpoints.**
>
> - $x = -3$ is excluded (zero denominator).
> - $x = 1$ gives $\frac{0}{4} = 0$, and $0 \le 0$ is true, so $x = 1$ is included **even though the pieces on both sides are positive**.
>
> **Answer.** $(-\infty, -3) \cup \{1\}$.
>
> *Why:* the squared factor touches zero without changing sign, so $x = 1$ is an isolated solution. A sign chart alone, without checking the critical points themselves, would miss it.

---

### Retention Anchors

**Decision triggers.**

- See $<, >, \le, \ge$ with a product or quotient? Make one side $0$.
- Variable in a denominator? Combine into one fraction. **Do not multiply** by it.
- See $x^2$ compared with a positive number? Move it over, factor as a difference of squares, and use a chart.

**The six-step skeleton.**

1. Zero on one side.
2. Factor everything.
3. List critical points (zeros of numerator, zeros of denominator).
4. Cut the line and test one number per piece.
5. Include or exclude each critical point.
6. Write the intervals, joined by "or."

**Invariants (always true).**

- A factor changes sign only at its own zero.
- Between consecutive critical points, the sign of the whole expression is constant.
- A zero of the denominator is never in the solution set.
- A squared factor never goes negative.

**Common error traps.**

| Trap | Fix |
| --- | --- |
| "$x^2 > 4$ means $x > \pm 2$" | Solve $(x-2)(x+2) > 0$; answer is $x < -2$ or $x > 2$ |
| Multiplying by $x - 2$ and keeping the direction | Subtract, combine, and use signs instead |
| Using $[\,]$ at an excluded value | Excluded values always get $(\,)$ |
| Testing only one piece | Test every piece; signs do not simply alternate when a factor is repeated |
| Forgetting an isolated zero (as in the transfer case) | Check each critical point directly in the original expression |

**Looking ahead.** In calculus, this same chart shows where a quantity is increasing or decreasing. In probability, it identifies the values for which a requirement such as "at least 0" holds. In the next chapter, you will use this squared-quantity reasoning in geometry, where the Pythagorean Theorem relates the squares of lengths.
