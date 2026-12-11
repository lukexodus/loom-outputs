## Polynomial Anatomy and Addition

### Advance Organizer

**Where you are.** Chapter 7 begins here. Every expression you have met so far was a short list of added parts. Polynomials are the family of expressions that factoring will later take apart, and this unit teaches the vocabulary and the safe way to combine them.

**What you already own.**

- *Like terms (ch01.it05):* terms with the same variable part merge by adding their coefficients, with a reason written beside every line.
- *Exponent laws (ch06.it01):* $x^n$ means $n$ copies of $x$ multiplied together, so $x^2 = x\cdot x$ and $x^3 = x\cdot x\cdot x$ are built from different numbers of factors.

**The problem this unit solves.** Expressions like $2x^3 + 4x^2 - 12x + 3$ are long. You need names to describe them quickly, and a combining method that never loses a sign.

**What is a polynomial?** A **polynomial** is a sum of terms. Each term is a number times a variable raised to a whole-number power ($0, 1, 2, 3,\dots$). Terms such as $\frac{1}{x}$ or $\sqrt{x}$ do not qualify, because those powers are not whole numbers.

> [!question] Entry Prediction  
> Let $x = 2$. Compute $x^2 + x^3$ and compute $x^5$. Before you calculate, predict: are the two results equal? If your instinct says "add the exponents" or "add them up to $x^5$", test it.

> [!check]- Answer & Why  
> $x^2 + x^3 = 4 + 8 = 12$, but $x^5 = 32$. They are not equal. $x^2$ counts two factors of $x$ and $x^3$ counts three, so they are different quantities, like squares and cubes. Adding them gives a sum, not a product, and exponent addition only applies when factors are *multiplied*. This is why $x^2$ and $x^3$ cannot merge into one term.

---

### Concrete-to-Abstract Model

**Step 1: a grounded case.** Picture a storage room that holds only four kinds of items, each stored in its own bin:

| Bin | Item | Variable part |
| --- | --- | --- |
| Cubes | $x\cdot x\cdot x$ blocks | $x^3$ |
| Squares | $x\cdot x$ tiles | $x^2$ |
| Strips | $x\cdot 1$ bars | $x$ |
| Singles | $1\times 1$ pieces | $1$ (no variable) |

The polynomial $4x^3 - 2x^2 + 5x - 7$ is a ledger of how many items sit in each bin: $+4$ cubes, $-2$ squares, $+5$ strips, $-7$ singles. A negative count means that many are owed. Combining two ledgers means adding bin by bin. Squares and cubes never share a bin, because they are different shapes.

**Step 2: the structure.**

```mermaid
flowchart TD
  P["Polynomial: 4x³ − 2x² + 5x − 7"] --> A["Term 4x³<br/>coefficient 4, degree 3"]
  P --> B["Term −2x²<br/>coefficient −2, degree 2"]
  P --> C["Term 5x<br/>coefficient 5, degree 1"]
  P --> D["Term −7<br/>coefficient −7, degree 0"]
  A --> L["Highest degree wins:<br/>leading term 4x³, leading coefficient 4,<br/>polynomial degree 3"]
```

**Step 3: the vocabulary.**

- The **degree of a term** is the exponent on its variable. A bare $x$ is $x^1$, so its degree is 1. A bare number such as $-7$ has degree 0, because $-7 = -7x^0$ (zero exponent).
- The **degree of a polynomial** is the largest degree among its terms *after* like terms are combined.
- The **leading term** is the term with that largest degree. Its coefficient is the **leading coefficient**.
- **Standard form** lists terms from highest degree to lowest, which puts the leading term first.

**Step 4: the invariant.** Two terms merge only when their variable parts are *identical*, exponent included. Merging adds the coefficients and leaves the variable part untouched: $6x^2 + 4x^2 = 10x^2$. A power that is missing has coefficient $0$.

---

### Worked -> Faded Practice + Misconception Repair

**Worked Example 1: adding.** Find $(3x^2 - 5x + 4) + (2x^3 + x^2 - 7x - 1)$.

| Line | Work | Reason |
| --- | --- | --- |
| 1 | $3x^2 - 5x + 4 + 2x^3 + x^2 - 7x - 1$ | Adding removes no signs, so the grouping symbols can be dropped (associative property). |
| 2 | $2x^3 + (3x^2 + x^2) + (-5x - 7x) + (4 - 1)$ | Commutative and associative properties: gather terms with identical variable parts. |
| 3 | $2x^3 + 4x^2 - 12x + 3$ | Add the coefficients in each group: $3+1=4$, $-5-7=-12$, $4-1=3$. |

The result has degree 3, leading term $2x^3$, and leading coefficient 2.

**Check by substitution at $x=1$.** The first polynomial gives $3-5+4=2$ and the second gives $2+1-7-1=-5$, so the sum is $-3$. The result gives $2+4-12+3=-3$. ✓

**Worked Example 2: subtracting.** Subtraction is adding the opposite, so we first need the *opposite* of a polynomial. The opposite of $B$ is whatever polynomial adds with $B$ to give $0$. For $B = 2x^2 - 4x - 6$, the polynomial $-2x^2 + 4x + 6$ works: $2x^2-2x^2 = 0$, $-4x+4x=0$, and $-6+6=0$. Each term needs its own opposite to cancel, so **every** term changes sign.

Find $(5x^2 - 3x + 2) - (2x^2 - 4x - 6)$.

| Line | Work | Reason |
| --- | --- | --- |
| 1 | $(5x^2 - 3x + 2) + (-2x^2 + 4x + 6)$ | Subtraction is adding the opposite; the opposite flips *every* term of the second polynomial. |
| 2 | $(5x^2 - 2x^2) + (-3x + 4x) + (2 + 6)$ | Gather like terms. |
| 3 | $3x^2 + x + 8$ | Add the coefficients. |

**Check at $x=1$.** The first polynomial gives $4$ and the second gives $-8$, and $4-(-8)=12$. The result gives $3+1+8=12$. ✓

**Misconception repair.**

| Wrong belief | Why it fails |
| --- | --- |
| "$x^2$ and $x^3$ are like terms, so $x^2 + x^3 = x^5$ (or $2x^5$)." | Like terms need identical variable parts. Different exponents mean different numbers of factors. The entry test showed $12 \neq 32$. |
| "Subtracting a polynomial negates only its first term." | This gives $5x^2-3x+2-2x^2-4x-6 = 3x^2-7x-4$. At $x=1$ that is $-8$, but the true value is $12$. Only a full flip, which is the true opposite, adds with $B$ to give $0$. |

> [!question] Faded Step  
> Complete the work for $(4x^3 + x^2 - 2) - (x^3 - 6x^2 + 5x - 2)$.
>
> Line 1: $(4x^3 + x^2 - 2) + (\;\_\_\_\;)$ *(write the opposite of the second polynomial)*  
> Line 2: collect like terms.  
> Line 3: state the degree and the leading term.  
> *Hint: the first polynomial has no $x$ term, so its $x$ coefficient is $0$.*

> [!check]- Answer & Why  
> Line 1: $(4x^3 + x^2 - 2) + (-x^3 + 6x^2 - 5x + 2)$. All four terms of the second polynomial flip sign.  
> Line 2: $x^3$: $4-1=3$. $x^2$: $1+6=7$. $x$: $0-5=-5$. Constants: $-2+2=0$.  
> Line 3: $3x^3 + 7x^2 - 5x$, with degree 3 and leading term $3x^3$.  
> The constants cancelled to $0$, so no constant term remains. Check at $x=1$: $3-(-2)=5$, and the result gives $3+7-5=5$. ✓

---

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In your own words, explain why $6x^2 + 4x^2$ can become $10x^2$ but $6x^2 + 4x^3$ cannot be shortened. Use the bin picture or factor counts.

> [!check]- Answer & Why  
> $6x^2$ and $4x^2$ count the *same kind* of item (squares of $x\cdot x$), so adding their counts, $6+4=10$, gives $10$ of that item. $x^2$ has two factors of $x$ and $x^3$ has three, so they are different items in different bins. Adding their counts would be like adding 6 squares and 4 cubes and calling the result 10 squares. Substituting $x=2$ confirms this: $6(4)+4(8)=56$, but no single term $c\,x^n$ built from 10 does the job consistently.

> [!question] Novel Application  
> Compute $(2x^4 + x^3 - 3x^2 - 5) - (x^4 - 3x^2 + 8x)$. Then state the degree, leading term, and leading coefficient of your answer.

> [!check]- Answer & Why  
> Opposite of the second polynomial: $-x^4 + 3x^2 - 8x$ (all three terms flip).  
> Sum: $x^4$: $2-1=1$. $x^3$: $1$. $x^2$: $-3+3=0$. $x$: $0-8=-8$. Constants: $-5$.  
> Result: $x^4 + x^3 - 8x - 5$. The degree is 4, the leading term is $x^4$, and the leading coefficient is $1$ (since $x^4 = 1\cdot x^4$).  
> Check at $x=1$: the first polynomial gives $-5$ and the second gives $6$, so $-5-6=-11$. The result gives $1+1-8-5=-11$. ✓ The $x^2$ terms cancelled, so no $x^2$ term appears in the answer.

> [!question] Boundary Case  
> Does adding two degree-3 polynomials always give a degree-3 polynomial? Test $(4x^3 + 2x) + (-4x^3 + x^2)$.

> [!check]- Answer & Why  
> No. The $x^3$ terms combine to $4-4=0$, leaving $x^2 + 2x$, which has degree 2. Degree is measured *after* combining like terms, so leading terms can cancel and lower the degree.

---

### Retention Anchors

**Core primitives.**

- A polynomial is a sum of terms, each a number times $x$ to a whole-number power.
- Degree of a term is its exponent. A bare number has degree 0 and a bare $x$ has degree 1.
- Degree of a polynomial is the highest term degree after combining. The leading term is that term, and its number is the leading coefficient.

**Causal edges.**

- Different exponents mean different numbers of $x$ factors, so the terms are different items and cannot merge.
- Subtraction is adding the opposite, and the opposite must cancel *every* term. Therefore every term flips sign.
- Merging adds coefficients and leaves the variable part alone, so $x^2 + x^2 = 2x^2$, not $x^4$.

**Boundary conditions.**

- Leading terms can cancel, so always find the degree from the combined result.
- A missing power has coefficient $0$, so write it explicitly if it helps you line up the columns.
- Always verify by substituting a simple value such as $x=1$ into the original and the result. Unlike a sign slip, a substitution mismatch cannot hide.

**Spiral link and next step.** This unit used the like-terms ledger from ch01.it05 with a reason beside every line. The next unit, ch07.it02, asks what happens when polynomials are *multiplied* rather than added.
