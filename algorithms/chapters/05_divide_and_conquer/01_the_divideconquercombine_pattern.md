## The divide-conquer-combine pattern

### Advance Organizer

You already have three tools: **recursive definitions** (base case plus a rule on smaller input), **strong induction**, and **recurrences** solved with recursion trees. This unit joins them into one design method.

| You already know how to | This unit adds |
| --- | --- |
| Read a recurrence off recursive code | Write the recurrence **before** there is any code |
| Sum a recursion tree | Predict whether a proposed split is worth it |
| Prove a recursive function by strong induction | See which part of that proof needs your own idea |

The problem it solves: you face a large instance and do not see how to solve it directly. You ask whether **smaller instances of the same problem** would help you finish.

> [!question] Entry Prediction  
> You want the largest of 8 different numbers.
>
> - **Method A:** scan left to right, keeping the largest so far.
> - **Method B:** split into two groups of 4, find each group's largest (splitting again in the same way), then compare the two winners.
>
> How many comparisons between numbers does each method use? Commit to two numbers before opening the answer.

> [!check]- Answer & Why  
> Both use **7**.
>
> Each comparison rules out at most one number (the smaller one) from being the largest. To be left with one winner among 8, you must rule out 7. Splitting changes the **order** of the comparisons, not how many are needed.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a knockout tournament

Take the numbers `3, 9, 4, 1, 7, 2, 8, 5` and run Method B. The work happens as the winners come back together.

| Stage | Numbers still in play | Comparisons made |
| --- | --- | --- |
| Start | 3, 9, 4, 1, 7, 2, 8, 5 | 0 |
| Winners of pairs | 9, 4, 7, 8 | 4 |
| Winners of fours | 9, 8 | 2 |
| Final | 9 | 1 |

#### Representational: the call tree

Here is the same idea on four numbers.

```mermaid
flowchart TD
    R["[3, 9, 4, 1] returns 9"] --> L["[3, 9] returns 9"]
    R --> Q["[4, 1] returns 4"]
    L --> a["[3] returns 3"]
    L --> b["[9] returns 9"]
    Q --> c["[4] returns 4"]
    Q --> d["[1] returns 1"]
```

Reading **downward**, the problem is cut apart. At the **bottom**, the answer is immediate. Reading **upward**, answers are put together.

#### Abstract: three named steps

A **subproblem** is a smaller instance of the same problem. The pattern is:

1. **Base case:** if the instance is small enough, answer it directly.
2. **Divide:** build $a$ subproblems, each of size about $n/b$.
3. **Conquer:** solve each subproblem by a recursive call.
4. **Combine:** build the answer to the whole from the answers to the parts.

(The base case is where the recursion stops. The pattern is named after steps 2 to 4.)

Two subproblems are **independent** when neither needs the other's answer in order to be solved. For the split to avoid wasted work, they should also not **overlap**, meaning they should not both solve the same smaller instance.

The cost of one call, leaving out its recursive calls, is the divide cost $D(n)$ plus the combine cost $C(n)$:

$$
T(n) = a\,T(n/b) + f(n), \qquad f(n) = D(n) + C(n)
$$

| Symbol | Question it answers |
| --- | --- |
| $a$ | How many recursive calls does one call make? |
| $b$ | By what factor does the size shrink? |
| $f(n)$ | How much work do splitting and combining take? |

---

#### Worked Example: largest element

**Step 1. State the contract.** Precondition: $0 \le lo < hi \le$ length of `A`. Postcondition: return the largest value among positions $lo$ through $hi-1$.

*Why first:* the recursive calls must satisfy this same contract, so it has to be exact.

**Step 2. Ask the design question.** Suppose the largest of each half were handed to you. Could you finish? Yes, with one comparison.

*Why this works:* every element is in one half or the other, so the overall largest is the larger of the two half-winners.

**Step 3. Write the recurrence before the code.** There are 2 calls, each on half the size. Computing a middle index and comparing once take constant time.

$$
T(1) = c_0, \qquad T(n) = 2T(n/2) + c
$$

(For cost, take $n$ to be a power of 2.)

**Step 4. Solve it.** Level $k$ of the tree has $2^k$ nodes doing $c$ work each. The $n$ leaves cost $c_0$ each.

$$
T(n) = c(1 + 2 + 4 + \dots + n/2) + c_0 n = c(n-1) + c_0 n = \Theta(n)
$$

*Check against the template:* with $f(n) = c\,n^d$ and $d = 0$, we get $a/b^d = 2 > 1$. The leaves dominate, giving $\Theta(n^{\log_2 2}) = \Theta(n)$.

**Step 5. Now write the code.**

```python
def largest(A, lo, hi):          # positions lo up to hi - 1
    if hi - lo == 1:             # base case: one element
        return A[lo]
    mid = (lo + hi) // 2         # divide  (// rounds down)
    left = largest(A, lo, mid)   # conquer
    right = largest(A, mid, hi)  # conquer
    if left >= right:            # combine
        return left
    return right
```

**Step 6. Prove it by strong induction on $n = hi - lo$.**

- **Base case** ($n = 1$): the only element is the largest, and it is returned.
- **Smaller valid instances** ($n \ge 2$): the halves have sizes $\lfloor n/2 \rfloor$ and $\lceil n/2 \rceil$. Both are at least 1 and less than $n$.
- **Hypothesis:** so both calls return the correct largest of their halves.
- **Combine:** the halves cover the whole segment with no gap, so the larger of the two results is the largest overall. ∎

---

#### Faded Example: is the list sorted?

"Sorted" here means that each element is less than or equal to the next one.

> [!question] Fill in the combine step
>
> 
>
```python
def is_sorted(A, lo, hi):        # requires hi - lo >= 1
    if hi - lo == 1:
        return True
    mid = (lo + hi) // 2
    left_ok = is_sorted(A, lo, mid)
    right_ok = is_sorted(A, mid, hi)
    return ________________
```
>
> 1. Complete the last line.
> 2. Give the recurrence and its $\Theta$ class.
> 3. Argue why your combine step is correct.

> [!check]- Answer & Why
>
> 1. `return left_ok and right_ok and A[mid - 1] <= A[mid]`
> 2. $T(n) = 2T(n/2) + c$, so $\Theta(n)$.
> 3. A segment is sorted exactly when every neighbouring pair is in order. Each neighbouring pair lies inside the left half, inside the right half, or **across the cut**. The two recursive calls check the first two kinds. The comparison `A[mid - 1] <= A[mid]` checks the single pair across the cut.
>
> Without that comparison, `[3, 4, 1, 2]` would be accepted: both halves are sorted, but the whole list is not.

---

### First-Principles Mechanism & Misconceptions

#### Why the pattern works

In the induction proof, correct answers to smaller instances are **given to you** by the hypothesis. Your creative work is in two places:

- choosing a split that produces valid, strictly smaller instances;
- showing that the combine step turns their answers into the right answer.

If combine cannot finish using only the returned answers, ask each call to **report more**. This is the same move as strengthening an induction hypothesis: you must then prove the extra information is correct too.

#### Boundary condition: every call must shrink

In `largest`, a segment of size 2 splits into sizes 1 and 1. Suppose the base case were `hi - lo == 0` instead. A segment of size 1 would split into sizes 0 and **1**. The size-1 call would repeat forever, because there is no strict decrease.

#### Boundary condition: dividing is not free

Consider a recursive binary search on a sorted list that passes `A[:mid]` or `A[mid + 1:]` to the next call. In Python, this slicing **copies** the elements, so the cost grows with the length copied.

> [!question] Predict  
> Binary search normally costs $\Theta(\log n)$. What does this copying version cost in the worst case?

> [!check]- Answer & Why  
> $T(n) = T(n/2) + cn$. The level costs are $cn, cn/2, cn/4, \dots$, which total less than $2cn$. So the cost is $\Theta(n)$.
>
> Here $a/b^d = 1/2 < 1$, so the root dominates. Passing the indices `lo` and `hi` makes the divide step constant and restores $\Theta(\log n)$.

---

#### Misconception 1: "Divide and conquer means halving an array"

> [!question] Predict  
> Computing $x^{13}$ involves no array. Can divide and conquer apply?

> [!check]- Answer & Why  
> **Refute:** yes. $x^{13} = x^6 \cdot x^6 \cdot x$. What gets smaller is the **exponent**.

```python
def power(x, n):                 # n >= 0; returns x to the n
    if n == 0:
        return 1
    half = power(x, n // 2)      # ONE call, answer used twice
    if n % 2 == 0:
        return half * half
    return half * half * x
```

Here $T(n) = T(n/2) + c$, so the cost is $\Theta(\log n)$. This counts each multiplication as one primitive step, which is not realistic for very large numbers. Note that $n$ is the exponent's **value**, not its size in bits.

The split also need not give two pieces. Take a $2^k \times 2^k$ board with one cell missing. The task is to cover all other cells with L-shaped pieces of three squares, without overlap.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 470 280" width="100%" style="max-width:470px" role="img">  
<title>Board split into four quadrants with one L piece at the centre (svg_diagram)</title>  
<rect x="0" y="0" width="470" height="280" fill="`#ffffff`" />  
<rect x="50" y="80" width="30" height="30" fill="`#222222`" />  
<path d="M20 20H260 M20 50H260 M20 80H260 M20 110H260 M20 170H260 M20 200H260 M20 230H260 M20 260H260 M20 20V260 M50 20V260 M80 20V260 M110 20V260 M170 20V260 M200 20V260 M230 20V260 M260 20V260" stroke="`#999999`" stroke-width="1" fill="none" />  
<path d="M140 20V260 M20 140H260" stroke="`#1f4e99`" stroke-width="4" fill="none" />  
<path d="M140 110H170V170H110V140H140Z" fill="`#f4a63a`" stroke="`#222222`" stroke-width="2" />  
<rect x="285" y="70" width="18" height="18" fill="`#222222`" />  
<text x="312" y="84" font-size="13" fill="`#222222`">missing cell</text>  
<rect x="285" y="105" width="18" height="18" fill="`#f4a63a`" />  
<text x="312" y="119" font-size="13" fill="`#222222`">one L piece</text>  
<rect x="285" y="148" width="18" height="4" fill="`#1f4e99`" />  
<text x="312" y="154" font-size="13" fill="`#222222`">cut into quadrants</text>  
<text x="285" y="195" font-size="13" fill="`#222222`">Each quadrant now has</text>  
<text x="285" y="213" font-size="13" fill="`#222222`">exactly one filled cell.</text>  
</svg>

Only one quadrant contains the hole, so at first the four parts are **not** the same type of problem. The divide step fixes this. One piece placed at the centre covers one cell in each of the other three quadrants. Now all four are "a board with one unavailable cell".

With side length $m$: $T(m) = 4T(m/2) + c = \Theta(m^2)$. The base case is a $2 \times 2$ board, which needs exactly one piece.

**Repair:** divide means "produce smaller instances of the same problem". The thing divided may be a list, a number, or a board. The number of calls may be 1, 2, 4, or something else. (Some books call the one-call case *decrease and conquer*. This course keeps it in the same pattern with $a = 1$.)

---

#### Misconception 2: "Splitting a problem always makes it faster"

Task: count the pairs of positions whose values add to 10. The direct method checks every pair with two nested loops. The split version counts pairs inside each half, then checks every pair that crosses the cut.

```python
def pairs10(A, lo, hi):
    if hi - lo <= 1:
        return 0
    mid = (lo + hi) // 2
    count = pairs10(A, lo, mid) + pairs10(A, mid, hi)
    for i in range(lo, mid):         # crossing pairs
        for j in range(mid, hi):
            if A[i] + A[j] == 10:
                count += 1
    return count
```

> [!question] Predict  
> For $n = 8$, how many pairs does the double loop check? How many does `pairs10` check in total?

> [!check]- Answer & Why  
> **Both check 28.**
>
> **Refute:** in the recursion, the root checks $4 \times 4 = 16$ crossing pairs. The next level checks $2 \times 4 = 8$, and the level below checks $4 \times 1 = 4$. The total is $16 + 8 + 4 = 28 = 8 \cdot 7 / 2$.
>
> Every pair is either inside one half or crosses the cut. So each pair is still checked exactly once. The work was **rearranged**, not reduced. The recurrence $T(n) = 2T(n/2) + cn^2$ gives $\Theta(n^2)$.

**Repair:** splitting helps only when it lets you **skip or reuse** work that the direct method does. `power` reuses one answer. Binary search discards half the candidates. `pairs10`, as written, does neither.

---

### Contrasting Cases

#### Same split, different number of calls

| Version of `power` | Recurrence | Cost | Why |
| --- | --- | --- | --- |
| Store `half`, then `half * half` | $T(n/2) + c$ | $\Theta(\log n)$ | One path down the tree |
| `power(x, n//2) * power(x, n//2)` | $2T(n/2) + c$ | $\Theta(n)$ | The same instance is solved twice |

(Both rows show the even case. An odd $n$ needs one extra multiplication by $x$.)

#### Two non-examples

**Dependent subproblems.** An account starts at 0. Apply the changes `+50, -20, -20, +10` in order, rejecting any change that would make the balance negative.

| Approach | Left half | Right half | Result |
| --- | --- | --- | --- |
| Process in order | ends at 30 | starts at 30, ends at 20 | **20** (correct) |
| Solve halves separately and add | 30 | starts at 0, rejects -20, ends at 10 | **40** (wrong) |

The right half cannot be run correctly until the left half's answer is known. The calls as defined are **not independent**.

**Overlapping subproblems.** `fib(n) = fib(n-1) + fib(n-2)` produces correct answers, and neither call needs the other's result. But `fib(5)` calls `fib(4)` and `fib(3)`, and `fib(4)` calls `fib(3)` again. This repeated work compounds into exponential growth.

#### The three questions to ask before coding

1. Can I form **smaller instances of the same problem**?
2. Are they **independent**, and do they avoid repeating each other's work?
3. **How cheaply** do their answers combine? Write $aT(n/b) + f(n)$ and compare it with the direct method.

---

### Exit Check (Unassisted Production)

Answer each one on paper before opening it.

> [!question] 1. Mechanism recall  
> Name the three steps. Say what $a$, $b$, and $f(n)$ measure. In the correctness proof, which facts are assumed and which must you show?

> [!check]- Answer & Why  
> **Divide, conquer, combine.** $a$ is the number of recursive calls, $b$ is the factor by which the size shrinks, and $f(n)$ is divide cost plus combine cost.
>
> You **assume** that calls on smaller valid instances are correct (the strong induction hypothesis). You **show** that the base case is correct, that each call receives a valid and strictly smaller instance, and that combine produces the required answer.

> [!question] 2. Discrimination  
> For each task, does the proposed split fit the pattern without trouble?
>
> - (a) Count negative numbers: count in each half and add.
> - (b) Start with $x_0 = 1$ and compute $x_n$ using $x_i = (x_{i-1}^2 + 1) \bmod 97$: handle the first half of the steps and the second half as two calls.
> - (c) Count grid routes with $P(r, c) = P(r-1, c) + P(r, c-1)$, where $P = 1$ if $r = 0$ or $c = 0$.
> - (d) Check that all numbers are positive: check each half and join with `and`.

> [!check]- Answer & Why
>
> - (a) **Fits.** The halves are independent and combining is one addition: $\Theta(n)$.
> - (b) **Does not fit.** The second half needs $x_{n/2}$ as its starting value, so it depends on the first call's answer.
> - (c) **Correct but wasteful.** The two calls overlap: both eventually need $P(r-1, c-1)$.
> - (d) **Fits.** All elements are positive exactly when all in the left half and all in the right half are positive: $\Theta(n)$.

> [!question] 3. Novel transfer  
> `A` lists prices by day. Find the largest value of `A[j] - A[i]` with $i \le j$ (buy, then sell later or the same day). Split into halves and use a **constant-time** combine step.
>
> What must each call return? Write the combine rule, the recurrence, and the correctness argument.
>
> *Hint: where can the buying day and selling day lie relative to the cut?*

> [!check]- Answer & Why  
> Each call returns **(best profit, minimum price, maximum price)**. For one element `x`, return `(0, x, x)`.
>
> Combine:
>
> - `best = max(bestL, bestR, maxR - minL)`
> - `low = min(minL, minR)`
> - `high = max(maxL, maxR)`
>
> **Why it is correct:** both days are in the left half, both are in the right half, or we buy on the left and sell on the right. In the third case, the best choice is the cheapest left day and the dearest right day. By strong induction the two calls report all three values correctly, so all three combined values are correct.
>
> $T(n) = 2T(n/2) + c = \Theta(n)$.
>
> **Why report more:** the two best profits alone cannot reveal a trade that crosses the cut.
>
> Test on `[5, 1, 4 | 2, 6, 0]`: the left returns (3, 1, 5) and the right returns (4, 0, 6). The answer is $\max(3, 4, 6 - 1) = 5$.

> [!question] 4. Spiral link: code to recurrence to tree
>
> 
>
```python
def mystery(A, lo, hi):
    if hi - lo <= 1:
        return 0
    mid = (lo + hi) // 2
    total = 0
    for i in range(lo, hi):
        for j in range(lo, hi):
            total += A[i] * A[j]
    total += mystery(A, lo, mid)
    total += mystery(A, mid, hi)
    total += mystery(A, lo, mid)
    return total
```
>
> Give the recurrence and its $\Theta$ class. Then say whether removing the repeated call would change the class.

> [!check]- Answer & Why  
> $T(n) = 3T(n/2) + cn^2$. The level costs are $cn^2 (3/4)^k$. Since $a/b^d = 3/4 < 1$, the root dominates: $\Theta(n^2)$.
>
> The third call repeats the first, so you could store that result and add it twice. This gives $2T(n/2) + cn^2$, which is **still** $\Theta(n^2)$. It does less work, but the root's double loop already decides the growth rate. To improve the class, you would have to make $f(n)$ cheaper.

---

### Retention Anchors

**Primitives**

- **Divide, conquer, combine:** make smaller instances, solve them recursively, assemble the answer.
- **Independent:** no call needs another's answer. **Non-overlapping:** no smaller instance is solved twice.
- **Cost split:** $T(n) = a\,T(n/b) + f(n)$, where $f(n)$ is divide plus combine.

**Causal edges**

- Strictly smaller valid instances → strong induction applies.
- Correct sub-answers + correct combine → correct answer.
- Combine cannot finish → have each call report more.
- Fewer calls, smaller pieces, or cheaper $f(n)$ → possibly lower cost. Check with the tree.

**Refuted**

- ✗ "It means halving an array." Exponents and boards split too, into various numbers of pieces.
- ✗ "Splitting is always faster." `largest` still needs $n-1$ comparisons, and `pairs10` still checks every pair.
