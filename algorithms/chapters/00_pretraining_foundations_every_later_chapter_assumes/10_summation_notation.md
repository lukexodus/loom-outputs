## Summation notation

### Advance Organizer

**Goal.** By the end you can turn an accumulating loop into sigma notation and back. You can also derive the formula for $1 + 2 + \dots + n$ yourself by pairing terms, so you never have to remember it.

**What you already know, in one line each.**

- *Loops and arrays (ch00.it04):* an accumulator starts at 0, and each pass through a loop adds something to it.
- *Multi-step rewriting (ch00.it06):* you can expand, factor, and substitute an expression for a symbol without changing its value.

**When to use this.** Use it whenever a quantity is built by adding many similar pieces, such as the total work done by a loop. In this course you will often need a short, exact formula for such a total instead of a long list of additions.

**Default assumption.** Throughout this unit, $n$ is a positive whole number.

> [!question] Entry Prediction  
> A sum runs over $i = 3, 4, 5, 6, 7$. A friend says: "The number of terms is the top minus the bottom, so $7 - 3 = 4$ terms."
>
> 1. Is your friend right? Count the terms.
> 2. Which step of "top minus bottom" went wrong?
> 3. Without any trick, how would you add $1 + 2 + \dots + 100$, and why would you not want to do that for $n = 1{,}000{,}000$?

> [!check]- Answer & Why
>
> 1. There are **5** terms: 3, 4, 5, 6, 7. Your friend is off by one.
> 2. Subtracting counts the *gaps between* the numbers (3→4, 4→5, 5→6, 6→7, which is 4 gaps). Both endpoints are terms, so there is one more term than gaps. The correct count is $\text{top} - \text{bottom} + 1$.
> 3. Adding one at a time takes 99 additions for $n = 100$ and about a million for $n = 1{,}000{,}000$. The pairing idea below replaces all of that with one multiplication and one halving.

---

### Conceptual Why + Worked Example

#### Concrete: a loop you can run in your head

```python
total = 0
for i in range(2, 6):     # i takes the values 2, 3, 4, 5
    total += i * i
```

Trace it: $\text{total}$ goes $0 \to 4 \to 13 \to 29 \to 54$. The loop adds $2^2 + 3^2 + 4^2 + 5^2$.

#### Representational: the same thing in sigma notation

Mathematicians write "add these pieces up" with the Greek capital letter sigma, $\Sigma$. It has three parts:

$$
\sum_{i=2}^{5} i^2
$$

| Part | Where it sits | Meaning | In the loop |
| --- | --- | --- | --- |
| **Index** | below, e.g. $i$ | the counter that changes from term to term | the loop variable `i` |
| **Bounds** | below (start) and above (stop) | first and last value of the index, **both included** | start of `range`, and one *less* than its stop value |
| **Summand** | to the right, e.g. $i^2$ | the formula for one term, using the index | the line `total += i * i` |

The accumulator starting at 0 is implied by the notation, so it is not written.

```mermaid
flowchart LR
  subgraph Code["Loop"]
    C1["total = 0"]
    C2["for i in range(2, 6)"]
    C3["total += i * i"]
  end
  subgraph Sig["Sigma form"]
    S1["start from 0 (implicit)"]
    S2["index i from 2 to 5 (both ends included)"]
    S3["summand: i squared"]
  end
  C1 --> S1
  C2 --> S2
  C3 --> S3
```

Notice the trap in the middle row. `range(2, 6)` *stops before* 6, so the sigma's top bound is **5**. Sigma bounds always include both ends.

#### Counting terms

A sum from $i = a$ to $i = b$ has $b - a + 1$ terms. For $a = 2$ and $b = 5$ that gives $5 - 2 + 1 = 4$ terms, matching the loop above. A sum of the constant $c$ over $n$ terms is $n \cdot c$, because you are adding $c$ to itself $n$ times.

---

#### Two rules that let you rearrange a sum

Write a sum out in full and these rules become visible.

**Pulling out a constant.** A constant is a number that does not change with $i$.

$$
\sum_{i=1}^{3} 5i = 5\cdot 1 + 5\cdot 2 + 5\cdot 3 = 5(1+2+3) = 5\sum_{i=1}^{3} i
$$

This is just factoring (ch00.it06) with a common factor $5$ in every term.

**Splitting a sum.** If the summand is itself a sum of pieces, you can add the pieces separately.

$$
\sum_{i=1}^{3} (i + 4) = (1+4) + (2+4) + (3+4) = (1+2+3) + (4+4+4) = \sum_{i=1}^{3} i + \sum_{i=1}^{3} 4
$$

This only reorders additions, which is always allowed.

> **Refuting a tempting rule.** It is *not* true that a sum of products equals the product of sums. Take $i = 1, 2$ with $a_1 = 1,\ a_2 = 2$ and $b_1 = 3,\ b_2 = 4$:
>
> $$
> \sum a_i b_i = 1\cdot 3 + 2\cdot 4 = 11 \qquad\text{but}\qquad \Big(\sum a_i\Big)\Big(\sum b_i\Big) = 3 \cdot 7 = 21.
> $$
>
> Pulling out works only for a factor that is **the same in every term**. A factor like $i$ changes from term to term, so it cannot leave.

---

#### Arithmetic series: $1 + 2 + \dots + n$ by pairing

An *arithmetic series* is a sum where each term is a fixed amount bigger than the one before. The simplest one is $1 + 2 + \dots + n$.

**Concrete, $n = 10$.** Pair the first with the last, the second with the second-to-last, and so on:

| Pair | Sum |
| --- | --- |
| $1 + 10$ | 11 |
| $2 + 9$ | 11 |
| $3 + 8$ | 11 |
| $4 + 7$ | 11 |
| $5 + 6$ | 11 |

There are 5 pairs, each worth 11, so the total is $5 \times 11 = 55$. *Why every pair matches:* moving one step up from the left end means moving one step down from the right end, so the two changes cancel.

**General $n$, without worrying about odd or even.** If $n$ is odd, one middle term has no partner. To avoid that, write the sum twice, once forwards and once backwards, and add them column by column:

|  | $i=1$ | $i=2$ | $i=3$ | $\dots$ | $i=n$ |  |
| --- | --- | --- | --- | --- | --- | --- |
| $S$ forwards | $1$ | $2$ | $3$ | $\dots$ | $n$ | $= S$ |
| $S$ backwards | $n$ | $n-1$ | $n-2$ | $\dots$ | $1$ | $= S$ |
| column sum | $n+1$ | $n+1$ | $n+1$ | $\dots$ | $n+1$ | $= 2S$ |

There are $n$ columns, each equal to $n+1$. So $2S = n(n+1)$, and dividing both sides by 2:

$$
\boxed{\sum_{i=1}^{n} i = \frac{n(n+1)}{2}}
$$

**Sanity check:** for $n = 10$ this gives $\frac{10 \cdot 11}{2} = 55$, which matches the pairing.

---

#### Worked example: a sum that needs both rules

**Problem.** Find a closed form for $\displaystyle\sum_{i=1}^{n} (3i + 2)$.

1. **Split** the summand into its two pieces, because addition can be reordered:

   $$
   \sum_{i=1}^{n} (3i+2) = \sum_{i=1}^{n} 3i + \sum_{i=1}^{n} 2.
   $$
2. **Pull out** the constant 3 from the first sum, because 3 is the same in every term:

   $$
   = 3\sum_{i=1}^{n} i + \sum_{i=1}^{n} 2.
   $$
3. **Evaluate each piece.** The first sum is $\frac{n(n+1)}{2}$ from the pairing formula. The second adds the constant 2 exactly $n$ times, so it is $2n$:

   $$
   = 3\cdot\frac{n(n+1)}{2} + 2n.
   $$
4. **Check with a small case.** For $n = 4$ the terms are $5, 8, 11, 14$, which total $38$. The formula gives $3\cdot\frac{4\cdot 5}{2} + 8 = 30 + 8 = 38$. ✓

---

### Faded Example

**Problem.** Find a closed form for $\displaystyle\sum_{i=1}^{n} (4i + 1)$. Fill in blanks (a) to (d).

1. Split: $\displaystyle\sum_{i=1}^{n} (4i+1) = \sum_{i=1}^{n} 4i + \sum_{i=1}^{n} 1$.
2. Pull out the constant: $= \underline{\ \text{(a)}\ }\displaystyle\sum_{i=1}^{n} i + \sum_{i=1}^{n} 1$.
3. Evaluate: the first sum becomes $\underline{\ \text{(b)}\ }$, and the second becomes $\underline{\ \text{(c)}\ }$.
4. Simplify to a single expression $\underline{\ \text{(d)}\ }$, then check with $n = 3$.

> [!question] Fill in (a), (b), (c), (d)  
> Do this on paper before opening the answer.

> [!check]- Answer & Why
>
> - **(a)** $4$. It is the same in every term, so it can leave the sum.
> - **(b)** $\dfrac{n(n+1)}{2}$, the pairing formula. After the 4 is pulled out, the plain $\sum i$ is what remains.
> - **(c)** $n$. Adding the constant 1 over $n$ terms gives $n \cdot 1$.
> - **(d)** $4\cdot\dfrac{n(n+1)}{2} + n = 2n(n+1) + n = 2n^2 + 3n$. The 4 and the 2 in the denominator combine to $2$, then you expand and combine the $2n$ and $n$.
>
> **Check, $n=3$:** terms are $5, 9, 13$, total $27$. The formula gives $2\cdot 9 + 9 = 27$. ✓

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Counting terms from bounds $a$ to $b$ | Writing $b - a$ and missing a term | Use $b - a + 1$. Check on a tiny case such as $a = b$, which is one term. |
| Translating `range(a, b)` to sigma | Using $b$ as the top bound | The loop stops *before* $b$, so the top bound is $b - 1$. |
| Sum starts at $a > 1$, e.g. $\sum_{i=5}^{20} i$ | The formula $\frac{n(n+1)}{2}$ assumes a start at 1 | Subtract the part you do not want: $\sum_{i=1}^{20} i - \sum_{i=1}^{4} i = 210 - 10 = 200$. |
| Pulling out a factor that depends on $i$ | $\sum i \cdot i \ne i\sum i$. The $i$ outside would have no meaning. | Only factors free of the index can leave. |
| Sum of products / sum of squares | $\sum i^2 \ne \big(\sum i\big)^2$. For $i=1..3$ that is $14$ against $36$. | Sums do not distribute over multiplication. Evaluate $\sum i^2$ separately. |
| Top bound smaller than bottom bound | No index value fits, so there are no terms | The sum is $0$, just as a loop that never runs leaves the accumulator at $0$. |
| Index name | Reusing the bound's letter as the index, as in $\sum_{i=1}^{i} i$ | The index name is a dummy, so $\sum_{i=1}^{n} i = \sum_{k=1}^{n} k$. Keep it distinct from $n$. |

The pairing formula also depends on the terms being **consecutive whole numbers**. If the step between terms were different, the columns would still add to one constant, but that constant would no longer be $n+1$.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A (unassisted)  
> This loop runs with a positive integer $n$:
>
> 
>
```python
total = 0
for i in range(0, n):
    total += 2 * i + 1
```
>
> 1. Write the value of `total` in sigma notation, with correct bounds.
> 2. Find a closed form in terms of $n$ using splitting, pulling out a constant, and the pairing formula. (Hint: the pairing formula starts at 1 and stops at $n$. Here the sum for $i$ runs $0$ to $n-1$.)
> 3. Check your answer for $n = 3$ by running the loop by hand.
>
> **Problem B (transfer).** Find $100 + 101 + 102 + \dots + 200$ without adding term by term. Use a method from this unit.

> [!check]- Answer & Why  
> **Problem A.**
>
> 1. `range(0, n)` gives $i = 0, 1, \dots, n-1$, so $\displaystyle\text{total} = \sum_{i=0}^{n-1} (2i + 1)$. The top bound is $n-1$ because `range` stops before $n$.
> 2. Split and pull out the 2: $2\displaystyle\sum_{i=0}^{n-1} i + \sum_{i=0}^{n-1} 1$.
>    - The $i=0$ term contributes nothing, so $\sum_{i=0}^{n-1} i = \sum_{i=1}^{n-1} i$. This is the pairing formula with $n$ replaced by $n-1$, which gives $\frac{(n-1)n}{2}$.
>    - The constant sum has $(n-1) - 0 + 1 = n$ terms, so it equals $n$.
>    - Together: $2\cdot\frac{(n-1)n}{2} + n = n(n-1) + n = n^2$.
> 3. For $n=3$ the loop adds $1 + 3 + 5 = 9 = 3^2$. ✓
>
> **Problem B.** There are $200 - 100 + 1 = 101$ terms. First plus last is $100 + 200 = 300$, which is the column sum if you write the series forwards and backwards. So $2S = 101 \cdot 300$ and $S = \frac{101 \cdot 300}{2} = 15150$.
>
> Cross-check using subtraction: $\sum_{i=1}^{200} i - \sum_{i=1}^{99} i = 20100 - 4950 = 15150$. ✓ Both methods agree, and neither needed a memorised formula for a start other than 1.

---

### Retention Anchors

**Decision triggers**

- A loop with `total += (something using i)` means **a sum**. Write it as $\sum$ and note which values $i$ actually takes.
- You see $1 + 2 + \dots + n$ or any run of equally spaced numbers, so **pair first with last** (or write the sum forwards and backwards).
- A summand with `+` inside means **split**. A number multiplying the whole summand and not involving $i$ means **pull it out**.

**Invariants (always true)**

- Number of terms from $a$ to $b$ is $b - a + 1$.
- Pairing: forwards plus backwards gives $n$ columns, each equal to first plus last.
- $\displaystyle\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$, and $\displaystyle\sum_{i=1}^{n} c = nc$ for any constant $c$.

**Common error traps**

- Counting $b - a$ terms instead of $b - a + 1$.
- Copying `range`'s stop value as the sigma's top bound.
- Pulling out a factor that changes with $i$.
- Treating a sum of products as the product of sums.
- Using $\frac{n(n+1)}{2}$ directly when the sum does not start at 1. Subtract the missing head instead.

**Looking ahead.** The next unit asks what to do when each term is a fixed multiple of the one before it (doubling, halving) instead of a fixed amount bigger.
