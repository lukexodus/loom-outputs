## Merge sort: merging by invariant

### Advance Organizer

**Where you are.** This is the second unit of Divide and Conquer. Three earlier ideas carry over:

- **Divide, conquer, combine** (ch05.it01): split an instance into independent smaller instances of the same problem, solve each, then combine the answers.
- **Deriving an invariant from the postcondition** (ch03.it04): take the goal, replace a constant by a loop variable, and you get a statement that grows true as the loop runs.
- **Correctness of recursion by induction** (ch04.it01): assume the algorithm works on smaller inputs, then prove it works on the current one.

**The problem.** Given a list $L$ of $n$ numbers, return a list that is *sorted* (each item is $\le$ the next) and is a *rearrangement* of $L$ (the same items with the same repeat counts, in any order). Simple repeated-scanning approaches take on the order of $n^2$ steps. Here you will build a method that is provably correct and takes $\Theta(n \log n)$ steps.

**Three new ideas, one per part of the unit:**

1. **Merge**: combine two already-sorted lists into one sorted list, with a loop invariant.
2. **Merge sort**: prove it correct by strong induction, using merge's correctness as a building block.
3. **Cost**: derive $T(n) = 2T(n/2) + \Theta(n)$ and solve it to get $\Theta(n \log n)$.

> [!question] Entry Prediction  
> You hold two sorted lists, $A = [2, 5, 9]$ and $B = [1, 6, 7, 10]$, and must produce one sorted list of all 7 items.
>
> **(a)** Which item is the smallest of all 7, and which items did you have to look at to be certain?  
> **(b)** What is the most comparisons between two items you would ever need in total: 6, 12, or 21?
>
> Commit to both answers before opening the check.

> [!check]- Answer & Why  
> **(a)** The smallest is $1$. You only need the *first* item of each list ($2$ and $1$), because a sorted list's first item is its smallest, so the overall smallest must be one of the two first items.
>
> **(b)** The answer is 6. Each comparison permanently places one item in the output. Comparing is only needed while *both* lists still have items, which requires at least 2 items to remain, so at most $7 - 1 = 6$ comparisons happen. The number 12 is the count of all cross-list pairs ($3 \times 4$), and 21 is all pairs ($7 \cdot 6 / 2$). Both are what you would need if you compared everything with everything, and sortedness makes that unnecessary.

### Concrete-to-Abstract Model

#### Concrete: tracing one merge

The merge keeps two *pointers* (index variables). $i$ marks the first unused item of $A$ and $j$ marks the first unused item of $B$. It repeatedly takes the smaller of the two front items and appends it to the output $C$.

```text
merge(A, B):
    i = 0; j = 0; C = empty list
    while i < len(A) and j < len(B):
        if A[i] <= B[j]:  append A[i] to C; i = i + 1
        else:             append B[j] to C; j = j + 1
    while i < len(A):     append A[i] to C; i = i + 1
    while j < len(B):     append B[j] to C; j = j + 1
    return C
```

Trace for $A = [2,5,9]$, $B = [1,6,7,10]$:

| Step | $i$ | $j$ | Compare | Appended | $C$ afterwards |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | $2$ vs $1$ | $1$ (from $B$) | $[1]$ |
| 2 | 0 | 1 | $2$ vs $6$ | $2$ | $[1,2]$ |
| 3 | 1 | 1 | $5$ vs $6$ | $5$ | $[1,2,5]$ |
| 4 | 2 | 1 | $9$ vs $6$ | $6$ | $[1,2,5,6]$ |
| 5 | 2 | 2 | $9$ vs $7$ | $7$ | $[1,2,5,6,7]$ |
| 6 | 2 | 3 | $9$ vs $10$ | $9$ | $[1,2,5,6,7,9]$ |
| tail | 3 | 3 | none | $10$ | $[1,2,5,6,7,9,10]$ |

There were 6 comparisons for 7 items, matching your prediction. At every row, $C$ is sorted and everything in $C$ is $\le$ everything not yet used. For example, after step 2, $C = [1,2]$ and the unused items are $5, 9$ and $6, 7, 10$.

#### Representational: the invariant, derived from the postcondition

The **postcondition** is: $C$ is sorted and is a rearrangement of all of $A$ together with all of $B$. Apply the ch03.it04 move and replace the constants "all of $A$" and "all of $B$" with the loop variables $i$ and $j$. Write $A[0..i)$ for entries $0$ through $i-1$ (half-open: it excludes index $i$).

| Part | Statement | Role |
| --- | --- | --- |
| I1 | $C$ is sorted | Half of the postcondition |
| I2 | $C$ is a rearrangement of $A[0..i)$ and $B[0..j)$ together | The other half, with $i, j$ in place of the lengths |
| I3 | Every item in $C$ is $\le$ every *unused* item in $A[i..]$ and $B[j..]$ | Added because I1 and I2 alone fail to maintain |

**Why I3 exists.** Suppose only I1 and I2 held. After appending a new item $x$, you could not show $C$ is still sorted, because nothing says $x$ is at least as big as the last item of $C$. I3 supplies exactly that fact, which is what *strengthening an invariant* means.

The loop's state splits the data into three regions:

| Region | What it holds | What we know |
| --- | --- | --- |
| $C$ | Items already output | Sorted, and each item is $\le$ all unused items (I1, I3) |
| $A[i..]$ | Unused items of $A$ | Sorted, because $A$ was sorted to begin with |
| $B[j..]$ | Unused items of $B$ | Sorted, because $B$ was sorted to begin with |

#### Abstract: merge sort and its call tree

```text
merge_sort(L):
    n = len(L)
    if n <= 1: return L                 # base case: 0 or 1 items are already sorted
    mid = floor(n / 2)
    left  = merge_sort(L[0..mid))       # divide + conquer
    right = merge_sort(L[mid..n))
    return merge(left, right)           # combine
```

The two halves have sizes $\lfloor n/2 \rfloor$ and $\lceil n/2 \rceil$. They are independent subproblems of the same type. The call tree for $n = 4$, labelled with each call's *local* work, is:

```mermaid
graph TD
  A["merge_sort on 4 items<br/>local work: 4c"] --> B["merge_sort on 2 items<br/>local work: 2c"]
  A --> C["merge_sort on 2 items<br/>local work: 2c"]
  B --> D["1 item<br/>base cost: c0"]
  B --> E["1 item<br/>base cost: c0"]
  C --> F["1 item<br/>base cost: c0"]
  C --> G["1 item<br/>base cost: c0"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: merge maintains the invariant (the `<=` branch)

**Setting.** At the top of an iteration, I1–I3 hold and $i < \text{len}(A)$, $j < \text{len}(B)$. The test $A[i] \le B[j]$ is true, so the code appends $x = A[i]$ and increments $i$. **Goal:** I1–I3 hold again at the next test.

1. **$x$ is $\le$ every other unused item.**
   - For unused $A$-items: $A$ is sorted, so $A[i] \le A[i+1], A[i+2], \dots$
   - For unused $B$-items: $B$ is sorted, so every $B[j'] \ge B[j]$ with $j' \ge j$, and $B[j] \ge A[i]$ by the test.
   - *Why this step comes first:* it is the only place the sortedness of the inputs is used.
2. **I1 holds.** By I3, the last item of the old $C$ is $\le x$, since $x$ is an unused item. Appending an item that is $\ge$ the current last item keeps a sorted list sorted. An empty $C$ is trivially fine.
3. **I2 holds.** $C$ gained $x$, and $A[0..i+1)$ gained exactly $x$ compared to $A[0..i)$. Both sides changed by the same single item.
4. **I3 holds.** The unused items are the old unused items minus $x$.
   - Old $C$ items were $\le$ all old unused items, so they are $\le$ the smaller set too.
   - $x$ is $\le$ all remaining unused items by step 1.

The input-sortedness precondition feeds step 1, and the old invariant feeds steps 2 and 4. This is initialization-and-maintenance induction on iterations.

> [!question] Faded Step: the `else` branch  
> Now $A[i] > B[j]$, so the code appends $y = B[j]$ and increments $j$. Fill in the blanks:
>
> 1. Unused $B$-items after $y$ are $\ge y$ because ______.
> 2. Unused $A$-items are $\ge A[i]$ because ______, and $A[i] > y$ by ______.
> 3. So $y$ is $\le$ every other unused item. I1 then follows from ______.

> [!check]- Answer & Why
>
> 1. $B$ is sorted. This is the same fact as before with the roles of $A$ and $B$ swapped.
> 2. $A$ is sorted, so $A[i]$ is its smallest unused item. $A[i] > y$ is the *failed* test, since the `else` branch only runs when $A[i] \le B[j]$ is false.
> 3. I3 applied to $y$ as an unused item (it says old $C$ items are $\le y$). Appending $y$ then keeps $C$ sorted. I2 and I3 follow exactly as in steps 3 and 4 of the worked example. Nothing in the argument depended on which list the item came from, only on its being the smallest unused item.

#### Worked Example 2: exit, tails, and termination

- **Exit.** The first loop stops when $i = \text{len}(A)$ or $j = \text{len}(B)$, so at least one list has no unused items.
- **Tails.** Say $A$ is used up. The second tail loop copies $B[j], B[j+1], \dots$ in order. Each copy is $\le$ the later $B$-items because $B$ is sorted. No $A$-items remain to compare with, so the Example 1 argument still maintains I1–I3, with the empty list making the $A$ part vacuous.
- **Postcondition.** When all loops finish, $i = \text{len}(A)$ and $j = \text{len}(B)$. I2 then says $C$ is a rearrangement of all of $A$ and $B$, and I1 says it is sorted.
- **Variant.** $(\text{len}(A) - i) + (\text{len}(B) - j)$ is a nonnegative integer that drops by exactly 1 in every iteration of every loop. By well-ordering it cannot drop forever, so the code terminates.

#### Worked Example 3: merge sort is correct (strong induction)

**Claim $P(n)$:** for every list $L$ of length $n$, `merge_sort(L)` returns a sorted rearrangement of $L$.

- **Base cases, $n = 0$ and $n = 1$.** The code returns $L$ itself. A list with at most one item is trivially sorted, and it is a rearrangement of itself.
- **Inductive step, $n \ge 2$.** Assume $P(k)$ for *all* $k < n$.
  1. **Obligation: both calls get a smaller valid instance.** The halves have sizes $\lfloor n/2 \rfloor \ge 1$ and $\lceil n/2 \rceil \le n - 1$. For example, $n = 2$ gives $1$ and $1$, and $n = 3$ gives $1$ and $2$. Both sizes are in $[0, n-1]$, so the hypothesis applies to each.
  2. **Use the hypothesis.** `left` is a sorted rearrangement of the first half, and `right` is a sorted rearrangement of the second half.
  3. **Use merge's correctness.** Both inputs are sorted, so Examples 1–2 give a sorted rearrangement of `left` and `right` together. That is a sorted rearrangement of $L$.

Strong induction is needed because the sub-instances have size about $n/2$, not $n-1$. Assuming only $P(n-1)$ would not cover them. The hypothesis supplies *exactly* the precondition that merge needs, which is the link between the two proofs.

> [!question] Faded Step: verify the cost formula  
> Take $n = 2^k$. Suppose merge sort's cost satisfies $T(1) = c_0$ and $T(n) = 2T(n/2) + cn$, where $c n$ covers slicing plus merging. Unrolling levels suggests $T(n) = c\,n \log_2 n + c_0 n$. Complete the induction step for $T(2n)$, assuming the formula holds for $n$:
>
> $T(2n) = 2T(n) + c(2n) = 2\bigl(\_\_\_\_\bigr) + 2cn = \_\_\_\_$
>
> and compare with the formula at $2n$.

> [!check]- Answer & Why  
> $T(2n) = 2(c\,n\log_2 n + c_0 n) + 2cn = 2cn(\log_2 n + 1) + 2c_0 n = c(2n)\log_2(2n) + c_0(2n)$.
>
> The last step uses $\log_2 n + 1 = \log_2(2n)$. This matches the formula at $2n$. The base case $T(1) = c_0 \cdot 1 + c \cdot 1 \cdot 0 = c_0$ checks out. The *same* constants $c$ and $c_0$ appear throughout, which is why no strengthening is needed here: the guess was exact.

#### Deriving the cost, from first principles

**Cost of merge.** Every iteration of any of the three loops appends exactly one item to $C$, and the final $C$ has $m$ items, so the loops run exactly $m$ times in total. Each iteration does constant work, giving $\Theta(m)$ on *every* instance of size $m$. The comparisons number at most $m-1$.

**Recurrence.** Local work in a call on $n$ items is slicing plus merging, which is at most $cn$ for one constant $c$. Combined with the recursive calls and the base case:

$$
T(1) = c_0, \qquad T(n) = T(\lfloor n/2 \rfloor) + T(\lceil n/2 \rceil) + cn \quad (n \ge 2).
$$

For $n = 2^k$ this reads $T(n) = 2T(n/2) + cn$. Here $a = 2$, $b = 2$, $d = 1$, so $a / b^d = 1$ and the level costs come out equal.

| Level $j$ | Nodes | Size per node | Local work per node | Level total |
| --- | --- | --- | --- | --- |
| $0$ | $1$ | $n$ | $cn$ | $cn$ |
| $1$ | $2$ | $n/2$ | $cn/2$ | $cn$ |
| $j$ | $2^j$ | $n/2^j$ | $cn/2^j$ | $cn$ |
| $\log_2 n$ (leaves) | $n$ | $1$ | $c_0$ | $c_0 n$ |

Sizes reach $1$ when $n/2^j = 1$, that is, at depth $j = \log_2 n$. Levels $0$ through $\log_2 n - 1$ are merging levels, which gives $\log_2 n$ of them at $cn$ each. Summing the levels:

$$
T(n) = cn\log_2 n + c_0 n.
$$

**The Θ claim.** For $n \ge 2$ we have $\log_2 n \ge 1$, so $c_0 n \le c_0 n \log_2 n$. Taking witnesses $n_0 = 2$:

$$
c\, n \log_2 n \;\le\; T(n) \;\le\; (c + c_0)\, n \log_2 n,
$$

so $T(n) = \Theta(n \log n)$. For $n$ not a power of two, strong induction shows $T(n) \le c\,n\lceil \log_2 n\rceil + c_0 n$ with the same fixed constants. The key fact is $\lceil \log_2 \lceil n/2 \rceil \rceil = \lceil \log_2 n \rceil - 1$ for $n \ge 2$, so the halves only shift constants.

**What this buys.** At $n = 10^6$, $n \log_2 n \approx 2 \times 10^7$ while $n^2 = 10^{12}$, a ratio of about $50{,}000$.

#### Misconception repair

**Tempting belief 1: "Merging must compare every element with every other."** The invariant refutes it. Because each list is sorted, its front item is its smallest unused item (the region table shows this). The smallest of *all* unused items is therefore one of just two candidates, and one comparison decides it. Each comparison places one item for good, so the whole merge uses at most $m - 1$ comparisons, not the roughly $m^2/4$ cross-list pairs.

**Tempting belief 2: "Merge sort naturally sorts in place with constant extra space."** It does not. Say the merge's inputs share one array, $[5, 6, 1, 2]$ with $A$ = first two entries and $B$ = last two. The first output is $1$, and writing it to position $0$ would overwrite $5$, an item not yet used, so the simple merge needs a separate output list $C$ of size $m$. At the top level that is $\Theta(n)$ extra memory. There are intricate in-place merging techniques, but they are different, harder algorithms, not the merge you just proved.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Run `merge` on $A = [3]$ and $B = [7, 1]$, where $B$ is **not** sorted.
>
> **(a)** What does it return?  
> **(b)** Which invariant part fails first, after which iteration, and which step of Worked Example 1 was relying on a precondition that is now false?  
> **(c)** In the correctness proof of `merge_sort`, what supplies this precondition?

> [!check]- Answer & Why  
> **(a)** The first iteration compares $3 \le 7$ and appends $3$. The first loop then ends, since $A$ is used up. The tail copies $7$, then $1$, so the result is $[3, 7, 1]$, which is not sorted.
>
> **(b)** I3 fails first, right after the first iteration. $C = [3]$ should be $\le$ every unused item, but the unused $B$-items are $7$ and $1$, and $3 > 1$. Step 1 of Worked Example 1 assumed all unused $B$-items are $\ge B[j]$, which requires $B$ to be sorted. With I3 broken, step 2 can no longer justify I1, and the tail appends $1$ after $7$.
>
> **(c)** The induction hypothesis $P(k)$ for the two smaller halves. This is why merge's correctness and merge sort's correctness are proved separately and then chained: merge's proof *assumes* sorted inputs, and the inductive step *delivers* sorted inputs.

> [!question] Novel application  
> Design "three-way merge sort": split $L$ into three parts of about $n/3$ items each, sort each recursively, then merge the first two parts, then merge that result with the third. Assume merging lists totalling $m$ items costs at most $cm$, and slicing costs at most $cn$ in total.
>
> **(a)** Write the recurrence for $n = 3^k$.  
> **(b)** Using a level table, find the cost per level, the depth, and the total in $\Theta$ terms.  
> **(c)** Is it asymptotically faster than two-way merge sort?

> [!check]- Answer & Why  
> **(a)** Local work is slicing ($cn$) plus the first merge ($\le cn \cdot \tfrac{2}{3}$) plus the second merge ($\le cn$), which is at most $3cn$. Calling that $c'n$ with $c' = 3c$, the recurrence is $T(n) = 3T(n/3) + c'n$ with $T(1) = c_0$.
>
> **(b)** Level $j$ has $3^j$ nodes, each of size $n/3^j$ and local work $c' n/3^j$, so every level costs $c'n$. Here $a / b^d = 3/3 = 1$, which again means equal level costs. Sizes reach $1$ at $j = \log_3 n$, so the total is $c'n\log_3 n + c_0 n = \Theta(n \log n)$.
>
> **(c)** No. $\log_3 n = \log_2 n / \log_2 3$, so the bases differ by a constant factor only (log base is only a constant factor). Only the constants change, not the growth rate. The pattern to recognise is "constant work per item per level, with depth logarithmic in $n$", whatever the split factor.

### Retention Anchors

**Core primitives**

- **Merge invariant** (I1–I3): $C$ is sorted, $C$ rearranges $A[0..i)$ and $B[0..j)$, and every item of $C$ is $\le$ every unused item.
- **Merge cost:** exactly $m$ appends, so $\Theta(m)$, and at most $m-1$ comparisons.
- **Merge sort:** base case for $n \le 1$, halves of size $\lfloor n/2 \rfloor$ and $\lceil n/2 \rceil$, then merge.
- **Recurrence:** $T(n) = 2T(n/2) + cn$, giving $T(n) = cn\log_2 n + c_0 n = \Theta(n\log n)$.

**Causal edges**

- The invariant comes from the postcondition by replacing the lengths with $i$ and $j$, and I3 is added because I1 and I2 alone do not maintain.
- Sorted inputs make each front item the smallest of its list, which is why one comparison suffices per output item.
- The induction hypothesis on the halves supplies merge's sorted-inputs precondition. Merge's correctness then discharges the inductive step.
- Every call-tree level costs $cn$ because the node count doubles while the per-node work halves. Total cost is then (number of merging levels) $\times\, cn$.

**Boundary conditions**

- Merge's correctness needs both inputs sorted. With an unsorted input, I3 breaks after one step.
- Strong induction is required because the sub-instance sizes are about $n/2$, not $n-1$, and both sizes must lie in $[0, n-1]$ when $n \ge 2$.
- The simple merge needs $\Theta(n)$ extra memory, since writing into the input would overwrite unused items.
- For $n$ not a power of two, floors and ceilings change only constants, and the $\Theta(n \log n)$ result stands.
