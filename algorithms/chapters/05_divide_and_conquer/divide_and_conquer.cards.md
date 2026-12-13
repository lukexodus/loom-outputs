---
deck: Learning::algorithms
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Divide and Conquer] Why does strong induction (not ordinary induction) fit correctness proofs for divide and conquer?
A: The sub-instances are strictly smaller but not necessarily size $n-1$, so the hypothesis must cover every smaller size.
Extra: Merge sort's halves are about $n/2$, and quicksort's split sizes depend on the data.

---

Q: [Ch5 / Divide and Conquer] Divide-and-conquer gives you correct sub-answers, but the combine step cannot finish. What is the standard fix?
A: Have each recursive call return more information than the original problem asks for.
Extra: The combine step can only use what the sub-answers report, so enriching the return value supplies what it was missing.

---

Q: [Ch5 / Divide and Conquer] True or false: splitting a problem always makes the algorithm faster. Give a counterexample.
A: False. Finding the largest element by divide and conquer still needs $n-1$ comparisons.
Extra: Fewer calls, smaller pieces, or cheaper $f(n)$ can lower cost, but none is guaranteed. Check with the call tree.

---

Q: [Ch5 / Divide and Conquer] Does divide and conquer always mean halving an array? Contrast with the real definition.
A: No. The instance can be an exponent or a board, and it can split into any number of pieces.
Extra: The defining feature is smaller, independent, non-overlapping instances solved recursively and combined.

---

Q: [Ch5 / Merge Sort] What are the three merge invariants (I1–I3) for output list $C$ after $i$ items of $A$ and $j$ items of $B$ are consumed?
A: $C$ is sorted; $C$ is a rearrangement of $A[0..i)$ and $B[0..j)$; every item in $C$ is $\le$ every unused item.
Extra: The invariant is the postcondition with the lengths replaced by $i$ and $j$, plus I3.

---

Q: [Ch5 / Merge Sort] Why is I3 (every item in $C$ is $\le$ every unused item) needed in the merge invariant?
A: I1 and I2 alone are not preserved by an append step. I3 guarantees that the next appended item is not smaller than anything already in $C$.
Extra: Without I3, "C is sorted" cannot be maintained when a new item is appended.

---

Q: [Ch5 / Merge Sort] Why does merge need only one comparison per output item?
A: Both inputs are sorted, so each list's front item is the smallest of that list. The smaller of the two fronts is therefore the smallest unused item overall.
Extra: This is why merge does at most $m-1$ comparisons for $m$ output items.

---

Q: [Ch5 / Merge Sort] What happens to merge's correctness if one input is unsorted?
A: I3 breaks after one step, because the front item no longer guarantees it is the smallest remaining item in its list.
Extra: This is why merge sort's induction hypothesis on the halves matters: it supplies merge's sorted-inputs precondition.

---

Q: [Ch5 / Merge Sort] Why does every level of the merge sort call tree cost about $cn$?
A: The number of nodes doubles with each level while the work per node halves, so the level total stays constant.
Extra: Total cost = (number of merging levels) × $cn$, which gives $cn\log_2 n$ plus a lower-order term.

---

Q: [Ch5 / Merge Sort] Why does the simple merge need $\Theta(n)$ extra memory?
A: Writing output into the input arrays would overwrite items not yet consumed, so merge writes into a separate buffer.
Extra: Merge is a front-to-back scan with unused items still stored in the inputs.

---

Q: [Ch5 / Merge Sort] How does merge sort's correctness proof use strong induction?
A: The hypothesis on the two halves gives sorted halves, and merge's correctness then proves the whole range sorted.
Extra: Both half sizes lie in $[0, n-1]$ when $n \ge 2$, so the hypothesis applies to them.

---

Q: [Ch5 / Quicksort] What are the three regions maintained during one partition scan with the pivot at `lo`?
A: Items $<p$, items $\ge p$, and the unexamined items, with the pivot parked at `lo` until a final swap places it.
Extra: The invariant is `A[lo+1..m] < p` and `A[m+1..i-1] ≥ p`.

---

Q: [Ch5 / Quicksort] How many comparisons does one partition of $n$ items make, and does it depend on the input?
A: Exactly $n-1$, on every input.
Extra: Each non-pivot item is compared with the pivot once; only the split sizes vary with the data.

---

Q: [Ch5 / Quicksort] What determines quicksort's recurrence $T(n)=T(k)+T(n-1-k)+\Theta(n)$?
A: The data and pivot choice fix the pivot's final rank $k$, which fixes the split $(k, n-1-k)$.
Extra: Unlike merge sort, the split sizes are not under the algorithm's control.

---

Q: [Ch5 / Quicksort] Why does an even split give $\Theta(n\log n)$ while a maximally lopsided split gives $\Theta(n^2)$?
A: An even split has depth $\log_2 n$ with about $n$ work per level; a lopsided split has depth about $n$ and level costs forming an arithmetic series.
Extra: $T(n)=T(n-1)+\Theta(n)$ sums to $\Theta(n^2)$.

---

Q: [Ch5 / Quicksort] With a first-element pivot, which inputs trigger the worst case?
A: Sorted, strictly descending, and all-equal inputs.
Extra: The pivot lands at its rank position, not near the middle, so each partition peels off only a constant number of items.

---

Q: [Ch5 / Quicksort] Does a lopsided split such as 1/10 versus 9/10 ruin quicksort's $O(n\log n)$ bound?
A: No. Proportional lopsided splits still give $O(n\log n)$, only with a larger constant. Only shaving off a constant number of items per call degrades to $\Theta(n^2)$.
Extra: Depth stays logarithmic when each call shrinks the instance by a constant factor.

---

Q: [Ch5 / Quicksort] What two facts does quicksort's strong-induction correctness proof rely on?
A: Partition's postcondition (pivot in its final place, smaller items left, others right), and that both recursive ranges are strictly smaller.
Extra: Strictly smaller ranges guarantee termination; the postcondition guarantees sorted halves combine with no merge step.

---

Q: [Ch5 / Karatsuba] When a method makes $a$ subproblems of size $n/b$ with linear combine and $a>b$, what is the total cost exponent, and why?
A: $\log_b a$. The level costs grow geometrically, so the last level dominates, and its size is the leaf count $a^{\log_b n}=n^{\log_b a}$.
Extra: With ratio $>1$ the sum over levels is dominated by its largest term.

---

Q: [Ch5 / Karatsuba] Splitting a product into halves gives no speedup. What should you change to get one?
A: Reduce the number of subproblems $a$ using an algebraic identity, rather than making the pieces smaller.
Extra: Schoolbook splitting makes 4 half-size products, giving $n^{\log_2 4}=n^2$; reducing to 3 gives $n^{\log_2 3}$.

---

Q: [Ch5 / Karatsuba] What identity lets Karatsuba get $ad+bc$ from one product instead of two?
A: $ad+bc=(a+b)(c+d)-ac-bd$, where $ac$ and $bd$ are already computed.
Extra: It is exact algebra, so the answer never changes, only the number of products.

---

Q: [Ch5 / Karatsuba] Karatsuba uses extra additions. Why don't they raise the exponent?
A: The combine cost stays $\Theta(n)$, and extra additions only change its constant, not the leaf-dominated exponent.
Extra: The exponent depends on $a$ and $b$ alone: $T(n)=3T(n/2)+cn$ gives $\Theta(n^{\log_2 3})$.

---

Q: [Ch5 / Karatsuba] Is Karatsuba faster than schoolbook multiplication at every input size?
A: No. The crossover depends on constants, so practical implementations use schoolbook below a threshold size.
Extra: Karatsuba's extra additions and recursion overhead dominate for small $n$.

---

Q: [Ch5 / Karatsuba] Which is the Karatsuba exponent: $\log_2 3\approx1.585$ or $\log_3 2\approx0.63$?
A: $\log_2 3\approx1.585$.
Extra: The form is $\log_b a$ with $a=3$ subproblems and $b=2$; the other value would be less than linear, which is impossible when even reading the input costs $n$.

---

Q: [Ch5 / Comparison Lower Bound] What does it mean for an algorithm to be a "comparison sort"?
A: It learns about the input only through yes/no questions of the form "is $x_i < x_j$?"
Extra: Algorithms that use element values directly, such as as array indices, fall outside the model.

---

Q: [Ch5 / Comparison Lower Bound] In a decision tree for sorting, what do a path, a leaf, and the height correspond to?
A: A path is one run of the algorithm, a leaf is a final output, and the height is the worst-case number of comparisons.
Extra: The lower bound is therefore a statement about tree height.

---

Q: [Ch5 / Comparison Lower Bound] Why must a sorting decision tree have at least $n!$ leaves?
A: Each of the $n!$ input orderings needs a different output permutation, so no two orderings can share a leaf.
Extra: If two orderings reached the same leaf, the algorithm would give a wrong answer for at least one.

---

Q: [Ch5 / Comparison Lower Bound] Why does a decision tree of height $h$ have at most $2^h$ leaves?
A: Each comparison has two answers, so the number of reachable nodes at most doubles at each level.
Extra: Combined with $\ge n!$ leaves, this forces $2^h \ge n!$, so $h \ge \log_2(n!)$.

---

Q: [Ch5 / Comparison Lower Bound] How do you show $\log_2(n!) = \Omega(n\log n)$ without Stirling's formula?
A: Keep only the top half of the factors, each at least $n/2$, so $n! \ge (n/2)^{n/2}$, and then take $\log_2$.
Extra: This gives $\log_2(n!) \ge \frac n4\log_2 n$ for $n \ge 4$.

---

Q: [Ch5 / Comparison Lower Bound] Merge sort is $O(n\log n)$ and the lower bound is $\Omega(n\log n)$. What do the two together prove?
A: Comparison sorting has worst-case cost $\Theta(n\log n)$, and merge sort is asymptotically optimal among comparison sorts.
Extra: The lower bound covers all comparison algorithms, because it is proved from tree structure and not from any one algorithm's code.

---

Q: [Ch5 / Comparison Lower Bound] A teammate says the $\Omega(n\log n)$ bound rules out sorting 1,000,000 integers in under $n\log n$ time. What is the flaw?
A: The bound covers only comparison sorts. An algorithm that uses values directly, for instance as array indices, is outside the model.
Extra: The proof assumes all information comes from pairwise comparisons.

---

Q: [Ch5 / Comparison Lower Bound] Does $h \ge \log_2(n!)$ show that exactly $\lceil\log_2(n!)\rceil$ comparisons are achievable?
A: No. It is only a lower bound ("at least"), and does not by itself show any algorithm matches it exactly.
Extra: Achievability requires an explicit algorithm; merge sort only shows $O(n\log n)$.

---

Q: [Ch5 / Cross-cutting] Quicksort and merge sort both split into two recursive calls. Which one's split sizes can the algorithm guarantee, and what does that change?
A: Merge sort: the split is by position, so halves are always $\lfloor n/2 \rfloor$ and $\lceil n/2 \rceil$ and the worst case is $\Theta(n\log n)$. Quicksort's split depends on the pivot's rank, so the worst case can reach $\Theta(n^2)$.
Extra: Merge sort puts its work in combine (merge); quicksort puts it in divide (partition).

---

Q: [Ch5 / Cross-cutting] You must multiply two $n$-digit numbers and halving the digits gives no speedup. Which divide-and-conquer lever should you try first, and what is the result for $a=3$, $b=2$?
A: Reduce the number of subproblems $a$ via an identity. With $a=3$, $b=2$ the cost is $\Theta(n^{\log_2 3})\approx\Theta(n^{1.585})$.
Extra: With $a>b$ the leaves dominate, so $a$ sets the exponent.
