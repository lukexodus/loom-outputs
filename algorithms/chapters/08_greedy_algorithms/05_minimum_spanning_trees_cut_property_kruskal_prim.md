## Minimum spanning trees: cut property, Kruskal, Prim

### Advance Organizer

**Where this sits.** You are in Chapter 8 (Greedy Algorithms). This is the first greedy problem whose pieces are graph edges instead of jobs on a timeline. The question is the one you asked in scheduling: *which choice can I commit to right now and never regret?* This unit answers it once, with a single lemma (the **cut property**). It then **derives** two different algorithms from that lemma, so neither has to be memorized.

**Four things you already own:**

| Prerequisite | One-sentence refresher |
| --- | --- |
| ch08.it03 · When greedy is valid | A greedy rule is correct when some optimal solution begins with its first choice (the greedy-choice property) and what remains is a smaller instance of the same problem (optimal substructure). |
| ch08.it04 · Union-find with union by size | `find(x)` names the set containing `x`, `union(x, y)` merges two sets, and attaching the smaller set under the larger keeps every depth at most $\log_2 V$, because an element's depth grows only when its set at least doubles. |
| ch07.it02 · Representations and input size | $V$ is the number of vertices, $E$ the number of edges, and an adjacency list stores each undirected edge twice (once per endpoint), $2E$ entries in all. |
| ch06.it03 · Binary heaps | A min-heap keeps its smallest item at the root, and inserting an item or removing the minimum costs $O(\log n)$ for $n$ stored items, because sift-up and sift-down walk at most the height. |

**The problem.** Input: a connected, undirected graph with $V$ vertices and $E$ edges, where every edge $e$ carries a number $w(e)$ called its *weight* (think: the price of a cable). Output: a set of edges that keeps all vertices connected, with the smallest possible total weight.

Defaults used throughout:

- The graph is *simple*: no edge from a vertex to itself, and at most one edge per pair of vertices.
- Weights are any real numbers.
- Ties between weights are allowed unless stated otherwise.

> [!question] Entry Prediction  
> Three towns $X, Y, Z$ can be joined by cables priced $XY = 3$, $YZ = 4$, $XZ = 6$. Split the towns into the groups $\{Z\}$ and $\{X, Y\}$. The cables running *between* the groups are $YZ$ (4) and $XZ$ (6), so the cheapest between-groups cable is $YZ$, even though the cheapest cable overall is $XY$.
>
> Now generalize. For *any* connected network and *any* split of the towns into two non-empty groups, is the cheapest between-groups cable guaranteed to belong to some cheapest overall network?
>
> (a) Yes, always. (b) Only when it is also the cheapest cable overall. (c) No guarantee at all.
>
> Commit to a letter and write one sentence of reasoning before opening the answer.

> [!check]- Answer & Why  
> **(a).** Any network that connects both groups must contain at least one cable running between them. Suppose a cheapest network skips our cheapest between-groups cable $e$. That network still joins the two ends of $e$, so its route between them has to cross from one group to the other somewhere, on some cable $f$. Since $e$ was the cheapest between-groups cable, $f$ is no cheaper than $e$. Swap $f$ out and $e$ in: everyone stays connected and the price cannot rise. So *some* cheapest network contains $e$.
>
> Option (b) fails on the example: $YZ$ is not the cheapest cable overall, yet $\{XY, YZ\}$ (price 7) is the cheapest network. Option (c) fails because of the swap argument. That swap is the whole idea of this unit. The rest makes it precise ("some" cheapest network, not "every" one) and turns it into algorithms.

### Concrete-to-Abstract Model

#### Stage 1 — Concrete: five towns, seven possible cables

| Cable | A–B | A–C | B–C | B–D | C–D | C–E | D–E |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Price | 4 | 1 | 2 | 5 | 8 | 10 | 3 |

Towns $A$ to $E$ must all be able to reach each other, directly or through other towns, at the lowest total price. In graph words: the towns are vertices, the cables are edges, and the prices are weights. Two facts shape what a best answer looks like.

**Fact 1: the best answer is a tree.** With positive prices, a chosen set containing a *cycle* (a route that returns to its start without reusing a cable) wastes money. Drop any one cable on the cycle and traffic simply goes the long way round. So we look for edge sets that are connected and cycle-free. A connected, cycle-free graph is a *tree*. A tree touching every vertex is a **spanning tree**. A spanning tree of smallest total weight is a **minimum spanning tree (MST)**. We write $w(T)$ for the total weight of an edge set $T$.

**Fact 2: every spanning tree has exactly $V-1$ edges.** Start with $V$ single-vertex *components*, where a component is a maximal group of vertices that can all reach each other. In a cycle-free set, every edge must join two *different* components, because joining two vertices that can already reach each other would close a cycle. So each edge lowers the component count by exactly one, and going from $V$ components to 1 takes exactly $V-1$ edges. For our towns that is 4 edges. This fact is also the stopping rule for both algorithms below.

#### Stage 2 — Representational: a cut splits the towns in two

A **cut** splits the vertices into two non-empty groups: a set $S$ with $S \neq \emptyset$ and $S \neq V$, plus everything else, $V \setminus S$. Three terms ride on it:

- An edge **crosses** the cut if exactly one endpoint is in $S$.
- A set of chosen edges $F$ **respects** the cut if none of its edges crosses.
- A **light edge** of the cut is a crossing edge whose weight is no larger than that of any other crossing edge. Ties are allowed, so we say "a light edge", not "the".

```mermaid
graph LR
  subgraph S["S = {A, C}"]
    A((A)) ---|1| C((C))
  end
  subgraph R["Everything else = {B, D, E}"]
    B((B)) ---|5| D((D))
    D ---|3| E((E))
  end
  A ---|4| B
  C ---|2| B
  C ---|8| D
  C ---|10| E
```

*The cut $S=\{A,C\}$. Four edges cross (weights 4, 2, 8, 10). The light edge is B–C with weight 2.*

| $S$ | Crossing edges (weight) | Light edge |
| --- | --- | --- |
| $\{A\}$ | A–B (4), A–C (1) | A–C (1) |
| $\{A, C\}$ | A–B (4), B–C (2), C–D (8), C–E (10) | B–C (2) |
| $\{E\}$ | C–E (10), D–E (3) | D–E (3) |
| $\{D, E\}$ | B–D (5), C–D (8), C–E (10) | B–D (5) |

Collect those four light edges: A–C, B–C, D–E, B–D. They form a spanning tree of total weight $1+2+3+5 = 11$, and the most expensive cable (C–E, 10) was never light in any of these cuts. Coincidence? The cut property says no.

#### Stage 3 — Abstract: the cut property and its exchange proof

##### Tool: the swap lemma

**Swap lemma.** Let $T$ be a spanning tree and $e = \{u, v\}$ an edge of the graph with $e \notin T$. Then $T \cup \{e\}$ contains exactly one cycle, and removing *any* edge $f$ on that cycle gives another spanning tree, $T - f + e$.

*Why.* In a tree, two vertices are joined by exactly one cycle-free route: at least one because it is connected, and two different routes would together contain a cycle. Let $P$ be the route from $u$ to $v$. A cycle in $T \cup \{e\}$ must use $e$ (since $T$ alone has none), and a cycle through $e$ is $e$ plus a route from $v$ back to $u$ inside $T$, which is $P$. So $P + e$ is the only cycle. Removing $f$ from it keeps everything connected, because anyone who used $f$ detours along the rest of the cycle. It also destroys the only cycle.

##### The statement

Call an edge set $F$ **extendable** if $F$ is contained in some MST.

> **Cut property.** Let $F$ be extendable, let $(S, V \setminus S)$ be a cut that $F$ respects, and let $e$ be a light edge of that cut. Then $F \cup \{e\}$ is extendable.

##### Proof by exchange

Let $T$ be an MST with $F \subseteq T$.

1. If $e \in T$, we are done.
2. Otherwise write $e = \{u, v\}$ with $u \in S$, $v \notin S$. The route $P$ in $T$ from $u$ to $v$ starts inside $S$ and ends outside, so some edge $f$ on $P$ has one end in $S$ and one outside: $f$ crosses.
3. $f \in T$. Also $f \neq e$ (as $e \notin T$), and $f \notin F$ (as $F$ respects the cut and $f$ crosses).
4. $f$ lies on the cycle $P + e$, so by the swap lemma $T' = T - f + e$ is a spanning tree.
5. $w(T') = w(T) - w(f) + w(e) \le w(T)$, because $e$ is light and $f$ crosses, so $w(e) \le w(f)$.
6. $T$ is minimum, so $w(T') \ge w(T)$. Hence $w(T') = w(T)$ and $T'$ is also an MST.
7. $F \subseteq T - f \subseteq T'$ and $e \in T'$, so $F \cup \{e\} \subseteq T'$. $\blacksquare$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" style="max-width:640px;width:100%;height:auto;font-family:sans-serif;font-size:15px">  
 <title>(svg_diagram) Exchange argument: the tree route from u to v must cross the cut at some edge f, and swapping f for the light edge e cannot raise the weight</title>  
 <ellipse cx="170" cy="160" rx="145" ry="110" fill="none" stroke="currentColor" stroke-width="2" />  
 <ellipse cx="470" cy="160" rx="145" ry="110" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="170" y="38" text-anchor="middle" fill="currentColor">S</text>  
 <text x="470" y="38" text-anchor="middle" fill="currentColor">V \ S</text>  
 <line x1="100" y1="105" x2="210" y2="205" stroke="currentColor" stroke-width="2" />  
 <line x1="430" y1="205" x2="540" y2="105" stroke="currentColor" stroke-width="2" />  
 <line x1="210" y1="205" x2="430" y2="205" stroke="currentColor" stroke-width="5" />  
 <line x1="100" y1="105" x2="540" y2="105" stroke="currentColor" stroke-width="2" stroke-dasharray="8 6" />  
 <circle cx="100" cy="105" r="7" fill="currentColor" />  
 <circle cx="210" cy="205" r="7" fill="currentColor" />  
 <circle cx="430" cy="205" r="7" fill="currentColor" />  
 <circle cx="540" cy="105" r="7" fill="currentColor" />  
 <text x="100" y="90" text-anchor="middle" fill="currentColor">u</text>  
 <text x="210" y="232" text-anchor="middle" fill="currentColor">x</text>  
 <text x="430" y="232" text-anchor="middle" fill="currentColor">y</text>  
 <text x="540" y="90" text-anchor="middle" fill="currentColor">v</text>  
 <text x="320" y="95" text-anchor="middle" fill="currentColor">e ∉ T</text>  
 <text x="320" y="228" text-anchor="middle" fill="currentColor">f ∈ T</text>  
</svg>

*Solid lines are edges of $T$. The thick one is $f = \{x, y\}$, the crossing edge on the tree route from $u$ to $v$. (The stretches $u \to x$ and $y \to v$ may have several edges.) The dashed line is the light edge $e$. Swapping $f$ for $e$ reconnects the same two sides without raising the weight.*

Every hypothesis earns its place:

| Hypothesis | Where it is used | What breaks without it |
| --- | --- | --- |
| $F \subseteq T$ for some MST $T$ | Step 7 | Nothing to preserve, no tree to modify |
| $e$ crosses the cut | Step 2: $P$ must leave $S$ | No crossing edge $f$ to swap out |
| $F$ respects the cut | Step 3: $f \notin F$ | The swap might delete an edge of $F$ |
| $e$ is light | Step 5: $w(e) \le w(f)$ | The swap could raise the weight |
| $T$ is minimum | Step 6 | Could not conclude $T'$ is minimum |

**Spiral link — exchange arguments (ch08.it02).** In minimizing maximum lateness you took any optimal schedule, swapped one out-of-order pair toward the greedy order, and showed the result was no worse. The shape is identical here: take any optimal tree, swap one edge toward the greedy choice, and show it is no heavier.

#### Stage 4 — The invariant, and two ways to choose the cut

The cut property is the greedy-choice property from ch08.it03 in new clothes: committing to a light edge never rules out an optimal solution. Turn it into a loop with this invariant:

**(I) $F$ is extendable.**

- **Initialization.** Start with $F = \emptyset$. $G$ is connected, so it has a spanning tree, and there are finitely many, so an MST exists. $\emptyset$ lies inside it.
- **Maintenance.** While $|F| < V-1$, Fact 2 says $(V, F)$ has $V - |F| \ge 2$ components. Let $S$ be one component. $F$ respects the cut $(S, V\setminus S)$, and because $G$ is connected some edge crosses it. Add a light edge, and the cut property keeps (I) true.
- **Exit.** When $|F| = V-1$, $F$ lies inside some MST $T^*$, which also has $V-1$ edges. So $F = T^*$, and $F$ is itself an MST.

The only freedom left is *which cut* to use and *how to find its light edge quickly*. Two answers give two algorithms:

```mermaid
graph TD
  I["Invariant (I): F is inside some MST"] --> C["Pick a cut that F respects"]
  C --> L["Take a light edge e crossing the cut"]
  L --> CP["Cut property: F plus e is still inside some MST"]
  CP --> I
  C -.->|"cut = one component vs the rest; light edge found by sorted scan + find"| K["Kruskal"]
  C -.->|"cut = the growing tree vs the rest; light edge found by min-heap"| P["Prim"]
```

|  | Kruskal | Prim |
| --- | --- | --- |
| Shape of $F$ during the run | a *forest* (cycle-free, possibly many components) | one tree |
| Cut behind each accepted edge | one component vs everything else | the tree's vertex set $S$ vs everything else |
| How the light edge is found | scan edges in sorted order; `find` rejects edges inside a component | min-heap holding all crossing edges |
| Helper structure | union-find (union by size) | binary heap |
| Running time | $O(E \log V)$ | $O(E \log V)$ |

##### Kruskal, derived

Sort all edges by weight once and examine them in that order. Keep $F$, plus a union-find whose sets are exactly the components of $(V, F)$.

```python
def kruskal(V, edges):               # edges: list of (w, u, v)
    F = []
    sets = UnionFind(V)              # each vertex starts alone
    for (w, u, v) in sorted(edges):
        if sets.find(u) != sets.find(v):
            F.append((u, v, w))
            sets.union(u, v)
    return F
```

**Why each accepted edge is safe.** Say $e = \{u, v\}$ is accepted, so `find(u) != find(v)`. Take $S$ to be the component of $u$.

- $F$ respects $(S, V \setminus S)$, because a component is closed under $F$-edges.
- $e$ crosses it, since $v \notin S$.
- $e$ is light. Suppose a crossing edge $g$ had $w(g) < w(e)$. Then $g$ was examined earlier. If it was accepted, $g \in F$ would cross a cut that $F$ respects, which is impossible. If it was skipped, its ends already shared a component then. Components only merge as $F$ grows, so they share one now, and $g$ does not cross. Both cases contradict.

So the cut property applies and (I) holds. A skipped edge leaves $F$ unchanged, so (I) holds trivially.

**Exit.** Every edge was either accepted or skipped with its ends already together, so at the end every edge of $G$ has both ends in one component of $(V, F)$. $G$ is connected, so there is a single component. $F \subseteq T^*$ is cycle-free, so $F$ is a spanning tree inside the tree $T^*$, and equal edge counts force $F = T^*$.

**Spiral link — union-find (ch08.it04).** The test "are these two ends already together?" is exactly two `find` calls, and union by size makes each cost $O(\log V)$.

##### Prim, derived

Grow one tree from any start vertex $s$. Let $S$ be the vertices it touches. Every edge of $F$ lies inside $S$, so $F$ respects the cut $(S, V \setminus S)$. The cut property says: add a light crossing edge. To find it quickly, keep crossing edges in a min-heap.

```python
def prim(adj, s):                    # adj[v] = list of (w, x) pairs
    V = len(adj)
    inS = {s}
    F = []
    heap = MinHeap()
    for (w, x) in adj[s]:
        heap.push((w, s, x))         # (weight, near end in S, far end)
    while not heap.is_empty() and len(F) < V - 1:
        (w, u, x) = heap.pop_min()
        if x in inS:                 # stale: both ends already in the tree
            continue
        F.append((u, x, w))
        inS.add(x)
        for (w2, y) in adj[x]:
            if y not in inS:
                heap.push((w2, x, y))
    return F
```

**Heap invariant (H):** every edge with exactly one end in $S$ is in the heap. The heap may also hold *stale* entries, meaning edges whose two ends are both in $S$ by now. Stale entries are harmless and are discarded when popped.

- **(H) is maintained.** When $x$ joins $S$, the new crossing edges are exactly the edges from $x$ to vertices outside $S$, and the loop pushes exactly those. Edges that used to cross into $x$ turn stale.
- **A popped non-stale entry is a light edge.** Its near end $u$ is in $S$ and its far end $x$ is not, so it crosses. It is the minimum of the whole heap, which contains every crossing edge, so no crossing edge is lighter.

The cut property then keeps (I) true, and the exit argument is the generic one.

**Spiral link — binary heaps (ch06.it03).** Prim only needs `push` and `pop_min`, both $O(\log n)$.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1 — Kruskal on the five towns, every step justified

Sorted edges: A–C (1), B–C (2), D–E (3), A–B (4), B–D (5), C–D (8), C–E (10).

| # | Edge examined | Already same component? | Action | Cut and why it is safe |
| --- | --- | --- | --- | --- |
| 1 | A–C (1) | no: $\{A\}$, $\{C\}$ | add | $S=\{A\}$. Crossing: A–B (4), A–C (1). Light: A–C. $F=\emptyset$ respects any cut. |
| 2 | B–C (2) | no: $\{B\}$, $\{A,C\}$ | add | $S=\{A,C\}$ (the diagram above). Crossing weights 4, 2, 8, 10. Light: B–C. $F$'s only edge A–C is inside $S$, so $F$ respects the cut. |
| 3 | D–E (3) | no: $\{D\}$, $\{E\}$ | add | $S=\{E\}$. Crossing: C–E (10), D–E (3). Light: D–E. |
| 4 | A–B (4) | **yes**: both in $\{A,B,C\}$ | skip | Adding it would close the cycle A–C–B–A. No cut that $F$ respects separates A from B, since $F$'s own edges connect them. Nothing is lost: $F$ is unchanged. |
| 5 | B–D (5) | no: $\{A,B,C\}$, $\{D,E\}$ | add | $S=\{A,B,C\}$. Crossing: B–D (5), C–D (8), C–E (10). Light: B–D. Now $|F| = 4 = V-1$: stop. |

Result: $\{$A–C, B–C, D–E, B–D$\}$ with weight $1+2+3+5 = 11$.

Notice what sorting bought at step 5. Every edge lighter than B–D (A–C, B–C, D–E, A–B) was already handled, and none of them crosses the cut. That is exactly the "light" argument from the derivation.

#### Faded Practice 1 — finish Prim from A

Done for you, with $s = A$:

- Start: $S=\{A\}$. Heap: $(4, A\to B)$, $(1, A\to C)$.
- Pop $(1, A\to C)$: C is outside, so accept A–C. $S=\{A,C\}$. Push C's edges to outside vertices: $(2, C\to B)$, $(8, C\to D)$, $(10, C\to E)$.
- Pop $(2, C\to B)$: accept B–C. $S=\{A,B,C\}$. Push B's edges to outside vertices: $(5, B\to D)$.

> [!question] Your turn  
> The heap now holds $(4, A\to B)$, $(8, C\to D)$, $(10, C\to E)$, $(5, B\to D)$. Carry out the next **three** pops. For each, say whether it is stale or accepted, and what (if anything) gets pushed. Then give the final edge set and its weight.

> [!check]- Answer & Why
>
> 1. **Pop $(4, A\to B)$: stale.** Its far end B joined $S$ one step ago. The edge crossed the cut when $S=\{A,C\}$ but is now inside $S$, and accepting it would close the cycle A–C–B–A. Discard; push nothing.
> 2. **Pop $(5, B\to D)$: accepted.** D is outside. $S=\{A,B,C,D\}$. Push D's edges to outside vertices: only $(3, D\to E)$ (D–B and D–C have both ends inside).
> 3. **Pop $(3, D\to E)$: accepted**, since the heap's minimum is now 3. $S = V$ and $|F| = 4 = V-1$, so stop.
>
> Final edges: A–C, B–C, B–D, D–E, weight $1+2+5+3 = 11$. It is the same tree Kruskal found, though the edges were found in a different order. The entries $(8, C\to D)$ and $(10, C\to E)$ are left over and stale. Check (H) at $S=\{A,B,C,D\}$: the crossing edges C–E (10) and D–E (3) were both in the heap, so the minimum popped was truly the lightest crossing edge.

#### Worked Example 2 — Kruskal's running time, derived

Count the work phase by phase.

| Phase | How often | Cost | Total |
| --- | --- | --- | --- |
| Sort the edges | once, $E$ items | comparison sort | $O(E \log E)$ |
| Create $V$ singleton sets | once | $O(1)$ per vertex | $O(V)$ |
| Two `find`s per edge | $E$ iterations | $O(\log V)$ each, since depth $\le \log_2 V$ | $O(E \log V)$ |
| `union` when accepting | at most $V-1$ times | $O(\log V)$ each | $O(V \log V)$ |

Three simplifications finish it:

- The graph is simple, so $E < V^2$ and $\log E < 2\log V$. The sort is therefore $O(E \log V)$.
- $G$ is connected, so $E \ge V-1$, which means $V = O(E)$.
- So the $O(V)$ and $O(V \log V)$ terms are absorbed.

**Total: $O(E \log V)$.**

#### Faded Practice 2 — Prim's running time

> [!question] Your turn  
> Use the `prim` code and invariant (H). Fill the blanks, then combine.
>
> 1. Each edge $\{a, b\}$ is pushed at most ____ time(s). (Think about what happens when its *first* endpoint joins $S$, and when its *second* does.)
> 2. So the heap never holds more than ____ entries, and there are at most ____ pops.
> 3. Each push or pop costs O(\log\ \text{____}), which equals $O(\log V)$ because ____.
> 4. Over the whole run, the adjacency-list scans look at ____ entries, at $O(1)$ each.
>
> Give a bound in terms of $V$ and $E$.

> [!check]- Answer & Why
>
> 1. **Once.** When the first endpoint joins $S$, the other end is outside, so the edge is pushed. When the second endpoint joins, the first is already inside, so the `if y not in inS` test blocks a second push.
> 2. **$E$ entries**, and at most **$E$ pops**, since you cannot pop more than was pushed.
> 3. Each operation costs $O(\log E)$ because the heap holds at most $E$ items. That equals $O(\log V)$ because $E < V^2$ gives $\log E < 2 \log V$.
> 4. **$2E$** entries: each edge appears in two adjacency lists (degree sum $= 2E$).
>
> Total: at most $2E$ heap operations at $O(\log V)$, plus $O(E)$ scanning, plus $O(V)$ setup, and $V = O(E)$ by connectivity. So Prim is $O(E \log V)$, the same bound as Kruskal. Kruskal pays its $\log$ factor in sorting and in `find`s, Prim in heap operations.

#### Misconception 1: "A shortest-path tree is a minimum spanning tree"

A *shortest-path tree* from a vertex $s$ takes, for every other vertex, a cheapest route from $s$ (cheapest by total weight along the route) and keeps those routes as a tree. It is tempting because both objects are spanning trees built from cheap edges.

**Counterexample.** Triangle on $s, a, b$ with $w(sa) = 4$, $w(sb) = 5$, $w(ab) = 3$.

- Cheapest route to $a$: direct (4) beats going via $b$ ($5+3 = 8$).
- Cheapest route to $b$: direct (5) beats going via $a$ ($4+3 = 7$).
- The shortest-path tree is $\{sa, sb\}$, with weight **9**.
- The cut property builds a different tree. $S = \{s\}$ has light edge $sa$ (4). Then $S = \{s, a\}$ (which $\{sa\}$ respects) has crossing edges $sb$ (5) and $ab$ (3), so the light edge is $ab$. The MST is $\{sa, ab\}$, with weight **7**.

**The real difference.** A route's cost *accumulates* along the way from $s$, which penalizes edges far from $s$. A cut compares *single* edge weights and has no idea where $s$ is. One objective minimizes each route, the other minimizes the total weight of the edge set. They are different objectives, so they can give different trees.

#### Misconception 2: "The MST is always unique"

**Counterexample.** A triangle whose three edges all weigh 1. Any two edges form a spanning tree of weight 2, so there are three different MSTs.

**Where the theorem allows this.** The cut property says a light edge is in *some* MST, not *every* MST. When several edges tie for lightest across a cut, each is in some MST. Kruskal and Prim may return different trees depending on tie-breaking, but all have the same total weight, because all MSTs are minimum by definition.

**When it *is* unique.** If all weights are distinct, the MST is unique. Sketch by exchange: suppose MSTs $T_1 \neq T_2$ exist. Among edges lying in exactly one of them, let $e$ be the lightest, say $e \in T_1 \setminus T_2$. By the swap lemma, $T_2 \cup \{e\}$ has one cycle. Not every edge of it lies in $T_1$ (that tree has no cycle), so the cycle has an edge $f \notin T_1$, and $f \in T_2$. Since $f$ is in exactly one tree and weights are distinct, $w(f) > w(e)$. Then $T_2 - f + e$ is a lighter spanning tree than $T_2$, contradicting minimality.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1 — Causal explanation  
> In Kruskal's algorithm an edge $e = \{u, v\}$ has just been accepted. (a) Name the cut that justifies accepting it. (b) Explain why $e$ is a light edge of that cut. State the two facts about the algorithm that your explanation depends on.

> [!check]- Answer & Why  
> **(a)** $S$ = the component of $(V, F)$ containing $u$, against $V \setminus S$. $F$ respects it because components are closed under $F$-edges, and $e$ crosses it because `find(u) != find(v)` puts $v$ outside $S$.
>
> **(b)** Suppose a crossing edge $g$ were strictly lighter than $e$. Then $g$ was examined earlier. If it had been accepted, it would sit in $F$ yet cross a cut $F$ respects, which is impossible. If it had been skipped, its ends were already in one component then, and they are still in one component now, so $g$ would not cross. Either way, no such $g$ exists.
>
> **Two facts needed:** (1) edges are examined in nondecreasing weight order, so lighter edges come first. (2) Components only merge over time, so "already together" stays true.

> [!question] Exit Check 2 — Novel application  
> A graph contains a cycle $C$, and an edge $e \in C$ is strictly heavier than every other edge of $C$. Prove that no MST contains $e$. (Hint: delete $e$ from a spanning tree that contains it, and ask what cut you have just created.)

> [!check]- Answer & Why  
> Suppose a spanning tree $T$ contains $e = \{u, v\}$. Deleting $e$ splits $T$ into exactly two components, so let $S$ be the vertex set of the one containing $u$. Then $e$ is the *only* edge of $T$ crossing $(S, V\setminus S)$, since any other crossing tree edge would have kept the pieces joined.
>
> $C - e$ is a route from $u$ to $v$, so it leaves $S$ somewhere, along an edge $f \in C$ with $f \neq e$ that crosses the cut. Then $f \notin T$, because $e$ was the only crossing tree edge. Since $f$ joins two different components of $T - e$, the set $T - e + f$ is cycle-free and connected, hence a spanning tree.
>
> Its weight is $w(T) - w(e) + w(f) < w(T)$, because $e$ is strictly heavier than every other edge of $C$, including $f$. So $T$ was not minimum. Hence no MST contains $e$.
>
> This is the same exchange move as the cut property, read in reverse: there we added a light edge, here we remove a heavy one.

### Retention Anchors

**Core primitives**

- **Spanning tree:** connected, cycle-free edge set touching all $V$ vertices, with exactly $V-1$ edges. **MST:** one of minimum total weight.
- **Cut** $(S, V \setminus S)$; an edge **crosses** if it has one end on each side; a set $F$ **respects** the cut if none of its edges crosses; a **light edge** is a lightest crossing edge.
- **Invariant (I):** $F$ is contained in some MST. Both algorithms keep it true at every step.

**Causal edges**

- Tree route from $u$ to $v$ must leave $S$ $\Rightarrow$ some crossing tree edge $f$ exists $\Rightarrow$ swap $f$ for light $e$ $\Rightarrow$ weight does not rise $\Rightarrow$ result is still an MST.
- $F$ respects the cut $\Rightarrow$ $f \notin F$ $\Rightarrow$ the swap never damages what is already chosen.
- **Kruskal:** sorted order plus "components only merge" makes each accepted edge light for the cut "one component vs the rest". Union-find supplies the test.
- **Prim:** the heap holds every crossing edge of "tree vs the rest", so its minimum non-stale entry is light.
- Both do about $E$ operations at $O(\log E) = O(\log V)$ each, because $E < V^2$, giving $O(E \log V)$. $V = O(E)$ because $G$ is connected.

**Boundary conditions**

- The graph must be connected and undirected. The proof uses connectivity to guarantee a crossing edge exists.
- The cut must respect $F$. Otherwise $f$ might belong to $F$, and the swap would break the invariant.
- Ties give "*some* MST", never "every MST". Distinct weights give a unique MST.
- A shortest-path tree minimizes accumulated route cost, an MST minimizes total edge weight, and they can differ.
