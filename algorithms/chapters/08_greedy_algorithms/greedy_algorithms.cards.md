---
deck: Learning::algorithms
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Greedy commitment] How do you refute a proposed greedy rule?
A: Exhibit one small input where the rule's output is worse than the best possible.
Extra: One counterexample kills a rule, but surviving many tests proves nothing, so a correct rule needs a proof.

---

Q: [Ch8 / Interval scheduling / Boundary] Requests carry values, and you must maximize total value. Why does earliest-finish fail on [0,2) worth 1 and [1,3) worth 10?
A: It picks [0,2) because it finishes first, which blocks the [1,3) worth 10.
Extra: The rule optimizes the *number* of intervals, so it ignores value.

---

Q: [Ch8 / Interval scheduling / Stays-ahead base case] Why does sorting by finish time make greedy's first interval no worse than any schedule's first interval?
A: Greedy's first pick has the globally earliest finish, so it finishes no later than any rival's first interval.
Extra: An earlier finish leaves at least as much room for later intervals.

---

Q: [Ch8 / Interval scheduling / Stays-ahead step] Greedy's $k$-th interval finishes no later than a rival's $k$-th. Why is the rival's $(k+1)$-th interval still available to greedy?
A: The rival's $(k+1)$-th starts after its $k$-th finishes, which is no earlier than greedy's $k$-th finish, so it conflicts with none of greedy's first $k$.
Extra: Greedy's $(k+1)$-th pick therefore finishes no later than the rival's, which carries the induction forward.

---

Q: [Ch8 / Interval scheduling / Conclusion] How does "never behind through $k = m$" show greedy is optimal?
A: If greedy stopped with fewer than $m$ intervals, the rival's $m$-th interval would still be compatible and available, contradicting that greedy only stops when none remain.
Extra: This is a proof by contradiction at the last index, with the optimum's size taken as $m$.

---

Q: [Ch8 / Interval scheduling / Proof structure] Why does interval scheduling need two separate proofs, one for validity and one for optimality?
A: Validity (no overlaps) and optimality (largest count) are different claims, and a valid output can still be too small.
Extra: Validity follows from the compatibility test in the scan; optimality needs stays-ahead.

---

Q: [Ch8 / Interval scheduling / Boundary] With half-open intervals $[s,f)$, why does the scan test `start >= last_finish`, and what changes if touching endpoints counted as overlap?
A: An interval starting exactly when another ends does not overlap it under half-open semantics, so `>=` accepts it. If touching counted as overlap, the test would be `>`.
Extra: The code also assumes $s < f$, since zero-length intervals would need separate tie handling.

---

Q: [Ch8 / Interval scheduling / Cost] Where does the $\Theta(n \log n)$ running time of interval scheduling come from?
A: Sorting by finish time costs $\Theta(n \log n)$, and the single scan afterwards costs only $\Theta(n)$.
Extra: Sorting dominates, so the greedy rule is cheap once the order is fixed.

---

Q: [Ch8 / Exchange arguments / Setup] What does an exchange argument do, and how does it differ from stays-ahead?
A: Exchange edits an optimal (or arbitrary) solution step by step into the greedy one without worsening it. Stays-ahead compares greedy and a rival position by position.
Extra: Interval scheduling used stays-ahead, and EDF for lateness uses exchange.

---

Q: [Ch8 / EDF / Inversions] Why does any schedule that is not in deadline order contain an *adjacent* inversion?
A: If every adjacent pair had non-decreasing deadlines, the whole sequence would be sorted, so an unsorted schedule has some adjacent pair with $d_i > d_j$ in the wrong order.
Extra: This lets the proof use only adjacent swaps, which affect just two jobs.

---

Q: [Ch8 / EDF / Swap calculation] Jobs $i$ then $j$ are adjacent with $d_i > d_j$, and the pair ends at time $F$. Why doesn't swapping them raise the maximum lateness?
A: After the swap, $j$ finishes earlier, so its lateness does not rise. Job $i$ now ends at $F$ with lateness $F - d_i < F - d_j$, which was $j$'s old lateness.
Extra: Both jobs end at the same $F$, so every other job is unaffected.

---

Q: [Ch8 / EDF / Termination] Why must the swapping process terminate?
A: Each adjacent swap removes exactly one inversion, and there are at most $n(n-1)/2$ inversions to begin with.
Extra: A finite measure that strictly decreases guarantees the transformation ends.

---

Q: [Ch8 / EDF / Ties] Why do all zero-inversion schedules have the same maximum lateness?
A: They differ only in how equal-deadline jobs are ordered, and reordering within a tie group leaves the group's last finish time and the maximum lateness unchanged.
Extra: Together with the swaps, every optimal schedule can be turned into EDF without raising $L$.

---

Q: [Ch8 / EDF / Boundary] Jobs have different release times. Why can "run the ready job with earliest deadline" fail on A: ready at 0, $(t,d) = (10,100)$ and B: ready at 1, $(1,2)$?
A: Starting A at once makes B finish at 11, which is 9 late. Waiting for B makes nobody late.
Extra: The EDF proof assumes one machine, all jobs ready at time 0, and no interruption.

---

Q: [Ch8 / Exchange arguments / Transfer] The goal changes from maximum lateness to a different objective. Why is "sort by deadline" no longer justified by name?
A: The sorting key comes out of the swap calculation for that objective, so a new goal needs a fresh adjacent-swap computation.
Extra: Derive the key from the swap rather than reusing the name "EDF".

---

Q: [Ch8 / Validity of greedy] State the greedy-choice property.
A: Some optimal solution contains the greedy rule's first pick.
Extra: It is typically proved by an exchange that swaps the pick into an optimal solution without worsening it.

---

Q: [Ch8 / Validity of greedy] Why do greedy-choice property plus optimal substructure imply the greedy algorithm is correct?
A: By strong induction on instance size: some optimal solution includes the pick, and the best solution to the remaining smaller instance completes that pick optimally.
Extra: Choice property fixes the first step, and substructure reduces the rest to a smaller instance.

---

Q: [Ch8 / Validity of greedy / Refuted] Why is optimal substructure alone not enough to justify greedy?
A: 0/1 knapsack has optimal substructure, yet the value-density rule fails there, so the choice property is also required.
Extra: Substructure says the remainder is solvable, but not that the greedy pick belongs to an optimal solution.

---

Q: [Ch8 / Knapsack / Contrast] Why does an exchange argument work for fractional knapsack but not for 0/1 knapsack?
A: Fractional items can be cut to fit capacity exactly, so swapping lower-density weight for higher-density weight loses nothing. Whole items can leave capacity unused after a swap.
Extra: Indivisibility is what breaks the exchange.

---

Q: [Ch8 / Knapsack / Transfer] Capacity 50, items (weight, value) = (10, 60), (20, 100), (30, 120). How does the density rule fail for 0/1 knapsack?
A: Densities are 6, 5, 4, so greedy takes the first two items for value 160. The optimum takes the last two for 220.
Extra: After the first two picks, the 30-weight item no longer fits, so 20 units of capacity are wasted.

---

Q: [Ch8 / Union-find / Representation] Why must union-by-size compare the sizes of the *roots*, not of the two items passed in?
A: `size` is valid only at roots, and a non-root item's `size` is stale.
Extra: Always `find` both items first, and check `rx == ry` before linking.

---

Q: [Ch8 / Union-find / Boundary] What goes wrong if `union` skips the `rx == ry` check?
A: It can link a tree to itself, creating a cycle, and it double-counts `size`.
Extra: A cycle makes `find` loop forever, since the walk to the root never ends.

---

Q: [Ch8 / Union-find / Depth bound] Why is every tree's depth at most $\log_2 n$ under union by size?
A: An item's depth grows only when its tree is hung under a tree at least as large, which at least doubles its group. Doubling from 1 to at most $n$ can happen at most $\log_2 n$ times.
Extra: So `find` costs $O(\log n)$, and `union` (two finds plus $O(1)$) does too.

---

Q: [Ch8 / Union-find / Doubling lemma] In the induction proving $2^{\operatorname{depth}(x)} \le |\text{group}|$, which step uses the union-by-size rule?
A: When $x$'s tree $A$ is hung under $B$, the rule guarantees $|A| \le |B|$, so the merged size $|A|+|B| \ge 2|A| \ge 2 \cdot 2^{\operatorname{depth}_{\text{old}}(x)}$.
Extra: Without $|A| \le |B|$, depth could rise while size barely grows.

---

Q: [Ch8 / Union-find / Link back] How does the role of doubling in union-find differ from its role in amortized dynamic arrays?
A: In dynamic arrays, doubling averages rare expensive resizes into cheap amortized cost. In union-find, doubling caps how often an item's depth can grow, which gives a worst-case per-operation bound.
Extra: One argument is about averaging cost, the other about limiting an event's count.

---

Q: [Ch8 / Union-find / Tightness] Is the $\log_2 n$ depth bound loose or tight for union by size?
A: Tight. Merging equal-size trees repeatedly reaches it, for example depth 3 with 8 items.
Extra: The bound also holds regardless of how ties are broken.

---

Q: [Ch8 / MST / Cut property] State the cut property in terms of the invariant that Kruskal and Prim maintain.
A: If $F$ is contained in some MST and a cut respects $F$, then adding a light edge crossing the cut keeps $F$ contained in some MST.
Extra: This is why every accepted edge is safe to commit to.

---

Q: [Ch8 / MST / Cut-property proof] Why does an MST $T$ not containing light edge $e = (u,v)$ have a crossing edge $f$ to swap out?
A: The tree path from $u$ to $v$ joins the two sides of the cut, so it must cross it, and its crossing edge is $f$.
Extra: Connectivity guarantees the path exists, and swapping $f$ for the light $e$ cannot raise the weight.

---

Q: [Ch8 / MST / Boundary] Why must the cut respect $F$ in the cut property?
A: Otherwise the removed crossing edge $f$ might belong to $F$, and the swap would destroy an already chosen edge.
Extra: Respecting the cut means $f \notin F$, so the swap never damages what is already chosen.

---

Q: [Ch8 / MST / Kruskal] Why is each edge Kruskal accepts a light edge for some cut respecting $F$?
A: Take the cut "one endpoint's component vs. the rest". No edge of $F$ crosses it, and any lighter crossing edge would have been processed earlier and merged the components already.
Extra: Sorted order plus "components only merge" makes the accepted edge the lightest crossing; union-find supplies the same-component test.

---

Q: [Ch8 / MST / Prim] Why is the smallest non-stale entry in Prim's heap a light edge for the cut?
A: The heap holds every edge crossing "tree vs. the rest", so its minimum valid entry is a lightest crossing edge. Stale entries, with both ends already in the tree, are skipped.
Extra: The cut respects $F$ because $F$ lies entirely inside the tree.

---

Q: [Ch8 / MST / Contrast] How do the shapes of $F$ differ between Kruskal's and Prim's algorithms while both keep the invariant?
A: Kruskal grows many components (a forest) that merge over time. Prim grows one tree outward from a start vertex.
Extra: Each step in both is justified by the cut property, with a different cut.

---

Q: [Ch8 / MST / Complexity] Why do Kruskal and Prim both run in $O(E \log V)$ rather than $O(E \log E)$ or worse?
A: Each does about $E$ operations at $O(\log E)$, and since $E < V^2$, $\log E = O(\log V)$.
Extra: $V = O(E)$ because $G$ is connected, so $V$ does not dominate the bound.

---

Q: [Ch8 / MST / Ties] If edge weights tie, what does the cut property guarantee about the resulting tree?
A: It guarantees *some* MST, not every MST.
Extra: Ties mean a light edge need not be unique, and different tie-breaks can give different (equally optimal) trees.

---

Q: [Ch8 / MST / Transfer] Why is Kruskal's per-edge cycle test affordable, and what does it cost with union by size?
A: The test is two `find` calls on the endpoints, each $O(\log V)$ with union by size, plus one `union` if the edge is accepted.
Extra: Sorting the edges also costs $O(E \log E) = O(E \log V)$, which matches the overall bound.
