## Simplifying Rational Expressions

### Advance Organizer

**Where this fits.** Chapter 7 gave you factoring and the zero product property. Chapter 0 gave you fractions as single numbers that can be reduced. This unit combines them.

A **rational expression** is a fraction whose top (the *numerator*) and bottom (the *denominator*) are polynomials, meaning sums of terms like $3x^2$, $-5x$, and $7$. Two examples are $\frac{x^2-9}{x^2-x-6}$ and $\frac{4}{x+1}$. The word "rational" comes from "ratio."

**The problem it solves.** A rational expression can hide a much shorter form of itself. Shortening it is only honest if you also keep track of which values of $x$ the original could never accept. Calculus later asks what happens to a fraction as $x$ gets close to a value that breaks it, so you need to see those values clearly now.

**Two refreshers.**

- *The Zero Product Property (ch07.it05):* a product equals $0$ only when at least one factor equals $0$. This is how we find where a factored denominator breaks.
- *Fractions as Numbers (ch00.it05):* a fraction is one number, and dividing top and bottom by the same nonzero number leaves it unchanged. That is how $\frac{6}{10}$ becomes $\frac{3}{5}$.

**Four new ideas:** (1) the name *rational expression*, (2) **excluded values**, (3) **cancelling factors, never terms**, and (4) the fact that restrictions survive simplification.

> [!question] Entry Prediction  
> Compare $\frac{x^2-4}{x-2}$ with $x+2$. Before reading on, commit to two predictions. (a) Will they give the same number for $x=0,1,3,4$? (b) What happens to each at $x=2$?
>
> > [!check]- Answer & Why  
> > (a) Yes. For example, at $x=3$ the left side is $\frac{5}{1}=5$ and the right side is $5$. The top factors as $x^2-4=(x-2)(x+2)$, so for any $x$ other than $2$ the shared piece $x-2$ divides out.
> >
> > (b) The right side gives $4$. The left side gives $\frac{0}{0}$, which is not a number. If $\frac{0}{0}=q$, then $0\cdot q=0$ would have to hold, and it holds for every $q$, so no single answer exists. The two expressions agree everywhere except $x=2$. That one-value gap is the subject of this unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a story and plain numbers)

Share 12 cookies equally among $x-2$ friends. Each friend gets $\frac{12}{x-2}$ cookies.

- If $x=5$, there are 3 friends and each gets 4.
- If $x=2$, there are 0 friends. Nobody can receive a share, so the question has no answer.

So $x=2$ is an **excluded value**: a value of the variable that makes the denominator $0$, which means the expression is not a number there.

Now use plain numbers to see what may be cancelled:

$$
\frac{2\cdot 7}{2\cdot 5}=\frac{7}{5}\qquad\text{but}\qquad \frac{2+7}{2+5}=\frac{9}{7}\neq\frac{7}{5}.
$$

In the first fraction the $2$ *multiplies* the whole top and the whole bottom, so dividing both by $2$ is safe. In the second fraction the $2$ is only *added* inside each part, so removing it changes the value.

#### Stage 2: Representational (a table of values)

Compare $\frac{x^2-4}{x-2}$ and $x+2$ value by value:

| $x$ | $\frac{x^2-4}{x-2}$ | $x+2$ |
| --- | --- | --- |
| $0$ | $\frac{-4}{-2}=2$ | $2$ |
| $1$ | $\frac{-3}{-1}=3$ | $3$ |
| $3$ | $\frac{5}{1}=5$ | $5$ |
| $4$ | $\frac{12}{2}=6$ | $6$ |
| $2$ | $\frac{0}{0}$: **not a number** | $4$ |

The columns match everywhere except the single row where the original breaks. The shorter form is correct *only on the allowed values*.

#### Stage 3: Abstract (the rule)

**Cancelling a common factor.** Let $A$, $B$, $C$ stand for expressions in $x$. For every value of $x$ with $B\cdot C\neq 0$:

$$
\frac{A\cdot C}{B\cdot C}=\frac{A}{B}.
$$

**Why it is valid.** Pick any allowed value of $x$. Then $A$, $B$, $C$ are just numbers, and this is the numeric rule you already know: divide top and bottom by the same nonzero number. By the zero product property, $B\cdot C\neq 0$ means $B\neq0$ *and* $C\neq0$. "Cancelling" is therefore short for "dividing the whole top and the whole bottom by a nonzero factor." It is not crossing things out.

**Convention used here:** the excluded values are written beside the final answer as "for $x\neq\dots$".

```mermaid
flowchart TD
  S["Start: one rational expression"] --> F["1. Factor top and bottom completely"]
  F --> E["2. Set each bottom factor equal to 0 and solve: list the excluded values"]
  E --> C["3. Divide out each factor that multiplies the whole top AND the whole bottom"]
  C --> R["4. Write the result with its excluded values beside it"]
  E -. "carried forward unchanged" .-> R
```

Step 2 comes *before* step 3 on purpose. Once a factor is cancelled, the evidence that it ever restricted $x$ is no longer visible, so we record the restrictions first.

#### Worked Example 1

Simplify $\dfrac{x^2-9}{x^2-x-6}$.

| Line | Reason |
| --- | --- |
| $\dfrac{x^2-9}{x^2-x-6}=\dfrac{(x-3)(x+3)}{(x-3)(x+2)}$ | Top: difference of squares. Bottom: sum-product pattern, since $-3$ and $2$ multiply to $-6$ and add to $-1$. |
| $(x-3)(x+2)=0\ \Rightarrow\ x=3\ \text{or}\ x=-2$ | Excluded values come from the *original* denominator, found with the zero product property. |
| $=\dfrac{x+3}{x+2}$ | Divide top and bottom by $x-3$. This is legal because we are only working with $x\neq3$. |
| **Answer:** $\dfrac{x+3}{x+2}$, for $x\neq3,\ x\neq-2$ | The restrictions travel with the answer. |

**Check at $x=4$:** the original gives $\frac{7}{6}$ and the answer gives $\frac{7}{6}$. ✓

**Check at $x=3$:** the original gives $\frac{0}{0}$, which is undefined. The simplified form gives $\frac{6}{5}$, a perfectly good number. They disagree at $3$, which is why "$x\neq3$" must be written down.

**Notice:** $x=-3$ makes the *numerator* $0$, but it is not excluded. The original gives $\frac{0}{6}=0$, which is fine. Only the denominator can break an expression.

#### Worked Example 2 (the variable disappears)

Simplify $\dfrac{4x+12}{6x+18}$.

| Line | Reason |
| --- | --- |
| $\dfrac{4x+12}{6x+18}=\dfrac{4(x+3)}{6(x+3)}$ | Factor out the common factor in each part. |
| $6(x+3)=0\ \Rightarrow\ x+3=0\ \Rightarrow\ x=-3$ | The $6$ can never be $0$, so only $x+3$ can break the denominator. |
| $=\dfrac{4}{6}=\dfrac{2}{3}$ | Divide by $x+3$, then reduce the numbers by $2$. |
| **Answer:** $\dfrac{2}{3}$, for $x\neq-3$ |  |

The $x$ is gone from the answer, but the restriction is not. At $x=-3$ the original is $\frac{0}{0}$. The answer $\frac{2}{3}$ would otherwise suggest it is fine.

---

### First-Principles Mechanism & Misconceptions

**Why the restriction survives (the causal chain).**

1. The original expression is the thing being simplified, so it sets the rules.
2. If a value makes its denominator $0$, the original is not a number there (division by zero is undefined).
3. Cancelling a factor $C$ is dividing top and bottom by $C$. That division is only legal when $C\neq 0$, so the equality "original $=$ simplified" is only claimed where $C\neq0$.
4. The simplified form often *is* defined at those values. It has simply forgotten why they were off limits. The restriction must therefore be written beside it.

**Boundary conditions.**

- Only the *denominator* creates excluded values. Zeros of the numerator are fine.
- A constant denominator, such as $5$, never creates an excluded value.
- If a factor appears twice, such as $(x-2)^2$, one cancellation leaves one copy behind. The value still stays excluded.

#### Misconception 1: "$\frac{x+3}{3}=x$"

> [!question] Predict  
> A student cancels the $3$s in $\frac{x+3}{3}$ and writes $x$. Test the claim at $x=3$ and at $x=0$. Does it hold?
>
> > [!check]- Refute & Why  
> > At $x=3$: $\frac{3+3}{3}=2$, but the claim says $3$. At $x=0$: $\frac{0+3}{3}=1$, but the claim says $0$. One counterexample is enough to kill a "for all $x$" claim, and here there are two. The mistake is that this $3$ is not a factor of the numerator. It is one *term* of a sum, so dividing only that term is not the same as dividing the whole top.

**Repair.** Read the structure with an expression tree. The last operation in the numerator names it, and that decides what the $3$ is.

```mermaid
flowchart TD
  subgraph L["Numerator x + 3 : a SUM"]
    D1["divide"] --> N1["+  (whole numerator)"]
    D1 --> K1["3  (denominator)"]
    N1 --> X1["x  (a term)"]
    N1 --> T1["3  (a term)"]
  end
  subgraph R["Numerator 3(x + 3) : a PRODUCT"]
    D2["divide"] --> N2["x  (whole numerator)"]
    D2 --> K2["3  (denominator)"]
    N2 --> F1["3  (a factor)"]
    N2 --> F2["x + 3  (a factor)"]
  end
```

On the left the $3$ hangs below a plus sign, so it is a term and cannot be cancelled. On the right the $3$ hangs below a times sign, so it is a factor of the whole numerator and can cancel. The honest rewrite of the left side is $\frac{x+3}{3}=\frac{x}{3}+1$, because $x+3$ copies of $\frac13$ are $x$ copies plus $3$ copies. It is not "$x$".

#### Misconception 2: "A cancelled factor no longer restricts $x$"

> [!question] Predict  
> After Worked Example 1 we have $\frac{x^2-9}{x^2-x-6}=\frac{x+3}{x+2}$. A student says "the $x-3$ is gone, so $x=3$ is now allowed." Evaluate both sides at $x=3$. Are they equal?
>
> > [!check]- Refute & Why  
> > The left side is $\frac{9-9}{9-3-6}=\frac{0}{0}$, which is not a number. The right side is $\frac{6}{5}$. A non-number cannot equal $\frac65$, so the two sides are not equal at $x=3$. Cancelling does not erase the restriction. It only hides it, because the shorter formula no longer shows the zero.

**Repair.** List excluded values from the original denominator first, and attach them to the answer. Think of the shorter formula as a copy that no longer carries the warning label.

---

### Contrasting Cases

| Expression | What multiplies the whole top *and* whole bottom? | Result | Why |
| --- | --- | --- | --- |
| $\dfrac{6x}{9x^2}$ | $3x$, since $6x=3x\cdot 2$ and $9x^2=3x\cdot 3x$ | $\dfrac{2}{3x}$, for $x\neq0$ | A product on both sides, so the shared piece divides out. |
| $\dfrac{(x+2)(x-1)}{(x-1)(x+4)}$ | $x-1$ | $\dfrac{x+2}{x+4}$, for $x\neq1,\ x\neq-4$ | A whole bracket can be a factor, and $x=1$ stays excluded. |
| $\dfrac{x-5}{5-x}$ | $x-5$, since $5-x=(-1)(x-5)$ | $-1$, for $x\neq5$ | Multiplying by $-1$ flips every sign. The variable vanishes, but the restriction stays. |
| **Non-example:** $\dfrac{x+2}{x+4}$ | Nothing. Top and bottom are sums, and the $x$'s are terms. | Already simplest | "Cancelling" $x$ to get $\frac{2}{4}$ fails at $x=1$: the original gives $\frac{3}{5}$, not $\frac12$. |

**What stays the same across the first three:** the cancelled piece is a factor of the *entire* numerator and the *entire* denominator. **What breaks in the non-example:** the pieces are terms inside sums, so no whole-numerator factor is shared.

#### Faded Example 1 (steps 1 and 2 shown)

Simplify $\dfrac{x^2+5x}{x^2-25}$.

Step 1 (given): $\dfrac{x(x+5)}{(x-5)(x+5)}$, using the common factor $x$ on top and a difference of squares on the bottom.

> [!question] Your steps  
> Step 2: find the excluded values. Step 3: cancel. Step 4: write the answer with restrictions. Then say why $x=-5$ is still excluded even though $x+5$ was cancelled.
>
> > [!check]- Answer & Why  
> > Excluded: $(x-5)(x+5)=0$ gives $x=5$ or $x=-5$. Cancelling $x+5$ leaves $\frac{x}{x-5}$, for $x\neq5,\ x\neq-5$.
> >
> > At $x=-5$ the original is $\frac{25-25}{25-25}=\frac00$, which is undefined, while $\frac{x}{x-5}$ gives $\frac{-5}{-10}=\frac12$. The two forms disagree there, so the restriction must stay. Note that $x=0$ makes the top $0$ but is *not* excluded, because the original gives $\frac{0}{-25}=0$.

#### Faded Example 2 (only a hint given)

Simplify $\dfrac{2x^2-8}{x^2-4x+4}$. Hint: take the common factor $2$ out of the top first.

> [!question] Your steps  
> Factor both parts completely, list excluded values, cancel, and write the answer. How many copies of $x-2$ can you cancel?
>
> > [!check]- Answer & Why  
> > Top: $2x^2-8=2(x^2-4)=2(x-2)(x+2)$. Bottom: $x^2-4x+4=(x-2)(x-2)$, since $-2$ and $-2$ multiply to $4$ and add to $-4$. Excluded: $x-2=0$, so $x=2$.
> >
> > The factor $x-2$ appears twice below and once above, so only **one** copy cancels. The result is $\frac{2(x+2)}{x-2}$, for $x\neq2$. Check at $x=0$: the original is $\frac{-8}{4}=-2$ and the answer is $\frac{2\cdot2}{-2}=-2$. ✓ One copy of $x-2$ remains in the denominator, so $2$ remains excluded in the answer as well.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why $x\neq3$ must still be written after simplifying $\frac{(x-3)(x+3)}{(x-3)(x+2)}$ to $\frac{x+3}{x+2}$.
>
> > [!check]- Answer & Why  
> > Cancelling $x-3$ means dividing the whole top and bottom by $x-3$, which is only legal when $x-3\neq0$. At $x=3$ the original denominator is $0$, so the original is not a number there. The simplified formula does not show that. It gives $\frac65$ at $x=3$, so it would wrongly suggest the two agree. The restriction records where the equality is actually claimed.

> [!question] 2. Discrimination  
> For each, say whether the cancellation is legitimate. If it is, give the excluded values. If not, give a counterexample.  
> (a) $\frac{x+5}{5}\to x$ (b) $\frac{x^2+3x}{x}\to x+3$ (c) $\frac{x+2}{x+4}\to\frac{2}{4}$ (d) $\frac{x^2-1}{x-1}\to x+1$
>
> > [!check]- Answer & Why  
> > (a) **Not legitimate.** The $5$ is a term in a sum. At $x=0$ the original is $\frac55=1$, not $0$.  
> > (b) **Legitimate after factoring.** $x^2+3x=x(x+3)$, so the $x$ is a factor of the whole top. Excluded: $x\neq0$.  
> > (c) **Not legitimate.** The $x$'s are terms. At $x=1$ the original is $\frac35$, not $\frac24$.  
> > (d) **Legitimate.** $x^2-1=(x-1)(x+1)$. Excluded: $x\neq1$.

> [!question] 3. Novel transfer  
> Simplify $\dfrac{x^2-2x-15}{x^2+3x}$ and state all excluded values. Then say whether $x=5$ is excluded, and why or why not.
>
> > [!check]- Answer & Why  
> > Top: $-5$ and $3$ multiply to $-15$ and add to $-2$, so the top is $(x-5)(x+3)$. Bottom: $x(x+3)$. Excluded: $x(x+3)=0$ gives $x=0$ or $x=-3$. Cancelling $x+3$ gives $\frac{x-5}{x}$, for $x\neq0,\ x\neq-3$.
> >
> > Check at $x=1$: the original is $\frac{-16}{4}=-4$ and the answer is $\frac{-4}{1}=-4$. ✓
> >
> > $x=5$ is **not** excluded. It makes the *top* $0$, and the original gives $\frac{0}{40}=0$, a fine number. Only denominator zeros are excluded.

> [!question] 4. Spiral link (fractions as numbers and expression trees)  
> The number fraction $\frac{2+7}{2+5}$ equals $\frac97$. (i) In its expression tree, what is the last operation on the top, so what role do the $2$s play? (ii) Rewrite $\frac{2x+14}{2x+10}$ so the $2$ *is* a factor, simplify it, and state any excluded value.
>
> > [!check]- Answer & Why  
> > (i) The last operation on top is addition, so each $2$ is a **term** hanging below a plus sign. A fraction is one number, $\frac97$, and removing the $2$s gives $\frac75\neq\frac97$. They cannot cancel.
> >
> > (ii) $\frac{2x+14}{2x+10}=\frac{2(x+7)}{2(x+5)}$. Now the $2$ multiplies the whole top and the whole bottom, so it is a factor. Excluded: $x+5=0$ gives $x=-5$. The result is $\frac{x+7}{x+5}$, for $x\neq-5$. Check at $x=1$: the original is $\frac{16}{12}=\frac43$ and the answer is $\frac86=\frac43$. ✓

---

### Retention Anchors

**Lean primitives**

- **Rational expression:** a fraction with polynomials on top and bottom.
- **Excluded value:** a value of $x$ that makes the denominator $0$.
- **Cancelling:** dividing the whole top and whole bottom by the same nonzero *factor*.
- **Factor vs term:** the last operation names the piece. A piece below a $\times$ is a factor, and a piece below a $+$ is a term.

**Causal edges**

- Denominator $=0$ $\Rightarrow$ not a number $\Rightarrow$ the value is excluded.
- Factor first, because only factors can cancel.
- List excluded values *before* cancelling, because cancelling hides the evidence.
- Cancelling is legal only where the factor $\neq0$, so "original $=$ simplified" holds only on allowed values.
- Zeros of the numerator do not restrict $x$. Only denominator zeros do.

**Refuted misconceptions**

- ✗ $\frac{x+3}{3}=x$. The $3$ is a term. At $x=3$ the left side is $2$, not $3$. The honest rewrite is $\frac{x}{3}+1$.
- ✗ "A cancelled factor no longer restricts $x$." At $x=3$ the original is $\frac00$ while the shorter form gives $\frac65$, so the restriction must travel with the answer.
