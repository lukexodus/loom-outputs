## Simplifying Radicals

### Advance Organizer

**Goal.** By the end you will be able to rewrite a square root or cube root in its simplest form. You will also be able to remove a root from a denominator, and explain why a root can be split across a product but never across a sum.

**Words to pre-train.**

- A **radical** is any expression built with a root sign, such as $\sqrt{72}$.
- The **radicand** is the number under the root sign. In $\sqrt{72}$ it is $72$.
- A **perfect square** is a whole number that is a whole number multiplied by itself: $1, 4, 9, 16, 25, 36, 49, \dots$
- A **perfect cube** is a whole number multiplied by itself three times: $1, 8, 27, 64, 125, \dots$
- **Simplest form** means no perfect-power factor remains inside the radicand and no radical remains in the denominator.

**Refreshers.** $\sqrt{a}$ is the nonnegative number whose square is $a$. A prime factorization writes a whole number as a product of primes. Multiplying a fraction by a form of $1$, such as $\frac{3}{3}$, does not change its value.

**Convention for this unit.** All radicands are nonnegative numbers, and letters like $a$ and $b$ stand for fixed nonnegative numbers.

**Use this procedure when:**

- a radicand has a repeated prime factor, as in $\sqrt{72}$ or $\sqrt[3]{54}$;
- a root appears in a denominator, as in $\frac{6}{\sqrt{3}}$.

---

> [!question] Entry Prediction  
> A student writes $\sqrt{9+16} = \sqrt{9}+\sqrt{16} = 3+4 = 7$.
>
> 1. Without any new rules, what does $\sqrt{9+16}$ equal if you add first?
> 2. Predict whether $\sqrt{9\cdot 16}$ equals $\sqrt{9}\cdot\sqrt{16}$. Then say what that suggests about where splitting a root is safe.
>
> > [!check]- Answer & Why
> >
> > 1. Adding first gives $\sqrt{25}=5$, not $7$. One counterexample is enough to show that "a root of a sum is the sum of the roots" is false.
> > 2. $\sqrt{9\cdot16}=\sqrt{144}=12$ and $\sqrt{9}\cdot\sqrt{16}=3\cdot4=12$, so the product does split. The naive step fails across $+$ but works across $\times$. The rest of this unit explains why.

---

### Conceptual Why + Worked Example

#### Why a root splits across a product

Recall that $\sqrt{a}=a^{1/2}$ and that the power of a product law says $(ab)^{n}=a^{n}b^{n}$. Putting these together:

$$
\sqrt{ab}=(ab)^{1/2}=a^{1/2}\,b^{1/2}=\sqrt{a}\cdot\sqrt{b}.
$$

The same argument works for quotients, because the power of a quotient law gives:

$$
\sqrt{\tfrac{a}{b}}=\frac{\sqrt{a}}{\sqrt{b}}\quad(b\neq 0),\qquad\text{and for any index } n:\ \sqrt[n]{ab}=\sqrt[n]{a}\,\sqrt[n]{b}.
$$

A direct check agrees. $\sqrt{a}\cdot\sqrt{b}$ is nonnegative, and squaring it gives $a\cdot b$. The only nonnegative number whose square is $ab$ is $\sqrt{ab}$, so the two are equal.

#### Why no such law exists for a sum

The exponent law is about *products raised to a power*. No law turns $(a+b)^{1/2}$ into $a^{1/2}+b^{1/2}$. Squaring shows the failure: $(\sqrt a+\sqrt b)^2$ would have to equal $a+b$ for the split to be valid. Using $9$ and $16$, $(3+4)^2=49$, not $25$.

| Expression | Splits? | Evidence |
| --- | --- | --- |
| $\sqrt{a\cdot b}$ | Yes | $\sqrt{9\cdot16}=12=3\cdot4$ |
| $\sqrt{a/b}$ | Yes | $\sqrt{36/4}=3=6/2$ |
| $\sqrt{a+b}$ | **No** | $\sqrt{9+16}=5\neq7$ |
| $\sqrt{a-b}$ | **No** | $\sqrt{25-9}=4\neq5-3$ |

---

#### The simplification procedure

```mermaid
flowchart TD
    A["Radical to simplify"] --> B{"Sum or difference under the root?"}
    B -- "Yes" --> C["Evaluate inside first. Never split across + or -"]
    C --> D
    B -- "No" --> D["Prime-factor the radicand"]
    D --> E["Group n equal primes for an nth root"]
    E --> F["Each full group exits as one factor. Leftovers stay inside"]
    F --> G{"Radical in the denominator?"}
    G -- "Yes" --> H["Multiply top and bottom by that radical: multiplying by 1"]
    H --> I["Reduce by a common factor"]
    G -- "No" --> J["Simplest form"]
    I --> J
```

#### Worked Example 1: Extract a perfect square from $\sqrt{72}$

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $72 = 2\cdot2\cdot2\cdot3\cdot3$ | Prime factorization exposes repeated factors. |
| 2 | $72=(2\cdot2)\cdot(3\cdot3)\cdot2 = 36\cdot 2$ | For a square root, each pair of equal primes forms a perfect square. $2\cdot2\cdot3\cdot3=36$. |
| 3 | $\sqrt{72}=\sqrt{36\cdot2}=\sqrt{36}\cdot\sqrt{2}$ | The product law splits the root across the product. |
| 4 | $=6\sqrt{2}$ | $\sqrt{36}=6$. The unpaired $2$ has no partner, so it stays inside. |

**Check:** $\sqrt{72}\approx 8.485$ and $6\sqrt2\approx6(1.414)=8.485$. ✓

#### Worked Example 2: A cube root, $\sqrt[3]{54}$

For an index of $3$ you need *triples* of equal primes, because $\sqrt[3]{p\cdot p\cdot p}=p$.

$54=2\cdot3\cdot3\cdot3=27\cdot2$, so $\sqrt[3]{54}=\sqrt[3]{27}\cdot\sqrt[3]{2}=3\sqrt[3]{2}$.

The rule is that the index tells you the group size.

#### Worked Example 3: A quotient, $\sqrt{\tfrac{50}{9}}$

$\sqrt{\tfrac{50}{9}}=\dfrac{\sqrt{50}}{\sqrt{9}}$ (quotient law). Then $\sqrt{50}=\sqrt{25\cdot2}=5\sqrt2$ and $\sqrt9=3$, so the result is $\dfrac{5\sqrt{2}}{3}$.

---

#### Rationalizing a denominator

**Rationalizing** means rewriting a fraction so its denominator is a rational number (a ratio of whole numbers) instead of a root like $\sqrt2$. It matters because $\sqrt2$ is irrational, and dividing by an endless non-repeating decimal is awkward by hand and hard to compare or combine with other numbers.

The key fact is $\sqrt{a}\cdot\sqrt{a}=a$, which is a rational number when $a$ is a whole number. Multiplying by a form of $1$ leaves the value unchanged (equivalent fractions as multiplication by $1$), so choose the form of $1$ that turns the denominator into $a$.

**Worked Example 4: $\dfrac{6}{\sqrt{3}}$**

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $\dfrac{6}{\sqrt3}=\dfrac{6}{\sqrt3}\cdot\dfrac{\sqrt3}{\sqrt3}$ | $\dfrac{\sqrt3}{\sqrt3}=1$, so the value is unchanged. |
| 2 | $=\dfrac{6\sqrt3}{\sqrt3\cdot\sqrt3}=\dfrac{6\sqrt3}{3}$ | $\sqrt3\cdot\sqrt3=3$, which is rational. |
| 3 | $=2\sqrt3$ | $6$ and $3$ share the common factor $3$. Reduce. |

**Worked Example 5: simplify first, then rationalize, $\dfrac{10}{\sqrt8}$**

1. $\sqrt8=\sqrt{4\cdot2}=2\sqrt2$, so $\dfrac{10}{\sqrt8}=\dfrac{10}{2\sqrt2}=\dfrac{5}{\sqrt2}$. Here $10$ and $2$ share the common factor $2$.
2. Multiply by $\dfrac{\sqrt2}{\sqrt2}$: $\dfrac{5\sqrt2}{\sqrt2\cdot\sqrt2}=\dfrac{5\sqrt2}{2}$.

Simplifying first keeps the numbers small. Multiplying $\frac{10}{\sqrt8}$ by $\frac{\sqrt8}{\sqrt8}$ also works, but it forces extra reduction afterward.

---

### Faded Example

> [!question] Faded Example A: Simplify $\sqrt{180}$  
> Fill in each blank.
>
> 1. $180 = 2\cdot2\cdot3\cdot3\cdot\underline{\ ?\ }$
> 2. Pairs: $(2\cdot2)=\underline{\ ?\ }$ and $(3\cdot3)=\underline{\ ?\ }$, so $180=\underline{\ ?\ }\cdot 5$.
> 3. $\sqrt{180}=\sqrt{\underline{\ ?\ }}\cdot\sqrt{5}=\underline{\ ?\ }\sqrt5$
>
> > [!check]- Answer & Why
> >
> > 1. The last prime is $5$, since $4\cdot9=36$ and $36\cdot5=180$.
> > 2. $4$ and $9$, so $180=36\cdot5$. The pairs combine to a single perfect square, $36$.
> > 3. $\sqrt{180}=\sqrt{36}\cdot\sqrt5=6\sqrt5$. The $5$ has no partner, so it stays under the root.
> >
> > **Check:** $\sqrt{180}\approx13.416$ and $6\sqrt5\approx6(2.236)=13.416$. ✓

> [!question] Faded Example B: Simplify $\dfrac{9}{\sqrt{12}}$
>
> 1. $\sqrt{12}=\sqrt{4\cdot3}=\underline{\ ?\ }\sqrt3$, so the fraction is $\dfrac{9}{\underline{\ ?\ }\sqrt3}$.
> 2. Multiply top and bottom by $\underline{\ ?\ }$ to make the denominator rational: $\dfrac{9\cdot\underline{\ ?\ }}{2\sqrt3\cdot\underline{\ ?\ }}=\dfrac{9\sqrt3}{\underline{\ ?\ }}$.
> 3. Reduce by the common factor $\underline{\ ?\ }$ to finish.
>
> > [!check]- Answer & Why
> >
> > 1. $\sqrt{12}=2\sqrt3$, so the fraction is $\dfrac{9}{2\sqrt3}$.
> > 2. Multiply by $\dfrac{\sqrt3}{\sqrt3}$. The denominator becomes $2\sqrt3\cdot\sqrt3=2\cdot3=6$, giving $\dfrac{9\sqrt3}{6}$. Only the radical needs to be cleared, so the whole-number factor $2$ stays as it is.
> > 3. $9$ and $6$ share the common factor $3$, so the result is $\dfrac{3\sqrt3}{2}$.
> >
> > **Check:** $9/\sqrt{12}\approx9/3.464=2.598$ and $3(1.732)/2=2.598$. ✓

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Correct move |
| --- | --- | --- |
| $\sqrt{9+16}$ or $\sqrt{25-9}$ | Splitting across $+$ or $-$ gives a wrong value. | Evaluate inside first: $\sqrt{25}=5$. |
| Expressions like $\sqrt{a^2+b^2}$ with no further structure | Nothing inside can be extracted. | Leave it as it stands. |
| $\sqrt{2\cdot4}$ read as "$\sqrt{8}=4$" | A factor is not a pair. The square root needs $4=2\cdot2$ to come out as $2$. | $\sqrt{8}=\sqrt{4\cdot2}=2\sqrt2$. |
| Stopping at $\sqrt{72}=2\sqrt{18}$ | $18=9\cdot2$ still has a square factor. | Keep extracting, or start with the *largest* perfect square, $36$. |
| $\sqrt{30}=\sqrt{2\cdot3\cdot5}$ | No repeated prime. | It is already simplest. Do not force a change. |
| Negative radicands in $\sqrt{ab}=\sqrt a\sqrt b$ | The law is only proven here for $a,b\ge0$. | Stay with nonnegative radicands. |
| A denominator like $1+\sqrt2$ (a sum with a root) | Multiplying by $\frac{\sqrt2}{\sqrt2}$ does not remove the radical. | This needs a different technique, outside this unit. Here, denominators have a single radical term. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check  
> **Unassisted problem.** Write each in simplest form:  
> (a) $\sqrt{\tfrac{48}{25}}$ (b) $\dfrac{15}{\sqrt{20}}$
>
> **Transfer.**  
> (c) Is $\sqrt{100-36}=\sqrt{100}-\sqrt{36}$? Evaluate both sides and explain.  
> (d) Simplify $\sqrt[3]{250}$.  
> (e) Find $\sqrt{2}\cdot\sqrt{8}$ without a calculator and say what kind of number it is.
>
> > [!check]- Answer & Why  
> > **(a)** $\sqrt{\tfrac{48}{25}}=\dfrac{\sqrt{48}}{\sqrt{25}}=\dfrac{\sqrt{16\cdot3}}{5}=\dfrac{4\sqrt3}{5}$. The quotient law lets you root the top and bottom separately, and $48=16\cdot3$ contains the perfect square $16$.
> >
> > **(b)** $\sqrt{20}=\sqrt{4\cdot5}=2\sqrt5$, so $\dfrac{15}{2\sqrt5}$. Multiply by $\dfrac{\sqrt5}{\sqrt5}$ to get $\dfrac{15\sqrt5}{2\cdot5}=\dfrac{15\sqrt5}{10}$. Reduce by the common factor $5$ to get $\dfrac{3\sqrt5}{2}$.  
> > Check: $15/\sqrt{20}\approx3.354$ and $3(2.236)/2=3.354$. ✓
> >
> > **(c)** No. The left side is $\sqrt{64}=8$, and the right side is $10-6=4$. A root does not split across a difference, since the splitting law comes from the *product* law for exponents.
> >
> > **(d)** $250=2\cdot5\cdot5\cdot5=125\cdot2$. The triple of $5$s exits as one $5$, so $\sqrt[3]{250}=\sqrt[3]{125}\cdot\sqrt[3]{2}=5\sqrt[3]{2}$. The index $3$ means the group size is $3$.
> >
> > **(e)** $\sqrt2\cdot\sqrt8=\sqrt{16}=4$. The product law works in reverse. Two irrational numbers can multiply to a rational one, which is the same fact that makes rationalizing work.

---

### Retention Anchors

**Decision triggers**

| If you see... | Do this |
| --- | --- |
| A radicand that is a product or has repeated primes | Prime-factor it and extract groups of size $n$. |
| A fraction under a root | Split into top root over bottom root. |
| A sum or difference under a root | Evaluate inside first. Do not split. |
| A single radical in a denominator | Multiply top and bottom by that radical, then reduce. |
| A big radicand | Look for the largest perfect-power factor, or factor fully into primes. |

**Invariants**

- $\sqrt[n]{ab}=\sqrt[n]{a}\sqrt[n]{b}$ and $\sqrt[n]{a/b}=\sqrt[n]{a}/\sqrt[n]{b}$ for nonnegative $a,b$ and $b\neq0$. Both come from the power of a product or quotient law.
- Multiplying by $\frac{\sqrt a}{\sqrt a}=1$ never changes the value. Every rewrite can be checked with a decimal estimate.
- The index $n$ equals the group size of equal primes needed to leave the root.

**Error traps**

- Splitting across $+$ or $-$. The check $\sqrt{9+16}=5\neq7$ refutes it.
- Treating a factor as a pair, so that $\sqrt8$ is taken to be $4$.
- Stopping before the radicand has no perfect-power factors left.
- Multiplying only the denominator, and forgetting the numerator, when rationalizing.

**Spiral links.** Prime factorization and greatest common factor (ch00.it04) decide which pairs exit the root. Equivalent fractions as multiplication by $1$ and reducing by a common factor (ch00.it05) are the whole mechanism of rationalizing.
