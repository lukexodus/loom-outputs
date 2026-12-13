## Loop invariants: initialization, maintenance, exit

### Advance Organizer

**Goal.** By the end you can write, for a simple array loop, a statement called a *loop invariant* and prove in writing that it supports the correctness of the whole loop.

**What you already have.**

- From specifications and testing (ch03.it01): a *contract* says "if the precondition holds on input, the output satisfies the postcondition," and tests can reveal bugs but never prove there are none.
- From loops and arrays (ch00.it04): a loop is repeated state update, and an accumulator is a variable that builds up a result one step at a time.
- From induction (ch00.it13): to prove a claim for every step, prove a base case, then prove "if true at step $k$, then true at step $k+1$."

**When this procedure applies.** Use it when you must convince a skeptical reader that a loop computes what its postcondition says, for *every* valid input rather than the few you tried.

**Scope.** This unit proves that *if* the loop finishes, the answer is right. Proving that the loop does finish is the next unit's job. Here, take for granted that our loops stop.

---

> [!question] Entry Prediction  
> Here is a loop that sums an array, traced on `A = [3, 1, 4]` (so $n = 3$). Each row shows the values the moment the test `i < n` is evaluated.
>
> 
>
```
s = 0
i = 0
while i < n:
    s = s + A[i]
    i = i + 1
```
>
| Test # | `i` | `s` |
| --- | --- | --- |
| 1 | 0 | 0 |
| 2 | 1 | 3 |
| 3 | 2 | 4 |
| 4 | 3 | 8 |
>
> The postcondition is "`s` is the sum of all of `A`." Row 2 shows `s = 3`, which is not the sum of all of `A`. So what statement linking `s`, `A`, and `i` is true in **every** row?

> [!check]- Answer & Why  
> `s` equals the sum of the first `i` elements of `A`, that is $A[0] + A[1] + \dots + A[i-1]$.
>
> Check: row 1 has `i = 0` and an empty sum, which is $0$. Row 2 has $A[0] = 3$. Row 3 has $3 + 1 = 4$. Row 4 has $3 + 1 + 4 = 8$.
>
> The postcondition ("`s` is the sum of *all* of `A`") is only true in the last row. The statement above is true in *every* row, and that is the kind of statement we are hunting for. Naive reasoning fails here because it tries to prove the postcondition at every step, and it is false in the middle of the loop.

---

### Conceptual Why + Worked Example

#### The idea

A **loop invariant** is a statement that is true *every time the loop test is about to be evaluated*: before the first iteration, between iterations, and after the last. The word "invariant" means "does not change from true to false." The variables `s` and `i` change constantly, but the *relationship* between them stays fixed.

An invariant earns its keep through three obligations:

| Obligation | What you prove | Why it is enough |
| --- | --- | --- |
| **Initialization** | The invariant is true just before the test is evaluated the first time. | It is the base case. |
| **Maintenance** | If the invariant is true at a test and the test passes (so the body runs), it is true again at the next test. | It is the inductive step. |
| **Exit** | When the test finally fails, invariant + failed test imply the postcondition. | It turns "true at every test" into "the answer is right." |

#### Why this is induction in disguise

Let $P(k)$ mean: "the invariant is true at the $k$-th time the test is evaluated."

- Initialization proves $P(1)$, the base case.
- Maintenance proves "$P(k)$ and the test passes $\Rightarrow P(k+1)$," the inductive step. Its hypothesis is exactly where we get to *use* the invariant.
- Induction then gives $P(k)$ for every test that occurs, **including the last one**, the evaluation where the test fails.

```mermaid
flowchart TD
    A["Before loop: s = 0, i = 0"] -->|"Initialization: invariant I holds"| T{"Test: i < n ?"}
    T -->|"true: I holds and i < n"| B["Body: s = s + A[i], then i = i + 1"]
    B -->|"Maintenance: I holds again"| T
    T -->|"false: I holds and i >= n"| E["Exit: I plus failed test gives the postcondition"]
```

The arrows leaving the test are the only places the invariant is promised. Inside the body it is *not* promised, as the next section shows.

---

#### Worked example: proving `array_sum`

```
def array_sum(A):          # precondition: A is an array of n numbers, n >= 0
    n = len(A)
    s = 0
    i = 0
    while i < n:
        s = s + A[i]
        i = i + 1
    return s               # postcondition: returns A[0] + ... + A[n-1]
```

**Postcondition in sigma notation:** $s = \sum_{j=0}^{n-1} A[j]$.

**Invariant $I$** (a statement with two parts):

$$
0 \le i \le n \quad\text{and}\quad s = \sum_{j=0}^{i-1} A[j]
$$

An *empty sum* (upper bound below lower bound) is defined to be $0$, which matches how an accumulator starts.

**Step 1: Initialization.** Just before the first test, `s = 0` and `i = 0`.

- *Part one:* $0 \le 0 \le n$ holds because $n = \texttt{len}(A) \ge 0$.
- *Part two:* with $i = 0$, the sum $\sum_{j=0}^{-1} A[j]$ is empty, so it equals $0 = s$. ✓

*Why this step matters:* it is the base case. Without it, the induction has nothing to start from.

**Step 2: Maintenance.** Assume $I$ holds at some test with the values $i, s$, and assume the test passes, so $i < n$. The body runs and produces new values $s' = s + A[i]$ and $i' = i + 1$.

- *Part two:* $s' = s + A[i] = \sum_{j=0}^{i-1} A[j] + A[i] = \sum_{j=0}^{i} A[j] = \sum_{j=0}^{i'-1} A[j]$. ✓ (The first equality *uses* the hypothesis $I$. This is the one place it enters.)
- *Part one:* $i \ge 0$ gives $i' = i + 1 \ge 1 \ge 0$. Since $i < n$ and both are integers, $i + 1 \le n$, so $i' \le n$. ✓

**Step 3: Exit.** Suppose the test fails: $i \ge n$ is not-($i < n$). The invariant gives $i \le n$. Together, $i = n$. Substituting into part two: $s = \sum_{j=0}^{n-1} A[j]$, which is the postcondition. ✓

*Why part one of the invariant matters:* the failed test alone says only $i \ge n$. Without $i \le n$ we could not conclude $i = n$.

---

#### Two misconceptions, refuted

**"The invariant must hold after every line of the body."** No. It is promised only at the test. Look inside one pass, after `s = s + A[i]` but before `i = i + 1`: at that moment `s` already includes `A[i]` while `i` has not moved, so $s = \sum_{j=0}^{i-1} A[j]$ is **false**. The body is allowed to break the invariant temporarily, as long as it is restored by the time control returns to the test.

**"The invariant is just the postcondition restated."** No. Try $s = \sum_{j=0}^{n-1} A[j]$ as the invariant. Initialization fails at once: before the loop `s = 0`, but for `A = [3, 1, 4]` the sum is $8$. A useful invariant is true at the *start*, true in the *middle*, and only becomes the postcondition at the *end*. It mentions the loop variable `i`, which the postcondition never does.

---

### Faded Example

Here is a second loop. The invariant and the initialization step are done for you. You supply the rest.

```
def sum_to(n):             # precondition: n is an integer, n >= 0
    s = 0
    k = 1
    while k <= n:
        s = s + k
        k = k + 1
    return s               # postcondition: s = 1 + 2 + ... + n = n(n+1)/2
```

**Invariant $J$:** $1 \le k \le n+1$ and $s = \dfrac{(k-1)k}{2}$.

**Initialization (done).** Before the loop, `k = 1` and `s = 0`. Then $1 \le 1 \le n+1$ since $n \ge 0$, and $\frac{(1-1)\cdot 1}{2} = 0 = s$. ✓

> [!question] Fading step A: Maintenance  
> Assume $J$ holds with values $k, s$ and the test passes ($k \le n$). The body gives $s' = s + k$ and $k' = k + 1$. Prove both parts of $J$ for $s', k'$.

> [!check]- Answer & Why  
> *Part two:* $s' = s + k = \dfrac{(k-1)k}{2} + k$ (using the hypothesis $J$). Put over a common denominator: $\dfrac{(k-1)k + 2k}{2} = \dfrac{k(k+1)}{2}$. Since $k' = k+1$, we have $\dfrac{(k'-1)k'}{2} = \dfrac{k(k+1)}{2}$. ✓
>
> *Part one:* $k' = k+1 \ge 2 \ge 1$. Since the test passed, $k \le n$, so $k' = k + 1 \le n + 1$. ✓
>
> The *why*: the hypothesis is used exactly once, to replace `s` with its closed form. Everything after that is algebra.

> [!question] Fading step B: Exit  
> The test `k <= n` fails. Show that $J$ plus the failed test gives the postcondition $s = \frac{n(n+1)}{2}$.

> [!check]- Answer & Why  
> A failed test means $k \le n$ is false, so $k > n$, and since these are integers, $k \ge n+1$. Invariant part one gives $k \le n+1$. Together, $k = n+1$.
>
> Substitute into part two: $s = \dfrac{(k-1)k}{2} = \dfrac{n(n+1)}{2}$. ✓
>
> The *why*: once again the "upper bound" half of the invariant is what pins `k` down exactly. A failed test alone gives only an inequality.

---

### Boundary Conditions & Failure Modes

The procedure is only as good as the invariant you choose. Each row shows one way it can break.

| Situation | Which obligation fails | Why |
| --- | --- | --- |
| Invariant is "$s = \sum_{j=0}^{n-1} A[j]$" (postcondition restated) | Initialization | `s` starts at $0$, not at the total. |
| Invariant is just "$i \ge 0$" | Exit | It is true and maintained, but it says nothing about `s`, so the postcondition does not follow. |
| Invariant is $s = \sum_{j=0}^{i-1} A[j]$ with the bound $i \le n$ omitted | Exit | The failed test gives only $i \ge n$, so you cannot conclude $i = n$. |
| Bug: body says `s = s + A[i+1]` | Maintenance | The new `s` is not the sum of the first $i+1$ elements. The failed proof points at the bug. |
| Loop body is empty: `while i < n: pass` | Nothing fails! | The invariant is trivially maintained forever, yet the loop never stops. |

**The last row is the limit of this unit.** An invariant proof shows: *if* the loop exits, the answer is right. It cannot show that the loop *does* exit. That is why this guarantee is called *partial correctness*. Proving the loop stops is a separate argument, and it is the subject of the next unit.

**Also remember:** a proof is only valid under the precondition. If `A` could be something other than an array of numbers, "$s + A[i]$" might not even make sense.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)
>
> 
>
```
def count_equal(A, x):     # precondition: A is an array of n values
    c = 0
    i = 0
    while i < len(A):
        if A[i] == x:
            c = c + 1
        i = i + 1
    return c               # postcondition: c = number of positions j with A[j] == x
```
>
> State an invariant, then write the three proofs: initialization, maintenance, exit.

> [!check]- Answer & Why  
> **Invariant:** $0 \le i \le n$ and $c$ equals the number of positions $j$ with $0 \le j < i$ and $A[j] = x$.
>
> **Initialization:** $c = 0$, $i = 0$. There are no positions $j$ with $0 \le j < 0$, so the count is $0 = c$. And $0 \le 0 \le n$. ✓
>
> **Maintenance:** assume the invariant and $i < n$. Split into two cases, because the body has an `if`:
>
> - If $A[i] = x$: `c` goes up by $1$, and position $i$ is a new matching position among $0 \le j < i+1$. The count rises by exactly $1$. ✓
> - If $A[i] \ne x$: `c` is unchanged, and position $i$ is not a match. The count is unchanged. ✓
>
> In both cases `i` becomes $i+1 \le n$ (integers, $i < n$), so $0 \le i+1 \le n$. ✓
>
> **Exit:** test fails, so $i \ge n$; with $i \le n$ we get $i = n$. Then the invariant says $c$ counts matches among all positions $0 \le j < n$, which is the postcondition. ✓
>
> *The why:* a conditional in the body means maintenance must be checked on **every branch**. Skipping a branch is the most common hole in these proofs.

> [!question] Problem 2 (transfer: no array this time)
>
> 
>
```
def power(b, m):           # precondition: b is a number, m is an integer, m >= 0
    r = 1
    k = 0
    while k < m:
        r = r * b
        k = k + 1
    return r               # postcondition: r = b^m
```
>
> Find an invariant and prove all three obligations. Which part of your invariant plays the role of "$0 \le i \le n$" from `array_sum`?

> [!check]- Answer & Why  
> **Invariant:** $0 \le k \le m$ and $r = b^k$.
>
> **Initialization:** $r = 1 = b^0$ and $0 \le 0 \le m$. ✓
>
> **Maintenance:** assume the invariant and $k < m$. New values: $r' = r \cdot b = b^k \cdot b = b^{k+1} = b^{k'}$ (using the hypothesis, then the exponent law for products). Also $k' = k + 1 \le m$ since integers and $k < m$. ✓
>
> **Exit:** failed test gives $k \ge m$; with $k \le m$, $k = m$. So $r = b^m$. ✓
>
> The bound "$0 \le k \le m$" plays the role of "$0 \le i \le n$": it lets the failed test pin the counter to an exact value. The shape of the proof is identical even though no array appears. The pattern is the three obligations, not the particular loop.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A loop and a postcondition to justify | Write the invariant first, then the three obligations in order. |
| An accumulator that does not equal the answer until the end | The invariant must relate it to the loop variable. |
| An exit that needs a *value* ($i = n$), not just an inequality | Include both bounds of the counter in the invariant. |
| An `if` inside the body | Check maintenance on every branch. |

**The three obligations, one line each**

- **Initialization:** true before the first test (base case).
- **Maintenance:** true at a test and body runs $\Rightarrow$ true at the next test (inductive step; the hypothesis is used here).
- **Exit:** invariant + failed test $\Rightarrow$ postcondition.

**Common error traps**

- Demanding the invariant after *every line*. It is only promised at the test.
- Using the postcondition as the invariant. It usually fails initialization.
- Forgetting the counter's bounds, so the exit step proves only an inequality.
- Checking one branch of an `if` and not the other.
- Claiming the invariant proves the loop *stops*. It does not. That is the next unit.
