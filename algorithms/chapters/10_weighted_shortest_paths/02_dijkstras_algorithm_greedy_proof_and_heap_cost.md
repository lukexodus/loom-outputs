## Dijkstra's algorithm: greedy proof and heap cost

### Advance Organizer

**Where we are.** Chapter 10 asks one question: given a graph whose edges carry weights, what is the cheapest route from one starting vertex $s$ to every other vertex? In the last unit you met *relaxation*: if you know an estimate $d[u]$ for how far $u$ is from $s$, and there is an edge $u \to v$ of weight $w$, you may lower the estimate of $v$ to $d[u] + w$ whenever that is smaller. You also met the **upper-bound invariant**: every estimate $d[v]$ is always at least the true distance $\delta(v)$ (the symbol $\delta(v)$ means "the real shortest-path weight from $s$ to $v$"), because an estimate only ever comes from a real path.

**What is missing.** Relaxation tells us *how* to improve an estimate, but not *in what order* to relax edges, and not *when an estimate is final*. Order matters for cost: a careless order may relax the same edge many times.

**Prerequisites in one line each.**

- *Weighted paths and relaxation (ch10.it01):* relaxing edge $u \to v$ sets $d[v] \leftarrow \min(d[v],\ d[u] + w(u,v))$, and estimates never drop below true distances.
- *When greedy is valid (ch08.it03):* a greedy algorithm is correct when a locally safe choice exists (greedy-choice property) and the rest of the problem is a smaller instance of the same kind (optimal substructure).
- *Binary heaps (ch06.it03):* a heap keeps the minimum at the top, and insert and remove-minimum each cost $O(\log n)$ for $n$ stored items.

**The problem this unit solves.** We introduce three ideas:

1. **Settle the closest unsettled vertex**: always finalize the vertex with the smallest current estimate.
2. **The invariant**: a settled vertex's estimate equals its true distance, *provided no edge weight is negative*.
3. **The cost**: $O((V+E)\log V)$ with a binary heap.

Throughout, $V$ is the number of vertices and $E$ the number of edges.

---

> [!question] Entry Prediction  
> Take a graph with three vertices $s, a, b$ and edges $s \to a$ of weight $2$, $s \to b$ of weight $5$, and $a \to b$ of weight $1$. Start with $d[s]=0$ and $d[a]=d[b]=\infty$.
>
> You relax the edges out of $s$. Now $d[a]=2$ and $d[b]=5$. Of the two unfinished vertices, which would you declare "final" first, and what single fact about edge weights would make you confident that nothing discovered later could improve it?
>
> Commit to an answer before opening the check.
>
> > [!check]- Answer & Why  
> > Declare $a$ final first, since $d[a]=2$ is the smallest estimate. The confidence comes from this: any other route to $a$ must leave $s$ through some other first edge, and the only other edge, $s \to b$, already costs $5 > 2$ before it could go anywhere further. If every weight is non-negative, extending a path can never make it cheaper, so no alternative can beat $2$. Afterwards, relaxing $a \to b$ gives $2 + 1 = 3 < 5$, so $b$'s estimate *does* drop from $5$ to $3$. That shows $b$'s first estimate was not final, which matters later.

---

### Concrete-to-Abstract Model

#### Step 1: A concrete trace

Use a slightly larger graph. Vertices: $s, a, b, c$. Directed edges:

| Edge | Weight |
| --- | --- |
| $s \to a$ | 4 |
| $s \to b$ | 1 |
| $b \to a$ | 2 |
| $a \to c$ | 1 |
| $b \to c$ | 6 |

We keep two groups of vertices: **settled** (final, never touched again) and **unsettled** (estimate may still change). The rule is: *pick the unsettled vertex with the smallest estimate, settle it, then relax every edge leaving it.*

| Round | Settle | Relax | $d[s]$ | $d[a]$ | $d[b]$ | $d[c]$ |
| --- | --- | --- | --- | --- | --- | --- |
| start | – | – | 0 | $\infty$ | $\infty$ | $\infty$ |
| 1 | $s$ | $s\to a$: 4, $s\to b$: 1 | **0** | 4 | 1 | $\infty$ |
| 2 | $b$ (smallest: 1) | $b\to a$: $1+2=3<4$ ✔ improves; $b\to c$: $1+6=7$ | 0 | 3 | **1** | 7 |
| 3 | $a$ (smallest: 3) | $a\to c$: $3+1=4<7$ ✔ improves | 0 | **3** | 1 | 4 |
| 4 | $c$ | no outgoing edges | 0 | 3 | 1 | **4** |

Notice what happened to $a$: its first estimate was $4$ (round 1), and it dropped to $3$ (round 2). Likewise $c$ went $\infty \to 7 \to 4$. Estimates change *before* a vertex is settled; once settled, they never change.

#### Step 2: The structure

```mermaid
flowchart LR
  subgraph S["Settled set S (estimates final)"]
    s0["s: 0"]
    b1["b: 1"]
  end
  subgraph U["Unsettled (estimates are upper bounds)"]
    a3["a: 3"]
    c7["c: 7"]
  end
  s0 -->|"4"| a3
  b1 -->|"2"| a3
  b1 -->|"6"| c7
  a3 -. "next to settle: smallest estimate" .-> c7
```

The picture shows the moment after round 2. Edges cross from the settled region into the unsettled region, and the vertex we settle next is the unsettled one with the smallest estimate (here $a$, estimate $3$).

#### Step 3: The invariant

> **Invariant.** At the start of every round, for every settled vertex $v$: $d[v] = \delta(v)$.

Written as a loop-invariant proof (you have seen this shape before: initialization, maintenance, then use at exit).

**Initialization.** Before round 1 the settled set is empty, so the claim holds for every element of the empty set (vacuously true).

**Maintenance.** Suppose the invariant holds, and the algorithm now settles $u$, the unsettled vertex with the smallest $d$. We must show $d[u] = \delta(u)$.

*Setup.* Because estimates are always upper bounds, $d[u] \ge \delta(u)$. Suppose for contradiction that $d[u] > \delta(u)$. Then a true shortest path $P$ from $s$ to $u$ exists with weight $\delta(u) < d[u]$.

*Find the crossing edge.* $P$ starts at $s$ (settled) and ends at $u$ (unsettled). Let $x \to y$ be the **first edge on $P$ that leaves the settled set**, so $x$ is settled and $y$ is not. (It may be that $y = u$.)

*Why $d[y]$ is correct.* When $x$ was settled, we relaxed the edge $x \to y$. By the invariant, $d[x] = \delta(x)$. The part of $P$ up to $y$ is itself a shortest path (a piece of a shortest path is shortest: otherwise swap in a cheaper piece and $P$ would not be shortest). So

$$
d[y] \le d[x] + w(x,y) = \delta(x) + w(x,y) = \delta(y).
$$

Combined with $d[y] \ge \delta(y)$, we get $d[y] = \delta(y)$.

*Where non-negativity is used.* The rest of $P$ goes from $y$ on to $u$. **Because every weight is $\ge 0$, that remaining stretch adds a non-negative amount**, so

$$
\delta(y) \le \delta(u).
$$

*Contradiction.* Chain these:

$$
d[y] = \delta(y) \le \delta(u) < d[u].
$$

But $y$ is unsettled and the algorithm chose $u$ because $d[u]$ was the *smallest* unsettled estimate, so $d[u] \le d[y]$. We now have $d[y] < d[u] \le d[y]$, an impossibility. So $d[u] = \delta(u)$. ∎

**Exit.** When all vertices are settled, the invariant says every $d[v] = \delta(v)$, which is the postcondition (for unreachable vertices, both are $\infty$).

#### Step 4: Connecting to greedy validity

The spiral link to ch08.it03 is direct:

- **Greedy-choice property:** settling the minimum-estimate vertex is safe, because the proof above shows its estimate is already true.
- **Optimal substructure:** once $u$ is settled, the remaining task (distances to the unsettled vertices, using $u$ as an additional known-final source of edges) is the same kind of problem on a smaller unsettled set.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: writing the algorithm from a blank page

*Goal.* Build the program from three requirements: (1) always find the smallest unsettled estimate quickly; (2) relax out of each vertex once; (3) estimates can drop, so the structure holding them must tolerate changes.

*Reasoning for the data structure.* Requirement (1) asks for "find and remove the minimum", which is what a heap does in $O(\log n)$. Requirement (3) is a wrinkle: when $d[v]$ drops, the heap's stored value for $v$ is stale. The simplest fix (the one we adopt, stated as a default) is **lazy deletion**: push a *new* pair $(\text{new estimate}, v)$ instead of editing the old one, and when popping, skip any pair whose vertex is already settled.

```plaintext
dijkstra(graph, s):
    for each vertex v: d[v] = infinity
    d[s] = 0
    settled = empty set
    heap = [(0, s)]                      # pairs (estimate, vertex)
    while heap is not empty:
        (est, u) = remove_min(heap)
        if u in settled: continue        # stale entry, skip
        add u to settled                 # u's estimate is now final
        for each edge (u, v, w) leaving u:
            if d[u] + w < d[v]:          # relaxation
                d[v] = d[u] + w
                insert (d[v], v) into heap
    return d
```

*Annotated check on the trace* (graph from Step 1):

- Pop $(0,s)$: settle $s$. Insert $(4,a)$ and $(1,b)$.
- Pop $(1,b)$: settle $b$. Relax $b\to a$: $3 < 4$, insert $(3,a)$. Relax $b \to c$: insert $(7,c)$.
- Pop $(3,a)$: settle $a$. Relax $a\to c$: $4<7$, insert $(4,c)$.
- Pop $(4,a)$: **stale**, $a$ already settled, skip. This is why the `continue` exists.
- Pop $(4,c)$: settle $c$. Pop $(7,c)$: stale, skip. Heap empty.

#### Cost derivation

Count how many times each operation can run.

- **Inserts.** An insert happens only after a successful relaxation, and each edge relaxes at most once (we relax edges out of $u$ only when $u$ is settled, which happens once per vertex). So the heap receives at most $E$ inserts, plus the one initial insert: at most $E + 1$ items.
- **Removals.** Every inserted item is removed at most once, so at most $E + 1$ removals.
- **Cost per heap operation.** A heap with at most $E+1$ items costs $O(\log (E+1))$ per operation. Since a graph without repeated edges has $E \le V^2$, we get $\log E \le \log V^2 = 2\log V$, which is $O(\log V)$ (log laws: the 2 is a constant factor).
- **Other work.** Scanning the edge lists of all settled vertices touches each edge once: $O(E)$. Marking each vertex settled: $O(V)$.

Total:

$$
O\big((E+1)\log V\big) + O(E) + O(V) = O\big((V+E)\log V\big).
$$

(The $V$ term covers the case $E < V$, where the algorithm still sets up and visits every vertex.)

#### Faded step 1

> [!question] Run it  
> Graph: $s \to a$ (3), $s \to b$ (1), $b \to a$ (1), $a \to c$ (2), $b \to c$ (7). Start at $s$. Fill in the order in which vertices are settled and the final $d$ values. Work it with the table method from Step 1.
>
> > [!check]- Answer & Why  
> > Order settled: $s$ (0), $b$ (1), $a$ (2), $c$ (4).
> >
> > - Settle $s$: $d[a]=3$, $d[b]=1$.
> > - Settle $b$ (smallest, 1): $b \to a$ gives $1+1=2<3$, so $d[a]=2$; $b\to c$ gives $8$, so $d[c]=8$.
> > - Settle $a$ (2): $a \to c$ gives $2+2=4<8$, so $d[c]=4$.
> > - Settle $c$: nothing leaves it.
> >
> > Final: $d[s]=0,\ d[b]=1,\ d[a]=2,\ d[c]=4$. Both $a$ and $c$ improved after their first estimate, which is the point of the next misconception.

#### Faded step 2

> [!question] Mark where non-negativity is used  
> In the maintenance proof, one inequality in the chain $d[y] = \delta(y) \le \delta(u) < d[u]$ needs non-negative weights. Which one, and what is the exact sentence of reasoning behind it?
>
> > [!check]- Answer & Why  
> > The middle one, $\delta(y) \le \delta(u)$. It says the true distance to $y$ cannot exceed the true distance to $u$ even though $y$ lies *earlier* on a shortest path to $u$. That is true only if the path stretch from $y$ onward to $u$ has non-negative total weight. With a negative edge in that stretch, $\delta(u)$ could be *smaller* than $\delta(y)$, the chain breaks, and no contradiction follows.

#### Misconception repair 1: "A vertex's estimate is final once first assigned"

**Refuted by the traces above.** In the first graph, $a$ received estimate $4$ in round 1 and $3$ in round 2; $c$ went $\infty \to 7 \to 4$. A first estimate is only an upper bound from *some* path found so far. The estimate becomes final at one moment only: **when the vertex is settled** (popped from the heap as the smallest unsettled estimate). That is why the code needs the stale-entry check.

#### Misconception repair 2: "Add a large constant to every weight to remove negatives"

[Inference] Many learners expect this to be a harmless fix. It is not, and a small counterexample shows why. Take edges $s \to t$ of weight $3$, and the two-step route $s \to m$ of weight $5$, $m \to t$ of weight $-4$.

| Route | Original weight |
| --- | --- |
| $s \to t$ | $3$ |
| $s \to m \to t$ | $5 + (-4) = 1$ |

The true shortest path is the two-edge route (weight $1$). Add $4$ to every weight: the direct edge becomes $7$; the two-edge route becomes $9 + 0 = 9$. Now the one-edge route looks cheaper. **Paths with more edges receive the constant more times**, so the shift penalizes long paths unfairly and changes which path is shortest. The answer changes.

#### Building a negative-edge counterexample to Dijkstra itself

Use the same graph (original weights). Run Dijkstra from $s$:

- Settle $s$: $d[t]=3$, $d[m]=5$.
- Smallest unsettled is $t$ (3). **Settle $t$ with $d[t]=3$.**
- Settle $m$ (5), relax $m \to t$: $5 - 4 = 1 < 3$. But $t$ is already settled and was declared final.

The algorithm reports $3$ when the truth is $1$. The invariant failed exactly where the proof said it would: the remainder of the path beyond the crossing vertex ($m$) *decreased* the cost.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words, explain why Dijkstra's algorithm is allowed to finalize the *minimum-estimate* vertex immediately, and name the exact property of the graph that this depends on. Then state the cost bound and say in one sentence where each of the two factors ($V+E$ and $\log V$) comes from.
>
> > [!check]- Answer & Why  
> > Any other route to the minimum-estimate vertex $u$ must pass through some unsettled vertex $y$ whose estimate is at least $d[u]$ and whose true distance already equals that estimate. Continuing from $y$ to $u$ can only add weight if all edges are non-negative, so no other route can be cheaper than $d[u]$. The dependency is **non-negative edge weights**. Cost: $O((V+E)\log V)$. The factor $V+E$ counts how many heap operations and edge scans occur (at most one insert per edge, one setup per vertex), and the $\log V$ is the cost of each binary-heap operation, since a heap with up to $E \le V^2$ items has height $O(\log V)$.

> [!question] Transfer  
> A map has cities as vertices and roads as edges, but each road weight is a *toll discount* that may be negative (a road that pays you a rebate). A colleague proposes: "Find the most negative weight $-M$, add $M$ to every edge, run Dijkstra, then subtract $M$ times the number of edges on the returned path from the answer." Build a three-vertex counterexample showing this fails, and say which earlier misconception it repeats.
>
> > [!check]- Answer & Why  
> > Use the graph from the repair section: $s\to t$ (3), $s\to m$ (5), $m \to t$ (−4). Here $M = 4$. Shifted weights: $7$, $9$, $0$. Dijkstra on the shifted graph returns the direct edge $s \to t$ (weight $7$ beats $9+0=9$), which after un-shifting is $7 - 4 = 3$. The true shortest is $s \to m \to t$ with weight $1$. The method fails because paths with more edges absorb the constant more times, so the shift changes the *ranking* of paths, not just their totals. It repeats Misconception 2, "add a large constant to remove negatives". Correcting for the edge count of the returned path afterwards cannot recover a path that was never returned.

---

### Retention Anchors

**Core primitives**

- *Estimate* $d[v]$: best-known path weight so far, always $\ge \delta(v)$.
- *Settled set*: vertices whose estimates are final. Grows by one per round.
- *Relaxation*: $d[v] \leftarrow \min(d[v],\ d[u]+w(u,v))$.
- *Rule*: settle the unsettled vertex with the smallest estimate, then relax its outgoing edges.

**Causal edges**

- Minimum-estimate choice $+$ non-negative weights $\Rightarrow$ no hidden cheaper route $\Rightarrow$ settled estimate equals $\delta$ (greedy-choice property).
- Each vertex settles once, each edge relaxes once $\Rightarrow$ at most $E+1$ heap inserts $\Rightarrow$ $O((V+E)\log V)$ with a binary heap, using $\log E \le 2\log V$.
- Stale heap entries exist because decreases are pushed as new pairs; the settled check discards them.

**Boundary conditions**

- A negative edge breaks the step $\delta(y) \le \delta(u)$, and so breaks the invariant; the three-vertex $s, t, m$ graph is the minimal witness to remember.
- Adding a constant to all weights changes which path wins, because paths differ in edge count.
- A first estimate is only an upper bound; it is final only at settling time.
- Next unit (ch10.it03): when negative edges are present, a different strategy is needed.
