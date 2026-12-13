## Counting steps in loops

### Advance Organizer

**Goal.** By the end you can read a loop (or a loop inside a loop), write its number of iterations as a summation, and evaluate that summation to an exact formula. You will get $n$ for a plain loop, $\frac{n(n-1)}{2}$ for a loop whose inner part shrinks, and $\lceil \log_2 n \rceil$ for a loop that doubles its variable.

**Quick refreshers.**

- *Cost model (ch01.it02):* we measure an algorithm by counting primitive steps as a function $T(n)$ of the input size $n$.
- *Loops and arrays (ch00.it04):* a loop repeats a body while updating state, and arrays are indexed from 0.
- *Logarithms (ch00.it09):* $\log_2 n$ is how many times you can halve $n$ before reaching 1.
- *Summation (ch00.it10):* $\sum$ adds up a summand as an index runs between two bounds.

**Terms used here.** One **iteration** is one pass through a loop's body. A **nested loop** is a loop placed inside the body of another loop. The **iteration count** is how many times the body runs in total.

**Convention for this unit.** We charge 1 unit each time the marked `step()` runs. The loop's own bookkeeping (the comparison and the variable update) adds a fixed extra amount per pass, and we leave it out for now. We also take $n \ge 1$ throughout, and every loop here runs a number of times fixed by $n$ alone.

**When this procedure applies.** Use it whenever you must say exactly how many times a loop body runs as a function of $n$.

> [!question] Entry Prediction  
> For each program, guess how many times `step()` runs *before* opening the answer.
>
> - **A:** `for i in range(10): step()`
> - **B:** `for i in range(4):` then inside it `for j in range(i): step()`
> - **C:** `i = 1`, then `while i < 16:` run `step()` and set `i = 2 * i`
>
> Two of these tempt a quick guess of 16. Which two, and why?

> [!check]- Answer & Why  
> **A runs 10 times.** `range(10)` gives $i = 0,\dots,9$.
>
> **B runs 6 times, not $4 \times 4 = 16$.** The inner loop runs $i$ times on pass $i$, so the passes cost $0, 1, 2, 3$. Multiplying outer by inner only works when the inner count is the same every time, and here it is not.
>
> **C runs 4 times, not 16.** The values of `i` are $1, 2, 4, 8$, and then $16 < 16$ is false. The loop does not walk up to 16 one step at a time. It jumps, so it needs far fewer iterations.
>
> The two tempting ones are B (nested, so "multiply") and C (stops at 16, so "16 steps").

### Conceptual Why + Worked Example

#### A single loop is a sum of 1s

Each iteration costs 1 unit, so the total is "1 added once per iteration." That is exactly a sum whose bounds are the first and last values of the loop variable:

$$
T(n) = \sum_{i=\text{first}}^{\text{last}} 1 = \text{last} - \text{first} + 1.
$$

The last equality is the inclusive counting rule: the integers from $a$ to $b$, both included, number $b - a + 1$.

**Worked example 1.**

```python
total = 0
for i in range(n):          # i = 0, 1, ..., n-1
    total = total + A[i]    # charge 1 unit
```

1. *Find the values of the variable.* `range(n)` gives $i = 0$ through $n-1$.
2. *Write the sum.* $T(n) = \sum_{i=0}^{n-1} 1$.
3. *Evaluate it.* By the inclusive rule, $(n-1) - 0 + 1 = n$, so $T(n) = n$.
4. *Check.* For $n = 3$ the body runs for $i = 0, 1, 2$, which is 3 times. ✓

If the body had 3 primitive steps instead of 1, the summand becomes 3, and pulling the constant out of the sum gives $\sum_{i=0}^{n-1} 3 = 3n$.

#### Nested loops: work from the inside out

The rule is: *the cost of one pass of the outer loop is the whole cost of the inner loop for that value of the outer variable.* So you evaluate the inner sum first, and its result becomes the summand of the outer sum.

```mermaid
flowchart TD
  A[Take the innermost loop] --> B[List its variable's values and count them]
  B --> C[That count is the cost of ONE pass of the loop around it]
  C --> D{Does the count contain the outer variable?}
  D -- No --> E[Multiply: outer passes times the count]
  D -- Yes --> F[Write a sum over the outer variable and evaluate it]
  E --> G[Repeat outward until no loops remain]
  F --> G
```

### Worked Example: a triangle of steps

```python
for i in range(n):          # i = 0, 1, ..., n-1
    for j in range(i):      # j = 0, 1, ..., i-1
        step()              # charge 1 unit
```

1. *Innermost loop for a fixed $i$.* The values $j = 0,\dots,i-1$ number $i$. When $i = 0$ the range is empty, so there are 0 iterations, and the formula agrees.
2. *Plug that into the outer loop.* Each outer pass costs $i$, so

   $$
   T(n) = \sum_{i=0}^{n-1} \sum_{j=0}^{i-1} 1 = \sum_{i=0}^{n-1} i.
   $$
3. *Evaluate by pairing.* We know $1 + 2 + \dots + m = \frac{m(m+1)}{2}$. Substituting $m = n-1$ gives

   $$
   T(n) = 0 + 1 + \dots + (n-1) = \frac{(n-1)\,n}{2}.
   $$
4. *Check with $n = 5$.* The inner counts are $0, 1, 2, 3, 4$, which total 10, and $\frac{5 \cdot 4}{2} = 10$. ✓

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 190" role="img" width="360">  
 <title>(svg_diagram) Steps executed for n = 5: row i has i filled dots (j &lt; i); empty circles are pairs (i, j) never visited</title>  
 <text x="70" y="14" font-size="11" fill="currentColor">j = 0</text>  
 <text x="190" y="14" font-size="11" fill="currentColor">j = 4</text>  
 <text x="8" y="34" font-size="11" fill="currentColor">i = 0</text>  
 <text x="8" y="64" font-size="11" fill="currentColor">i = 1</text>  
 <text x="8" y="94" font-size="11" fill="currentColor">i = 2</text>  
 <text x="8" y="124" font-size="11" fill="currentColor">i = 3</text>  
 <text x="8" y="154" font-size="11" fill="currentColor">i = 4</text>  
 <g fill="none" stroke="#999" stroke-width="1">  
 <circle cx="70" cy="30" r="7" /><circle cx="100" cy="30" r="7" /><circle cx="130" cy="30" r="7" /><circle cx="160" cy="30" r="7" /><circle cx="190" cy="30" r="7" />  
 <circle cx="100" cy="60" r="7" /><circle cx="130" cy="60" r="7" /><circle cx="160" cy="60" r="7" /><circle cx="190" cy="60" r="7" />  
 <circle cx="130" cy="90" r="7" /><circle cx="160" cy="90" r="7" /><circle cx="190" cy="90" r="7" />  
 <circle cx="160" cy="120" r="7" /><circle cx="190" cy="120" r="7" />  
 <circle cx="190" cy="150" r="7" />  
 </g>  
 <g fill="`#2b6cb0`">  
 <circle cx="70" cy="60" r="7" />  
 <circle cx="70" cy="90" r="7" /><circle cx="100" cy="90" r="7" />  
 <circle cx="70" cy="120" r="7" /><circle cx="100" cy="120" r="7" /><circle cx="130" cy="120" r="7" />  
 <circle cx="70" cy="150" r="7" /><circle cx="100" cy="150" r="7" /><circle cx="130" cy="150" r="7" /><circle cx="160" cy="150" r="7" />  
 </g>  
 <text x="225" y="34" font-size="11" fill="currentColor">0</text>  
 <text x="225" y="64" font-size="11" fill="currentColor">1</text>  
 <text x="225" y="94" font-size="11" fill="currentColor">2</text>  
 <text x="225" y="124" font-size="11" fill="currentColor">3</text>  
 <text x="225" y="154" font-size="11" fill="currentColor">4</text>  
 <text x="70" y="182" font-size="11" fill="currentColor">filled dots total 0+1+2+3+4 = 10</text>  
</svg>

The picture shows why the answer is about half of the $n \times n$ grid of pairs. Only the pairs with $j < i$ are visited, which is the triangle below the diagonal. The full grid has $n^2 = 25$ cells and the triangle has $\frac{n(n-1)}{2} = 10$.

### Worked Example: the doubling loop

```python
i = 1
while i < n:
    step()           # charge 1 unit
    i = 2 * i
```

This is still "a sum of 1s over the iterations," but there is no `range` to read the last value from. We have to find out how many iterations there are.

1. *Track the state.* Before the first pass `i` is $1 = 2^0$. Each pass multiplies it by 2, so at the start of pass number $k+1$ the value is $i = 2^k$. After $k$ completed iterations, `i` equals $2^k$.
2. *Translate the loop test.* Pass $k+1$ happens only if $2^k < n$. The loop stops at the first $k$ where $2^k \ge n$, and that $k$ is the number of iterations.
3. *Solve for $k$.* Since $\log_2$ is increasing, $2^k \ge n \iff k \ge \log_2 n$. The smallest whole number $k$ with $k \ge \log_2 n$ is the ceiling:

   $$
   T(n) = \lceil \log_2 n \rceil.
   $$
4. *Why this is the halving fact in reverse.* Going from $n$ down to 1 by halving takes about $\log_2 n$ moves, and going from 1 up to $n$ by doubling takes the same number. The ceiling appears because we stop only when `i` reaches *or passes* $n$.

| $n$ | values of `i` that pass the test | iterations | $\lceil \log_2 n \rceil$ |
| --- | --- | --- | --- |
| 1 | none ($1 < 1$ is false) | 0 | 0 |
| 8 | 1, 2, 4 | 3 | 3 |
| 9 | 1, 2, 4, 8 | 4 | 4 ($\log_2 9 \approx 3.17$) |
| 16 | 1, 2, 4, 8 | 4 | 4 |
| 17 | 1, 2, 4, 8, 16 | 5 | 5 |

Notice that going from $n=16$ to $n=17$ adds one iteration, while going from $n = 9$ to $n=16$ adds none. The count only changes when `n` crosses a power of two.

### Faded Example

**Part A: a nested loop with a different inner start.**

```python
for i in range(1, n + 1):      # i = 1, 2, ..., n
    for j in range(i, n + 1):  # j = i, i+1, ..., n
        step()
```

1. *Inner loop for fixed $i$* (given): $j$ runs from $i$ to $n$, so by the inclusive rule it runs $n - i + 1$ times.
2. *Write the outer sum:* $T(n) = \sum_{i=1}^{n} (\ \_\_\_\ )$.
3. *Evaluate.* As $i$ runs $1, 2, \dots, n$, the summand takes the values $\_\_\_, \dots, \_\_\_$. Add them to get $T(n) = \_\_\_$.
4. *Check* with $n = 3$ by listing every `(i, j)` pair.

**Part B: a tripling loop.**

```python
i = 1
while i < n:
    step()
    i = 3 * i
```

After $k$ iterations $i = \_\_\_$. The loop stops at the first $k$ with $\_\_\_ \ge n$, so $T(n) = \lceil \log_? n \rceil$. Fill in the base, then use change of base to write it with $\log_2$.

> [!question] Faded Example: fill in the blanks  
> Complete steps 2 to 4 of Part A and the blanks of Part B, then open the answer.

> [!check]- Answer & Why  
> **Part A.**
>
> - Step 2: the summand is $n - i + 1$.
> - Step 3: when $i = 1$ the summand is $n$, and when $i = n$ it is $1$, so the summands are $n, n-1, \dots, 1$. This is the same sum as $1 + 2 + \dots + n$ written backwards, so $T(n) = \frac{n(n+1)}{2}$. Reversing the order of an addition does not change its total.
> - Step 4: for $n = 3$, $i=1$ gives $j = 1,2,3$ (3 steps), $i=2$ gives 2 steps, and $i=3$ gives 1 step. The total is 6, and $\frac{3 \cdot 4}{2} = 6$. ✓
>
> Compare with the triangle example. The inner loop here includes the diagonal pair $j = i$, which adds $n$ more pairs, and indeed $\frac{n(n+1)}{2} - \frac{n(n-1)}{2} = n$.
>
> **Part B.** After $k$ iterations $i = 3^k$. The loop stops at the first $k$ with $3^k \ge n$, so $T(n) = \lceil \log_3 n \rceil = \left\lceil \frac{\log_2 n}{\log_2 3} \right\rceil$. For $n = 10$ the values $1, 3, 9$ pass the test, giving 3 iterations, and $\log_3 10 \approx 2.10$ has ceiling 3. ✓ The base of the logarithm is whatever number the variable is multiplied by.

### Boundary Conditions & Failure Modes

**Check the two misconceptions directly.**

| Claim | Counterexample | Actual count |
| --- | --- | --- |
| "Nested loops always cost $n^2$." | Outer `range(n)`, inner `range(3)` | $\sum_{i=0}^{n-1} 3 = 3n$ |
|  | Triangle loop above | $\frac{n(n-1)}{2}$ |
|  | Outer `range(n)`, inner is the doubling loop | $n \cdot \lceil \log_2 n \rceil$ (inner count does not mention $i$, so multiply) |
| "A halving loop costs about $n$ steps." | `i = n; while i > 1: step(); i = i // 2` | $\lfloor \log_2 n \rfloor$ |

For the halving loop, take $n = 100$. The values of `i` that pass the test are $100, 50, 25, 12, 6, 3$, so there are 6 iterations, and $\lfloor \log_2 100 \rfloor = 6$. In general, iteration number $m$ runs exactly when $2^m \le n$, which gives $m = 1, \dots, \lfloor \log_2 n \rfloor$. (Integer division by 2 drops the remainder, which is why this is a floor, while the doubling loop gave a ceiling.)

**Where the procedure breaks or needs care.**

- **Multiplying when you should sum.** If the inner count mentions the outer variable, as in $i$ or $n-i+1$, you must sum over the outer variable. Multiplying "outer count × inner count" is only valid when the inner count is the same on every pass.
- **Off-by-one in bounds.** Python's `range(a, b)` stops *before* $b$, so it has $b - a$ values. A mathematical sum $\sum_{i=a}^{b}$ includes $b$ and has $b - a + 1$ terms. Convert carefully, and check with $n = 2$ or $3$ by listing.
- **Adding is not doubling.** `i = i + 2` takes about $\frac{n}{2}$ iterations, and `i = i - 1` takes $n-1$. Only a *multiplication* or *division* of the variable by a constant greater than 1 gives a logarithm.
- **Tiny $n$.** The doubling count $\lceil \log_2 n \rceil$ is for $n \ge 1$, since $\log_2 0$ is undefined, and a loop with $n \le 1$ simply runs 0 times. The triangle formula $\frac{n(n-1)}{2}$ gives 0 at $n = 0$ and $n = 1$, which matches.
- **Loops that stop early because of the data.** A loop like "stop when the value is found" cannot be counted from $n$ alone. This unit only counts loops whose iteration count is fixed by $n$, and the next unit takes up the rest.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check  
> **Problem (unassisted).** How many times does `step()` run in terms of $n$, and what is the value for $n = 20$?
>
> 
>
```python
for i in range(1, n + 1):
    j = 1
    while j < n:
        step()
        j = 2 * j
```
>
> **Transfer (new situation).** For the program below, find the exact number of iterations as a function of $n$, then evaluate it at $n = 100$. Finally, say how the count would change if the last line were `i = i - 1`.
>
> 
>
```python
i = n
while i > 1:
    step()
    i = i // 2
```

> [!check]- Answer & Why  
> **Problem.** The inner loop does not use `i`, and it restarts at `j = 1` on every outer pass. Its count is the doubling count $\lceil \log_2 n \rceil$, which is the same for every $i$. So we multiply:
>
> $$
> T(n) = \sum_{i=1}^{n} \lceil \log_2 n \rceil = n \cdot \lceil \log_2 n \rceil.
> $$
>
> For $n = 20$ the inner values are $j = 1, 2, 4, 8, 16$, which is 5 iterations. The total is $20 \cdot 5 = 100$. This is neither $n^2 = 400$ nor $n$, because an inner loop that doubles is short.
>
> **Transfer.** This is a halving loop, so $T(n) = \lfloor \log_2 n \rfloor$. For $n = 100$ the values $100, 50, 25, 12, 6, 3$ pass the test, then `i` becomes 1 and the test fails. That is 6 iterations, and $\lfloor \log_2 100 \rfloor = 6$ since $2^6 = 64 \le 100 < 128$. With `i = i - 1` the variable only drops by 1 each time, so the loop runs $n - 1$ times. That is 99 for $n = 100$, versus 6 for halving. Halving shrinks the remaining work *proportionally* each pass, while subtracting a constant removes the same fixed amount no matter how large `i` is.

### Retention Anchors

**Decision triggers.**

| If you see... | Do this |
| --- | --- |
| A plain loop over `range(n)` | Count the values: $n$. Multiply by the number of steps in the body. |
| A loop inside a loop | Count the inner loop first, then wrap that count in the outer sum. |
| Inner count mentions the outer variable | Sum it. Do not multiply. |
| Inner count is the same every pass | Multiply: outer passes × inner count. |
| Variable is multiplied by a constant $c>1$ each pass | Iterations are $\lceil \log_c n \rceil$ when climbing from 1 up to $n$. |
| Variable is divided by 2 (integer division) each pass | Iterations are $\lfloor \log_2 n \rfloor$ when going from $n$ down to 1. |

**Always-true facts.**

- The integers from $a$ to $b$ inclusive number $b - a + 1$.
- $0 + 1 + \dots + (n-1) = \frac{n(n-1)}{2}$ and $1 + \dots + n = \frac{n(n+1)}{2}$. They differ by exactly $n$.
- After $k$ doublings starting from 1, the variable equals $2^k$.

**Common error traps.**

- Writing $n \cdot n$ for any nested loop without checking whether the inner bound depends on the outer variable.
- Reading a halving or doubling loop as if it counted by ones.
- Mixing up the ceiling (doubling up to $n$) with the floor (halving down to 1).
- Forgetting the off-by-one: always test your formula on $n = 1, 2, 3$ by listing the iterations.
