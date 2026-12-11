## Roots, Real Numbers, and Rational Exponents

### Advance Organizer

**Where this fits:** Earlier in this chapter you learned that $a^0 = 1$ and $a^{-n} = \frac{1}{a^n}$ for $a \neq 0$, and that exponent laws such as the power of a power, $(a^m)^n = a^{mn}$, come from counting factors. Absolute value $|x|$ is the distance of $x$ from $0$ on the number line, so it is never negative.

**The problem this unit solves:** Squaring turns $7$ into $49$. How do you undo that? And could an exponent like $\tfrac12$ mean something, so that the exponent laws keep working?

**New ideas (three):**

1. **Principal and $n$th roots**: undoing a power, and choosing one answer.
2. **Rational and irrational numbers**: which roots are fractions and which are not.
3. **Rational exponents**: writing roots as exponents.

> [!question] Entry Prediction  
> Suppose the power-of-a-power law $(a^m)^n = a^{mn}$ still works when an exponent is a fraction. Then $\left(9^{1/2}\right)^2 = 9^{\frac12 \cdot 2}$. What does that tell you about the number $9^{1/2}$? Commit to a guess before reading on.
>
> > [!check]- Answer & Why  
> > $\left(9^{1/2}\right)^2 = 9^1 = 9$, so $9^{1/2}$ must be a number whose square is $9$. Both $3$ and $-3$ square to $9$, so the law alone does not say which one. Choosing between them is the job of the *principal root* below.

### Intuition to Formalism (Concreteness Fading)

**Concrete: square tiles.** A square tile has area $49$ cm². Its side is $7$ cm, because $7^2 = 49$. A side length cannot be negative, so we say $7$, not $-7$.

A second tile has area $2$ cm². Try some squares:

| Side guess | Side squared | Compared with 2 |
| --- | --- | --- |
| $1.4$ | $1.96$ | too small |
| $1.5$ | $2.25$ | too big |
| $1.41$ | $1.9881$ | too small |
| $1.42$ | $2.0164$ | too big |

The side sits between $1.41$ and $1.42$, and you can keep narrowing it forever without landing exactly.

**Representational: one table for several powers.**

| Equation | Real numbers $b$ that work | Which one the radical symbol names |
| --- | --- | --- |
| $b^2 = 49$ | $7$ and $-7$ | $\sqrt{49} = 7$ |
| $b^3 = 8$ | $2$ only | $\sqrt[3]{8} = 2$ |
| $b^3 = -8$ | $-2$ only, since $(-2)^3 = -8$ | $\sqrt[3]{-8} = -2$ |
| $b^4 = 16$ | $2$ and $-2$ | $\sqrt[4]{16} = 2$ |
| $b^2 = -4$ | none, since a square is never negative | undefined in the real numbers |

**Abstract: the definitions.**

- An **$n$th root** of $a$ is a number $b$ with $b^n = a$.
- The **principal $n$th root**, written $\sqrt[n]{a}$, is the one root the symbol means:
  - If $n$ is **even** and $a \ge 0$, it is the **nonnegative** root.
  - If $n$ is **odd**, it is the single real root, which has the same sign as $a$. An odd power keeps the sign of its base, and larger bases give larger powers, so only one root exists.
- Vocabulary: $n$ is the **index** and $a$ is the **radicand**. For $n = 2$ we write $\sqrt{a}$ and leave off the index.

```mermaid
flowchart TD
  A["Want the nth root of a"] --> B{"Is n even?"}
  B -- yes --> C{"Is a at least 0?"}
  C -- yes --> D["Principal root: the nonnegative b with b^n = a"]
  C -- no --> E["No real root"]
  B -- no --> F["Exactly one real root, same sign as a"]
```

### Rational and Irrational Numbers

A **rational number** is a number that can be written as $\frac{a}{b}$ with $a$ and $b$ integers and $b \neq 0$. This includes:

- integers, since $5 = \frac51$;
- terminating decimals, since $0.75 = \frac{75}{100} = \frac34$ (decimals as base-ten fractions);
- repeating decimals, such as $0.333\ldots = \frac13$.

An **irrational number** is a real number on the number line that is *not* rational. Its decimal never ends and never repeats.

**Known fact (stated, not proved here):** for a whole number $a$, $\sqrt{a}$ is either a whole number or irrational. So $\sqrt{49} = 7$ is rational, while $\sqrt{2} \approx 1.41421356\ldots$ is irrational.

**Why $\sqrt2$ is not a fraction.** The method is new: assume the opposite and show it collides with something you already know.

| Line | Reason |
| --- | --- |
| Suppose $\sqrt2 = \frac pq$ in lowest terms (no common factor). | Assumption to test |
| $p^2 = 2q^2$ | Square both sides, multiply by $q^2$ |
| $p^2$ is even, so $p$ is even. | If $p$ were odd, $p^2$ would be odd (contrapositive) |
| Write $p = 2k$. Then $4k^2 = 2q^2$, so $q^2 = 2k^2$. | Substitute and divide by $2$ |
| $q^2$ is even, so $q$ is even. | Same reasoning as for $p$ |
| $p$ and $q$ share the factor $2$. | Contradicts "lowest terms" |

So no such fraction exists.

### Rational Exponents

**Goal:** give $a^{1/n}$ a meaning that keeps $(a^m)^n = a^{mn}$ true.

**Step 1.** Apply the law: $\left(a^{1/n}\right)^n = a^{\frac1n \cdot n} = a^1 = a$. So $a^{1/n}$ must be an $n$th root of $a$.

**Step 2.** Pick the principal one:

$$
a^{1/n} = \sqrt[n]{a}
$$

**Step 3.** For a numerator, use the power of a power again:

$$
a^{m/n} = \left(a^{1/n}\right)^m = \left(\sqrt[n]{a}\right)^m, \qquad a^{-m/n} = \frac{1}{a^{m/n}}
$$

**Default stated for this unit:** the base $a$ is positive. The reason is in the next section.

**Worked Example 1: evaluate $16^{3/4}$.**

1. Rewrite: $16^{3/4} = \left(16^{1/4}\right)^3$, by the definition above.
2. Take the root first: $16^{1/4} = \sqrt[4]{16} = 2$, because $2^4 = 16$. Taking the root first keeps the numbers small.
3. Raise: $2^3 = 8$.
4. Check: $8 = 2^3$, and $\left(2^3\right)^{4/3} = 2^4 = 16$ ✓.

**Worked Example 2: convert between forms.**

- $\sqrt{x} = x^{1/2}$ (index $2$ becomes denominator $2$).
- $\sqrt[3]{x^2} = \left(\sqrt[3]{x}\right)^2 = x^{2/3}$ (power on top, index on bottom).
- $\dfrac{1}{\sqrt{x}} = \dfrac{1}{x^{1/2}} = x^{-1/2}$ (a negative exponent means the reciprocal).

> [!question] Faded Example 1  
> Evaluate $27^{2/3}$. Steps 1 and 2 are done: $27^{2/3} = \left(27^{1/3}\right)^2$, and $27^{1/3} = \sqrt[3]{27} = 3$. Finish it and check.
>
> > [!check]- Answer & Why  
> > $\left(27^{1/3}\right)^2 = 3^2 = 9$. Check: $9^{3/2} = \left(9^{1/2}\right)^3 = 3^3 = 27$ ✓. Taking the root first turned the problem into small whole-number powers.

> [!question] Faded Example 2  
> Evaluate $9^{-3/2}$. Only the first line is given: $9^{-3/2} = \dfrac{1}{9^{3/2}}$. Complete the rest, with a reason for each line.
>
> > [!check]- Answer & Why  
> > $9^{3/2} = \left(9^{1/2}\right)^3 = 3^3 = 27$, so $9^{-3/2} = \dfrac{1}{27}$. The negative exponent contributes the reciprocal, the denominator $2$ contributes a square root, and the numerator $3$ contributes a cube.

### First-Principles Mechanism & Misconceptions

**Why one answer?** A radical symbol is meant to return *one* number for each input, so that expressions like $5 + \sqrt{9}$ have a single value. Mathematicians therefore fixed the convention that the even-index radical returns the nonnegative root.

> [!question] Misconception 1: Predict  
> A classmate says $\sqrt{9} = \pm 3$. Treat equality as chainable and see what follows if that were true.
>
> > [!check]- Answer & Why  
> > If $\sqrt9 = 3$ and $\sqrt9 = -3$, then chaining gives $3 = \sqrt9 = -3$, so $3 = -3$, which is false. The claim collapses. **Repair:** $\sqrt9 = 3$. The *equation* $x^2 = 9$ has two solutions, $3$ and $-3$, and we write $\pm\sqrt9$ only when we deliberately want both.

> [!question] Misconception 2: Predict  
> Is $\sqrt{x^2} = x$ for every $x$? Test $x = -5$.
>
> > [!check]- Answer & Why  
> > $\sqrt{(-5)^2} = \sqrt{25} = 5$, but $x = -5$, so the claim fails. One counterexample is enough to refute a "for all" statement.

**Repair by case analysis.** The principal square root of $x^2$ is the nonnegative number whose square is $x^2$.

- **If $x \ge 0$:** $x$ itself is nonnegative and squares to $x^2$, so $\sqrt{x^2} = x$.
- **If $x < 0$:** $-x$ is positive and $(-x)^2 = x^2$, so $\sqrt{x^2} = -x$.

This is exactly the description of the distance from zero:

$$
\sqrt{x^2} = |x|
$$

The same idea extends: $\sqrt[n]{x^n} = |x|$ when $n$ is even, but $=x$ when $n$ is odd, because $\sqrt[3]{(-2)^3} = \sqrt[3]{-8} = -2$.

**Solving $x^2 = 9$ with this.** Taking the principal root of both sides gives $|x| = 3$. The numbers at distance $3$ from zero are $3$ and $-3$, so the solution set is $\{-3, 3\}$. Check: $(-3)^2 = 9$ and $3^2 = 9$ ✓.

**Boundary: why the base must be positive.**

- Even roots of negatives do not exist in the reals, so $(-4)^{1/2}$ is undefined.
- Odd roots of negatives do exist, so $(-8)^{1/3} = -2$.
- But $\frac26 = \frac13$, and $(-8)^{2/6}$ would be a sixth root of $-8$, which does not exist, while $(-8)^{1/3}$ does. Equivalent fractions would give different results, so the exponent rules are only safe for positive bases.

### Contrasting Cases

| Expression | Value | Real? | Rational? | Why |
| --- | --- | --- | --- | --- |
| $\sqrt{49}$ | $7$ | yes | yes | $7^2 = 49$, nonnegative root |
| $\sqrt{2}$ | $\approx 1.414$ | yes | **no** | not a whole number, so irrational |
| $\sqrt[3]{-27}$ | $-3$ | yes | yes | odd index, one real root with the sign of $a$ |
| $25^{1/2}$ | $5$ | yes | yes | same as $\sqrt{25}$ |
| $\sqrt{-25}$ | none | **no** | n/a | no real number squares to a negative |
| $\sqrt{25} = \pm5$ | (false) | n/a | n/a | the symbol returns one value, $5$ |

**What differs:** whole-number answers are rational, non-whole answers from whole radicands are irrational, even index with a negative radicand has no real value, and a radical symbol never means "both roots."

### Exit Check (Unassisted Production)

> [!question] Mechanism Recall  
> Explain in a sentence why $\sqrt{x^2}$ is not always $x$. Then evaluate $\sqrt{x^2}$ for $x = -7$ and for $x = 4$.
>
> > [!check]- Answer & Why  
> > The principal root is never negative, but $x$ can be. $\sqrt{x^2} = |x|$, so for $x = -7$ it is $7$ and for $x = 4$ it is $4$.

> [!question] Discrimination  
> For each, decide whether it is a real number and give its value if so: (a) $\sqrt[3]{-64}$ (b) $\sqrt{-64}$ (c) $64^{1/6}$
>
> > [!check]- Answer & Why  
> > (a) $-4$, since $(-4)^3 = -64$ and an odd index allows a negative radicand. (b) Not a real number: an even index with a negative radicand. (c) $2$, since $64^{1/6} = \sqrt[6]{64}$ and $2^6 = 64$.

> [!question] Novel Transfer  
> A square garden has area $50$ m². (a) Write its side length as a radical and as an exponent. (b) Between which two whole numbers does it lie? (c) Is it rational? Also evaluate $32^{-3/5}$.
>
> > [!check]- Answer & Why  
> > (a) Side $= \sqrt{50} = 50^{1/2}$. (b) $7^2 = 49 < 50 < 64 = 8^2$, so it lies between $7$ and $8$ (about $7.07$). (c) $50$ is not the square of a whole number, so $\sqrt{50}$ is irrational. For the last part: $32^{-3/5} = \dfrac{1}{32^{3/5}} = \dfrac{1}{\left(\sqrt[5]{32}\right)^3} = \dfrac{1}{2^3} = \dfrac18$, which is rational.

> [!question] Spiral Link  
> (a) Using the product law from counting factors, $a^m \cdot a^n = a^{m+n}$, show that $9^{1/2} \cdot 9^{1/2} = 9$, and say which of $3$ and $-3$ equals $9^{1/2}$. (b) Solve $x^2 = 49$ using $\sqrt{x^2} = |x|$ and distance from zero, then verify by substitution.
>
> > [!check]- Answer & Why  
> > (a) $9^{1/2} \cdot 9^{1/2} = 9^{\frac12 + \frac12} = 9^1 = 9$, so $9^{1/2}$ is a square root of $9$. By the principal convention it is $3$. (b) Taking principal roots gives $|x| = 7$. The points at distance $7$ from zero are $7$ and $-7$, so the solution set is $\{-7, 7\}$. Check: $7^2 = 49$ and $(-7)^2 = 49$ ✓.

### Retention Anchors

- **Primitives:** $n$th root means $b^n = a$. The principal root is the nonnegative one for even $n$, and the single real one for odd $n$. $\sqrt[n]{a} = a^{1/n}$ and $a^{m/n} = \left(\sqrt[n]{a}\right)^m$ for $a > 0$.
- **Causal edges:** power of a power forces $\left(a^{1/n}\right)^n = a$, so $a^{1/n}$ is an $n$th root. A function-like symbol needs one output, so the principal root is nonnegative. $x^2 = |x|^2$, so $\sqrt{x^2} = |x|$.
- **Rational vs. irrational:** fractions, terminating decimals, and repeating decimals are rational. $\sqrt{a}$ for a whole number $a$ is a whole number or irrational.
- **Refuted:** $\sqrt{9} = \pm3$ is false (chaining gives $3 = -3$). $\sqrt{x^2} = x$ for all $x$ is false (counterexample $x = -5$).
- **Boundary:** even roots of negatives have no real value, and rational exponents are used here only with positive bases.

**Next Steps:** In the next unit (ch06.it04, Simplifying Radicals in Exponents and Radicals), you will practice rewriting radical expressions in simpler exponent form, building on the conversions here.
