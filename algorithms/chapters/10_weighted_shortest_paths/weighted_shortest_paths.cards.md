---
deck: Learning::algorithms
tags: [weave, ch10]
status: draft
---

Q: [Ch10 / Relaxation] Why can relaxation never push $d[v]$ below the true distance $\delta(s,v)$?
A: The value it writes is $d[u]+w$, and $d[u]\ge\delta(s,u)$ by induction, so $d[u]+w\ge\delta(s,u)+w\ge\delta(s,v)$.
Extra: The last step is the triangle inequality, since going through $u$ is one candidate path to $v$.

---

Q: [Ch10 / Relaxation invariant] What does the invariant $d[v]\ge\delta(s,v)$ guarantee, and what does it leave open?
A: It guarantees estimates are upper bounds on true distance (never too optimistic), but not that they are exact.
Extra: Exactness depends on the order of relaxations, which is what Dijkstra and Bellman-Ford each choose differently.

---

Q: [Ch10 / Weighted paths] Contrast: when does the path with the fewest edges also have the smallest weight?
A: Only when all edge weights are equal (e.g. all 1), as in unweighted BFS.
Extra: With unequal weights, a direct edge of weight 10 loses to a two-edge path of weight 1+1.

---

Q: [Ch10 / Dijkstra greedy choice] Why is the estimate of the minimum-estimate unsettled vertex $u$ already equal to $\delta(u)$?
A: Any rival path must leave the settled set through some unsettled $y$ with $d[y]\ge d[u]$, and non-negative edges after $y$ cannot make it cheaper.
Extra: The proof needs $\delta(y)\le\delta(u)$ for the rival path's exit vertex, which only holds with non-negative weights.

---

Q: [Ch10 / Dijkstra boundary] Which exact step of Dijkstra's correctness proof fails when a negative edge exists?
A: The step $\delta(y)\le\delta(u)$ for the rival path's exit vertex $y$.
Extra: A later negative edge can make a path that looks costlier at settling time cheaper overall, so the settled estimate is not final.

---

Q: [Ch10 / Dijkstra transfer] Why does adding a constant $c$ to every edge weight not fix negative edges for Dijkstra?
A: A path with $k$ edges is shifted by $kc$, so paths with more edges are penalized more and the winning path can change.
Extra: The shortest path under the shifted weights need not be the shortest under the original weights.

---

Q: [Ch10 / Dijkstra order] What rule for choosing the next relaxation turns the "$\ge$" invariant into exactness for non-negative weights?
A: Settle the unsettled vertex with the smallest estimate, then relax its outgoing edges.
Extra: Settling in this order means each vertex's estimate is final the moment it is chosen.

---

Q: [Ch10 / Dijkstra timing] When is $d[v]$ guaranteed final: when first assigned, or when settled?
A: When settled (popped as the minimum).
Extra: A first estimate is only an upper bound, and a cheaper route through another vertex may still lower it before $v$ is settled.

---

Q: [Ch10 / Dijkstra heap cost] Why is binary-heap Dijkstra $O((V+E)\log V)$?
A: Each vertex settles once and each edge relaxes once, so there are at most $E+1$ heap inserts, each costing $O(\log E)=O(\log V)$.
Extra: $\log E\le 2\log V$ because $E\le V^2$.

---

Q: [Ch10 / Dijkstra lazy heap] Why are stale heap entries harmless in the push-new-pair version of Dijkstra?
A: A stale pair is popped after its vertex is already settled, so the settled check skips it.
Extra: The decreased pair always has the smaller key, so it pops first and the vertex settles at its correct estimate.

---

Q: [Ch10 / Bellman-Ford recurrence] Why does $D_k(v)=\min\big(D_{k-1}(v),\ \min_{(u,v)}[D_{k-1}(u)+w(u,v)]\big)$ hold?
A: Split the best at-most-$k$-edge walk at its last edge $(u,v)$; the prefix must itself be a best at-most-$(k-1)$-edge walk to $u$.
Extra: This is cut-and-paste: a better prefix would give a better whole walk.

---

Q: [Ch10 / Bellman-Ford passes] Why do $V-1$ passes suffice when no reachable negative cycle exists?
A: Cycles of non-negative weight can be cut out, so some shortest path is simple and has at most $V-1$ edges.
Extra: After pass $k$, $d[v]\le D_k(v)$, so pass $V-1$ covers every simple path.

---

Q: [Ch10 / Bellman-Ford correctness] Why does `d[v]` equal $\delta(s,v)$ after pass $V-1$, rather than merely being close?
A: Every finite `d[v]` is the weight of a real walk, so $d[v]\ge\delta(s,v)$, and the induction gives $d[v]\le D_{V-1}(v)=\delta(s,v)$.
Extra: A lower bound from real walks plus an upper bound from the induction pins the value exactly.

---

Q: [Ch10 / Bellman-Ford detection] Why does a change in pass $V$ imply a reachable negative cycle?
A: If nothing changes, every edge satisfies $d[v]\le d[u]+w$, and summing around any cycle gives cycle weight $\ge 0$.
Extra: So pass $V$ changes something exactly when a reachable negative cycle exists.

---

Q: [Ch10 / Bellman-Ford boundary] Contrast: how do a negative cycle unreachable from the source and a reachable one affect shortest paths?
A: An unreachable one is harmless; a reachable one makes $\delta$ undefined, since looping drives the weight arbitrarily low.
Extra: Only cycles reachable from $S$ can ever influence an estimate.

---

Q: [Ch10 / Bellman-Ford boundary] Why can Bellman-Ford not handle an undirected edge of negative weight?
A: It becomes two directed edges forming a negative 2-cycle, so $\delta$ is undefined.
Extra: Traversing the edge back and forth lowers the walk weight without bound.

---

Q: [Ch10 / Bellman-Ford transfer] If edges are listed in the reverse of the order along a path $s\to a\to b\to c$, why does a single pass fail?
A: Each pass relaxes only one edge of that path usefully (the edge out of the vertex finalized last pass), so the path needs 3 passes.
Extra: This is why the guarantee is $V-1$ passes in general, not one.

---

Q: [Ch10 / Algorithm choice] Given a graph with only non-negative weights, which algorithm do you pick, Dijkstra or Bellman-Ford, and why?
A: Dijkstra, at $O((V+E)\log V)$ versus $O(VE)$.
Extra: Bellman-Ford's extra cost buys negative-edge support and negative-cycle detection, which this graph does not need.
