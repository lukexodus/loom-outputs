---
deck: Learning::algorithms
tags: [weave, ch09]
status: draft
---

Q: [Ch9 DP / Overlap] Merge sort and naive Fibonacci both split into two recursive calls. Why would caching speed up one but not the other?
A: Fibonacci's calls repeat the same arguments, while merge sort's subcalls work on disjoint halves, so no state is ever requested twice.
Extra: Caching only helps when calls ≫ distinct states; recursion itself is not the culprit.

---

Q: [Ch9 DP / Overlap] Why does $C(n)=C(n-1)+C(n-2)+1$ give exponentially many calls for naive Fibonacci?
A: Each call spawns two overlapping subcalls whose own call trees recompute the same smaller states, so the call count grows like Fibonacci itself.
Extra: The recurrence counts calls, not distinct states; the distinct states number only $n+1$.

---

Q: [Ch9 DP / Memoization] Why does memoization bring fib(n) down to $O(n)$ calls?
A: A cache hit returns without running the body, so each state's body runs once and total calls are at most $1+2\cdot(\text{bodies})$.
Extra: Each body makes at most 2 calls, and every extra call is an $O(1)$ cache hit.

---

Q: [Ch9 DP / Tabulation] What property must a tabulation fill order satisfy, and what graph does it come from?
A: Every cell's dependencies must be filled before it is read, which is a topological order of the "needs" graph.
Extra: The same order is the induction order in the correctness proof.

---

Q: [Ch9 DP / Memoization vs Tabulation] Same number of state bodies, so what extra cost does memoized fib have that the tabulated version avoids?
A: $O(n)$ call-stack depth, since memoization recurses down the whole dependency chain before any value is stored.
Extra: Tabulation is a plain loop and never recurses.

---

Q: [Ch9 DP / Cost model] Why is "fib(n) in $O(n)$" only valid under an assumption, and what is the cost without it?
A: It assumes unit-cost additions; fib(n) has $\Theta(n)$ bits, so each addition costs $\Theta(n)$ and the total is $O(n^2)$.
Extra: Always check whether table entries stay word-sized before quoting a cell-count bound.

---

Q: [Ch9 DP / Choosing the state] What is the correct test for whether a proposed DP state is sufficient?
A: Any two histories that reach the same state must have the same remaining options and the same best future value.
Extra: Sufficiency for the future decides it, and ease of indexing is irrelevant.

---

Q: [Ch9 DP / Choosing the state] You can't decide what to index a DP by. What single question do you ask?
A: "What must I know to finish the job, and nothing more?" The answer is the state.
Extra: Anything the future doesn't depend on only inflates the state count (see the multiplication of state counts).

---

Q: [Ch9 DP / Recurrence design] A recurrence omits one possible first choice but passes the sample tests. Why is this dangerous?
A: The omitted choice only matters on inputs where it is optimal (or contributes to the count), so the bug stays hidden until one of those inputs appears.
Extra: This is Part B (all choices covered) of the three-part proof; matching samples never replaces it.

---

Q: [Ch9 DP / Recurrence design] Why should base cases be settled second, right after the state, instead of last?
A: Every recursive path ends at a base case, so a wrong base value shifts every answer built on it.
Extra: Also fix where the answer lives: the state that describes the full original instance.

---

Q: [Ch9 DP / Combining choices] When does a recurrence combine alternatives with max/min, and when with sum?
A: Use max/min when asking for the best value over the alternatives, and sum when counting disjoint cases.
Extra: Using max on a counting problem silently drops all but one case.

---

Q: [Ch9 DP / Cut-and-paste proof] After swapping a better sub-solution into an optimal solution, what must you verify besides "it's better"?
A: That the resulting whole solution is still **legal**.
Extra: Legality is what fails when subproblems interact, which is why independence of subproblems is the key hypothesis.

---

Q: [Ch9 DP / Optimal substructure] Why does longest *simple* path in a cyclic graph fail optimal substructure?
A: Pasting a better subpath can reuse a vertex already on the rest of the path, which makes the whole path non-simple, so the paste is illegal.
Extra: In a DAG, acyclicity guarantees independence, so the same cut-and-paste works there.

---

Q: [Ch9 DP / Optimal substructure] True or false: optimal substructure is a property of the problem alone. Why?
A: False. It depends on how the subproblem is defined, since a poor definition can make pieces interact.
Extra: Redefining the state (for example by adding information) can restore substructure.

---

Q: [Ch9 DP / DP vs greedy] What does greedy need that DP does not?
A: A greedy-choice property, meaning one locally best choice is provably part of some optimal solution. DP needs only optimal substructure plus exhaustive enumeration of choices.
Extra: DP tries all first choices, while greedy commits to one without a proof.

---

Q: [Ch9 DP / Weighted intervals] In $OPT(j)=\max(OPT(j-1),\,w_j+OPT(p(j)))$, why is the take-branch $OPT(p(j))$ and not $OPT(j-1)$?
A: Taking job $j$ forbids every job overlapping it, and after sorting by finish time the earlier jobs compatible with $j$ are exactly $1..p(j)$.
Extra: Using $OPT(j-1)$ could include a job that overlaps $j$, producing an illegal schedule.

---

Q: [Ch9 DP / Weighted intervals] Why does earliest-finish-first, optimal for unweighted interval scheduling, fail with weights?
A: Finishing early no longer implies value, since one heavy job can outweigh several short light ones that fit before it.
Extra: The weighted version needs the DP recurrence that compares both branches.

---

Q: [Ch9 DP / Weighted intervals] When computing $p(j)$ by binary search, which comparison do you use if touching intervals ($f_i = s_j$) are allowed?
A: Treat job $i$ as compatible when $f_i \le s_j$, a non-strict comparison.
Extra: A strict $f_i<s_j$ wrongly excludes touching jobs and underestimates the optimum.

---

Q: [Ch9 DP / Coin change] Give the greedy counterexample family for coin change, and what it teaches.
A: Coins $\{1,k,k+1\}$ with amount $2k$ and $k\ge3$: greedy takes $k+1$ then $k-1$ ones ($k$ coins), but optimal is two $k$-coins.
Extra: Greedy correctness is a property of the coin system, so a single passing example proves nothing.

---

Q: [Ch9 DP / Coin change] State and recurrence for min-coin exact change, and its cost?
A: State is the remaining amount $a$, with $\text{best}(a)=1+\min_{d\le a}\text{best}(a-d)$ over coins $d$; the cost is $O(kA)$ for $k$ coins and amount $A$.
Extra: Handle unreachable amounts (for example, no coin of value 1) with an infinity sentinel and $\text{best}(0)=0$.

---

Q: [Ch9 DP / LCS] In an LCS table, what does cell $T[i][j]$ mean?
A: The LCS length of the *prefixes* $X_i$ and $Y_j$, never a position in the full strings.
Extra: Misreading it as a position breaks the recurrence and the answer location, which is $T[m][n]$.

---

Q: [Ch9 DP / LCS] On a last-character mismatch, why can't LCS use the diagonal neighbor $T[i-1][j-1]$?
A: A mismatch means at least one of $x_i,y_j$ is unused, so the answer is $\max(T[i-1][j],T[i][j-1])$, which already covers dropping either one.
Extra: The diagonal $+1$ is valid only when $x_i=y_j$.

---

Q: [Ch9 DP / Edit distance] Why must the edit-distance borders be $T[i][0]=i$ and $T[0][j]=j$ rather than zero?
A: Turning a length-$i$ prefix into the empty string costs $i$ deletions, and the empty string into length $j$ costs $j$ insertions.
Extra: Zero borders (correct for LCS) would make the first rows and columns free and understate every distance.

---

Q: [Ch9 DP / Two-dimensional DP] Why does a traceback through an LCS/edit-distance table take at most $m+n$ steps?
A: Each step moves to a neighbor that strictly decreases $i+j$, which starts at $m+n$ and ends at $0$.
Extra: The fill costs $\Theta(mn)$, so the traceback never dominates.

---

Q: [Ch9 DP / LCS vs edit distance] What do LCS and edit distance share, and what differs?
A: They share the same three-neighbor skeleton over prefix pairs; they differ in base values and in the combine rule (max with $+1$ on match vs min with edit costs).
Extra: Recognizing the skeleton lets you adapt the recurrence to other alignment problems.

---

Q: [Ch9 DP / Knapsack] Why is $(i,c)$, items considered and remaining capacity, a sufficient state for 0/1 knapsack?
A: The future depends on the past only through the room left, so different histories with equal remaining room merge into the same state.
Extra: This merging is exactly what creates the overlap that DP exploits.

---

Q: [Ch9 DP / Knapsack] Why does greedy by value density fail for 0/1 knapsack but work for fractional knapsack?
A: In the 0/1 case, leftover room that no whole item fits cannot be refilled, whereas fractions let greedy use all the space.
Extra: The DP avoids the issue by enumerating take/skip at each item.

---

Q: [Ch9 DP / Pseudo-polynomial time] Why is the $\Theta(nW)$ knapsack algorithm not polynomial time?
A: Input size for $W$ is its bit length $\approx\log_2 W$, so $W$ is exponential in the input size.
Extra: Adding one bit to $W$ doubles $W$ and doubles the running time.

---

Q: [Ch9 DP / Pseudo-polynomial time] When does the $\Theta(nW)$ knapsack DP genuinely run in polynomial time?
A: When $W$ is bounded by a polynomial in $n$, since then $nW$ is polynomial in the input size.
Extra: A huge $W$ written in few bits makes the table astronomically large despite a small input.

---

Q: [Ch9 DP / Knapsack variants] Why can unbounded knapsack drop the item index from its state?
A: Items are never used up, so the options available at capacity $c$ don't depend on which items were already considered.
Extra: 0/1 knapsack needs the item index because using an item removes it from the future.

---

Q: [Ch9 DP / Interval state] Why does matrix-chain multiplication need an interval state $(i,j)$ rather than a single prefix index?
A: The last multiplication splits the chain at some $k$ in the middle, leaving *two* sub-chains, and the right one is not a prefix.
Extra: A prefix-only table returns $1224$ instead of $1080$ on the unit's example.

---

Q: [Ch9 DP / Matrix chain] Why does cut-and-paste prove optimal substructure for matrix chain?
A: The cost of the final multiplication, $d_{i-1}d_kd_j$, doesn't depend on how the inside of each side is parenthesized, so the two sides are independent and any better sub-parenthesization can be pasted in legally.
Extra: The recurrence takes $\min_{i\le k<j}$ over splits, giving $\Theta(n^3)$ time (the $n^2$ states each loop over up to $n$ splits).

---

Q: [Ch9 DP / Fill order] What fill order works for interval DP, and why is it valid?
A: Increasing interval length, because every $(i,j)$ depends only on strictly shorter intervals.
Extra: Strictly smaller leftovers mean no cycles in the dependency graph, so a valid order exists.

---

Q: [Ch9 DP / State multiplication] Why is adding extra state variables never free, and when should one be dropped?
A: State counts multiply (a subset variable alone costs $2^n$), so add a variable only if the future depends on it and drop any variable determined by the others.
Extra: Extra variables raise both table size and fill time without improving correctness.

---

Q: [Ch9 DP / Transfer: state shape] Cutting a stick at marked points, where each cut costs the current piece length. What state shape, and why?
A: An interval over cut marks $(i,j)$, because a cut in the middle splits the leftover into two independent pieces.
Extra: It has the same structure as matrix chain, with $\Theta(n^3)$ time.

---

Q: [Ch9 DP / Transfer: state shape] Visit every city exactly once at minimum cost (TSP-style). What state shape, and what cost does it carry?
A: (set of visited cities, current city): the unordered leftover is a subset, so it needs a bitmask, giving $2^n$ times the other factor in states.
Extra: Order of past visits is irrelevant; only the set and the current position affect the future.

---

Q: [Ch9 DP / Transfer: state shape] Maximum-weight independent set on a tree. What is the state, and why do the subproblems stay independent?
A: A node plus a flag for whether it is taken, because once the node's status is fixed, its child subtrees don't interact.
Extra: Fill order is children before parents.
