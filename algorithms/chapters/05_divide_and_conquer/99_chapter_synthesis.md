## Chapter 5 Synthesis: Divide and Conquer

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Pattern: divide, conquer, combine"]
    P -->|"smaller valid instances"| I["Strong induction proves correctness"]
    P -->|"count the work"| R["Recurrence: T(n) = a T(n/b) + f(n)"]
    R --> T["Recursion tree: add the work level by level"]

    P -->|"easy divide, work in combine"| MS["Merge sort"]
    P -->|"work in divide, nothing to combine"| QS["Quicksort"]

    MS -->|"needs sorted halves"| MI["Merge invariant"]
    I -->|"supplies sorted halves"| MI
    MS -->|"always an even split"| NL["Theta(n log n)"]

    QS -->|"needs a correct split"| PI["Partition invariant"]
    QS -->|"data decides the split"| S{"How even?"}
    S -->|"even or proportional"| NL2["O(n log n)"]
    S -->|"constant-size shaving"| SQ["Theta(n squared)"]

    T -->|"leaves dominate"| K["Lever: make fewer calls"]
    K -->|"4 products become 3"| KA["Karatsuba: about n to the 1.585"]

    LB["Decision tree: n! orderings need n! leaves"] -->|"every comparison sort"| OM["Worst case Omega(n log n)"]
    NL -->|"upper bound meets lower bound"| OPT["Comparison sorting is Theta(n log n)"]
    OM --> OPT
```

### Side-by-Side Discrimination Table

| Confusable pair | First idea: what it means or when to use it | Second idea: what it means or when to use it | Failure mode |
| --- | --- | --- | --- |
| **Merge sort** vs **quicksort** | Split by position, then do the work in merge. Use when you need a guaranteed $\Theta(n\log n)$. | Split by value using a pivot, with no combine. Use when working in place matters and bad splits are unlikely. | Forgetting that simple merge needs $\Theta(n)$ extra memory, or that first-element quicksort is $\Theta(n^2)$ on sorted input. |
| **Merge invariant** vs **partition invariant** | The output so far is sorted and no larger than anything unused. | The scanned items sit in two regions, $<p$ and $\ge p$. | Claiming partition sorts each side. It only separates them. |
| **Proportional** vs **constant-size** lopsidedness | A split such as $n/10$ and $9n/10$ keeps the depth logarithmic. | A split such as $2$ and $n-3$ makes the depth about $n$. | Judging a split as bad only because it is not half and half. |
| **Fewer calls** ($a$) vs **smaller pieces** ($b$) | Reusing results lowers the number of subproblems, as in Karatsuba. | Splitting more finely usually changes how many pieces there are too. | Shrinking the pieces while $a$ grows, so the exponent $\log_b a$ does not improve. |
| **Algorithm's upper bound** vs **problem's lower bound** | "This method never needs more than this." | "Every method in this model needs at least this on some input." | Reading $\Omega(n\log n)$ as "every input takes $n\log n$". |
| **Independent** vs **non-overlapping** | No call needs another call's answer. | No smaller instance is solved twice. | Plain recursive Fibonacci: the calls are independent but heavily overlapping. |
| **Correct** vs **fast** | Strong induction: correct sub-answers plus a correct combine. | Recursion tree: the total cost over all calls. | Assuming that splitting a problem makes it faster. |

### Interleaved Practice Set

> [!question] Problem 1: One trade per season  
> You have daily prices $p[0..n)$ with $n \ge 2$. Find the largest value of $p[j]-p[i]$ with $i<j$ (it may be negative).
>
> A classmate splits the days into halves, solves each half, and takes the larger of the two answers.
>
> (a) What case does this miss?  
> (b) What should each call return so that combining takes constant time?  
> (c) What are the recurrence and running time?

> [!check]- Answer & Why  
> **(a)** It misses buying in the left half and selling in the right half.
>
> **(b)** Each call returns three values: `(best, lowest, highest)`.
>
> - `best = max(left.best, right.best, right.highest - left.lowest)`
> - `lowest = min(left.lowest, right.lowest)`
> - `highest = max(left.highest, right.highest)`
>
> For a single day, return $(-\infty,\ p,\ p)$, because no valid trade exists.
>
> **(c)** $T(n)=2T(n/2)+c=\Theta(n)$. The node count doubles at each level and each node costs a constant, so the leaves dominate.
>
> **Why:** When combine cannot finish, have each call report more. If you instead rescanned both halves for the minimum and maximum, the recurrence would be $2T(n/2)+cn=\Theta(n\log n)$.

> [!question] Problem 2: The already-tidy ledger  
> A program sorts $n=1000$ distinct records that usually arrive already in increasing order.
>
> (a) How many comparisons does first-element-pivot quicksort make on sorted input?  
> (b) Roughly how many does merge sort need at most?  
> (c) A teammate adds a check: "if the input is already sorted, return". It costs at most $n-1=999$ comparisons. Does this break the sorting lower bound?  
> (d) Does the check fix quicksort's worst case?

> [!check]- Answer & Why  
> **(a)** Each partition of size $m$ makes $m-1$ comparisons, and the size drops by only one each time:
>
> $$
> 999+998+\dots+1=499{,}500
> $$
>
> **(b)** There are $\lceil \log_2 1000\rceil = 10$ merging levels, each with fewer than $1000$ comparisons. The total is under $10{,}000$.
>
> **(c)** No. The lower bound is about the **worst case over all orderings**. Finishing quickly on one particular ordering is allowed.
>
> **(d)** No. Strictly descending input fails the check and is still quadratic. So is an input that is sorted except for its last two items: the check fails late, and quicksort then does nearly all the quadratic work.
>
> **Why:** A shortcut for one input does not change the worst case. Also, quicksort's $\Theta(n^2)$ does not conflict with $\Omega(n\log n)$, since a lower bound does not stop an algorithm from doing worse.

> [!question] Problem 3: Four designs on the desk  
> Four methods solve the same problem. Each does $cn$ work outside its recursive calls.
>
> - **A:** 3 calls of size $n/2$
> - **B:** 2 calls of size $n/2$
> - **C:** 1 call of size $n-1$
> - **D:** 4 calls of size $n/2$
>
> Rank them from fastest to slowest for large $n$. For each, say where the work concentrates.

> [!check]- Answer & Why
>
| Design | Running time | Where the work is |
| --- | --- | --- |
| B | $\Theta(n\log n)$ | Spread evenly, $cn$ per level |
| A | $\Theta(n^{\log_2 3})\approx\Theta(n^{1.585})$ | Dominated by the leaves |
| C | $\Theta(n^2)$ | A chain of depth about $n$, with level costs forming an arithmetic series |
| D | $\Theta(n^2)$ | Dominated by the leaves |
>
> **Ranking:** B, then A, then C and D tied in growth rate.
>
> **Why:** C and D are both quadratic for different reasons. C is too **deep** because each call shrinks the problem by only one. D is too **wide** because it makes too many calls. Going from D to A is the Karatsuba lever: one fewer call lowers the exponent.

> [!question] Problem 4: Two one-line edits  
> Find what breaks in each.
>
> **Edit 1:** In merge sort, only the left half is sorted recursively. The result is then merged with the untouched right half. Trace the merge of $[2,6]$ with $[5,1]$.
>
> **Edit 2:** In quicksort, after partition places the pivot at index $q$, the right recursive call covers $q..\text{hi}$ in place of $q+1..\text{hi}$ (both ends included).

> [!check]- Answer & Why  
> **Edit 1:** The output is $[2,5,1,6]$, which is not sorted. The first step appends $2$ while the unused items still include $1$. That breaks I3 (every item in $C$ is $\le$ every unused item). The cause is that merge's precondition, two sorted inputs, was never established.
>
> **Edit 2:** Whenever $q<\text{hi}$, the call on $q..\text{hi}$ never terminates. Its first element is the old pivot, and nothing after it is smaller. Partition therefore returns $q$ again, which produces the identical call forever.
>
> **Why:** Strong induction needs every recursive call to be on a **strictly smaller** instance and to satisfy the preconditions. Edit 1 leaves a half unsolved, and Edit 2 can fail to shrink.

### Novel Transfer Challenge

> [!question] Nuts and bolts  
> You have $n$ bolts of distinct sizes and the $n$ matching nuts, all mixed up. The differences are too small to see.
>
> The only test is to try **one nut on one bolt**. The result is "nut too small", "fits", or "nut too big". You cannot compare two nuts or two bolts directly.
>
> (a) Why can't you simply merge sort the nuts?  
> (b) Design a divide and conquer method that matches every pair.  
> (c) Give its worst-case and balanced-split costs.  
> (d) Show that every method needs $\Omega(n\log n)$ tests in the worst case.

> [!check]- Answer & Why  
> **(a)** Merging requires comparing the front items of two lists of nuts. A nut-to-nut comparison is not available.
>
> **(b)** Partition each collection using an item from the other:
>
> 1. Pick any bolt. Try every nut on it, giving smaller nuts, the matching nut, and larger nuts.
> 2. Use that matching nut on the other $n-1$ bolts, giving smaller bolts and larger bolts.
> 3. Recursively match the smaller nuts with the smaller bolts, and the larger with the larger.
>
> There is nothing to combine. The method is correct by strong induction: a smaller nut's partner must be a smaller bolt, and both recursive groups exclude the matched pair, so they are strictly smaller.
>
> **(c)** One round costs at most $2n-1$ tests, so with $k$ smaller pairs:
>
> $$
> T(n)=T(k)+T(n-1-k)+\Theta(n)
> $$
>
> - **Worst case:** the chosen bolt is always the smallest or largest, giving $\Theta(n^2)$.
> - **Balanced splits:** $2T(n/2)+\Theta(n)=\Theta(n\log n)$.
>
> **(d)** Fix the order of the nuts. The bolts can then correspond to them in $n!$ ways, and each needs a different final answer, so there are at least $n!$ leaves. Each test has **three** outcomes, so a tree of height $h$ has at most $3^h$ leaves:
>
> $$
> 3^h \ge n! \;\Rightarrow\; h \ge \log_3(n!)=\frac{\log_2(n!)}{\log_2 3}=\Omega(n\log n)
> $$
>
> **Why:** This is quicksort's partition idea combined with the decision-tree argument. A third outcome per test changes only the constant factor. The method above reaches $n\log n$ when its splits are balanced, but this does **not** guarantee $O(n\log n)$ in the worst case.
