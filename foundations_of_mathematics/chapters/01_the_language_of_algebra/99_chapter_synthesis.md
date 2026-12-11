## Chapter 1 Synthesis: The Language of Algebra

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  V["Variable: a number not yet announced"]
  S["Substitution: value goes in parentheses"]
  E["Expression names a number; equation claims two are equal"]
  T["Expression tree: last operation decides the shape"]
  TF["Terms are pieces of a sum; factors are pieces of a product"]
  P["Properties: commutative, associative, identity, inverse"]
  C["Cancelling: only shared factors of the whole top and whole bottom"]
  D["Distributive property: factor times a group of added terms"]
  L["Combining like terms: only the coefficient changes"]
  J["Justification ledger: a reason beside every line"]
  N["Next chapter: what makes a step trustworthy"]

  V -->|"replace every copy of the letter"| S
  S -->|"same sign rules and order of operations; denominator zero means undefined"| E
  E -->|"order of operations picks the last operation"| T
  T -->|"plus gives a sum, times gives a product"| TF
  TF -->|"subtraction becomes adding the opposite, division becomes multiplying by the reciprocal"| P
  P -->|"inverse then identity makes the pair vanish"| C
  TF -->|"a term is not a factor, so it cannot cancel"| C
  P -->|"commutative and associative allow reordering and regrouping"| L
  TF -->|"group of added terms times a factor"| D
  D -->|"every term inside is multiplied; a leading minus flips each sign"| L
  L -->|"every line must keep the same value"| J
  C -->|"each cancellation needs a reason"| J
  S -.->|"test a rewrite with a value like 2 or 3"| J
  J -->|"habit of writing reasons"| N
```

### Side-by-Side Discrimination Table

| Confusable pair | Reach for A when… | Reach for B when… | Failure mode |
| --- | --- | --- | --- |
| **Expression** vs **equation** | A: you want a number's name, to evaluate or simplify. | B: you have a claim with $=$ that may hold or fail. | Trying to "solve" an expression, or treating an equation as always true. |
| **Term** vs **factor** | A: the last operation is $+$, so you are looking at pieces of a sum. | B: the last operation is $\times$, so you are looking at pieces of a product. | In $\dfrac{x+3}{3}$, calling the $3$ in the numerator a factor and cancelling it. |
| **Cancelling a factor** vs **"cancelling" a term** | A: the same factor divides the whole numerator and the whole denominator. | B: the matching symbol sits inside a sum (it's a term). Do not cancel it. | $\dfrac{3x+6}{3}$ becoming $x+6$. Test with $x=3$: the true value is $5$, not $9$. |
| **Commutative** vs **associative** | A: only the order changes ($a+b=b+a$). | B: only the grouping changes ($(a+b)+c=a+(b+c)$). | Using either on subtraction or division. $a-b\neq b-a$. |
| **Identity** vs **inverse** | A: you want a piece to drop out unchanged ($+0$, $\times1$). | B: you want a piece to vanish ($a+(-a)=0$, $a\cdot\frac1a=1$). | Treating $0$ as having a reciprocal, or thinking an inverse alone removes a piece. |
| **Expanding** vs **factoring out** | A: you have a factor times a group, $a(b+c)$, and want separate terms. | B: you have terms sharing a factor, $ab+ac$, and want one product. Pull out the GCF. | Multiplying only the first term in the group, or forgetting to flip signs after a leading minus. |
| **Distributing** vs **combining like terms** | A: parentheses are present, so expand first. | B: no parentheses are left and terms share a variable part. | Combining across parentheses before expanding, or distributing over a product of two groups (not covered yet). |
| **Adding copies** vs **multiplying copies** | A: $x+x=2x$ (two copies added; only the coefficient changes). | B: $x\cdot x=x^2$ (a product). | Writing $x+x=x^2$, or $3x+2=5x$, which merges unlike terms. |
| **Sanity check** vs **proof** | A: a test value that mismatches. This proves an error. | B: a test value that matches. This proves nothing by itself. | Trusting a match at $0$ or $1$. Use $2$ or $3$. |

### Interleaved Practice Set

> [!question] **Problem 1**  
> Maya reduces $\dfrac{3x+6}{3}$ to $x+6$. Jo reduces it to $x+2$. Decide who is right, name the pieces of the numerator, and defend your answer using the value $x=3$.

> [!check]- Answer & Why  
> Jo is right. The numerator $3x+6$ is a **sum**, so its terms are $3x$ and $6$. Factor out the shared $3$: $3x+6=3(x+2)$. The numerator is now a product, so the factor $3$ divides the whole top and the whole bottom, leaving $x+2$.
>
> Maya cancelled the $3$ against only the term $3x$, but a term inside a sum is not a factor of the whole numerator.
>
> Check with $x=3$:
>
> - Original: $\dfrac{3(3)+6}{3}=\dfrac{15}{3}=5$.
> - Jo: $3+2=5$. ✓
> - Maya: $3+6=9$. ✗ A mismatch always means an error.

> [!question] **Problem 2**  
> Simplify $5-2(x-4)+3x$. Write a reason beside every line, then check your final answer with $x=2$.

> [!check]- Answer & Why
>
| Line | Reason |
| --- | --- |
| $5-2(x-4)+3x$ | Start |
| $5+(-2)(x-4)+3x$ | Subtraction is adding the opposite, so the sign stays with the term |
| $5+(-2)(x)+(-2)(-4)+3x$ | Distributive property: every term in the group is multiplied |
| $5-2x+8+3x$ | Multiply with sign rules ($-2\cdot-4=8$) |
| $5+8+(-2x)+3x$ | Commutative property: reorder the terms |
| $13+x$ | Combine like terms: $-2+3=1$, and a lone $x$ has coefficient $1$ |
>
> Check with $x=2$:
>
> - Start: $5-2(2-4)+3(2)=5-2(-2)+6=5+4+6=15$.
> - End: $13+2=15$. ✓
>
> The match is only a sanity check. The reasons on each line are what make the work trustworthy.

> [!question] **Problem 3**  
> Zed says "$a-b=b-a$ is just the commutative property, so it's always true." Test it with $a=7$ and $b=3$. Then decide whether there is any pair of values where it works, and whether that rescues Zed's claim.

> [!check]- Answer & Why  
> With $a=7$ and $b=3$:
>
> - $a-b=7-3=4$.
> - $b-a=3-7=-4$.
>
> They differ, so the claim fails. Subtraction is not commutative. One mismatch rules the move out.
>
> The claim does hold when the two letters happen to match. With $a=b=4$, both sides are $0$. Different letters *may* stand for the same number, but one match does not rule a move in. It does not rescue "always true".
>
> What *is* commutative is addition after rewriting: $a-b=a+(-b)=(-b)+a$. That is not $b-a$.

> [!question] **Problem 4**  
> For $\dfrac{12}{x-5}+2x$, state the last operation and name the terms. Then evaluate the expression at $x=3$ and at $x=5$.

> [!check]- Answer & Why  
> The last operation is $+$, so the expression is a **sum** with two terms: $\dfrac{12}{x-5}$ and $2x$. In the first term, the whole denominator $x-5$ is one piece at its outer level.
>
> **At $x=3$** (insert the value in parentheses):
>
> $\dfrac{12}{(3)-5}+2(3)=\dfrac{12}{-2}+6=-6+6=0$.
>
> **At $x=5$:** the denominator becomes $(5)-5=0$, so the first term is undefined. A sum with an undefined term is undefined, so the whole expression is undefined at $x=5$.

### Novel Transfer Challenge

> [!question] A stationery shop sells notebooks at $p$ dollars each. An order of $n$ notebooks costs a flat $4$ dollars for shipping, and a coupon takes $2$ dollars off **each** notebook. Three friends write the total cost:
>
> - Ana: $n(p-2)+4$
> - Ben: $np-2n+4$
> - Cy: $np-2+4$
>
> **(a)** Name the last operation and the factors in Ana's expression.  
> **(b)** Using a ledger with reasons, show Ana's and Ben's expressions always agree.  
> **(c)** Cy claims his is right too, and says his check with $n=1$ and $p=6$ matched Ana's. Find the value pair that exposes Cy's error, and explain why Cy's check was misleading.

> [!check]- Answer & Why  
> **(a)** The last operation is $+4$, so Ana's total is a sum. Its first term, $n(p-2)$, is a product whose factors are $n$ and the group $(p-2)$.
>
> **(b)**
>
| Line | Reason |
| --- | --- |
| $n(p-2)+4$ | Start (Ana) |
| $n(p+(-2))+4$ | Subtraction is adding the opposite |
| $np+n(-2)+4$ | Distributive property: $n$ multiplies every term in the group |
| $np-2n+4$ | $n(-2)=-2n$ by commutativity of multiplication (Ben) |
>
> Every line keeps the same value for any $n$ and $p$. Check with $n=3$, $p=5$: Ana gives $3(3)+4=13$, and Ben gives $15-6+4=13$. ✓
>
> **(c)** Cy's expression subtracts the coupon only once, as if it were $2$ dollars off the whole order. Cy never multiplied the $-2$ by $n$. With $n=3$, $p=5$:
>
> - Cy: $15-2+4=17$.
> - Ana: $13$. ✗
>
> The values $n=3$ and $p=5$ expose the error because the coupon is applied to three notebooks, not one.
>
> Cy's check with $n=1$ matched because with a single notebook "$2$ off each notebook" and "$2$ off once" are the same: $1(6-2)+4=8$ and $6-2+4=8$. Testing with $0$ or $1$ can hide mistakes, so use $2$ or $3$.
