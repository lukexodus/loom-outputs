## Recursion: definitions, unfolding, call stack

### Advance Organizer

**Goal.** By the end you can (1) read a definition that uses itself and compute its values by hand, (2) write recursive functions for factorial, sum, and power from a blank page, and (3) draw the call tree and call stack of a recursive computation such as Fibonacci(5).

**What you already have.**

- **Functions and conditionals** (ch00.it02): a function turns inputs into one returned output, and `if` chooses between branches.
- **Loops and accumulators** (ch00.it04): a loop repeats a state update, and an accumulator collects a running result.
- **Algebra rewriting** (ch00.it06): you can substitute an expression for a symbol and simplify.
- **Induction** (ch00.it13): to prove a claim for all $n$, prove a base case and show that $P(k)$ implies $P(k+1)$.

**When this applies.** Use recursion when the answer for an input is easy to state *given the answer for a smaller input of the same kind*. Sums, products, and powers work this way, and so does any definition that says "a thing is built from a smaller copy of itself."

**Four terms, defined now.**

- **Recursive definition:** a definition with a *base case* (inputs whose answer is stated outright) and a *rule* (the answer for a larger input, written using the answer for a *smaller* input).
- **Unfolding:** repeatedly replacing a self-reference by its definition, on paper.
- **Call stack:** the pile of unfinished function calls the computer keeps, newest on top.
- **Call tree:** a diagram with one box per call and an arrow from each call to the calls it makes.

> [!question] Entry Prediction  
> **(a)** Define $a(0) = 2$ and $a(n) = a(n-1) + 3$ for $n \ge 1$. Predict $a(4)$.
>
> **(b)** Now define only $b(n) = b(n-1) + 3$ for $n \ge 1$, with no starting value. Predict $b(2)$.
>
> > [!check]- Answer & Why  
> > **(a)** $a(4) = 14$. Start from the known value and apply the rule: $a(1) = 5$, $a(2) = 8$, $a(3) = 11$, $a(4) = 14$.
> >
> > **(b)** It cannot be determined. The rule only says "each value is 3 more than the previous one," which is true of $3n$, of $3n + 1$, and of $3n + 100$. Each gives a different $b(2)$ (6, 7, 106). The rule links values to each other but nothing fixes any of them. The base case is what anchors the whole chain.

---

### Conceptual Why + Worked Example

#### Concrete: a line of people

You stand in a line and cannot see the front. You want your position. You ask the person ahead of you, "What is *your* position?", then add 1 to their answer. They ask the person ahead of them, and so on. The first person needs no one: they say "1".

Three things made this work:

1. Someone answers directly (the **base case**).
2. Everyone else answers using the reply from the line ahead of them, which is shorter by one (the **rule on a smaller input**).
3. Each question moves one person closer to the front, so the asking must stop.

#### Representational: unfolding $a(n)$

Take $a(0) = 2$, $a(n) = a(n-1) + 3$. **Unfolding** means replacing $a(\text{something})$ by its definition, again and again, until you reach the base case.

**Worked Example 1: compute $a(4)$ and find a formula for $a(n)$.**

| Step | What we write | Why |
| --- | --- | --- |
| 1 | $a(4) = a(3) + 3$ | The rule with $n = 4$. |
| 2 | $= (a(2) + 3) + 3$ | Substitute the rule for $a(3)$. |
| 3 | $= ((a(1) + 3) + 3) + 3$ | Substitute for $a(2)$. |
| 4 | $= (((a(0) + 3) + 3) + 3) + 3$ | Substitute for $a(1)$. Now $a(0)$ appears, and it is a base case, so we stop. |
| 5 | $= 2 + 3 + 3 + 3 + 3 = 14$ | Replace $a(0)$ by its stated value. |

**Spotting the pattern.** After $k$ substitutions we have $a(n) = a(n-k) + 3k$. The recursion bottoms out when $n - k = 0$, so set $k = n$:

$$
a(n) = a(0) + 3n = 2 + 3n.
$$

Check: $2 + 3 \cdot 4 = 14$ ✓.

**Why trust a pattern?** Unfolding *finds* the guess, and induction *certifies* it (spiral link to ch00.it13).

- Claim $P(n)$: $a(n) = 2 + 3n$.
- Base case: $a(0) = 2 = 2 + 3 \cdot 0$ ✓.
- Inductive step: assume $P(k)$, that is $a(k) = 2 + 3k$. By the rule, $a(k+1) = a(k) + 3 = (2 + 3k) + 3 = 2 + 3(k+1)$ ✓.

The induction hypothesis is used exactly where $a(k)$ is replaced by its formula. That is the same move a recursive definition makes when it relies on the smaller value.

---

#### Abstract: the shape of every recursive definition

1. **Base case(s):** for the smallest inputs, state the answer directly.
2. **Rule:** for any larger input, express the answer using the answer for one or more *strictly smaller* inputs.
3. **Reachability:** every chain of "smaller" inputs must land on a base case. Well-ordering (ch00.it13) guarantees that positive integers cannot decrease forever, so a chain that keeps shrinking *and stays inside the allowed inputs* must stop.

#### Writing it as a function

**Worked Example 2: factorial, sum, and power from a blank page.**

*Design recipe, with the reason for each step:*

1. **Name the smaller input.** For these three, it is $n - 1$. Without this you cannot write the rule.
2. **Write the base case first.** Find the smallest input and what the answer must be there. If you write the rule first, you tend to forget when to stop.
3. **Write the rule by *trusting* the smaller call.** Assume `f(n - 1)` already returns the correct answer, then ask how to turn it into the answer for `n`. This is the inductive step in code form.
4. **Check reachability.** Starting from any allowed input, do repeated "$n-1$" steps reach the base case?

```python
def fact(n):            # product 1 * 2 * ... * n, with fact(0) = 1
    if n == 0:          # base case: the empty product is 1
        return 1
    return n * fact(n - 1)    # rule: n times the product up to n-1

def sum_to(n):          # 1 + 2 + ... + n, with sum_to(0) = 0
    if n == 0:          # base case: nothing to add
        return 0
    return n + sum_to(n - 1)

def power(b, n):        # b multiplied by itself n times
    if n == 0:          # base case: no multiplications left
        return 1
    return b * power(b, n - 1)
```

Why the base values are $1$, $0$, $1$: they are the *neutral* values that leave the rule's operation unchanged (multiplying by 1, adding 0). A wrong base value poisons every answer above it.

**Correctness for `fact`, by induction.** Claim: `fact(n)` returns $1 \cdot 2 \cdots n$.

- Base: `fact(0)` returns 1, the empty product ✓.
- Step: assume `fact(k)` returns $1 \cdots k$. Then `fact(k+1)` returns $(k+1) \cdot \text{fact}(k) = (k+1) \cdot (1 \cdots k)$ ✓.

**Link to loops** (ch00.it04). `sum_to` as a loop keeps an accumulator that grows as `i` runs. In the recursive version the same partial additions sit *inside waiting calls*, as the next section shows.

---

#### The call stack: what the computer actually does

A **call** is one running of a function. Each call gets its own **frame**, a private page holding that call's own variables. Frames are piled like plates: the newest is on top, and only the top call is running. When a call **returns** a value, its frame is removed and the call beneath it resumes.

**Trace of `fact(3)`:**

| Event | Stack, bottom → top (values of `n`) | Note |
| --- | --- | --- |
| call `fact(3)` | 3 |  |
| it calls `fact(2)` | 3, 2 | `fact(3)` waits to compute $3 \cdot \square$ |
| it calls `fact(1)` | 3, 2, 1 |  |
| it calls `fact(0)` | 3, 2, 1, 0 | deepest point |
| `fact(0)` returns 1 | 3, 2, 1 | base case, no further call |
| `fact(1)` returns $1 \cdot 1 = 1$ | 3, 2 |  |
| `fact(2)` returns $2 \cdot 1 = 2$ | 3 |  |
| `fact(3)` returns $3 \cdot 2 = 6$ | (empty) | final answer |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 250" width="480" role="img" aria-label="Call stack at the deepest point of fact(3) (svg_diagram)" font-family="sans-serif" font-size="13">  
 <title>Call stack at the deepest point of fact(3) (svg_diagram)</title>  
 <rect x="10" y="20" width="280" height="44" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="22" y="46" fill="currentColor">fact(0): n = 0, returns 1</text>  
 <rect x="10" y="70" width="280" height="44" fill="none" stroke="currentColor" />  
 <text x="22" y="96" fill="currentColor">fact(1): n = 1, waiting: 1 × fact(0)</text>  
 <rect x="10" y="120" width="280" height="44" fill="none" stroke="currentColor" />  
 <text x="22" y="146" fill="currentColor">fact(2): n = 2, waiting: 2 × fact(1)</text>  
 <rect x="10" y="170" width="280" height="44" fill="none" stroke="currentColor" />  
 <text x="22" y="196" fill="currentColor">fact(3): n = 3, waiting: 3 × fact(2)</text>  
 <text x="300" y="46" fill="currentColor">← top: running now</text>  
 <text x="300" y="196" fill="currentColor">← bottom: called first</text>  
 <text x="10" y="238" fill="currentColor">Four frames coexist, each with its own n.</text>  
</svg>

**Refuting a common misconception.** It is tempting to think all the calls share one variable `n`, so that `n` "keeps changing." It does not. Four separate `n`s (3, 2, 1, 0) exist *at the same moment*, one per frame, and each frame sees only its own. This is why `fact(3)` can still use its own $n = 3$ after the deeper calls have finished.

---

#### The call tree: when a call makes two calls

Fibonacci numbers: $\text{fib}(0) = 0$, $\text{fib}(1) = 1$, and $\text{fib}(n) = \text{fib}(n-1) + \text{fib}(n-2)$ for $n \ge 2$.

There are **two base cases** because the rule reaches back two steps. If only $\text{fib}(0)$ were a base case, then $\text{fib}(1)$ would ask for $\text{fib}(-1)$ and the chain would never stop. This is the same reason strong induction (ch00.it13) needs two base cases.

**Worked Example 3: the call tree of `fib(5)`.** Each box is one call. Arrows go from a call to the calls it makes. A leaf is a base-case call.

```mermaid
graph TD
  A["fib(5) = 5"] --> B["fib(4) = 3"]
  A --> C["fib(3) = 2"]
  B --> D["fib(3) = 2"]
  B --> E["fib(2) = 1"]
  D --> F["fib(2) = 1"]
  D --> G["fib(1) = 1"]
  F --> H["fib(1) = 1"]
  F --> I["fib(0) = 0"]
  E --> J["fib(1) = 1"]
  E --> K["fib(0) = 0"]
  C --> L["fib(2) = 1"]
  C --> M["fib(1) = 1"]
  L --> N["fib(1) = 1"]
  L --> O["fib(0) = 0"]
```

**How to build it, with the reason for each move:**

1. Put `fib(5)` at the top. Its rule makes two calls, `fib(4)` and `fib(3)`, so draw two arrows down.
2. Expand every box whose argument is 2 or more, since only those use the rule.
3. Stop at boxes with argument 0 or 1. They are base cases and make no further calls.
4. Fill values from the bottom up: each box equals the sum of its two children ($1 + 0 = 1$, then $1 + 1 = 2$, and so on up to $\text{fib}(5) = 3 + 2 = 5$).

**Reading the tree.** It has 15 boxes, 8 leaves, and 7 boxes that use the rule. The same argument appears in separate boxes (`fib(3)` twice, `fib(2)` three times). Each box is its own call with its own frame, and nothing is shared between them.

**How the stack relates to the tree.** The computer visits the tree depth-first, finishing the left child before starting the right. At any moment the call stack is exactly the **path from the root to the box currently running**. When `fib(1)` at the bottom-left leaf runs, the stack is `fib(5)`, `fib(4)`, `fib(3)`, `fib(2)`, `fib(1)`: five frames, the deepest the stack ever gets here.

---

### Faded Example

Here the "smaller input" is not always $n - 1$, and part of the work is left to you.

> [!question] Faded Part 1: unfolding  
> Let $d(0) = 1$ and $d(n) = 2 \cdot d(n-1)$. Fill in the blanks.
>
> $d(3) = 2 \cdot d(2) = 2 \cdot (2 \cdot d(1)) = 2 \cdot (2 \cdot (2 \cdot d(\_\_)))= \_\_$
>
> After $k$ substitutions, $d(n) = 2^k \cdot d(\_\_)$. Setting $k = \_\_$ gives $d(n) = \_\_$.
>
> > [!check]- Answer & Why  
> > $d(3) = 2 \cdot (2 \cdot (2 \cdot d(0))) = 2 \cdot 2 \cdot 2 \cdot 1 = 8$.
> >
> > After $k$ substitutions, $d(n) = 2^k \cdot d(n-k)$: each substitution contributes one factor of 2 (exponent as repeated doubling) and lowers the argument by 1. The chain ends when $n - k = 0$, so $k = n$ and $d(n) = 2^n \cdot d(0) = 2^n$. Check: $2^3 = 8$ ✓.

> [!question] Faded Part 2: writing a function  
> Complete `digit_sum(n)`, which returns the sum of the decimal digits of a whole number $n \ge 0$ (for example, 472 gives $4 + 7 + 2 = 13$). Hint: `n // 10` removes the last digit, and `n % 10` is the last digit.
>
> 
>
```python
def digit_sum(n):
    if ________:
        return ________
    return ________ + digit_sum(________)
```
>
> Then trace `digit_sum(472)`.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```python
> > def digit_sum(n):
> >     if n < 10:
> >         return n
> >     return n % 10 + digit_sum(n // 10)
> > ```
> >
> > - **Smaller input:** `n // 10`, not `n - 1`. It has one fewer digit, so it is strictly smaller for $n \ge 10$.
> > - **Base case:** a single digit ($n < 10$) is its own digit sum. This also covers $n = 0$.
> > - **Rule:** the last digit `n % 10`, plus the answer for the remaining digits, trusted from the smaller call.
> > - **Reachability:** dividing a whole number by 10 (rounding down) shrinks it and keeps it $\ge 0$, so repeated steps must reach a value below 10.
> >
> > Trace: `digit_sum(472)` = $2 + \text{digit\_sum}(47)$ = $2 + (7 + \text{digit\_sum}(4))$ = $2 + 7 + 4 = 13$ ✓.

---

### Boundary Conditions & Failure Modes

**Refuting "a definition with no base case is still fine."** Entry Prediction (b) showed that $b(n) = b(n-1) + 3$ is satisfied by many different sequences, so it does not define *one* thing. It can be worse: $f(n) = f(n) + 1$ is satisfied by *no* function, since it would force $0 = 1$. A recursive definition needs its base case to be well-defined at all. In code, the failure shows up as a program that never finishes its descent.

| Failure | Example | What happens | Fix |
| --- | --- | --- | --- |
| **No base case** | `def f(n): return n * f(n-1)` | Frames pile up without end. Python stops with a `RecursionError` once the stack passes its limit (about a thousand frames by default). | Write the base case first. |
| **Base case unreachable** | `fact(n) = n * fact(n-2)`, base `n == 0`, called as `fact(3)` | The arguments run 3, 1, −1, −3, … and skip 0. | Make sure the step lands on the base case, or add base cases for every starting point the step can reach. |
| **Rule does not shrink the input** | `f(n) = f(n) + 1` | The same call is made forever. | Every recursive call must receive a strictly smaller input. |
| **Wrong base value** | `fact(0)` returns 0 | Every result above it becomes 0. | Use the neutral value of the combining operation. |
| **Too few base cases** | `fib` with only `fib(0)` | `fib(1)` asks for `fib(-1)` and keeps descending. | If the rule reaches back $j$ steps, provide $j$ base cases. |
| **Input outside the intended domain** | `fact(-2)` | Never reaches 0. | State the domain ($n \ge 0$) and guard against other inputs. |

**Second misconception, revisited.** "All recursive calls share one copy of local variables" is false. Every call creates a fresh frame, which is why `fact(3)`, `fact(2)`, `fact(1)`, and `fact(0)` can each hold a different `n` at once.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Write a recursive function `sum_squares(n)` returning $1^2 + 2^2 + \dots + n^2$ for $n \ge 0$. Then list the values of `n` on the call stack at its deepest point for `sum_squares(3)`, and give the value each call returns, from the top frame down.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```python
> > def sum_squares(n):
> >     if n == 0:
> >         return 0
> >     return n * n + sum_squares(n - 1)
> > ```
> >
> > - **Base case:** the empty sum is 0, the neutral value for addition.
> > - **Rule:** trust that `sum_squares(n - 1)` returns $1^2 + \dots + (n-1)^2$, then add $n^2$.
> > - **Deepest stack for `sum_squares(3)`**, bottom to top: `n = 3, 2, 1, 0`.
> > - **Returns, from the top frame down:** `n=0` returns 0, `n=1` returns $1 + 0 = 1$, `n=2` returns $4 + 1 = 5$, `n=3` returns $9 + 5 = 14$.
> >
> > Check: $1 + 4 + 9 = 14$ ✓.

> [!question] Transfer: a different kind of "smaller"  
> A positive whole number $n$ written in binary has some number of binary digits (13 is `1101`, which has 4). Write a recursive `bits(n)` for $n \ge 1$ that returns this count, using the fact that `n // 2` removes the last binary digit. State the base case, the rule, and why every call chain stops. Then trace `bits(13)`.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```python
> > def bits(n):
> >     if n == 1:
> >         return 1
> >     return 1 + bits(n // 2)
> > ```
> >
> > - **Base case:** $n = 1$ is the single digit `1`, so the count is 1.
> > - **Rule:** removing the last binary digit leaves `n // 2`. Trust that `bits(n // 2)` counts the remaining digits, then add 1 for the removed one.
> > - **Why it stops:** for $n \ge 2$, `n // 2` is at least 1 and strictly less than $n$. So the argument keeps decreasing while staying a positive integer, and by well-ordering it must reach 1.
> >
> > Trace: `bits(13)` calls `bits(6)`, then `bits(3)`, then `bits(1)`. Returns: `bits(1)` = 1, `bits(3)` = 2, `bits(6)` = 3, `bits(13)` = 4 ✓, matching `1101`.

---

### Retention Anchors

**Decision triggers**

- The answer for size $n$ is easy to state *given the answer for a smaller size*? Try a recursive definition.
- Writing a recursive function: **base case first**, then the rule, then check reachability.
- The rule reaches back $j$ steps? You need $j$ base cases.
- Unfolding by hand: write "after $k$ substitutions" and solve $n - k = (\text{base argument})$ for $k$.

**Invariants**

- Every call receives a *strictly smaller* input that is still allowed.
- Every chain of smaller inputs ends at a base case (well-ordering).
- Each call has its **own frame** with its own variables.
- The stack at any instant is the path from the root of the call tree to the running call.
- Correctness of a recursive function is an induction: base case ↔ base case, trusting the smaller call ↔ the induction hypothesis.

**Common error traps**

- Writing the rule before the base case, then forgetting to stop.
- A base value that is not neutral for the operation (`fact(0) = 0`).
- Assuming "smaller" always means $n - 1$ (digit sums use `n // 10`, bit counts use `n // 2`).
- Picturing one shared `n` that changes, instead of one `n` per frame.
- Treating repeated boxes in a call tree as one shared computation.
