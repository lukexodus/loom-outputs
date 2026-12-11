## Expression Trees: Terms and Factors

### Advance Organizer

**Where this fits.** In the previous unit you learned that a variable is an unspecified number and that substituting a value means putting it in parentheses. This unit teaches you to look at an expression and see its *structure*: which pieces are added, which are multiplied, and which piece is built from which.

**The problem it solves.** The same symbol can play different roles. The $3$ in $3 + x$ and the $3$ in $3x$ look alike, but they behave differently. If you cannot tell the roles apart, you will be tempted to do things that look natural but are wrong, such as crossing out a $3$ on top of a fraction against a $3$ on the bottom. A drawing called an **expression tree** makes the roles visible.

**New ideas (three):**

- The **last operation** performed names the whole expression.
- **Terms** are the parts that are added.
- **Factors** are the parts that are multiplied.

> [!question] Entry Prediction  
> Using the order of operations you already know, evaluate $2 + 3 \cdot 4$. Which operation did you perform *last*?
>
> > [!check]- Answer & Why  
> > Multiplication goes first: $3 \cdot 4 = 12$. Then $2 + 12 = 14$. The **last** operation is the addition. It is last because it must wait until the pieces it combines, $2$ and $12$, are finished. That waiting order is what an expression tree records.

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario.** You buy one pen for $4 and 2 notebooks at $3 each. The total cost is

$$
4 + 2 \cdot 3.
$$

Two separate costs are *added*: the pen, and the notebooks. The notebook cost is itself *made by multiplying* the count $2$ by the price $3$.

**Representational: the tree.** Draw the last operation at the top, and branch down to the pieces it combines. Each piece that is itself an operation branches again.

```mermaid
graph TD
  A["+  (last operation)"] --> B["4  (pen)"]
  A --> C["×  (notebooks)"]
  C --> D["2  (count)"]
  C --> E["3  (price)"]
```

Reading from the bottom up gives the order of evaluation: first $2 \cdot 3 = 6$, then $4 + 6 = 10$.

| Level | Piece | Combined with | Role |
| --- | --- | --- | --- |
| Top | $4$ and $2\cdot 3$ | $+$ | **terms** of the whole expression |
| One below | $2$ and $3$ | $\times$ | **factors** of the product $2 \cdot 3$ |

**Abstract rule.**

1. Find the last operation, following the order of operations and treating a parenthesized group as one finished piece.
2. If it is addition, the expression is a **sum** and its immediate pieces are **terms**.
3. If it is multiplication, the expression is a **product** and its immediate pieces are **factors**.
4. Repeat inside each piece that is not a single number or variable.

Subtraction is "adding the opposite," so $7 - 2x$ is the sum $7 + (-2x)$. Its terms are $7$ and $-2x$. The minus sign stays with the term it sits in front of.

#### Worked Example 1: $6 + 3(x+2)$

1. **Last operation of the whole expression.** Parentheses are finished first, then $3(x+2)$ is a multiplication, then the result is added to $6$. The last operation is addition, so this is a *sum* with terms $6$ and $3(x+2)$.
2. **Look inside the term $3(x+2)$.** Its last operation is multiplication, so it is a *product* with factors $3$ and $(x+2)$.
3. **Look inside the factor $(x+2)$.** Its last operation is addition, so it is a *sum* with terms $x$ and $2$.

```mermaid
graph TD
  A["+  (whole expression)"] --> B["6"]
  A --> C["×"]
  C --> D["3"]
  C --> E["(x + 2)  =  +"]
  E --> F["x"]
  E --> G["2"]
```

**Key point.** The $2$ is a term, but only *inside* the factor $(x+2)$. It is not a term of the whole expression. Being a term or a factor always depends on *which level* you are standing at.

#### Worked Example 2: $7 - 2x$

1. Subtraction means adding the opposite: $7 + (-2x)$.
2. The last operation is addition, so this is a sum with terms $7$ and $-2x$.
3. Inside the term $2x$ (the number whose opposite we take), the last operation is multiplication, so $2$ and $x$ are its factors.

#### Faded Example 1: $4(x-1) + 9$

Step 1 is done for you: parentheses first, then the multiplication $4(x-1)$, then addition last.

> [!question]  
> (a) What is the expression called, and what are its terms? (b) Pick the term that is not a single number. What are its factors? (c) Rewrite $x - 1$ as adding an opposite. What are its terms?
>
> > [!check]- Answer & Why  
> > (a) The last operation is addition, so it is a **sum** with terms $4(x-1)$ and $9$.  
> > (b) $4(x-1)$ ends in multiplication, so its factors are $4$ and $(x-1)$.  
> > (c) $x - 1 = x + (-1)$, so its terms are $x$ and $-1$. The minus sign belongs to the $1$ that follows it, which is why the term is $-1$ and not $1$.

#### Faded Example 2: $(2x+1) \cdot 7$

Nothing is done for you this time.

> [!question]  
> Build the tree: name the whole expression, then name every piece at each level down to single numbers and variables.
>
> > [!check]- Answer & Why  
> > The last operation is multiplication, so the whole expression is a **product** with factors $(2x+1)$ and $7$. Inside $(2x+1)$ the last operation is addition, so its terms are $2x$ and $1$. Inside the term $2x$ the last operation is multiplication, so its factors are $2$ and $x$. Each step repeats the same question: *what is the last operation here?*

### First-Principles Mechanism & Misconceptions

**Why the last operation names the expression.** The order of operations forces every other operation to be finished first. So the last operation is the one that combines the biggest finished pieces. Those pieces are what the expression is "made of" at the top level.

**Same symbols, different tree.** Moving a parenthesis changes which operation is last:

| Expression | Last operation | Name | Value |
| --- | --- | --- | --- |
| $2 + 3\cdot 4$ | $+$ | sum of $2$ and $3\cdot4$ | $14$ |
| $(2+3)\cdot 4$ | $\times$ | product of $(2+3)$ and $4$ | $20$ |

**Boundary conditions.**

- A lone number or variable has no operation to name. It is the end of a branch.
- A parenthesized group counts as *one* piece at the level outside it.
- The fraction bar is a grouping symbol, so everything on top is one piece and everything on the bottom is one piece. The last operation of $\dfrac{a}{b}$ is division, and division is multiplication by the reciprocal: $\dfrac{a}{b} = a \cdot \dfrac{1}{b}$.

#### Misconception: "Matching symbols above and below a fraction bar cancel"

> [!question] Predict  
> A student sees $\dfrac{2+3}{3}$, crosses out the $3$ on top and the $3$ on the bottom, and writes $2$. Compute $\dfrac{2+3}{3}$ the honest way. Does it equal $2$?
>
> > [!check]- Answer & Why  
> > $\dfrac{2+3}{3} = \dfrac{5}{3}$, which is not $2$. The crossing-out changed the value, so it was not a legal move.

**Refute.** Draw the tree of $\dfrac{x+3}{3}$:

```mermaid
graph TD
  A["÷  (fraction bar, last operation)"] --> B["x + 3  (numerator, one piece)"]
  A --> C["3  (denominator)"]
  B --> D["x"]
  B --> E["3  (a TERM inside the numerator)"]
```

The top $3$ is a **term** buried inside the numerator. It is not a factor of the numerator as a whole. Reducing a fraction means dividing the top and the bottom by the same *factor*, and the thing being divided on top is the *entire* numerator, not one term in it.

Test it with a value. Substitute $x = 6$: $\dfrac{(6)+3}{3} = \dfrac{9}{3} = 3$, but the student's answer $x$ gives $6$. One test value that disagrees is enough to show the move is wrong.

**Repair.** Cancel only when the matching piece is a *factor of the whole numerator* and a *factor of the whole denominator*. Check with $\dfrac{3x}{3\cdot 5}$. The numerator $3x$ is a product with factors $3$ and $x$. The denominator $3\cdot 5$ is a product with factors $3$ and $5$. The common factor $3$ may be reduced away, leaving $\dfrac{x}{5}$. Substitute $x = 10$: $\dfrac{30}{15} = 2$ and $\dfrac{10}{5} = 2$. They agree.

### Contrasting Cases

| Expression | Last operation | Name | Immediate pieces | Notes |
| --- | --- | --- | --- | --- |
| $2x + 5$ | $+$ | sum | terms: $2x$, $5$ | $2$ and $x$ are factors *inside* the term $2x$ |
| $2(x+5)$ | $\times$ | product | factors: $2$, $(x+5)$ | $5$ is a term, but only inside the factor $(x+5)$ |
| $7 - 2x$ | $+$ (after rewriting) | sum | terms: $7$, $-2x$ | the minus sign stays with the term after it |
| $\dfrac{x+5}{5}$ | $\div$, i.e. $\times\frac{1}{5}$ | product | factors: $(x+5)$, $\frac{1}{5}$ | top $5$ is a term, so it does not cancel the bottom $5$ |

**Non-example.** "In $2x + 5$, the factors are $2x$ and $5$." This is false. The expression is a sum, so its immediate pieces are terms. The words *term* and *factor* are assigned by the last operation, not by how big or small a piece looks.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> For $4 + 3(x-2)$, what is the last operation, what is the expression called, and what are its immediate pieces?
>
> > [!check]- Answer & Why  
> > The last operation is addition, so it is a **sum** with **terms** $4$ and $3(x-2)$. The multiplication $3(x-2)$ must be finished first, so it is one of the pieces being added, not the top of the tree.

> [!question] Discrimination  
> In $3x + 2(y+4)$, list the terms of the whole expression. Then, for $2(y+4)$, list its factors. Is $4$ a term, a factor, or neither of the whole expression?
>
> > [!check]- Answer & Why  
> > The last operation is addition, so the terms are $3x$ and $2(y+4)$. The product $2(y+4)$ has factors $2$ and $(y+4)$. The $4$ is a term of $(y+4)$ only. It is neither a term nor a factor of the whole expression, because it sits two levels down.

> [!question] Novel transfer  
> A student claims $\dfrac{a+6}{6} = a$ by crossing out the $6$s. Use a test value to show whether this is right, and say what the tree reveals about the top $6$.
>
> > [!check]- Answer & Why  
> > Substitute $a = 6$: $\dfrac{(6)+6}{6} = \dfrac{12}{6} = 2$, but the claim gives $6$. The claim is wrong. In the tree, the numerator's last operation is addition, so the top $6$ is a term of the numerator. Only a factor of the entire numerator could be reduced against the bottom.

> [!question] Spiral link (ch00.it05 and ch00.it09)  
> (a) Draw the tree for $10 - 2\cdot 3^2$ and evaluate it. (b) Reduce $\dfrac{2\cdot 9}{3\cdot 5}$ by a common factor and say why the move is legal.
>
> > [!check]- Answer & Why  
> > (a) Rewrite as $10 + (-(2\cdot 3^2))$. The last operation is addition, with terms $10$ and the opposite of $2\cdot3^2$. Inside, $2\cdot 3^2$ is a product with factors $2$ and $3^2$, and the power is done before the multiplication. So $3^2 = 9$, $2\cdot 9 = 18$, and $10 - 18 = -8$.  
> > (b) Top and bottom are both products, so $9$ and $3$ are factors of the whole numerator and the whole denominator. They share the factor $3$: $\dfrac{2\cdot 9}{3\cdot 5} = \dfrac{2\cdot 3}{5} = \dfrac{6}{5}$. It is legal because dividing top and bottom by the same factor is multiplying by $1$. Check: $\dfrac{18}{15} = \dfrac{6}{5}$.

### Retention Anchors

**Primitives**

- Last operation names the expression: $+$ gives a sum, $\times$ gives a product.
- Terms are the pieces of a sum. Factors are the pieces of a product.
- A parenthesized group or a numerator or denominator is one piece at its outer level.
- Subtraction is adding the opposite, so the minus sign stays with the term after it.

**Causal edges**

- The order of operations decides which operation is last, so it decides the tree.
- Moving a parenthesis changes the last operation, so the same symbols can give a different tree and a different value.
- Reducing a fraction divides the whole top and the whole bottom by a shared *factor*, so only factors of the whole numerator and whole denominator may be reduced.

**Refuted misconception**

- "Any matching symbol above and below a fraction bar cancels" is false. A symbol that is a term inside the numerator, as in $\dfrac{x+3}{3}$, does not cancel. Test with one value, such as $x = 6$.

**Next Steps**

- ch01.it03, *Properties That License Rearrangement*, uses these trees to ask which rearrangements of terms and factors keep the value unchanged.
