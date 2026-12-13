---
deck: Learning::algorithms
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / ADTs & Invariants] Why does moving a `front` index instead of shifting items change `dequeue` from $\Theta(m)$ to $\Theta(1)$?
A: Nothing has to move. Only one index changes.
Extra: The interface fixes behaviour, not layout, so shifting $m$ items was never required.

---

Q: [Ch06 / ADTs & Invariants] Must a queue keep its oldest item at `A[0]`?
A: No. The interface promises oldest-out-first, not where items sit.
Extra: Layout is an implementation choice, so any layout that preserves the invariant is correct.

---

Q: [Ch06 / ADTs & Invariants] What is the difference between the invariant and the reading rule?
A: The invariant says which field states are legal. The reading rule says which sequence a legal state means.
Extra: If one field state has two meanings, no correct implementation of the operations exists.

---

Q: [Ch06 / ADTs & Invariants] Why does the invariant hold after *any* sequence of legal calls?
A: `new` establishes it and every operation preserves it, so induction on the number of calls gives the result.
Extra: Every return is a possible starting point for the next call, so checking only the final state is not enough.

---

Q: [Ch06 / ADTs & Invariants] You must implement a queue from scratch. In what order do you work, and where does the correctness argument go?
A: Contract → fields → invariant and reading rule → code → one preservation argument per operation.
Extra: Fixing the invariant before coding gives each operation's proof a concrete target.

---

Q: [Ch06 / Amortized Analysis] What pattern in an operation's cost signals that amortized analysis is the right tool?
A: It is usually cheap and occasionally expensive, and the expensive calls leave the structure "roomy" again.
Extra: The occasional big cost is paid for by the many cheap calls it enables.

---

Q: [Ch06 / Amortized Analysis] When do you choose the aggregate method over the accounting method?
A: Use aggregate when the total cost is a sum with a clear pattern. Use accounting when operations are mixed or the pattern is messy.
Extra: Accounting works by finding an invariant on the bank, so it does not need a tidy closed-form sum.

---

Q: [Ch06 / Amortized Analysis] Why is the total cost of $n$ appends to a doubling array below $3n$?
A: $n$ writes plus fewer than $2n$ copies gives a total below $3n$.
Extra: The bound is $O(1)$ per append on average over the sequence, not for each individual append.

---

Q: [Ch06 / Amortized Analysis] Why must dynamic-array growth be multiplicative rather than a fixed additive increment?
A: A fixed increment forces resizes so often that the total copy cost is quadratic.
Extra: Only multiplicative growth makes each resize pay for a proportionally longer stretch of cheap appends.

---

Q: [Ch06 / Amortized Analysis] How does amortized cost differ from average-case cost?
A: Amortized cost is the worst case over a *sequence* of operations starting from empty, with no probability involved.
Extra: A single append can still cost $\Theta(n)$. Only the sequence total is bounded.

---

Q: [Ch06 / Amortized Analysis] In the accounting proof for charging 3 per append, what bank invariant is maintained, and where is the induction hypothesis used?
A: $\text{bank} \ge 2\cdot\text{size} - \text{capacity}$. The hypothesis is used in the "full" case, where the bank pays for the copies.
Extra: The proof has a base case, a "room" case and a "full" case.

---

Q: [Ch06 / Amortized Analysis] You propose an amortized charge that looks plausible. What check catches a charge that is too small?
A: Check that the bank invariant survives the largest growth step, the full-array copy.
Extra: A charge that works for cheap appends but leaves the bank short at resize time fails the invariant exactly there.

---

Q: [Ch06 / Binary Heaps] Why is a 0-indexed heap's parent $\lfloor (i-1)/2 \rfloor$, with children $2i+1$ and $2i+2$?
A: Level $k$ occupies indices $2^k - 1$ through $2^{k+1} - 2$, so each node's children land at those two indices in the next level.
Extra: The no-gaps shape is what makes the array layout encode the tree.

---

Q: [Ch06 / Binary Heaps] Why is a heap's height $\lfloor \log_2 n \rfloor$?
A: The shape rule (no gaps) forces $2^h \le n < 2^{h+1}$.
Extra: A short chain from root to any node is what makes every repair cost $O(\log n)$.

---

Q: [Ch06 / Binary Heaps] Why does repairing a heap after `insert` or `extract_min` touch only one root-to-leaf chain?
A: Heap order constrains only parent–child pairs, so a broken pair can only propagate along ancestors or descendants.
Extra: Siblings are never compared, so the repair never has to look sideways.

---

Q: [Ch06 / Binary Heaps] What loop invariant do `sift_up` and `sift_down` maintain, and why are there at most $\lfloor \log_2 n \rfloor$ iterations?
A: Everything is in heap order except one possibly broken pair. Each iteration moves that exception one level, and each iteration is $O(1)$.
Extra: One level per step, on a height of at most $\lfloor \log_2 n \rfloor$, gives $O(\log n)$ per operation.

---

Q: [Ch06 / Binary Heaps] What does heap order guarantee, and what does it not?
A: It guarantees only that $A[0]$ is the minimum. It does not sort the array or order siblings, and it does not make finding an arbitrary value fast.
Extra: Heap order is only parent ≤ child, which says nothing about where a given value sits.

---

Q: [Ch06 / Binary Search Trees] Why does inserting keys in sorted order break the speed of a plain BST?
A: Only the shape sets the height, and sorted insertion can build a chain with $h = n - 1$, so search and insert cost $\Theta(n)$.
Extra: Search and insert visit at most $h + 1$ nodes, so cost is $\Theta(h)$, and the order invariant alone says nothing about $h$.

---

Q: [Ch06 / Binary Search Trees] Why does the BST order invariant make search both correct and fast per step?
A: The invariant covers whole subtrees, so one comparison discards an entire subtree.
Extra: Speed overall still depends on height, which the invariant does not control.

---

Q: [Ch06 / Binary Search Trees] Why does a balanced BST have $h \le 2\log_2 n$?
A: Balance forces two tall subtrees, so the minimum node count obeys $N(h) = N(h-1) + N(h-2) + 1$ and grows exponentially in $h$.
Extra: Exponential growth of $N(h)$ inverts to a logarithmic bound on $h$.

---

Q: [Ch06 / Binary Search Trees] What are the boundary conditions of the $2\log_2 n$ height proof?
A: The balance rule must hold at *every* node, not just the root. The recurrence needs two base cases, and the result is an upper bound on height only.
Extra: Keeping a tree balanced during insertion is a separate technique that this proof does not supply.

---

Q: [Ch06 / Heap vs BST] How does heap order differ from BST order, and why does that depend on shape?
A: Heap order compares a parent with its children and works because the shape is fixed. BST order is about whole subtrees and the shape is *not* fixed.
Extra: Because BST shape varies with insertion order, its height needs a separate balance guarantee.

---

Q: [Ch06 / Choosing a Structure] You need the smallest item repeatedly and rarely look up arbitrary keys. Which structure fits, and what does it cost?
A: A binary heap: `peek_min` is $O(1)$, and `insert` and `extract_min` are $O(\log n)$ worst case.
Extra: For frequent arbitrary lookups, a heap is the wrong contract. A BST gives $\Theta(h)$ search, which is $O(\log n)$ only if it is balanced.
