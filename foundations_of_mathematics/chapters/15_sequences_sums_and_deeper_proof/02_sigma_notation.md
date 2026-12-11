## Sigma Notation

### Advance Organizer

**Goal:** By the end of this unit you will be able to write a long sum in compact form, expand a compact sum back into its terms, re-label the counter of a sum without changing its value, and split a sum of sums into separate sums.

**What you need:**

- From the previous unit (*Sequences*): a sequence is a function on the integers, so $a_k$ means "the $k$-th output of the rule". An explicit rule such as $a_k = 2k+1$ lets you compute any term directly.
- From *The Distributive Property*: $c(x+y) = cx + cy$, a factor outside a group multiplies every part inside.

**When this procedure applies:** whenever you meet a sum with many terms that follow a pattern, or a sum written with the symbol $\Sigma$ (the capital Greek letter *sigma*, which plays the role of the letter "S" for "sum").

---

> [!question] Entry Prediction  
> Consider $\displaystyle\sum_{k=0}^{4} (k+1)$ and $\displaystyle\sum_{k=1}^{5} k$.
>
> 1. How many terms does the first sum have? (Guess before you count.)
> 2. Without adding anything, do you expect the two sums to be equal?
>
> > [!check]- Answer & Why
> >
> > 1. **Five** terms, not four. The counter runs through the whole numbers $0, 1, 2, 3, 4$, and that is five values. The first sum is $1+2+3+4+5$.
> > 2. **Yes, equal.** The second sum is $1+2+3+4+5$ as well. Both lists of terms are identical; only the label on the counter changed. This is the idea behind *index shifting* later in this unit.
> >
> > Naive failure: subtracting $4-0$ and concluding "4 terms". Counting terms requires including both endpoints.

---

### Conceptual Why + Worked Example

#### The idea in three pictures

**Concrete.** Suppose you save money for five weeks: week 1 you save $3, week 2 $6, week 3 $9, week 4 $12, week 5 $15. Total saved:

$$
3+6+9+12+15
$$

**Representational.** Each term follows a rule: the $k$-th term is $3k$. Instead of writing every term, we write the rule once, and say where the counter starts and stops.

**Abstract.** That compact form is:

$$
\sum_{k=1}^{5} 3k
$$

Here is how to read each piece:

| Piece | Name | Meaning |
| --- | --- | --- |
| $\Sigma$ | sigma | "add up all of the following" |
| $k$ | **index** | a counter, a placeholder that takes whole-number values one at a time |
| $k=1$ (below) | **lower bound** | the first value the index takes |
| $5$ (above) | **upper bound** | the last value the index takes |
| $3k$ | summand (the thing being added) | the rule, evaluated at each value of the index |

The **index** is a *dummy* variable: it exists only inside the sum, like a counter on a turnstile. The final answer never contains $k$. So $\sum_{k=1}^{5} 3k$, $\sum_{j=1}^{5} 3j$, and $\sum_{i=1}^{5} 3i$ are the same number.

#### Counting terms

If the index runs from $m$ to $n$ (whole numbers, $m \le n$), the number of terms is

$$
n - m + 1
$$

Why the $+1$? Count $3, 4, 5$: that is three numbers, but $5-3 = 2$. The subtraction counts the *gaps between* values; there is always one more value than there are gaps. So $\sum_{k=0}^{n} a_k$ has $n+1$ terms, which refutes the tempting belief that "a sum from 0 to $n$ has $n$ terms."

#### Worked Example 1: Expanding

**Problem.** Expand and evaluate $\displaystyle\sum_{k=2}^{5} (k^2 - 1)$.

**Step 1: List the index values.** The index starts at 2 and ends at 5: $k = 2, 3, 4, 5$. *Reason:* the bounds tell us exactly which values to plug in. That is $5-2+1 = 4$ terms.

**Step 2: Substitute each value into the summand, using parentheses.**

$$
(2^2-1) + (3^2-1) + (4^2-1) + (5^2-1)
$$

*Reason:* substitution with parentheses keeps each term intact.

**Step 3: Simplify each term.**

$$
3 + 8 + 15 + 24
$$

**Step 4: Add.**

$$
3+8+15+24 = 50
$$

**Answer:** $50$.

---

#### Worked Example 2: Compressing

**Problem.** Write $5 + 8 + 11 + 14 + 17 + 20$ in sigma notation.

**Step 1: Find the rule.** The terms go up by 3 each time, so the rule involves $3k$. At $k=1$ we need 5, but $3(1) = 3$, which is 2 short. Try $3k+2$: $k=1 \to 5$ ✓, $k=2 \to 8$ ✓. *Reason:* a constant difference means a rule of the form (difference)$\cdot k$ + (adjustment), which you met in explicit rules for sequences.

**Step 2: Find the bounds.** The first term corresponds to $k=1$. There are 6 terms, so the last is $k=6$. Check: $3(6)+2 = 20$ ✓.

**Step 3: Write it.**

$$
\sum_{k=1}^{6} (3k+2)
$$

*Note:* the answer is not unique. Starting the counter at 0 gives $\sum_{k=0}^{5}(3k+5)$, which is the same sum. This is index shifting, covered next.

---

### Index Shifting

Shifting means re-labeling the counter so the bounds change but the sum does not. The rule: **if you change the bounds, you must change the summand to compensate.**

**Example.** Rewrite $\displaystyle\sum_{k=1}^{4} k^2$ so that the index starts at 0.

**Step 1: Introduce a new index.** Let $j = k - 1$. When $k=1$, $j=0$; when $k=4$, $j=3$. So the new bounds are $0$ to $3$.

**Step 2: Express the old index using the new one.** From $j=k-1$ we get $k = j+1$.

**Step 3: Substitute into the summand.** $k^2$ becomes $(j+1)^2$.

**Result:**

$$
\sum_{k=1}^{4} k^2 = \sum_{j=0}^{3} (j+1)^2
$$

**Verification by expanding both sides:**

- Left: $1^2 + 2^2 + 3^2 + 4^2 = 1+4+9+16$
- Right: $(0+1)^2+(1+1)^2+(2+1)^2+(3+1)^2 = 1+4+9+16$ ✓

```mermaid
flowchart LR
  A["Old sum: k runs 1 to 4"] --> B["Define j = k - 1"]
  B --> C["New bounds: j = 0 to 3"]
  B --> D["Solve for old index: k = j + 1"]
  D --> E["Rewrite summand: replace k with (j+1)"]
  C --> F["New sum: j = 0 to 3 of (j+1)^2"]
  E --> F
```

The diagram shows that the bounds and the summand are changed **together**, from the same definition $j=k-1$. Changing only one of them changes the value of the sum.

---

### Linearity of Sums

Two facts let you break a sum into simpler pieces.

**Fact 1 (sum of sums splits):**

$$
\sum_{k=1}^{n} (a_k + b_k) = \sum_{k=1}^{n} a_k + \sum_{k=1}^{n} b_k
$$

**Fact 2 (constant factors come out):**

$$
\sum_{k=1}^{n} c\,a_k = c\sum_{k=1}^{n} a_k
$$

**Why they work.** Expand with $n=3$:

$$
(a_1+b_1)+(a_2+b_2)+(a_3+b_3)
$$

Addition is commutative and associative, so we may regroup all the $a$'s and all the $b$'s:

$$
(a_1+a_2+a_3)+(b_1+b_2+b_3)
$$

Fact 2 is the **distributive property** again, in a longer version:

$$
c a_1 + c a_2 + c a_3 = c(a_1+a_2+a_3)
$$

This is the spiral link: sigma notation does not introduce a new law, it applies the distributive property to many terms at once.

**A constant summand.** If the summand does not contain the index, each term is the same number, so $\sum_{k=1}^{n} c = n\cdot c$ (adding $c$ to itself $n$ times).

#### The product trap

Linearity covers **sums** and **constant multiples**. It does **not** cover products of two changing quantities:

$$
\sum_{k=1}^{n} a_k b_k \;\neq\; \left(\sum_{k=1}^{n} a_k\right)\left(\sum_{k=1}^{n} b_k\right)\quad\text{(in general)}
$$

**Counterexample (recall: one failure disproves a "for all" claim).** Take $a_k = b_k = k$ and $n=2$.

- Left: $\sum_{k=1}^{2} k\cdot k = 1\cdot 1 + 2\cdot 2 = 5$
- Right: $(1+2)(1+2) = 9$

Since $5\neq 9$, the claimed rule is false. The right side, when expanded, produces cross terms like $a_1 b_2$ that the left side never contains.

---

### Faded Example

**Problem.** Evaluate $\displaystyle\sum_{k=1}^{4} (2k+3)$ using linearity.

**Step 1 (given):** Split the sum:

$$
\sum_{k=1}^{4} 2k + \sum_{k=1}^{4} 3
$$

**Step 2 (given):** Pull the constant factor out of the first sum:

$$
2\sum_{k=1}^{4} k + \sum_{k=1}^{4} 3
$$

**Step 3 (your turn):** Evaluate $\sum_{k=1}^{4} k$ by expanding, and evaluate $\sum_{k=1}^{4} 3$ using the constant-summand fact.

**Step 4 (your turn):** Combine.

> [!question] Fill in Steps 3 and 4.
>
> > [!check]- Answer & Why  
> > **Step 3:** $\sum_{k=1}^{4} k = 1+2+3+4 = 10$. The second sum has 4 terms, each equal to 3, so it equals $4\cdot 3 = 12$.
> >
> > **Step 4:** $2(10)+12 = 20+12 = 32$.
> >
> > **Why it is right:** check by direct expansion: $5+7+9+11 = 32$ ✓. The most common slip is writing $\sum_{k=1}^{4} 3 = 3$ (forgetting that the sum has four copies of 3) instead of $12$.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| Counting terms from $m$ to $n$ | Using $n-m$ | Use $n-m+1$ |
| Sum from $0$ to $n$ | Believing it has $n$ terms | It has $n+1$ terms |
| Shifting the index | Changing the bounds but not the summand (or the reverse) | Define $j=k\pm s$, solve for $k$, change both |
| $\sum a_kb_k$ | Splitting into $(\sum a_k)(\sum b_k)$ | Never; expand and add term by term |
| $\sum_{k=1}^n c$ | Answering $c$ | Answer $nc$ |
| Pulling out a factor | Pulling out something that contains $k$ | Only constants (not depending on the index) come out |
| Bounds with upper $<$ lower | Treating it as a normal sum | Convention: an empty sum equals $0$ [Inference: this is the standard convention; this unit does not rely on it further] |

**Using the dummy index outside the sum.** After $\sum_{k=1}^{5} 3k = 45$, the letter $k$ no longer exists. Writing "$k = $ something" about it is meaningless.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> (a) How many terms does $\displaystyle\sum_{k=3}^{9} (2k-1)$ have? Expand its first three and last two terms.  
> (b) Use linearity to evaluate $\displaystyle\sum_{k=1}^{5} (4k - 2)$.
>
> > [!check]- Answer & Why  
> > (a) $9-3+1 = 7$ terms. The terms are $k=3:5,\; k=4:7,\; k=5:9,\;\dots,\; k=8:15,\; k=9:17$. Written out: $5+7+9+\cdots+15+17$.
> >
> > (b) Split and factor: $4\sum_{k=1}^{5} k - \sum_{k=1}^{5} 2 = 4(1+2+3+4+5) - 5\cdot 2 = 4(15) - 10 = 50$. Check by expansion: $2+6+10+14+18 = 50$ ✓.
> >
> > **Why:** part (a) tests the $n-m+1$ count; part (b) tests splitting, pulling out the constant 4, and recognizing that $\sum_{k=1}^{5} 2$ is five copies of 2.

> [!question] Problem 2 (transfer)  
> (a) Rewrite $\displaystyle\sum_{k=3}^{7} k^2$ with the index starting at 1.  
> (b) A student claims $\displaystyle\sum_{k=1}^{3} k\cdot 2^k = \left(\sum_{k=1}^{3} k\right)\left(\sum_{k=1}^{3} 2^k\right)$. Decide whether the claim is true by evaluating both sides.
>
> > [!check]- Answer & Why  
> > (a) Let $j = k-2$. Then $k=3 \to j=1$ and $k=7 \to j=5$, and $k=j+2$. Result: $\displaystyle\sum_{j=1}^{5} (j+2)^2$. Check: $9+16+25+36+49$ on the left; $(1+2)^2+\dots+(5+2)^2 = 9+16+25+36+49$ ✓ (5 terms both ways).
> >
> > (b) Left: $1\cdot 2 + 2\cdot 4 + 3\cdot 8 = 2+8+24 = 34$. Right: $(1+2+3)(2+4+8) = 6\cdot 14 = 84$. Since $34\neq 84$, the claim is **false**. A sum of products is not the product of sums.

---

### Retention Anchors

**Decision triggers**

- See a long patterned sum → find the rule for the $k$-th term, then the first and last index values.
- See $\Sigma$ with unfamiliar bounds → count terms with $n-m+1$ and expand a few to be sure.
- Want different bounds → define $j=k\pm s$, change **both** bounds and summand.
- See a sum of sums or a constant multiple → use linearity.

**Invariants**

- The index is a dummy letter: renaming it never changes the value.
- Re-indexing never changes the list of terms, only how they are labeled.
- Linearity is the distributive property applied to many terms.

**Error traps**

- $\sum a_kb_k \ne (\sum a_k)(\sum b_k)$.
- A sum from $0$ to $n$ has $n+1$ terms, not $n$.
- $\sum_{k=1}^{n} c = nc$, not $c$.

*Next unit preview:* Arithmetic and Geometric Series applies these tools to sums whose terms follow a constant-difference or constant-ratio pattern.
