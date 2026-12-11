## Factoring by Common Factors and Grouping

### Advance Organizer

**Goal.** Rewrite a sum as a product, then prove the two are equal by expanding.

- **Terms** are the parts that are added.
- **Factors** are the parts that are multiplied.

So $6x+9$ is a sum of two terms, while $3(2x+3)$ is a product of two factors.

**What you need from before**

- **Multiplying polynomials:** multiply every term of one factor by every term of the other, then combine like terms.
- **Greatest common factor (GCF):** for whole numbers, it is the largest number that divides each of them exactly, and prime factorizations reveal it.
- **Distributive property:** $a(b+c)=ab+ac$.

**What is new**

| Idea | Plain meaning | When to use it |
| --- | --- | --- |
| Factoring as reverse expansion | Turning a sum back into a product | You want to see what an expression is built from |
| GCF extraction | Pulling out the largest factor shared by **every** term | Always check this first |
| Grouping | Factoring pairs of terms to uncover a shared bracket | Often useful with four terms |

> [!question] Entry Prediction  
> A learner factors $6x^2+3x$ and writes $3x(2x)$, saying: "I took the $3x$ out, so nothing is left of it."
>
> Predict whether this is correct. Test it with $x=0$ and then with $x=1$. What does each test tell you?

> [!check]- Answer & Why  
> It is **not** correct.
>
> - At $x=0$, both expressions equal $0$. Agreement at one value does not prove they are always equal.
> - At $x=1$, the original equals $9$, but $3x(2x)$ equals $6$. One counterexample is enough to disprove the claim.
>
> The term $3x$ is $3x\cdot 1$. Taking out the factor $3x$ leaves the other factor, $1$:
>
> $$
> 6x^2+3x=3x(2x+1)
> $$
>
> Expanding returns both original terms.

---

### Conceptual Why + Worked Example

#### From numbers to symbols

Start with $12+18$. Both numbers can be built from groups of $6$:

$$
12+18=6\cdot 2+6\cdot 3=6(2+3)
$$

Both sides equal $30$. The same structure with letters is

$$
ab+ac=a(b+c)
$$

An equality can be read in either direction. Left to right here is **factoring**. Right to left is **expanding**. Factoring is therefore the distributive property run in reverse, and expanding is your built-in check.

#### How to extract the GCF

1. Find the GCF of the number parts (the coefficients).
2. For each letter that appears in every term, take its **smallest** exponent. That is the number of copies all the terms can supply.
3. For each term, ask: "GCF times **what** gives this term?"
4. Write the GCF outside brackets and the answers inside.
5. Expand to check, and confirm that the terms inside share no further factor besides $1$ or $-1$.

#### Worked Example 1: GCF extraction

Factor $12x^3y-18x^2y^2+6x^2y$.

| Step | Work | Reason |
| --- | --- | --- |
| Numbers | GCF of $12, 18, 6$ is $6$ | $6$ is the largest number dividing all three |
| Letter $x$ | exponents $3,2,2$, so take $x^2$ | Every term has at least two copies of $x$ |
| Letter $y$ | exponents $1,2,1$, so take $y$ | Every term has at least one copy of $y$ |
| First term | $12x^3y=6x^2y\cdot 2x$ | Rebuilds the first term |
| Second term | $-18x^2y^2=6x^2y\cdot(-3y)$ | The minus sign stays with its term |
| Third term | $6x^2y=6x^2y\cdot 1$ | The whole term is the GCF, so $1$ remains |
| Result | $6x^2y(2x-3y+1)$ | Distributive property in reverse |

**Check:** $6x^2y(2x-3y+1)=12x^3y-18x^2y^2+6x^2y$. ✓

Three terms went in, so three terms must appear inside the brackets.

#### Why grouping works

In $xy+2x+3y+6$, no factor other than $1$ is shared by all four terms. Pairs of terms do share factors. The picture below shows each term as the area of a small rectangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 250" width="100%" style="max-width:480px" role="img">  
<title>Area model for grouping (svg_diagram)</title>  
<rect x="60" y="40" width="220" height="120" fill="`#3b82f6`" fill-opacity="0.22" stroke="currentColor" />  
<rect x="280" y="40" width="100" height="120" fill="`#3b82f6`" fill-opacity="0.22" stroke="currentColor" />  
<rect x="60" y="160" width="220" height="70" fill="`#f59e0b`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="280" y="160" width="100" height="70" fill="`#f59e0b`" fill-opacity="0.25" stroke="currentColor" />  
<g fill="currentColor" font-size="16" text-anchor="middle">  
<text x="170" y="28">y</text>  
<text x="330" y="28">2</text>  
<text x="40" y="105">x</text>  
<text x="40" y="200">3</text>  
<text x="170" y="105">xy</text>  
<text x="330" y="105">2x</text>  
<text x="170" y="200">3y</text>  
<text x="330" y="200">6</text>  
<text x="430" y="105">x(y + 2)</text>  
<text x="430" y="200">3(y + 2)</text>  
</g>  
</svg>

*Area model (svg_diagram).* Both rows have the same width, $y+2$. Stacked, they form one rectangle with height $x+3$:

$$
xy+2x+3y+6=x(y+2)+3(y+2)=(x+3)(y+2)
$$

The picture assumes positive lengths. The algebra holds for all values of $x$ and $y$.

The key move is treating the whole bracket $(y+2)$ as one object. It is the common factor, just as $a$ was in $ab+ac$.

#### Worked Example 2: grouping with a minus sign

Factor $2x^3-6x^2-5x+15$.

| Line | Reason |
| --- | --- |
| $=(2x^3-6x^2)+(-5x+15)$ | Group in pairs, keeping each sign with its term |
| $=2x^2(x-3)+(-5x+15)$ | GCF of the first pair is $2x^2$ |
| $=2x^2(x-3)-5(x-3)$ | Take out $-5$ so the bracket matches |
| $=(x-3)(2x^2-5)$ | The bracket $(x-3)$ is now a common factor |

**Check by expanding:**

$$
(x-3)(2x^2-5)=2x^3-5x-6x^2+15
$$

These are the original four terms in a different order. ✓

Taking out $+5$ instead would give $5(-x+3)$. That is true, but $-x+3$ is the **opposite** of $x-3$, so the brackets would not yet match.

#### The decision path

```mermaid
flowchart TD
    A["Start with a sum of terms"] --> B{"Factor shared by every term?"}
    B -- Yes --> C["Take out the GCF"]
    B -- No --> D{"Four terms to work with?"}
    C --> D
    D -- Yes --> E["Group into pairs and factor each pair"]
    D -- No --> J["Expand to verify"]
    E --> F{"Same bracket in both?"}
    F -- Yes --> G["Take out the bracket"]
    F -- No --> H{"Does a sign change or new pairing help?"}
    H -- Yes --> E
    H -- No --> I["Grouping does not work here"]
    G --> J
    I --> J
```

---

### Faded Example

Fill in each blank before opening the key.

> [!question] Faded Step A: GCF extraction  
> Factor $15a^3b^2+10a^2b^3-5a^2b^2$.
>
> 1. GCF of $15, 10, 5$: ______
> 2. Smallest power of $a$: ______ and of $b$: ______
> 3. Result: GCF $\times\,($ ______ $+$ ______ $-$ ______ $)$
> 4. Check by expanding.

> [!check]- Answer & Why
>
> 1. The number GCF is $5$.
> 2. The smallest powers are $a^2$ and $b^2$, because every term contains at least those copies.
> 3. $5a^2b^2(3a+2b-1)$. The last term is $-5a^2b^2=5a^2b^2\cdot(-1)$, so $-1$ remains.
> 4. Expanding gives $15a^3b^2+10a^2b^3-5a^2b^2$. ✓

> [!question] Faded Step B: grouping  
> Factor $3xy-12x+2y-8$.
>
> $=(3xy-12x)+(2y-8)$  
> $=$ ______ $(y-4)+$ ______ $(y-4)$  
> $=($ ______ $)($ ______ $)$
>
> Give a reason for each line, then expand to check.

> [!check]- Answer & Why  
> $=3x(y-4)+2(y-4)$, taking the GCF from each pair.
>
> $=(y-4)(3x+2)$, taking out the shared bracket.
>
> Expanding gives $3xy+2y-12x-8$, which matches the original terms. The order of the two factors does not matter, because multiplication is commutative.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A term equals the GCF: $4m^2+4m$ | Writing $4m(m)$ loses a term | Write $4m(m+1)$ |
| Only part of the GCF removed: $8x^2+12x=2x(4x+6)$ | True, but $4x+6$ still shares $2$ | Finish: $4x(2x+3)$ |
| Stopping at $x(y+2)+3(y+2)$ | This is still a **sum** | Take out $(y+2)$ |
| First term is negative: $-4x^2+10x$ | Signs are easy to mishandle | Take out $-2x$ to get $-2x(2x-5)$ |

#### Pairing order can matter

In $ac+bd+ad+bc$, the first two terms share no letter. Reordering is allowed because addition is commutative:

$$
ac+ad+bc+bd=a(c+d)+b(c+d)=(c+d)(a+b)
$$

#### A "nothing in common" pair may still work

$$
x^3+x^2+x+1=x^2(x+1)+1(x+1)=(x+1)(x^2+1)
$$

Writing the factor $1$ makes the matching bracket visible.

#### Grouping does not always work

In $xy+2x+3y+5$, none of the three ways of pairing the terms produces a shared bracket. Grouping cannot factor this expression. Do not force a match by changing a number, because that changes the expression.

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back, and verify each answer yourself.

> [!question] Problem 1  
> Factor completely: $14p^4q-21p^3q^2+7p^3q$.

> [!check]- Answer & Why
>
> $$
> 7p^3q(2p-3q+1)
> $$
>
> The number GCF is $7$, and the smallest powers are $p^3$ and $q$. The third term equals the GCF, so it leaves $1$.
>
> Expanding gives $14p^4q-21p^3q^2+7p^3q$. ✓

> [!question] Problem 2  
> Factor: $6x^3+9x^2-4x-6$.

> [!check]- Answer & Why
>
> $$
> 3x^2(2x+3)-2(2x+3)=(2x+3)(3x^2-2)
> $$
>
> Taking out $-2$ from the second pair makes the brackets match.
>
> Expanding gives $6x^3-4x+9x^2-6$. ✓

> [!question] Transfer: a bracket as the common factor  
> Factor: $2x(x+1)^3+3x^2(x+1)^2$.
>
> Do not expand everything first. Ask what both terms contain.

> [!check]- Answer & Why  
> Both terms contain $x$ and $(x+1)$. The smallest powers are $x^1$ and $(x+1)^2$, so the GCF is $x(x+1)^2$.
>
> $$
> x(x+1)^2\,\big[2(x+1)+3x\big]=x(x+1)^2(5x+2)
> $$
>
> To check, split $5x+2$ back into $2(x+1)+3x$ and distribute $x(x+1)^2$. This returns both original terms. The smallest-exponent rule works for a whole bracket exactly as it does for a single letter.

---

### Retention Anchors

**Decision triggers**

- Any sum to factor: look for the GCF **first**.
- Four terms: try grouping.
- Brackets that are opposites, such as $x-3$ and $3-x$: take out a negative factor.
- A repeated bracket: treat it as a single object.

**Invariants (always true of correct work)**

- Factoring changes the form of an expression, never its value.
- The finished result is a product.
- Expanding it returns every original term with its original sign.

**Common error traps**

- Taking out a whole term leaves $1$, not $0$ and not a blank.
- A single matching number test does not prove equality.
- A common factor must divide **every** term, not just most of them.

**One-line memory:** find what is shared, pull it outside, then expand to prove it.
