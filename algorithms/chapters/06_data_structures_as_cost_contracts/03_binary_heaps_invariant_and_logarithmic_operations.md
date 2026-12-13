## Binary heaps: invariant and logarithmic operations

### Advance Organizer

**Where this sits.** Chapter 6 treats each data structure as a *cost contract*: the outside promises operations, and the inside keeps a fact true so those operations stay cheap. Last unit gave you the vocabulary. An **abstract data type (ADT)** is a promise about operations. A **representation invariant** is a fact about the stored data that every operation must restore before it returns.

**The problem.** A **priority queue** is an ADT with two operations: `insert(x)` adds a number, and `extract_min()` removes and returns the smallest number stored. Two obvious array representations each make one operation slow:

| Representation | `insert` | `extract_min` |
| --- | --- | --- |
| Unsorted array | 1 step (append) | about $n$ steps (scan for the minimum) |
| Sorted array | about $n$ steps (shift to make room) | cheap (the minimum sits at one end) |

A **binary heap** is an array that obeys a weaker rule than "sorted", which is just strong enough that both operations take about $\log_2 n$ steps. For $n = 1{,}000{,}000$ that is about 20 steps instead of a million.

**Quick refreshers.** The only logarithm fact used here is that $\log_2 n$ counts how many times you can halve $n$ before reaching 1 (ch00.it09). From the ADT unit (ch06.it01), we need a representation invariant that is stated precisely, restored by every operation, and used to prove the contract.

**Conventions (defaults for this unit).** We build a **min-heap** (smallest value on top), use a **0-indexed** array, and allow duplicate values. A max-heap flips every $\le$ into $\ge$.

**You will be able to:**

- derive the parent and child index formulas;
- write `insert` and `extract_min`;
- prove they preserve heap order;
- explain the $O(\log n)$ bound.

> [!question] Entry Prediction  
> Here is a valid min-heap stored in an array of $n = 7$ numbers:
>
| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| value | 3 | 8 | 4 | 9 | 10 | 7 | 5 |
>
> You insert the value **1**, which is smaller than everything present, and the structure repairs itself. Commit to two predictions before opening the answer:
>
> 1. About how many existing elements get moved: nearly all of them, or only a handful?
> 2. Will the array end up sorted from smallest to largest?

> [!check]- Answer & Why
>
> 1. **Only 3 elements move**, and they are the ones on one chain of "parents" (defined below). The new value is compared only with its parent, then its parent's parent, and so on. A chain like that has about $\log_2 n$ links, not $n$.
> 2. **No.** The final array is `[1, 3, 4, 8, 10, 7, 5, 9]`, and 10 sits before 7 and 5. A heap guarantees much less than sortedness, and that weaker promise is what makes the repair cheap. The sections below make this precise.

### Concrete-to-Abstract Model

#### Concrete: a tree drawn on top of an array

Read the 7-element array as a family tree. A **binary tree** is a collection of **nodes** (boxes holding values) arranged in levels. The single node on top is the **root**. Every node may have up to two **children** directly below it. Each non-root node has exactly one **parent** directly above it. A node with no children is a **leaf**.

We fill levels top to bottom and left to right, with no gaps. This shape is called **complete**: every level is full except possibly the last, which is filled from the left. Filling in this order is the same as reading the array from index 0 upward.

#### Representational: the diagram and the index table

```mermaid
graph TD
  N0["index 0 : value 3"] --> N1["index 1 : value 8"]
  N0 --> N2["index 2 : value 4"]
  N1 --> N3["index 3 : value 9"]
  N1 --> N4["index 4 : value 10"]
  N2 --> N5["index 5 : value 7"]
  N2 --> N6["index 6 : value 5"]
```

*Structural diagram: arrows go from parent to child. Each box shows the array index and the stored value.*

Reading the diagram against the array gives a table of who is whose parent:

| index $i$ | value | parent index | child indices |
| --- | --- | --- | --- |
| 0 | 3 | none (root) | 1, 2 |
| 1 | 8 | 0 | 3, 4 |
| 2 | 4 | 0 | 5, 6 |
| 3–6 | 9, 10, 7, 5 | 1, 1, 2, 2 | none (leaves) |

Look for a pattern in the "child indices" column: $1,2$ then $3,4$ then $5,6$. The next two sections show it is not a coincidence.

#### Abstract: deriving the index formulas

**Level sizes.** Level $k$ holds $2^k$ nodes (each node on a level yields two on the next, the doubling you already know). Adding up the earlier levels, $2^0 + \dots + 2^{k-1} = 2^k - 1$ (geometric series), so level $k$ occupies indices $2^k - 1$ through $2^{k+1} - 2$.

| level $k$ | 0 | 1 | 2 | 3 | general $k$ |
| --- | --- | --- | --- | --- | --- |
| indices | 0 | 1–2 | 3–6 | 7–14 | $2^k-1 \ldots 2^{k+1}-2$ |

**Children.** Take node $i$ on level $k$, at offset $j = i - (2^k - 1)$ from the left end of its level. The $j$ nodes before it each have two children, which fill the first $2j$ slots of level $k+1$. So its left child sits at offset $2j$ on level $k+1$, which is index

$$
(2^{k+1}-1) + 2j = 2\bigl(2^k - 1 + j\bigr) + 1 = 2i + 1 .
$$

The right child is the next slot, $2i+2$.

**Parent.** If $i = 2p+1$ then $\lfloor (i-1)/2 \rfloor = \lfloor 2p/2 \rfloor = p$. If $i = 2p+2$ then $\lfloor (2p+1)/2 \rfloor = p$. Either way,

$$
\text{parent}(i) = \left\lfloor \tfrac{i-1}{2} \right\rfloor,\qquad \text{children}(i) = 2i+1,\ 2i+2 .
$$

**Height.** The **height** is the number of the last level. Suppose the last index $n-1$ lies on level $h$. Then $2^h - 1 \le n-1 \le 2^{h+1} - 2$, so $2^h \le n < 2^{h+1}$. Taking $\log_2$ gives $h \le \log_2 n < h+1$, so

$$
h = \lfloor \log_2 n \rfloor .
$$

**A shortcut view (the halving link).** Define the 1-based position $m = i + 1$. Then $\text{parent}(i) + 1 = \lfloor (i-1)/2 \rfloor + 1 = \lfloor (i+1)/2 \rfloor = \lfloor m/2 \rfloor$. Climbing to a parent therefore **halves** the position. Climbing from position $n$ down to position 1 takes at most $\lfloor \log_2 n \rfloor$ halvings.

#### The invariant

The heap has two parts, in the spirit of last unit's representation invariants:

- **Shape.** The $n$ elements occupy indices $0, \dots, n-1$ with no gaps, which is exactly the complete shape.
- **Heap order (min-heap).** For every index $i \ge 1$: $\ A[\text{parent}(i)] \le A[i]$.

Heap order says "each node is at most as large as each of its own children". It is a statement about **parent–child pairs only**. It says nothing about siblings, cousins, or neighbors in the array.

**Consequence: the minimum is at index 0.** Use strong induction on the index: $A[0] \le A[i]$ for all $i$. For $i = 0$ this is trivial. For $i > 0$ the parent index $p$ is smaller than $i$, so by the hypothesis $A[0] \le A[p]$. Heap order gives $A[p] \le A[i]$, so $A[0] \le A[i]$.

### Worked -> Faded Practice + Misconception Repair

#### The two operations

```python
def sift_up(A, i):                    # '//' means divide, then round down (floor)
    while i > 0 and A[(i - 1) // 2] > A[i]:
        p = (i - 1) // 2
        A[p], A[i] = A[i], A[p]       # swap child with its larger parent
        i = p

def insert(A, x):
    A.append(x)                       # new node at index n: shape stays complete
    sift_up(A, len(A) - 1)

def sift_down(A, n, i):
    while 2 * i + 1 < n:              # i has at least one child
        c = 2 * i + 1                 # left child
        if c + 1 < n and A[c + 1] < A[c]:
            c = c + 1                 # right child is the smaller one
        if A[i] <= A[c]:
            break
        A[i], A[c] = A[c], A[i]       # swap with the SMALLER child
        i = c

def extract_min(A):                   # precondition: A is a nonempty heap
    top = A[0]
    last = A.pop()                    # removing the last slot keeps the shape
    if A:
        A[0] = last                   # fill the hole at the root
        sift_down(A, len(A), 0)
    return top
```

"Sift" means "move an out-of-place value along its chain until it fits". The names say which direction it travels.

#### Worked example: `insert(1)` with a full correctness proof

**Trace** on `[3, 8, 4, 9, 10, 7, 5]`. Appending puts 1 at index 7, whose parent is $\lfloor 6/2 \rfloor = 3$.

| loop test | $i$ | array at the test | parent's value | action |
| --- | --- | --- | --- | --- |
| 1 | 7 | `[3,8,4,9,10,7,5,1]` | 9 | $9 > 1$: swap |
| 2 | 3 | `[3,8,4,1,10,7,5,9]` | 8 | $8 > 1$: swap |
| 3 | 1 | `[3,1,4,8,10,7,5,9]` | 3 | $3 > 1$: swap |
| 4 | 0 | `[1,3,4,8,10,7,5,9]` | none | $i = 0$: stop |

**Why the loop is correct.** Let $p = \text{parent}(i)$. The loop invariant, true before every loop test, is:

- **(U1)** every parent–child pair obeys heap order, *except possibly the pair $(p, i)$*;
- **(U2)** if $i$ has children, then $A[p] \le A[\text{child}]$ for each child of $i$ (the grandparent-level pairs are safe).

**Initialization.** Before the first test, $i = n$ is the new leaf. The old array was a heap, so every pair not involving the new node is fine. The new node has no children, so U2 has nothing to check.

**Maintenance.** Assume the loop body runs, so $A[p] > A[i]$. Call the moving value $x = A[i]$ and the old parent value $y = A[p]$, so $x < y$. Let $s$ be $i$'s sibling. After the swap, $p$ holds $x$ and $i$ holds $y$. We check each pair the swap touched:

| Pair | Why it holds (or becomes the new exception) |
| --- | --- |
| $(p, i)$: $x$ above $y$ | $x < y$, the very condition that triggered the swap |
| $(i, \text{its children})$: $y$ above them | by U2 before the swap, $y = A[p] \le$ each child of $i$ |
| $(p, s)$: $x$ above sibling | $y \le A[s]$ (this pair was not the exception), and $x < y$, so $x < A[s]$ |
| $(\text{parent}(p), p)$ | may fail now. It is the new exceptional pair, with $i$ replaced by $p$: U1 holds again |
| U2 for the new $i = p$ | its children are $i$ (holding $y$) and $s$. Before the swap, $A[\text{parent}(p)] \le y$ because that pair was fine, and $y \le A[s]$. So $A[\text{parent}(p)] \le y$ and $\le A[s]$ |

**Termination and result.** The loop stops when $i = 0$ (there is no exceptional pair at all) or when $A[p] \le A[i]$ (the exceptional pair is satisfied). Either way, U1 means *every* pair is in order, so the array is a heap. A **variant** (a nonnegative integer that strictly decreases) is $i$, since $\lfloor (i-1)/2 \rfloor < i$, so the loop terminates.

**Cost.** Each iteration is one comparison and one swap, a constant number of steps. Each iteration halves the 1-based position, so there are at most $\lfloor \log_2 n \rfloor$ iterations. Total: $O(\log n)$ in the worst case. In the best case the new value is already $\ge$ its parent, and the cost is one comparison.

#### Faded practice: `extract_min`

Start from the heap `[1, 3, 4, 8, 10, 7, 5, 9]`. `extract_min` returns 1, pops the last value 9, and writes it at the root, giving `[9, 3, 4, 8, 10, 7, 5]` with $n = 7$. Then `sift_down(A, 7, 0)` runs. The first iteration is done for you: the children of index 0 are 3 and 4, the smaller is 3 at index 1, and $9 > 3$, so swap, giving `[3, 9, 4, 8, 10, 7, 5]` with $i = 1$.

> [!question] Faded step 1: finish the trace  
> Continue the loop from $i = 1$. At each iteration, state the child indices, which child is smaller, and whether you swap. Say exactly why the loop stops, and write the final array.

> [!check]- Answer & Why  
> At $i = 1$ the children are indices 3 and 4, holding 8 and 10. The smaller is 8 at index 3. Since $9 > 8$, swap, giving `[3, 8, 4, 9, 10, 7, 5]` with $i = 3$. Now $2 \cdot 3 + 1 = 7 \ge n = 7$, so index 3 has no children and the loop condition fails. **Result:** `[3, 8, 4, 9, 10, 7, 5]`, which is the original heap, and it took 2 swaps ($\lfloor \log_2 7 \rfloor = 2$). The root's replacement value 9 sank because it was larger than the values below it, but each swap moved it only one level, so it could not sink more than the number of levels.

The `sift_down` loop invariant mirrors the one above:

- **(D1)** every parent–child pair obeys heap order, *except possibly the pairs $(i, \text{child of } i)$*;
- **(D2)** if $i$ has a parent, then $A[\text{parent}(i)] \le A[\text{child}]$ for both children of $i$.

Initialization is easy: only the root changed, and it has no parent. Maintenance takes some thought. Let $x = A[i]$, let $c$ be the smaller child with $m = A[c]$, and let $s$ be the other child. Suppose $x > m$, so the loop swaps.

> [!question] Faded step 2: complete the maintenance proof  
> After the swap, $i$ holds $m$ and $c$ holds $x$. Fill in each blank:
>
> 1. Pair $(i, c)$ holds because ______.
> 2. Pair $(i, s)$ holds because ______.
> 3. Pair $(\text{parent}(i), i)$ holds because ______.
> 4. The new possibly-broken pairs are ______, and D2 still holds for the new $i = c$ because ______.
> 5. Why must we swap with the *smaller* child, not just any child that is smaller than $x$?

> [!check]- Answer & Why
>
> 1. $m < x$, which is the swap condition.
> 2. $m \le A[s]$, because $c$ was chosen as the smaller child.
> 3. By D2 before the swap, $A[\text{parent}(i)] \le m$, and $m$ is now what sits at $i$.
> 4. The pairs are $(c, \text{children of } c)$, now with $x$ on top. D2 holds because $A[i] = m$ is the old $A[c]$, which was already $\le$ both children of $c$ (they formed an ordered pair before the swap).
> 5. If we swapped with the larger child $s$ instead, the smaller child $c$ (value $m \le A[s]$) would end up below $s$'s old value, a value $\ge m$ would sit above $m$, and pair $(i, c)$ would fail. Choosing the smaller child is the only choice that makes the sibling comparison come out right, which is why the code compares the two children.
>
> **Exit and cost.** The loop stops when $i$ has no child (no exceptional pairs) or when $x \le A[c]$ (then also $x \le A[s]$, so every pair is fine). The variant $n - i$ shrinks because $c > i$. After $k$ swaps the 1-based position is at least $2^k$ (it at least doubles each time) and at most $n$, so $k \le \log_2 n$, giving at most $\lfloor \log_2 n \rfloor$ swaps and $O(\log n)$ total.

#### Misconception repair

**Misconception 1: "A heap is sorted."** A sorted array satisfies $A[j] \le A[j+1]$ for every adjacent pair. A heap satisfies $A[\text{parent}(i)] \le A[i]$ for every $i \ge 1$. These are two different families of $n-1$ conditions. *Counterexample:* the heap `[3, 8, 4, 9, 10, 7, 5]` has $A[4] = 10 > A[5] = 7$, so reading the array left to right is not sorted. Also, the second smallest value is not guaranteed to be at index 1. After removing 3 from this heap, the next minimum is 4, at index 2.

**Misconception 2: "Heap order relates siblings."** The rule never compares two children of the same parent. Indices 5 and 6 are siblings holding 7 and 5, so the left sibling is larger. Indices 1 and 2 hold 8 and 4, again left larger. Cousins are also unconstrained: 8 at index 1 is larger than 7 at index 5. Only the "parent $\le$ child" arrows from the diagram are promises.

**Why the weak rule is the point.** A sorted array constrains every element against its neighbors, so one insertion can force a shift of about $n$ elements. A heap constrains each node only against the single chain of parents above it. A repair then touches only that chain, of length at most $\lfloor \log_2 n \rfloor$.

### Exit Check (Production & Transfer)

> [!question] Exit check 1: causal explanation  
> In `sift_up`, the code compares the moving value only with its parent, never with its sibling. Explain why that comparison is sufficient to restore heap order everywhere, and where the proof uses the fact that the rest of the array was a heap before the insertion.

> [!check]- Answer & Why  
> After a swap, the moving value $x$ sits above its sibling $s$. The pair $(p, s)$ still holds because the old parent value $y$ was $\le A[s]$ (the old array was a heap, so only the pair involving the new node could be broken) and $x < y$. So $x < A[s]$ follows transitively through $y$. This transitivity is why a single parent comparison is enough: the parent's old value acts as a relay that already dominated the sibling. That relay exists only because the rest of the array was a heap before the insertion, so the proof uses heap order in the initialization and in the "$y \le A[s]$" step. If the array were not a heap beforehand, the relay could fail and a one-chain repair would not suffice.

> [!question] Exit check 2: novel application  
> Here is a **max-heap** (each node is at least as large as its children) with $n = 6$:
>
| index | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| value | 50 | 30 | 40 | 10 | 20 | 35 |
>
> (a) Run `extract_max` by hand, adapting `sift_down`: show the array after each swap and the final result. State which two things in the algorithm change compared with the min-heap version.  
> (b) A max-heap holds 1,000,000 elements. How many swaps can `extract_max` perform at most? Justify using the halving idea.

> [!check]- Answer & Why  
> (a) Remove 50 and pop the last value 35 into the root: `[35, 30, 40, 10, 20]`, $n = 5$. The children of index 0 are 30 and 40, and the **larger** is 40 at index 2. Since $35 < 40$, swap, giving `[40, 30, 35, 10, 20]` with $i = 2$. Index 2 would have children at 5 and 6, but $n = 5$, so it has none and the loop stops. **Result:** `[40, 30, 35, 10, 20]`, in 1 swap. Check: $40 \ge 30, 35$ and $30 \ge 10, 20$. The two changes are that every comparison flips (swap when the node is *smaller* than a child) and that the child chosen is the *larger* one. The reasoning in the faded step is identical with the inequalities reversed: swapping with the larger child keeps the new parent $\ge$ its sibling.
>
> (b) At most **19** swaps. Each swap at least doubles the 1-based position, starting from 1 and never exceeding $n$, so the number of swaps $k$ satisfies $2^k \le 1{,}000{,}000$. Since $2^{19} = 524{,}288 \le 1{,}000{,}000 < 1{,}048{,}576 = 2^{20}$, we get $k \le 19 = \lfloor \log_2 10^6 \rfloor$.

### Retention Anchors

**Core primitives**

- **Layout:** 0-indexed array; $\text{parent}(i) = \lfloor (i-1)/2 \rfloor$, children $2i+1$ and $2i+2$. Derived from level $k$ occupying indices $2^k - 1 \ldots 2^{k+1} - 2$.
- **Invariant:** shape (indices $0..n-1$ with no gaps) plus heap order ($A[\text{parent}(i)] \le A[i]$ for all $i \ge 1$).
- **Height:** $\lfloor \log_2 n \rfloor$, because $2^h \le n < 2^{h+1}$.

**Causal edges**

- Shape forces a short chain, so a node is at most $\lfloor \log_2 n \rfloor$ levels from the root.
- Heap order is only parent–child, so a repair touches only one chain.
- Heap order plus strong induction means $A[0]$ is the minimum.
- `sift_up` and `sift_down` each keep "everything is in order except one possibly broken pair", and each iteration moves that exception one level.
- Each iteration moves one level, which halves or at least doubles the 1-based position, so there are at most $\lfloor \log_2 n \rfloor$ iterations, each $O(1)$.

**Contract summary**

| Operation | Precondition | Postcondition | Worst-case cost |
| --- | --- | --- | --- |
| `peek_min` | $n \ge 1$ | returns $A[0]$, the minimum | $O(1)$ |
| `insert(x)` | heap | heap with $x$ added | $O(\log n)$ |
| `extract_min` | $n \ge 1$ | returns minimum, rest is a heap | $O(\log n)$ |

**Boundary conditions**

- A heap is **not sorted** and does **not** order siblings; only the root's minimum is guaranteed.
- Finding an arbitrary value is **not** fast, since heap order says nothing about where a given value lives. That takes about $n$ steps in the worst case.
- The $\log n$ bound comes from the **shape rule**. Without a rule that keeps the tree complete, a chain of parents could be much longer than $\log_2 n$, and the next unit examines what happens then.
- Best case for `insert` is one comparison (the new value is already $\ge$ its parent), but the *worst case*, as in our trace, is the guarantee we contract for.
