## Breadth-first search: layers and fewest-edge paths

### Advance Organizer

**Where you are.** You can already describe a graph: vertices (points), edges (connections between two points), and two ways to store them. Now you will *walk* a graph in a controlled order and prove what that walk computes.

**The problem.**

- **Input:** a graph and a starting vertex $s$, called the **source**.
- **Output:** for every vertex $v$, the fewest number of edges on any path from $s$ to $v$, or $-1$ if no path exists.

We write $\delta(v)$ (read "delta of v") for that true fewest number. The program will compute an array called `dist`. Our job is to prove that `dist[v]` equals $\delta(v)$.

**Prerequisites, one sentence each.**

- **Representations:** an *adjacency list* stores, for each vertex, the list of its **neighbors** (the vertices one edge away, following arrow direction if the graph is directed), and input size is measured by $V$ (number of vertices) and $E$ (number of edges).
- **Abstract data types:** a **queue** promises "first in, first out": you add at the back and remove from the front.
- **Invariants:** you can often find a loop invariant by weakening the goal to "the goal holds for the part finished so far."

**Your route.** Two facts about distances → a layer-by-layer method → one queue → a correctness proof → a cost bound. We need the distance facts first because the proof is built from them.

> [!question] Readiness check
>
> 1. A queue holds `[X, Y]`, front on the left. You remove one item, then add `Z`. What does it hold?
> 2. In an undirected graph with 8 edges, what is the total length of all adjacency lists?

> [!check]- Answer & Why
>
> 1. `[Y, Z]`. `X` arrived first, so it leaves first.
> 2. $16$. Each edge $\{u,v\}$ appears twice: $v$ in $u$'s list and $u$ in $v$'s list. This is the degree-sum rule $2E$.

> [!question] Entry Prediction  
> Here is an undirected graph, written as adjacency lists:
>
> `A: B, C` · `B: A, C, D` · `C: A, B, D, E` · `D: B, C, F` · `E: C, F` · `F: D, E`
>
> Start at `A`. Vertices wait in a queue. You remove the front one and add its never-before-seen neighbors at the back.
>
> Commit to answers: **(a)** How many edges away will `F` be found? **(b)** Can the queue ever hold a vertex 1 edge from `A` and a vertex 3 edges from `A` at the same time? Why?

> [!check]- Answer & Why  
> **(a)** 3 edges, for example `A–B–D–F`.
>
> **(b)** No. A 3-edge vertex is added only while a 2-edge vertex is being removed. Every 1-edge vertex joined the queue before any 2-edge vertex, so first-in-first-out has already removed all of them. You will prove this in general below.

---

### Concrete-to-Abstract Model

#### The concrete picture

Suppose a message starts with `A`. In round 1, `A` tells all direct contacts. In round 2, those people tell everyone who has not heard it yet. The round in which you first hear it is your fewest-edge distance from `A`.

Group the vertices by that round. **Layer $d$** is the set of vertices with $\delta(v) = d$.

```mermaid
graph LR
  subgraph L0["Layer 0"]
    A
  end
  subgraph L1["Layer 1"]
    B
    C
  end
  subgraph L2["Layer 2"]
    D
    E
  end
  subgraph L3["Layer 3"]
    F
  end
  A --- B
  A --- C
  B --- C
  B --- D
  C --- D
  C --- E
  D --- F
  E --- F
```

In the picture, no edge skips a layer. That is not an accident.

#### Two facts about layers

**Fact 1 (one edge adds at most one).** If there is an edge from $u$ to $v$ and $u$ is reachable, then $\delta(v) \le \delta(u) + 1$.

*Why:* take a fewest-edge path to $u$ and add the edge to $v$. That is a route to $v$ with $\delta(u)+1$ edges. (If it repeats a vertex, cutting out the loop only makes it shorter.) The fewest can be no larger.

**Fact 2 (every layer hangs from the previous one).** If $\delta(w) = d+1$, then some vertex $x$ with $\delta(x) = d$ has an edge to $w$.

*Why:* let $x$ be the second-to-last vertex on a fewest-edge path to $w$. That path reaches $x$ in $d$ edges, so $\delta(x) \le d$. If $\delta(x) < d$, Fact 1 would give $\delta(w) < d+1$, a contradiction.

> [!question] Checkpoint: the two facts  
> In a *directed* graph, $\delta(u) = 5$ and there is an edge $u \to v$. Can $\delta(v)$ be 7? Can it be 2?

> [!check]- Answer & Why  
> It cannot be 7, because Fact 1 caps it at 6. It can be 2, because $v$ may have a short route of its own. Fact 1 is an upper bound only. An edge never jumps *forward* more than one layer, but it may point far back.

#### First version: one layer at a time

Fact 2 says layer $d+1$ can be built entirely from the neighbors of layer $d$. So keep two lists:

```python
current = [s]; next_layer = []
while current is not empty:
    for u in current:
        for v in adj[u]:
            if v is unmarked:
                mark v; dist[v] = dist[u] + 1
                add v to next_layer
    current = next_layer; next_layer = []
```

A vertex is **marked** once we have recorded a distance for it. The mark means "already placed in a layer; do not place it again."

#### Second version: one queue

Put `next_layer` directly behind `current` in a single line:

| front |  | back |
| --- | --- | --- |
| unprocessed layer $d$ | then | layer $d+1$ found so far |

The waiting vertices are called the **frontier**. Removing one from the front and adding its unmarked neighbors at the back is **queue-driven frontier expansion**. This is **breadth-first search (BFS)**.

```python
from collections import deque      # a queue with fast removal at the front

def bfs(adj, s):
    dist   = {v: -1 for v in adj}  # -1 means unmarked
    parent = {v: None for v in adj}
    dist[s] = 0
    q = deque([s])
    while q:                       # while the queue is non-empty
        u = q.popleft()            # remove from the front
        for v in adj[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                parent[v] = u      # who led us to v
                q.append(v)        # add at the back
    return dist, parent
```

To write this from a blank page, remember one sentence: **mark the source, then repeatedly take the front vertex and mark-and-append each unmarked neighbor.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: trace the graph from `A`

| Step | Removed | Newly marked (distance) | Queue afterward (distance) | Why |
| --- | --- | --- | --- | --- |
| start | none | A (0) | A(0) | Zero edges reach the source |
| 1 | A | B (1), C (1) | B(1), C(1) | Neighbors of layer 0 |
| 2 | B | D (2) | C(1), D(2) | A and C are already marked |
| 3 | C | E (2) | D(2), E(2) | D is marked, so it is not added twice |
| 4 | D | F (3) | E(2), F(3) | Layer 3 starts behind layer 2 |
| 5 | E | none | F(3) | F is already marked |
| 6 | F | none | empty | Nothing new, so the loop stops |

Read the fourth column from top to bottom. The queue always holds one distance, or two consecutive ones with the smaller in front.

To recover a path, follow `parent` backward: `F → D → B → A`. Reversed, it is `A, B, D, F`. Each step back lowers `dist` by exactly 1, so the path has exactly `dist[F]` edges.

#### The correctness proof

**Deriving the invariant.** The goal is "`dist[v]` $= \delta(v)$ for all $v$." Weaken it to "all layers up to $d$ are done," then record what the queue must hold to continue.

**Invariant**, true at each test of `while q`:

1. **Correct marks:** every marked $v$ has `dist[v]` $= \delta(v)$.
2. **No loose ends:** every marked vertex is either still in the queue, or all its neighbors are marked.

And if the queue is non-empty, with $d$ = the distance of its front vertex:

3. **Queue shape:** the queue holds distance-$d$ vertices, followed by distance-$(d+1)$ vertices (possibly none).
4. **Complete through $d$:** every vertex with $\delta(v) \le d$ is marked.

**Initialization.** The queue is `[s]` and $d=0$. The mark on $s$ is correct, $s$ is in the queue, the shape holds, and $s$ is the only vertex at distance 0.

**Maintenance.** Remove the front vertex $u$, so `dist[u]` $= d = \delta(u)$. Look at each neighbor $v$ that is unmarked:

- $\delta(v) \ge d+1$, because everything at distance $\le d$ is already marked (item 4).
- $\delta(v) \le d+1$, by Fact 1.
- So $\delta(v) = d+1$, which is exactly the value the code writes. Item 1 survives.
- $v$ goes to the back with distance $d+1$. Item 3 survives.

After the `for` loop, all of $u$'s neighbors are marked, so item 2 survives.

**When a layer runs out.** Suppose $u$ was the last distance-$d$ vertex and the queue is still non-empty. The front distance becomes $d+1$, so item 4 now claims more. Take any $w$ with $\delta(w) = d+1$:

- Fact 2 gives an $x$ at distance $d$ with an edge to $w$.
- $x$ is marked (old item 4) and is no longer in the queue.
- So all neighbors of $x$ are marked (item 2), including $w$. ∎

**Termination.** Let $M$ = (number of unmarked vertices) + (queue length). Each iteration removes one vertex from the queue. Each append moves a vertex from "unmarked" to "queued," leaving $M$ unchanged. So $M$ drops by exactly 1 per iteration and can never be negative.

**Exit.** The queue is empty, so by item 2 every marked vertex has all neighbors marked. Since $s$ is marked, following any path from $s$ edge by edge shows every vertex on it is marked. So every reachable vertex is marked, and item 1 says its value is right. An unreachable vertex keeps $-1$, because the code marks only neighbors of marked vertices. ∎

#### Cost: count totals, not loop nesting

A first guess is "at most $V$ removals, each scanning at most $V$ neighbors, so $O(V^2)$." That bound is true but can be loose. Instead, add up the actual work:

| Work | How many times | Reason |
| --- | --- | --- |
| Set up `dist` and `parent` | $V$ entries each | One per vertex |
| Append and remove | at most $V$ each | A vertex is appended only when unmarked, and is then marked for good |
| Neighbor checks | at most $2E$ undirected, $E$ directed | Each adjacency list is scanned once, when its owner is removed |

Each item costs constant time, so the total is $O(V + E)$. In the worked example there are 6 removals and $2+3+4+3+2+2 = 16 = 2 \cdot 8$ neighbor checks.

**Assumptions behind "constant time":** the queue removes from the front in one step, and looking up a mark is one step. Numbering vertices $0$ to $V-1$ and using arrays guarantees the second. The dictionaries above are for readability and give constant time on average.

With an adjacency *matrix*, finding the neighbors of one vertex means scanning a row of length $V$, so the bound becomes $O(V^2)$.

#### Faded practice

> [!question] Finish the trace  
> Directed graph: `s: a, b` · `a: c` · `b: c, d` · `c: e` · `d: e` · `e: a`
>
| Removed | Newly marked | Queue afterward |
| --- | --- | --- |
| (start) | s(0) | s |
| s | a(1), b(1) | a, b |
| a | c(2) | b, c |
| b | ___ | ___ |
| ___ | ___ | ___ |
>
> Complete the table. Then give the `parent` path to `e` and the total number of neighbor checks.

> [!check]- Answer & Why
>
| Removed | Newly marked | Queue afterward |
| --- | --- | --- |
| b | d(2) | c, d |
| c | e(3) | d, e |
| d | none | e |
| e | none | empty |
>
> The path is `s, a, c, e`, with 3 edges. There are $2+1+2+1+1+1 = 8 = E$ checks. The edge `e → a` points back two layers, which Fact 1 allows. The mark on `a` stops it from being processed again.

> [!question] Fill the proof step  
> In the first graph, just after `C` is removed, the queue is `[D, E]`, so $d$ becomes 2. Explain why every distance-2 vertex `w` must already be marked: "`w` has an edge from some `x` at distance ___. That `x` is marked and no longer ___. Therefore ___."

> [!check]- Answer & Why  
> "...at distance **1** (Fact 2). That `x` is marked and no longer **in the queue**. Therefore **all of its neighbors, including `w`, are marked** (item 2)."
>
> Here `x` is `B` or `C`. The argument never needs to know which one found `w`.

#### Repair 1: "BFS finds the cheapest path when edges have costs"

In a **weighted** graph, each edge carries a number, and a path costs the sum of its numbers. Take these directed edges:

`A → B` costs 10 · `A → C` costs 1 · `C → B` costs 1

BFS reaches `B` directly, using 1 edge with cost 10. The route through `C` uses 2 edges with cost 2.

**What broke:** BFS counts edges and never reads the costs. Fact 1 says an edge adds 1 to the edge count, and it says nothing about an edge that adds 10 to a cost. BFS gives **fewest-edge** paths. These are also cheapest when all edges cost the same positive amount.

#### Repair 2: "BFS works without visited marks"

- **With a cycle:** on a single undirected edge `A–B`, removing `A` adds `B`, removing `B` adds `A`, and so on forever.
- **Without any cycle:** the program stops, but can do enormous work. Chain $k$ "diamonds," where each one splits into two routes that rejoin. There are $2^k$ routes to the final vertex, so it is appended $2^k$ times, although the graph has only $3k+1$ vertices and $4k$ edges.

**Timing matters too.** Mark a vertex when you **append** it. If you mark only on removal, both `B` and `C` can append `D` before `D` is ever removed, and the "each vertex enters once" argument fails.

---

### Exit Check (Production & Transfer)

> [!question] 1. Why must it be a queue?  
> Change `q.popleft()` to `q.pop()`, which removes the **newest** item. Use the graph `s: a, b` · `a: t` · `b: c` · `c: t` · `t:` (no neighbors). What is `dist[t]`, what should it be, and which part of the proof fails?

> [!check]- Answer & Why  
> `s` appends `a` then `b`. The newest is `b`, which marks `c` with 2. Then `c` is removed and marks `t` with **3**. The true value is **2**, by `s, a, t`.
>
> The queue-shape and completeness items (3 and 4) fail. The search goes to distance 2 while a distance-1 vertex, `a`, is still waiting. So an unmarked neighbor no longer has to be exactly one layer beyond everything finished. The mark then locks in the wrong value.

> [!question] 2. New situation: nearest station  
> A road map is an undirected graph of intersections. Several intersections have fire stations. For **every** intersection, find the fewest road segments to its **nearest** station in $O(V+E)$ total. What do you change, and why is the result still correct?

> [!check]- Answer & Why  
> **Change only the start:** set `dist` to 0 for every station and put all stations in the queue. Then run the same loop.
>
> **Why it works:** redefine $\delta(v)$ as the distance to the nearest station. At the start, the queue holds exactly layer 0, so the invariant is true. Facts 1 and 2 still hold by the same path arguments, so maintenance is unchanged. At exit, follow a path from any station to show every reachable vertex is marked.
>
> **Cost:** each vertex still enters the queue at most once, giving $O(V+E)$. Running a separate BFS from each of $k$ stations would cost $O(k(V+E))$.

**Ready to move on?** You should be able to write the code from memory, state all four invariant items, prove the unmarked-neighbor step, and explain the $O(V+E)$ count. If the proof step is shaky, return to Facts 1 and 2. If the cost count is shaky, return to adjacency lists and the degree sum.

---

### Retention Anchors

**Core primitives**

- **Layer $d$:** the vertices whose fewest-edge distance is $d$.
- **Frontier:** the queue of marked vertices whose neighbors are not yet processed.
- **Mark on append:** `dist[v] != -1`.

**Causal edges**

- First in, first out → layer $d$ finishes before layer $d+1$ is processed.
- Layers processed in order → an unmarked neighbor is exactly at distance $d+1$.
- Permanent marks → each vertex enters the queue at most once.
- Each vertex once and each adjacency list once → $O(V+E)$.

**Boundary conditions**

- "Shortest" means fewest edges, not least total weight.
- Unreachable vertices keep $-1$.
- Directed graphs: follow arrows only.
- $O(V+E)$ relies on adjacency lists; a matrix gives $O(V^2)$.
