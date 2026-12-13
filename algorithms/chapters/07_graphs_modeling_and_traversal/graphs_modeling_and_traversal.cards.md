---
deck: Learning::algorithms
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Modeling direction] What question decides whether a relationship should be modeled with directed or undirected edges?
A: Does "$u$ linked to $v$" force "$v$ linked to $u$"? If yes, use undirected; if not, use directed.
Extra: A one-way relationship stored as undirected invents reverse links that traversal will then follow.

---

Q: [Ch07 / Modeling transfer] You want the fewest moves to solve a sliding puzzle. What should one vertex represent?
A: One complete board configuration.
Extra: An edge is then one legal move, so a fewest-move solution is a fewest-edge path.

---

Q: [Ch07 / Graph vs drawing] Two sketches place the vertices differently, and only one has crossing lines. Both have the same $V$ and $E$. Are they different graphs?
A: No, they are the same graph.
Extra: Only the pair $(V, E)$ carries meaning; position and crossings are drawing choices.

---

Q: [Ch07 / Connectivity] What is the smallest kind of evidence that proves an undirected graph is not connected?
A: One pair of vertices with no path between them.
Extra: Connectivity is a claim about every pair, so one counterexample refutes it.

---

Q: [Ch07 / Trees] Why does a tree have exactly one path between any two vertices?
A: Connectedness gives at least one path, and the absence of cycles rules out a second.
Extra: Two different paths between the same endpoints would force a cycle in an undirected graph.

---

Q: [Ch07 / Cycles: undirected vs directed] When is the walk $u$ to $v$ and back to $u$ a cycle?
A: In a directed graph with both arrows $u → v$ and $v → u$. Over a single undirected edge, it is not.
Extra: Correction to the first unit's anchors: the "at least 3 vertices" rule applies to undirected graphs only. Directed graphs can have cycles of length 2, or length 1 (a self-arrow).

---

Q: [Ch07 / Directed cycles] A graph has arrows $A → B$, $B → C$, and $A → C$. Does it contain a directed cycle?
A: No.
Extra: It looks like a loop only if arrows are ignored; no route following arrows returns to its start.

---

Q: [Ch07 / Degree sum] Why does $\sum_v \deg(v)$ equal $2E$ in an undirected graph?
A: Each edge adds one to the degree of each of its two endpoints.
Extra: This is also why adjacency lists hold $2E$ entries.

---

Q: [Ch07 / Directed list size] A directed graph has 500 arrows. How many entries do its adjacency lists hold in total?
A: 500.
Extra: Each arrow is recorded only in its source's list; an undirected graph with 500 edges would need 1000 entries.

---

Q: [Ch07 / Matrix neighbor listing] Why does listing the neighbors of $u$ in an adjacency matrix cost $\Theta(V)$ even if $\deg(u) = 1$?
A: The whole row must be scanned to find which cells mark an edge.
Extra: The matrix stores absent edges too, and they must be checked.

---

Q: [Ch07 / List neighbor listing] In the $\Theta(1+\deg(u))$ cost of listing neighbors, what does the $1$ cover?
A: The constant work of accessing `adj[u]`, even when it is empty.
Extra: A vertex of degree 0 still does not cost zero time.

---

Q: [Ch07 / Edge test: matrix vs list] Why is testing for edge $(u, v)$ slower with an unsorted adjacency list than with a matrix?
A: The list must be searched, while the matrix has a direct cell for the pair.
Extra: The costs are $O(1+\deg(u))$ for the list and $\Theta(1)$ for the matrix.

---

Q: [Ch07 / Sorted adjacency lists] What do you pay for the faster binary-search edge test in sorted adjacency lists?
A: Extra work to build the lists in order or keep them ordered during updates.
Extra: When $\deg(u) \ge 1$, the test improves to $O(1+\log \deg(u))$.

---

Q: [Ch07 / Cells vs bits] How can a matrix use less actual memory than adjacency lists on a dense graph?
A: Each matrix cell can be a single bit, while each list entry must store a vertex number.
Extra: The $\Theta(V^2)$ and $\Theta(V+E)$ bounds count cells and entries, not bits.

---

Q: [Ch07 / BFS layers] Why does a FIFO queue make BFS process all of layer $d$ before layer $d+1$?
A: Layer $d+1$ vertices are appended behind every layer $d$ vertex already waiting.
Extra: This order is what makes a newly found neighbor's distance exactly $d+1$.

---

Q: [Ch07 / BFS marking] Why should BFS mark a vertex when appending it, not when removing it from the queue?
A: Otherwise several neighbors can append the same vertex before it is removed.
Extra: Marking on append guarantees each vertex enters the queue at most once.

---

Q: [Ch07 / BFS and weights] Edge $A$–$B$ has weight 10, while $A$–$C$ and $C$–$B$ each have weight 1. What `dist[B]` does BFS from $A$ report?
A: 1.
Extra: BFS counts edges and ignores weights, although the route through $C$ has lower total weight.

---

Q: [Ch07 / BFS reachability] A directed graph's only arrow is $B → A$. What is `dist[B]` after BFS from $A$?
A: $-1$.
Extra: BFS follows arrows only, so $B$ is unreachable from $A$.

---

Q: [Ch07 / BFS running time] With adjacency lists, why is BFS $O(V+E)$ even though it has a loop inside a loop?
A: Each vertex is processed at most once, so each adjacency list is scanned at most once.
Extra: Add the scans across all vertices instead of multiplying worst cases; with a matrix the bound is $O(V^2)$.

---

Q: [Ch07 / DFS grey target] In directed DFS, why does an arrow from $u$ to a grey vertex $v$ prove there is a cycle?
A: The stack already holds a path from $v$ to $u$, and the arrow $u → v$ closes it.
Extra: Grey vertices form one chain of active recursive calls.

---

Q: [Ch07 / Grey vs black] In directed DFS, does an arrow to a black vertex show that there is a cycle?
A: No; only an arrow to a grey vertex (a back edge) does.
Extra: A black vertex has finished and is no longer on the active path.

---

Q: [Ch07 / Cycle detection completeness] Why can directed DFS not miss a cycle among the vertices it explores?
A: The first cycle vertex discovered stays grey while the rest of the cycle is explored, so its predecessor finds a back edge to it.
Extra: The whole cycle is reachable inside that first vertex's call.

---

Q: [Ch07 / Undirected DFS] An undirected edge is stored as two arrows. Why does the plain "grey means cycle" test fail?
A: It reports the arrow back to the vertex you just came from as a cycle.
Extra: That is the same edge traversed backward, so the grey test as stated is only for directed graphs.

---

Q: [Ch07 / DFS time intervals] DFS records interval $[2, 9]$ for $u$ and $[4, 5]$ for $v$. What does this say about `visit(v)`?
A: It ran entirely inside `visit(u)`.
Extra: Recursive calls make intervals nest or stay separate, never partly overlap.

---

Q: [Ch07 / Topological order] In an acyclic directed graph, why does sorting by decreasing $f$ put every arrow $u → v$ in the correct order?
A: With no back edge, $f[v] < f[u]$, so $u$ comes before $v$.
Extra: A back edge would break this, and a cycle admits no topological order at all.

---

Q: [Ch07 / Topological uniqueness] A directed graph has only $A → C$ and $B → C$. How many topological orders does it have?
A: Two: $A, B, C$ and $B, A, C$.
Extra: No arrow constrains $A$ relative to $B$.

---

Q: [Ch07 / Recursive DFS in Python] A correct recursive DFS fails on a very long chain with a recursion error. What change in implementation avoids this?
A: Use an explicit stack in place of recursive calls.
Extra: The failure comes from Python's recursion limit, not from the DFS logic; finish times must still be recorded only after a vertex's neighbors are done.

---

Q: [Ch07 / BFS vs DFS] You need a route with the fewest transfers in an unweighted transit graph. Which traversal should you use?
A: BFS.
Extra: BFS explores in distance layers, while DFS may reach the destination by an unnecessarily long route first.
