---
deck: Learning::algorithms
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Induction correctness] Why must every recursive call be on a strictly smaller size for an inductive correctness proof to work?
A: Well-ordering means every chain of strictly decreasing sizes must end, so the hypothesis is never circular and the base case is eventually reached.
Extra: A call on the same size would force you to assume the very claim you are proving.

---

Q: [Ch4 / Induction correctness] A recursive call uses `n-2`. Why is "it's smaller" not enough to apply the inductive hypothesis?
A: The smaller input must also be *valid*. If `n-2` can leave the precondition, the contract, and so the hypothesis, does not apply to that call.
Extra: Valid input → the contract applies → the hypothesis can be used. "Valid" and "smaller" are separate obligations.

---

Q: [Ch4 / Induction correctness] Why does a call on `⌊n/2⌋` call for strong induction rather than ordinary induction?
A: The jump from $n$ to $\lfloor n/2 \rfloor$ can be larger than 1, so the proof needs $P(m)$ for *all* sizes $m < n$, not just $P(n-1)$.
Extra: Strong induction assumes every smaller case at once, which is what an arbitrary jump needs.

---

Q: [Ch4 / Induction correctness] Code recurses on `ceil(n/2)`. What goes wrong at $n = 1$?
A: $\lceil 1/2 \rceil = 1$, so the call has the same size as the input. Proving $P(1)$ would assume $P(1)$, which is circular.
Extra: This is the "same size" case of the strictly-smaller obligation, and it often hides at a small boundary value.

---

Q: [Ch4 / Induction correctness] A function calls itself on $n-1$ and on $n-2$. Which base cases does the proof need, and why?
A: Both $n=0$ and $n=1$ (or equivalent). The $n-2$ chain can end at either value.
Extra: Every size that makes no recursive call needs its own base case, so check that the base cases cover every way a chain can end.

---

Q: [Ch4 / Induction correctness] The induction proof checks only one level of a recursive algorithm. Why is that enough when the call tree is huge?
A: The hypothesis guarantees each recursive call is correct, so you only check that the reduction gives valid, smaller inputs and that the finishing code combines correct answers correctly.
Extra: Tracing the whole tree is unnecessary because the hypothesis stands in for everything below one level.

---

Q: [Ch4 / Deriving recurrences] What does the number $a$ count in $T(n) = aT(n/b) + f(n)$, and what does $b$ describe?
A: $a$ is the number of recursive calls that actually run per invocation; $b$ is the factor by which the input size shrinks in each call.
Extra: Confusing them is a classic trap: three calls on $n/2$ gives $a=3$, $b=2$, not $a=2$, $b=3$.

---

Q: [Ch4 / Deriving recurrences] Code runs `for i in 1..3: solve(n/2)` and then does $\Theta(n)$ extra work. Write the recurrence.
A: $T(n) = 3T(n/2) + \Theta(n)$, plus a constant base case.
Extra: A call inside a loop multiplies by the number of iterations, so the loop gives $a = 3$.

---

Q: [Ch4 / Deriving recurrences] A function has an `if/else` with a recursive call in each branch. How many terms go in the recurrence for one invocation?
A: Only the branch that actually runs counts. Decide which case you are analyzing (for example, worst case) and use that branch's call.
Extra: Counting calls in the source text instead of calls that run gives an overcount.

---

Q: [Ch4 / Deriving recurrences] What is the local cost of `for (i = 1; i < n; i *= 2) work()` in a recurrence?
A: $\Theta(\log_2 n)$, not $\Theta(n)$.
Extra: A doubling loop runs about $\log_2 n$ times; the loop-counting skills from earlier chapters price $f(n)$.

---

Q: [Ch4 / Deriving recurrences] Why does every recurrence need a base case with constant cost?
A: Without it the equation never bottoms out and has no starting value, so $T(n)$ cannot be solved.
Extra: A recurrence is an equation to solve, not the final answer, and the base case anchors the solution.

---

Q: [Ch4 / Unrolling] Solve $T(n) = T(n-1) + n$ with $T(1) = 1$ by unrolling. What is the depth, and what is $T(n)$?
A: Depth is $n-1$ steps; $T(n) = 1 + 2 + \dots + n = n(n+1)/2 = \Theta(n^2)$.
Extra: For $T(n-s)$ with a fixed step, solve $n - sk = \text{base size}$ for $k$. Don't assume the depth is $n$ when the step is not 1.

---

Q: [Ch4 / Unrolling] Solve $T(n) = 2T(n/2) + n$ with $T(1)=1$ for $n = 2^m$.
A: $T(n) = n\log_2 n + n$.
Extra: Each of the $\log_2 n$ levels costs $n$ (the multiplier and the shrinking size cancel), and the base term $2^k T(1)$ at $k = \log_2 n$ adds another $n$.

---

Q: [Ch4 / Unrolling] After $k$ unrollings of $T(n) = 2T(n/2) + n$, what does the leftover recursive term look like, and why does the multiplier matter?
A: $2^k\,T(n/2^k)$. The multiplier doubles with each level, so the base term at the last level is $2^k T(1)$, not just $T(1)$.
Extra: Forgetting the multiplier on the base term is a common unrolling error.

---

Q: [Ch4 / Unrolling] You unrolled two levels and see a pattern. Why can't you simply declare the $k$-th form true?
A: Two levels are a guess. The $k$-th form must be proven (typically by induction on $k$) to show that the expression still equals $T(n)$ at every level.
Extra: The invariant "after every level, the expression equals $T(n)$" is what the proof preserves.

---

Q: [Ch4 / Unrolling] When summing level costs, how do you decide between "cost times number of levels" and the geometric series formula?
A: If every level costs the same, multiply by the number of levels; if costs change by a fixed ratio per level, use the geometric series.
Extra: Keeping terms like $n + n + n$ unsimplified for a moment helps you see which case you are in.

---

Q: [Ch4 / Recursion trees] For $T(n) = aT(n/b) + n^d$, how many nodes are in row $i$, what is each node's size, and what is the row's total cost?
A: $a^i$ nodes of size $n/b^i$, so the row costs $a^i \cdot (n/b^i)^d = n^d (a/b^d)^i$.
Extra: Always recompute each node's work from its own input size; never copy the top label down.

---

Q: [Ch4 / Recursion trees] Is the number of leaves always $n$? Give a counterexample.
A: No. There are $a^{\log_b n}$ leaves, which equals $n$ only when $a = b$. For $4T(n/2) + n$ there are $4^{\log_2 n} = n^2$ leaves.
Extra: The "leaves = $n$" intuition comes from mergesort-shaped trees ($a=b=2$).

---

Q: [Ch4 / Recursion trees] Why do three different cost regimes arise as the tree gets deeper?
A: More calls per node raises the node count, while smaller inputs lower each node's work. Which effect wins sets whether row costs shrink, stay level, or grow.
Extra: Shrinking rows → top dominates; equal rows → row cost × number of rows; growing rows → leaves dominate.

---

Q: [Ch4 / Substitution] Substitution proof of $T(n) = 2T(n/2) + 1$ with guess $T(n) \le cn$ ends at $cn + 1$. What do you do?
A: Strengthen the hypothesis to $T(n) \le cn - d$. The step gives $cn - 2d + 1 \le cn - d$ whenever $d \ge 1$.
Extra: Subtract a lower-order term of the same order as the leftover; the tree already says $\Theta(n)$ is right.

---

Q: [Ch4 / Substitution] A step ends with "$(c+1)n$, which is $O(n)$". Why is this not a valid inductive step?
A: The step must end at exactly the assumed form with the *same* $c$. If $c$ becomes $c+1$ each time, the constant grows with the depth and nothing is proven.
Extra: Choose $c$ (and $d$, $n_0$) once, from requirements collected at the base case and the step.

---

Q: [Ch4 / Substitution] Why does proving $T(n) \le c\,n\log_2 n$ fail with a base case at $n = 1$?
A: At $n = 1$ the right side is $c \cdot 1 \cdot 0 = 0$, which cannot bound $T(1) > 0$. Use $n_0 = 2$ as the starting base case.
Extra: The claimed range only has to start where the claimed bound is meaningful.

---

Q: [Ch4 / Substitution] When a substitution step fails, how do you tell "strengthen the guess" from "the guess is too small"?
A: If the leftover is small (such as $+1$ or $+n$ against $n^2$) and the tree says the guess is right, strengthen. If the leftover grows faster than any fixed correction can absorb, the guess is too small, so return to the tree.
Extra: A failed step does not make the bound false; check the tree before abandoning or changing the guess.

---

Q: [Ch4 / Substitution] "My table shows $T(n) \le 3n$ for every $n \le 16$." Why isn't that a proof of $T(n) = O(n)$?
A: A finite table cannot cover all $n$. You need an induction that holds for every $n \ge n_0$ with explicit $c$ and $n_0$.
Extra: Substitution is induction with a parameterized claim, and its conclusion is a Big-O statement with explicit witnesses.

---

Q: [Ch4 / Master pattern] For $T(n) = aT(n/b) + \Theta(n^d)$, how does $r = a/b^d$ determine the answer?
A: $r<1$ gives $\Theta(n^d)$; $r=1$ gives $\Theta(n^d \log n)$; $r>1$ gives $\Theta(n^{\log_b a})$.
Extra: $r$ is the per-row multiplier, so the geometric sum is controlled by the first row, all rows equally, or the last row respectively.

---

Q: [Ch4 / Master pattern] Solve $T(n) = 4T(n/2) + n$.
A: $\Theta(n^2)$.
Extra: $d=1$, $r = 4/2 = 2 > 1$, so leaves dominate: $n^{\log_2 4} = n^2$.

---

Q: [Ch4 / Master pattern] Solve $T(n) = 3T(n/3) + n$ and $T(n) = 2T(n/2) + n^2$. Which regimes do they fall in?
A: The first is $r = 3/3 = 1$, so $\Theta(n \log n)$. The second is $r = 2/4 < 1$, so $\Theta(n^2)$.
Extra: Equal rows multiply by the number of rows; shrinking rows are dominated by the root.

---

Q: [Ch4 / Master pattern] Why does the leaf count equal $a^{\log_b n} = n^{\log_b a}$?
A: Taking $\log_b$ of either side gives $(\log_b n)(\log_b a)$, so the two expressions are equal.
Extra: This identity converts the leaf count from a depth-based form to a power of $n$, which gives the $r>1$ answer.

---

Q: [Ch4 / Master pattern] When must you rebuild the recursion tree instead of using the $r$ table?
A: When any hypothesis fails: for example, calls are on $n-1$ (not $n/b$), the sizes are unequal ($n/3$ and $2n/3$), or the local work is not $\Theta(n^d)$.
Extra: Rebuild by counting nodes, finding each node's size and work, then summing the levels; confirm doubtful bounds by substitution.

---

Q: [Ch4 / Beyond the template] For $T(n) = T(n-c) + f(n)$ with fixed $c$, what is the depth and what do you do?
A: Depth is about $n/c$, not $\log n$. Unfold into a sum of $f$ at sizes $n, n-c, n-2c, \dots$.
Extra: Shrinking by subtraction removes a constant amount per level, so the tree is far deeper than for division.

---

Q: [Ch4 / Beyond the template] Analyze $T(n) = T(n/3) + T(2n/3) + n$. Why do you get a $\Theta$ bound even though the branches are unequal?
A: Each full level costs $n$ (the sizes add to $n$). The shortest path has depth $\log_3 n$, giving a lower bound $\Omega(n \log n)$; the longest has depth $\log_{3/2} n$, giving $O(n \log n)$. Hence $\Theta(n \log n)$.
Extra: The shortest path marks where the tree is certainly full; the longest path marks where it has certainly ended.

---

Q: [Ch4 / Beyond the template] Why is "sizes add to $n$" not the same as "total cost is $n$"? Use $T(n) = T(n/3) + T(2n/3) + n^2$.
A: Level 0 costs $n^2$, level 1 costs $n^2/9 + 4n^2/9 = 5n^2/9$, so rows shrink geometrically and the total is $\Theta(n^2)$.
Extra: Equal total size per level only gives equal cost per level when $f$ is linear.

---

Q: [Ch4 / Beyond the template] What does $T(n) = 2T(n-1) + 1$ with positive values grow like, and why?
A: $\Theta(2^n)$. Repeated doubling gives $T(n) \ge 2T(n-1) \ge 4T(n-2) \ge \dots$, so it grows exponentially.
Extra: Two or more calls on $n-c$ means the node count doubles with each level while depth is linear in $n$.

---

Q: [Ch4 / Beyond the template] When can you state $\Theta(g(n))$ from a lower-bound and upper-bound argument?
A: Only when the two bounds have the same growth rate. If they differ, state them as separate $\Omega$ and $O$ bounds.
Extra: Stating $\Theta$ with mismatched bounds is a typical error when shortest-path and longest-path depths give different rates.
