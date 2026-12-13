## Quicksort: partition and unbalanced recursion

### Advance Organizer

**Where we are.** Chapter 5 is Divide and Conquer: split a problem, solve the pieces recursively, and combine the answers. Merge sort (ch05.it02) put its effort into the *combine* step. It merged two sorted halves, and a loop invariant showed the merge was correct. Quicksort reverses this. It does the work *before* recursing and has nothing to combine afterward.

**Problem solved.** Merge sort always splits the array exactly in half, because the split is just an index calculation. Quicksort instead splits by *value*, so the sizes of the two pieces depend on the data. This unit asks how much that dependence costs.

**Two terms, defined now:**

- A **pivot** is one chosen element, here always the first one in the range, used as the dividing value.
- **Partition** rearranges a range so that everything smaller than the pivot comes before it and everything else comes after it. It works *in place*, meaning it swaps elements inside the same array instead of building a new one.

**Refresher (ch04.it07).** Recurrences need not have the form $T(n)=aT(n/b)+f(n)$. A recurrence like $T(n)=T(n-1)+n$ shrinks by subtraction, and an unequal split is bounded between its shortest and longest root-to-base paths. Both patterns appear below.

> [!question] Entry Prediction  
> Take the sorted array `[1, 2, 3, 4, 5, 6, 7, 8]` and use its first element, `1`, as the pivot. Commit to two predictions before reading on:
>
> 1. After partitioning, how many elements are in the part before the pivot and how many in the part after it?
> 2. Is a sorted array among the fastest inputs for quicksort, or among the slowest?

> [!check]- Answer & Why
>
> 1. The part before the pivot is empty (0 elements), and the part after holds 7. Nothing is smaller than `1`, so nothing can go before it.
> 2. It is among the slowest. The recursion removes only one element per call, so the next call faces a sorted array of 7, then 6, and so on. Many people predict "fastest" because the array is already in order. The cost, however, comes from how evenly each partition divides the work, and sortedness does not help that.

### Concrete-to-Abstract Model

#### Concrete: one partition, traced by hand

Partition `A = [6, 2, 9, 4, 8, 1, 5]`, indices 0 to 6, pivot $p = 6$. Keep a marker $m$ (starting at 0) for the last element known to be smaller than $p$. Scan $i$ from 1 to 6. When `A[i] < p`, advance $m$ and swap `A[m]` with `A[i]`.

| $i$ | `A[i]` | `A[i] < 6`? | Action | Array after step | $m$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 | yes | $m=1$, swap `A[1]`,`A[1]` (no change) | `[6,2,9,4,8,1,5]` | 1 |
| 2 | 9 | no | nothing | `[6,2,9,4,8,1,5]` | 1 |
| 3 | 4 | yes | $m=2$, swap `A[2]`,`A[3]` | `[6,2,4,9,8,1,5]` | 2 |
| 4 | 8 | no | nothing | `[6,2,4,9,8,1,5]` | 2 |
| 5 | 1 | yes | $m=3$, swap `A[3]`,`A[5]` | `[6,2,4,1,8,9,5]` | 3 |
| 6 | 5 | yes | $m=4$, swap `A[4]`,`A[6]` | `[6,2,4,1,5,9,8]` | 4 |

Finally swap `A[lo]` with `A[m]`, which gives `[5, 2, 4, 1, 6, 9, 8]`. The pivot `6` sits at index 4. Everything to its left is smaller and everything to its right is at least as large.

#### Representational: the three regions

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" role="img" aria-labelledby="inv-title" style="max-width:100%;height:auto;font-family:sans-serif;font-size:14px">  
<title id="inv-title">(svg_diagram) Partition invariant: pivot at lo, a less-than region, an at-least region, and an unexamined region, with markers m and i</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="10" y="30" width="60" height="50" />  
<rect x="70" y="30" width="150" height="50" />  
<rect x="220" y="30" width="150" height="50" stroke-dasharray="6 3" />  
<rect x="370" y="30" width="260" height="50" stroke-dasharray="2 4" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="40" y="60">p</text>  
<text x="145" y="60">&lt; p</text>  
<text x="295" y="60">≥ p</text>  
<text x="500" y="60">unexamined</text>  
<text x="40" y="105">lo</text>  
<text x="145" y="105">lo+1 … m</text>  
<text x="295" y="105">m+1 … i−1</text>  
<text x="500" y="105">i … hi</text>  
<text x="220" y="20">m</text>  
<text x="370" y="20">i</text>  
</g>  
</svg>

#### Abstract: the invariant

Let $n$ be the size of the range, from index `lo` to `hi`.

```
partition(A, lo, hi):
    p = A[lo]
    m = lo
    for i = lo + 1 to hi:
        if A[i] < p:
            m = m + 1
            swap A[m], A[i]
    swap A[lo], A[m]
    return m
```

**Invariant (true before every loop test).** `A[lo] = p`; every element of `A[lo+1..m]` is $< p$; every element of `A[m+1..i-1]` is $\ge p$; and `A[i..hi]` has not been looked at yet.

- **Initialization.** At the start $m=\text{lo}$ and $i=\text{lo}+1$, so both known regions are empty and the invariant holds trivially.
- **Maintenance, case `A[i] ≥ p`.** Increasing $i$ by 1 extends the $\ge p$ region by exactly this element.
- **Maintenance, case `A[i] < p`.** After $m$ increases, position $m$ holds the first element of the $\ge p$ region, or is $i$ itself if that region is empty. Swapping moves the small element into the $<p$ region and moves a $\ge p$ element to position $i$, which is the end of the $\ge p$ region. Then $i$ advances and the invariant holds again.
- **Exit.** The loop ends with $i=\text{hi}+1$, so the unexamined region is empty. Swapping `A[lo]` with `A[m]` puts the smaller element at `lo` and $p$ at $m$. The result is `A[lo..m-1] < p`, `A[m] = p`, `A[m+1..hi] ≥ p`.

The loop runs $n-1$ times with one comparison each, so partition costs exactly $n-1$ comparisons on *every* instance. Only the *sizes* of the two parts vary with the data.

#### Quicksort and its correctness

```
quicksort(A, lo, hi):
    if lo >= hi: return
    m = partition(A, lo, hi)
    quicksort(A, lo, m - 1)
    quicksort(A, m + 1, hi)
```

**Claim.** For every $n \ge 0$, `quicksort` leaves a range of size $n$ sorted. The proof is by strong induction on $n$.

- **Base cases.** For $n=0$ and $n=1$ the function returns, and such a range is already sorted.
- **Step.** Assume the claim holds for all sizes below $n$. Partition returns $m$ with the postcondition above. The pivot is excluded from both recursive ranges, so each has size at most $n-1$, which meets the obligation that each call gets a smaller valid instance. The induction hypothesis says both sides end up sorted. Recursive sorting only *permutes* elements inside each side, so every left element is still $<p$ and every right element is still $\ge p$. Therefore the left side, then $p$, then the right side forms a sorted range.

Termination follows because the size $n$ is a nonnegative integer that strictly decreases on each call.

### Worked → Faded Practice + Misconception Repair

#### Worked example: cost on a sorted input

Let $k$ be the number of elements smaller than the pivot. The recurrence for any input is

$$
T(n)=T(k)+T(n-1-k)+(n-1),\qquad T(0)=T(1)=0.
$$

Now take a sorted array of distinct values `[1, 2, …, n]`.

1. **The pivot is the minimum.** The first element is `1`, so no `A[i]` satisfies `A[i] < 1`.
2. **So $m$ never moves.** The `<` branch never runs, and $m$ stays at `lo`. The final swap changes nothing, and $k=0$.
3. **The split is as lopsided as possible.** The left part is empty (size 0), and the right part is `[2, …, n]`, size $n-1$. It is again sorted with its minimum first, so the next call repeats the situation.
4. **The recurrence follows.** $T(n)=T(n-1)+(n-1)$.
5. **Unroll** (a subtractive recurrence, as in ch04.it07):

   $$
   T(n)=(n-1)+(n-2)+\dots+1+0=\frac{n(n-1)}{2}=\Theta(n^2).
   $$

```mermaid
graph TD
  A["size n · partition cost n-1"] --> B["size 0 · empty"]
  A --> C["size n-1 · cost n-2"]
  C --> D["size 0 · empty"]
  C --> E["size n-2 · cost n-3"]
  E --> F["... depth about n"]
```

Per-level costs are $n-1, n-2, \dots$ over about $n$ levels, so the *depth* of the recursion, not the work per level, causes the blow-up.

#### Faded example: the balanced split

Suppose every partition splits its range into two parts of nearly equal size. Treating $n-1$ as about $n$ (the same simplification merge sort allowed with floors and ceilings), take $n=2^s$ and

$$
T(n)=2T(n/2)+cn.
$$

Level 0 has 1 call of size $n$, costing $cn$. Level 1 has 2 calls of size $n/2$, costing $2\cdot c\,(n/2)=cn$. Level 2 has 4 calls of size $n/4$, costing ______.

> [!question]  
> Complete the pattern: (a) the cost of level $j$, (b) the number of levels until ranges reach size 1, and (c) the total cost.

> [!check]- Answer & Why  
> (a) Level $j$ has $2^j$ calls of size $n/2^j$, so the cost is $2^j\cdot c\,(n/2^j)=cn$, the same at every level, because the split doubles the number of calls while halving each call's size.
>
> (b) Sizes go $n, n/2, n/4, \dots, 1$, which is $\log_2 n$ halvings, so there are $\log_2 n + 1$ levels.
>
> (c) Total $\approx cn\log_2 n=\Theta(n\log n)$. This is the same recurrence as merge sort, but the work happens in partition (divide) instead of merge (combine).

| Split pattern | Recurrence | Depth | Cost per level | Total |
| --- | --- | --- | --- | --- |
| Even | $2T(n/2)+\Theta(n)$ | $\log_2 n$ | about $n$ | $\Theta(n\log n)$ |
| Worst (one side empty) | $T(n-1)+\Theta(n)$ | $n$ | $n, n-1, \dots$ | $\Theta(n^2)$ |

Two caveats about these cases:

- The even split is the *best-case shape* here. This unit does not prove that no other pattern of splits could beat $n\log n$, so treat that as a claim not yet established.
- A lopsided but proportional split, such as always $1/10$ versus $9/10$, stays $O(n\log n)$. Every level costs at most $n$, and the longest path has only $\log_{10/9} n$ levels, which is $\Theta(\log n)$. Only splits that remove a constant number of elements, such as one element per call, degrade to $\Theta(n^2)$.

#### Misconception repair

**Misconception 1: "A sorted array is the best case when the pivot is the first element."**  
This is false. The trace above shows a sorted input gives $k=0$ on every call, the *worst* split. The idea feels plausible because a sorted array needs almost no swaps. But the cost counts comparisons, and partition performs $n-1$ of them no matter what. Strictly descending input is also worst: the pivot is the maximum, every other element goes to the $<p$ side, and the *right* part is empty. An array of all equal values is worst too, because the test is `<`, so nothing is ever strictly smaller than the pivot.

**Misconception 2: "After partitioning, the pivot sits in the middle."**  
This is false. In the trace, the pivot `6` landed at index 4 of 0 to 6, not at the middle index 3. The pivot's final index is $\text{lo}+k$, where $k$ is the number of elements smaller than it. It reaches the middle only if the pivot happens to be the median value of the range, and taking the first element guarantees nothing about that.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** Using the invariant, explain why the index $m$ returned by `partition` must equal $\text{lo}+k$, where $k$ is the count of elements smaller than the pivot, and why this makes the worst case depend on the input and not just on $n$.

> [!check]- Answer & Why  
> At exit, the invariant says `A[lo+1..m]` holds only elements $<p$, and `A[m+1..hi]` holds only elements $\ge p$, with nothing unexamined. So *all* $<p$ elements are exactly the ones in `A[lo+1..m]`. Their count is $m-\text{lo}$, so $k=m-\text{lo}$ and $m=\text{lo}+k$. Since $k$ is a count of values in the data, the split sizes $k$ and $n-1-k$ depend on which values sit where. Partition always costs $n-1$, so the recursion's total cost is determined by the sequence of $k$ values. That is why inputs of the same size $n$ can cost $\Theta(n\log n)$ or $\Theta(n^2)$.

> [!question]  
> **Novel application.** An array has $n=1000$ elements, all equal. Using the partition above (test `A[i] < p`), how many comparisons does quicksort make in total, and what is the Big-Theta class? Then name one further input shape of size 1000, different from sorted ascending, that is also worst for a first-element pivot.

> [!check]- Answer & Why  
> With all values equal, `A[i] < p` is never true, so $k=0$ at every call and each call leaves a range one element shorter. Total comparisons are $999+998+\dots+1=\frac{1000\cdot 999}{2}=499{,}500$, which is $\Theta(n^2)$. Strictly descending input is the other worst shape: the pivot is the maximum, so $k=n-1$ and the right part is empty, giving the same recurrence $T(n)=T(n-1)+(n-1)$.

### Retention Anchors

**Core primitives**

- **Partition around a pivot:** one left-to-right scan with three regions, $<p$, $\ge p$, unexamined, plus the pivot parked at `lo`; the final swap places the pivot.
- **Invariant:** `A[lo+1..m] < p` and `A[m+1..i-1] ≥ p`; at exit, the pivot's index is $\text{lo}+k$.
- **Cost of one partition:** exactly $n-1$ comparisons, on every instance.

**Causal edges**

- The data fixes $k$, which fixes the split $(k,\ n-1-k)$, which fixes the recurrence $T(n)=T(k)+T(n-1-k)+\Theta(n)$.
- Even split gives $T(n)=2T(n/2)+\Theta(n)$ and so $\Theta(n\log n)$, because the depth is $\log_2 n$ and each level costs about $n$.
- Maximally lopsided split gives $T(n)=T(n-1)+\Theta(n)$ and so $\Theta(n^2)$, because the depth is about $n$ and the level costs form an arithmetic series.
- Correctness by strong induction needs two facts: partition's postcondition, and the fact that both recursive ranges are strictly smaller.

**Boundary conditions**

- With a first-element pivot, sorted, strictly descending, and all-equal inputs are all worst cases, and the pivot lands at its rank position, not the middle.
- Proportional lopsided splits still give $O(n\log n)$; only constant-size shaving degrades to $\Theta(n^2)$.
- Not established here: that no split pattern beats $n\log n$, and how to choose pivots so that bad inputs are unlikely. The next unit (ch05.it04) turns to reducing the *number* of subproblems instead.
