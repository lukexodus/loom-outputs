## Deriving a recurrence from recursive code

### Advance Organizer

**Goal.** Given recursive code you have never seen, write down an equation for its cost $T(n)$, including the base case, by counting three things: how many recursive calls run, how big each call's input is, and how much work happens outside those calls.

**What you already have.**

- *ch04.it01:* a recursive function is correct if every call receives a smaller valid instance. The same "smaller instance" fact tells you the sizes in the cost equation.
- *ch01.it03:* a loop's cost is a sum, one term per iteration. You will use this to price the work a call does by itself.
- *ch00.it14:* each call lives in its own stack frame with its own copy of the input. So "a call on size $n$" is a well-defined thing to cost.

**When this applies.** Whenever you want to know how expensive a recursive algorithm is. Deriving the equation is step one. Solving it is the next unit (ch04.it03).

**Three ideas introduced here.**

1. *The cost of a call = the local work it does + the costs of the recursive calls it makes.*
2. *Base-case cost:* the cost of a call that makes no further calls. It is a plain constant.
3. *Reading off* $T(n) = a\,T(n/b) + f(n)$ or $T(n) = T(n-1) + f(n)$ from code. Here $a$ is the number of recursive calls that run, $n/b$ or $n-1$ is each call's input size, and $f(n)$ is the local work.

**Cost convention for this unit.** A *primitive operation* is one unit-cost step: a comparison, an arithmetic operation, an array read, an assignment, a return. A fixed handful of them is "a constant." We write $c$, $c_0$, $c_1$ for such constants instead of counting each one. The call overhead is folded into the constants.

> [!question] Entry Prediction  
> Here is a recursive binary search. It looks for `x` in the sorted slice `A[lo..hi)`, which is `A[lo]` up to but not including `A[hi]`.
>
> 
>
```python
def find(A, lo, hi, x):
    if hi - lo == 0:
        return -1
    mid = (lo + hi) // 2
    if A[mid] == x:
        return mid
    if A[mid] < x:
        return find(A, mid + 1, hi, x)
    return find(A, lo, mid, x)
```
>
> The text of the code contains **two** recursive calls. Before reading on, predict: should the cost equation contain $2\,T(\cdot)$? What size does each call get?

> [!check]- Answer & Why  
> No. The equation counts calls that **actually run** in one invocation, not calls that are *written* in the source. The two `return find(...)` lines sit under an `if`, so a single invocation runs **at most one** of them. The answer is a single $T(\cdot)$ term, not $2\,T(\cdot)$.
>
> The sizes also differ from "$n-1$". The slice has $n = hi - lo$ elements. Either recursive call receives a slice of at most $\lfloor n/2 \rfloor$ elements. The next sections build this up properly. The trap here is *reading the source text* instead of *tracing what one call does*.

### Conceptual Why + Worked Example

#### Why the equation has this shape

Run any call on an input of size $n$ and watch which steps get executed:

1. Some steps are the call's **own** work: the test, the arithmetic, a loop.
2. Some steps are **recursive calls**. Each of those runs the same function on a smaller input, and that costs $T(\text{smaller size})$ by the definition of $T$.

Total cost is the sum of everything that ran, so **cost of a call = local work + sum of the costs of the recursive calls it makes**. The diagram shows one call with two recursive calls (any number is possible).

```mermaid
flowchart TD
    A["One call on size n: cost T(n)"] --> B["Local work f(n): every step NOT inside a recursive call"]
    A --> C["Recursive call 1: costs T(size1)"]
    A --> D["Recursive call 2: costs T(size2)"]
    B --> E["T(n) = f(n) + T(size1) + T(size2)"]
    C --> E
    D --> E
```

A call with **no** recursive calls (the base case) has only local work, so its cost is a constant. The base case is half the equation. Without it, the equation has no starting point, just as recursive code without a base case never stops.

#### The five-question procedure

| # | Question | Where to look |
| --- | --- | --- |
| 1 | What is the input size $n$? | The quantity that shrinks (an array length, a number, $hi - lo$). Reuse the smaller-instance argument from ch04.it01. |
| 2 | How many recursive calls **run** in one invocation? | Trace the control flow. Branches (`if`/`else`) pick one. Loops and consecutive calls add. This count is $a$. |
| 3 | What size does each call get? | Express each argument in terms of $n$. |
| 4 | What is the local work? | Everything outside the recursive calls. Price loops with sums (ch01.it03). Call it $f(n)$. |
| 5 | What is the base case and its cost? | The `if` that returns without recursing. Its cost is a constant. |

#### Worked example 1: summing a prefix

```python
def total(A, k):          # sums A[0], ..., A[k-1]
    if k == 0:
        return 0
    return total(A, k - 1) + A[k - 1]
```

1. **Size.** The argument that shrinks is `k`, so $n = k$. *Rationale:* `k` decreases each call and the base case tests it. That is the same quantity an induction proof would use.
2. **Calls that run.** One: `total(A, k - 1)`. *Rationale:* there is no branch and no loop, so exactly one call per invocation. $a = 1$.
3. **Size of that call.** $n - 1$. *Rationale:* the argument is literally `k - 1`.
4. **Local work.** One comparison, one subtraction, one array read, one addition, one return. That is a fixed number of steps, so call it $c$. *Rationale:* none of these steps depends on $n$, so the local work is a constant.
5. **Base case.** When $n = 0$ the function compares, then returns `0`. That costs a constant $c_0$.

$$
T(0) = c_0, \qquad T(n) = T(n-1) + c \quad \text{for } n \ge 1.
$$

#### Worked example 2: binary search (back to the prediction)

Take $n = hi - lo$ as the size.

1. **Calls that run.** At most one. *Rationale:* after `A[mid] == x` fails, `A[mid] < x` chooses one of the two `return find(...)` lines. We analyze the **worst case** (ch01: cost is the maximum over instances of size $n$), where the search keeps recursing instead of finding `x` early. So $a = 1$.
2. **Size of the call.** The left slice `lo..mid` has $mid - lo = \lfloor n/2 \rfloor$ elements. The right slice `mid+1..hi` has $n - \lfloor n/2 \rfloor - 1 \le \lfloor n/2 \rfloor$ elements. Either way the input is at most $\lfloor n/2 \rfloor$, and the worst case takes $\lfloor n/2 \rfloor$.
3. **Local work.** Subtract, compare, add, divide, read `A[mid]`, two comparisons: constant $c$.
4. **Base case.** An empty slice ($n = 0$) returns `-1` after one comparison: constant $c_0$.

$$
T(0) = c_0, \qquad T(n) = T(\lfloor n/2 \rfloor) + c \quad \text{for } n \ge 1.
$$

**Notation default.** We usually write $n/2$ for $\lfloor n/2 \rfloor$. The $\pm 1$ differences from rounding do not change what kind of equation this is, and we will not track them until they matter.

### A recurrence is an equation, not the answer

Look at the two equations above. $T$ appears on **both sides**. This is a *recurrence*: a rule that defines $T(n)$ using values of $T$ at smaller inputs, just like the recursive definitions you unfolded in ch00.it14.

A recurrence is the **question**, not the answer. It says how costs relate, not how large $T(n)$ is. Take $T(n) = T(\lfloor n/2 \rfloor) + 1$ with $T(1) = 1$ and compute values bottom-up:

| $n$ | 1 | 2 | 3 | 4 | 8 |
| --- | --- | --- | --- | --- | --- |
| $T(n)$ | 1 | 2 | 2 | 3 | 4 |

Each entry is built from an earlier entry. That is just *running the cost rule*, and it gets slow for large $n$. What you want is a formula in $n$ that does not mention $T$. Producing it is a separate skill, and it is the subject of the next unit.

> [!question] Check Your Understanding  
> A classmate says: "I derived $T(n) = T(n-1) + c$, so the algorithm runs in time $c$." What is wrong?

> [!check]- Answer & Why  
> The recurrence is an equation with $T$ on both sides, and it does not say $T(n) = c$. The cost of one call is $c$ *plus the cost of the call below it*, so the total includes many such steps. Deriving the recurrence only translates code into mathematics. You still have to solve it to learn how cost grows with $n$.

### Faded Example

Here the sizes are not halves, and there are two calls. `n // 3` means $\lfloor n/3 \rfloor$.

```python
def f(n):
    if n <= 1:
        return 1
    s = 0
    for i in range(n):      # runs n times
        s += i
    return f(n // 3) + f(n // 3) + s
```

Fill in the blanks. Steps 1 and 2 are done for you.

1. **Size.** The input is $n$.
2. **Base case.** `n <= 1` returns after one comparison: $T(1) = c_0$ (and likewise for $n=0$).
3. **Calls that run:** $a = $ ____
4. **Size of each call:** ____
5. **Local work:** the `for` loop runs ____ iterations, each costing a constant $c_1$. The rest is a constant $c_2$. So $f(n) = $ ____
6. **Assemble** $T(n) = $ ____

> [!question] Fill in 3-6, then open the key  
> Try each blank before opening the key.

> [!check]- Answer & Why  
> 3. $a = 2$. Both `f(n // 3)` calls sit on the same line and neither is in a branch, so both run.  
> 4. Each call gets $\lfloor n/3 \rfloor$.  
> 5. The loop runs $n$ iterations, so the loop costs $c_1 n$. Initializing `s`, the test, the two divisions, the addition, and the return add up to a constant $c_2$. So $f(n) = c_1 n + c_2$.  
> 6. $T(n) = 2\,T(\lfloor n/3 \rfloor) + c_1 n + c_2$ for $n \ge 2$, with $T(1) = c_0$.
>
> **Why it matters:** the `3` in `n // 3` is the *size divisor* ($b = 3$). It is **not** the number of calls. The number of calls ($a = 2$) comes from counting the call expressions that run. In the template $a\,T(n/b) + f(n)$, the numbers $a$ and $b$ are independent and read from different parts of the code.

### Boundary Conditions & Failure Modes

The procedure is mechanical, but each question has a place where it breaks. Check these before trusting a recurrence.

- **Subproblem size is not always $n/2$.** Binary search halves, `total` subtracts one, `f` divides by 3, and some code takes a square root. Always read the size off the argument expression, never from habit. A recurrence with the wrong size describes a different algorithm.
- **Counting calls in the source text.** In binary search the source contains two calls but one runs. Conversely, a call inside a loop runs once per iteration, so `for _ in range(3): h(n // 2)` has $a = 3$ even though `h` appears once in the text.
- **Calls of different sizes.** If one call gets $n-1$ and another gets $n-2$, write **each** term: $T(n-1) + T(n-2) + f(n)$. The template $a\,T(n/b)$ only describes the case where all calls get the same size. Writing this kind of recurrence is fine now. Solving it comes later.
- **Forgetting the base case.** A recurrence with no base case is incomplete. Match the code's real `if`: for `total` it is $n = 0$, and for `f` it is $n \le 1$.
- **Mispriced local work.** A loop that doubles `i` runs about $\log_2 n$ times, not $n$ times. A nested loop is a double sum. Count the loop, do not guess.
- **Cost depends on the instance.** If different inputs of the same size take different paths (as in binary search), state which case you derive. We derived the worst case.
- **Invalid smaller instance.** If a call is not on a smaller valid instance, the recursion may not terminate. Then there is no finite $T(n)$ to write down. The correctness obligation from ch04.it01 doubles as a validity check here.

### Exit Check (Unassisted Problem & Transfer)

**Problem A.** Derive the recurrence, including the base case.

```python
def g(n):
    if n == 0:
        return 0
    t = 0
    i = 1
    while i <= n:
        t += i
        i *= 2
    return g(n - 1) + t
```

> [!question] Problem A: write $T(n)$ and its base case  
> Identify $a$, the size of the call, the local work $f(n)$ (careful with the loop), and the base case.

> [!check]- Answer & Why
>
> - $a = 1$, called on size $n - 1$.
> - The `while` loop doubles `i`: $1, 2, 4, \dots$ while $i \le n$. Writing $i = 2^j$, the loop runs while $2^j \le n$, i.e. $j \le \log_2 n$. That is $\lfloor \log_2 n \rfloor + 1$ iterations, each a constant $c_1$. The rest of the call is a constant $c_2$. So $f(n) = c_1(\lfloor \log_2 n \rfloor + 1) + c_2$.
> - Base case is $n = 0$, cost $c_0$.
>
> $$
> T(0) = c_0, \qquad T(n) = T(n-1) + c_1(\lfloor \log_2 n \rfloor + 1) + c_2 \quad (n \ge 1).
> $$
>
> **Why:** the size shrinks by one, so this is the $T(n-1) + f(n)$ shape. But the local work is **logarithmic**, not constant and not $n$, because the loop doubles. The base case is $n = 0$ because that is where the code stops, not $n = 1$.

**Problem B (transfer).** `isqrt(n)` returns $\lfloor \sqrt{n} \rfloor$ and costs one primitive operation.

```python
def h(n):
    if n <= 2:
        return 1
    r = isqrt(n)
    return h(r) + h(r)
```

> [!question] Problem B: write $T(n)$ and its base case  
> The input size is $n$. Neither the "halving" nor the "subtract one" pattern fits. Derive the recurrence from scratch, and explain why the recursion is valid (each call gets a smaller instance).

> [!check]- Answer & Why
>
> - $a = 2$: both `h(r)` calls run.
> - Each call gets $\lfloor \sqrt{n} \rfloor$.
> - Local work: one comparison, one `isqrt`, one addition, one return: a constant $c$.
> - Base case: $n \le 2$ returns after one comparison: $c_0$.
>
> $$
> T(n) = c_0 \ (n \le 2), \qquad T(n) = 2\,T(\lfloor \sqrt{n} \rfloor) + c \ (n \ge 3).
> $$
>
> **Validity:** for $n \ge 3$ we have $\lfloor \sqrt{n} \rfloor < n$ and $\lfloor \sqrt{n} \rfloor \ge 1$, so each call gets a smaller valid instance. This is the same obligation as in ch04.it01. **Why it matters:** the recurrence $T(n) = 2\,T(n/2) + \dots$ would be wrong here. The size comes only from the argument expression, which is why you read it off instead of assuming.

### Retention Anchors

**Decision triggers**

- See recursive code and need its cost: answer the five questions in order (size, calls that run, call sizes, local work, base case).
- See a call inside a loop: multiply by the number of iterations to get $a$.
- See an `if/else` with calls in both branches: only one runs per invocation, so decide which case you are analyzing.

**Invariants (always true of a correct recurrence)**

- Cost of a call = local work + costs of the recursive calls it makes.
- Every recursion needs a base case with constant cost.
- Each argument expression in a recursive call gives the size in that term.

**Common error traps**

- Treating the recurrence as the final answer. It is an equation to solve (next unit).
- Assuming every call gets $n/2$ (it can be $n-1$, $n/3$, $\sqrt{n}$, or others).
- Counting calls in the source text instead of calls that run.
- Confusing the divisor $b$ with the number of calls $a$.
- Pricing a doubling loop as $n$ instead of $\log_2 n$.
- Leaving out the base case.

**Spiral.** The loop counting of ch01.it03 prices $f(n)$, and the call-stack view of ch00.it14 makes "a call on size $n$" precise. Next, ch04.it03 asks: given $T(n) = a\,T(n/b) + f(n)$ or $T(n) = T(n-1) + f(n)$, how do you find a formula for $T(n)$?
