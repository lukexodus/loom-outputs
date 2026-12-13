## Bellman-Ford: dynamic programming over path length

### Advance Organizer

**Where this sits.** Dijkstra's rule from earlier in this chapter is to settle the closest unsettled vertex and never revisit it. It only works when no edge weight is negative. Negative weights are common in practice (refunds, discounts, energy recovered while braking). This unit builds an algorithm that stays correct with negative weights and also *tells you* when no shortest route exists.

**Three refreshers.**

- *Relaxation (ch10.it01):* if the estimate for $u$ plus the edge weight $w(u,v)$ beats the estimate for $v$, lower $v$'s estimate. An estimate never drops below what a real route costs.
- *Proving a DP correct (ch09.it03):* show that the parts of a best answer are best answers to smaller subproblems, then induct over the order the subproblems are filled.
- *Tabulation (ch09.it01):* fill a table in dependency order. Cost is the number of entries times the work per entry.

**Three new ideas.**

1. A new subproblem: the cheapest route using *at most $k$ edges*.
2. A cap: a shortest simple path has at most $V-1$ edges, so $k$ never needs to exceed $V-1$.
3. Negative-cycle detection, at total cost $O(VE)$.

**Vocabulary and defaults.**

- A *walk* is a route that follows edges and may revisit vertices. A *simple path* never revisits a vertex.
- A *negative cycle* is a cycle whose edge weights sum to less than 0.
- A vertex is *reachable* if some walk from the source $S$ gets there.
- $\delta(v)$ is the true shortest distance from $S$ to $v$, when one exists.
- Graphs are directed, with vertices numbered $0,\dots,V-1$ and integer weights that may be negative.
- When every vertex is reachable, $E \ge V-1$. Costs like $V(V+E)$ then simplify to $O(VE)$.

> [!question] Entry Prediction  
> Take edges $S\to A$ (weight 4), $S\to B$ (weight 5), and $B\to A$ (weight $-3$).
>
> (a) What is the cheapest route from $S$ to $A$, and how many edges does it use?
>
> (b) Now add one more edge, $A\to B$ with weight 1. What is the cheapest route from $S$ to $A$ now? Commit to an answer before opening the check.

> [!check]- Answer & Why  
> (a) The cheapest route is $S\to B\to A$ with weight $5 + (-3) = 2$, which uses **2 edges**. The one-edge route costs 4. With negative weights, a longer route can be cheaper, so "fewest edges" and "lowest cost" are different questions.
>
> (b) **There is no cheapest route.** The cycle $B\to A\to B$ has weight $-3 + 1 = -2$. Each extra lap lowers the total by 2: $2, 0, -2, -4, \dots$ with no floor. A "minimum" needs a smallest value, and none exists here. So an algorithm for negative weights must either find true distances or detect this situation.

### Concrete-to-Abstract Model

**Concrete: more edges can mean less cost.** Use this graph with source $S$.

```mermaid
graph LR
    S((S)) -->|2| A((A))
    S -->|6| B((B))
    S -->|8| C((C))
    A -->|3| B
    B -->|-4| C
    C -->|2| T((T))
```

Every route from $S$ to $T$:

| Route | Edges | Total weight |
| --- | --- | --- |
| $S\to C\to T$ | 2 | $8+2 = 10$ |
| $S\to B\to C\to T$ | 3 | $6-4+2 = 4$ |
| $S\to A\to B\to C\to T$ | 4 | $2+3-4+2 = 3$ |

If we allow at most 1, 2, 3, 4 edges, the best cost to $T$ is $\infty$ (no route), 10, 4, 3. Each extra edge we allow opens a cheaper route. So instead of asking directly for the cheapest route, ask for the cheapest route *within an edge budget $k$* and grow $k$ one step at a time. The budget becomes the order in which the DP table is filled.

**Representational: one table row per budget.** Define

$$
D_k(v) = \text{minimum weight of a walk from } S \text{ to } v \text{ using at most } k \text{ edges}
$$

with $D_k(v)=\infty$ if no such walk exists. Rows 0 and 1:

| $k$ | $S$ | $A$ | $B$ | $C$ | $T$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | ∞ | ∞ | ∞ | ∞ |
| 1 | 0 | 2 | 6 | 8 | ∞ |

Row 0 holds because zero edges only gets you to $S$. Row 1 is the weight of each edge leaving $S$.

Notice that $D_k(v)$ always exists, even with a negative cycle. Only finitely many walks have at most $k$ edges, so a smallest one exists. Trouble only appears when we ask for the best walk with *no* edge limit.

**Abstract: the recurrence.**

$$
D_0(S)=0,\qquad D_0(v)=\infty\ \ (v\neq S)
$$

$$
D_k(v)=\min\Big(D_{k-1}(v),\ \min_{(u,v)\in E}\big[D_{k-1}(u)+w(u,v)\big]\Big)
$$

*Why it is correct (cut-and-paste, from ch09.it03).* Take a best walk $P$ to $v$ with at most $k$ edges.

- If $P$ has at most $k-1$ edges, its weight is $D_{k-1}(v)$, the first term.
- Otherwise $P$ has exactly $k$ edges. Let its last edge be $(u,v)$ and let $Q$ be the part before it. If a cheaper walk $Q'$ to $u$ with at most $k-1$ edges existed, then $Q'$ followed by $(u,v)$ would beat $P$, a contradiction. So $Q$ costs exactly $D_{k-1}(u)$.
- Conversely, every term in the formula is the weight of a real walk with at most $k$ edges, so $D_k(v)$ cannot be larger than any of them.

By induction on $k$, every row is correct. Each row reads only the previous row.

**The cap: a shortest simple path has at most $V-1$ edges.** A simple path visits each vertex at most once, so it has at most $V$ vertices. A path with $m$ vertices has $m-1$ edges, so it has at most $V-1$ edges.

Now suppose no negative cycle is reachable from $S$. Take any walk to $v$ that repeats a vertex. The stretch between the two visits is a cycle. Its weight is $\ge 0$, so cutting it out never raises the total, and it removes at least one edge. The edge count is a positive integer that strictly decreases, so by well-ordering this stops, at a simple path. Hence some cheapest walk to $v$ has at most $V-1$ edges, and

$$
\delta(v) = D_{V-1}(v).
$$

**The code.** One array `d` replaces the whole table. A *pass* relaxes every edge once, in any fixed order.

```python
def bellman_ford(V, edges, s):
    INF = float("inf")
    d = [INF] * V
    d[s] = 0
    for _ in range(V - 1):            # passes 1 .. V-1
        for (u, v, w) in edges:
            if d[u] + w < d[v]:       # relaxation
                d[v] = d[u] + w
    for (u, v, w) in edges:           # pass V: check only
        if d[u] + w < d[v]:
            return None               # reachable negative cycle
    return d
```

**Why pass $k$ realizes row $k$.** Three facts hold throughout:

- (F1) Each finite `d[v]` is the weight of an actual walk from $S$ to $v$. Relaxing $(u,v)$ extends the walk behind `d[u]` by one edge. This is the upper-bound invariant from ch10.it01.
- (F2) `d[v]` never increases.
- (F3) After pass $k$, `d[v]` $\le D_k(v)$ for every $v$.

*Proof of F3 by induction on $k$.* For $k=0$ it is the initialization. Assume it holds after pass $k-1$, and take any $v$.

- If $D_k(v) = D_{k-1}(v)$, then by the hypothesis and F2, `d[v]` $\le D_{k-1}(v) = D_k(v)$.
- Otherwise $D_k(v) = D_{k-1}(u)+w(u,v)$ for some edge $(u,v)$. Pass $k$ relaxes that edge. At that moment `d[u]` $\le D_{k-1}(u)$ by the hypothesis and F2. So afterward `d[v]` $\le$ `d[u]` $+\,w \le D_k(v)$, and F2 keeps it there.

*Conclusion (no reachable negative cycle).* After pass $V-1$, F1 gives `d[v]` $\ge \delta(v)$ and F3 gives `d[v]` $\le D_{V-1}(v) = \delta(v)$. So `d[v]` $=\delta(v)$.

**Why an improvement in pass $V$ certifies a negative cycle.** Suppose no reachable negative cycle exists. After pass $V-1$, `d` equals $\delta$.

- For an edge $(u,v)$ with $u$ reachable, "walk to $u$, then this edge" is a walk to $v$. So $\delta(v) \le \delta(u)+w(u,v)$, and the relaxation test fails.
- If $u$ is unreachable, `d[u]` is $\infty$ by F1, and the test fails.

So pass $V$ changes nothing. Taking the contrapositive: **any improvement in pass $V$ proves a reachable negative cycle exists.**

The reverse also holds. Suppose pass $V$ changes nothing. Then every edge $(u,v)$ with finite `d[u]` satisfies `d[v]` $\le$ `d[u]` $+\,w$. Sum this over the edges of any reachable cycle $v_0\to v_1\to\dots\to v_0$. Every `d` term appears once on each side and cancels, leaving $0 \le$ (cycle weight). So no reachable cycle is negative.

**Cost.** There are $V-1$ passes plus one check pass, each doing $E$ constant-time relaxations. The total is $O(VE)$.

The same figure comes from the DP table. There are $V$ rows, and filling a row costs about $V+E$ (one "stay" term per vertex plus one term per edge). So the total is $O(V(V+E)) = O(VE)$ when every vertex is reachable. The price of allowing negative weights is the gap from Dijkstra's $O((V+E)\log V)$ to $O(VE)$.

### Worked -> Faded Practice + Misconception Repair

**Worked example: computing row 2 from row 1.** Row 1 is $S{=}0,\ A{=}2,\ B{=}6,\ C{=}8,\ T{=}\infty$.

1. **$D_2(B)$.** Option "stay" is $D_1(B)=6$. Incoming edge $S\to B$ gives $0+6=6$. Incoming edge $A\to B$ gives $D_1(A)+3 = 5$. The minimum is **5**. The new walk $S\to A\to B$ is only possible because $A$ was reachable with one edge.
2. **$D_2(C)$.** "Stay" is 8. $S\to C$ gives 8. $B\to C$ gives $D_1(B)+(-4) = 6-4 = 2$. The minimum is **2**. The formula uses *row 1's* $B=6$, not the new 5. That is why the even cheaper $5-4=1$ cannot appear until row 3.
3. **$D_2(T)$.** "Stay" is $\infty$. $C\to T$ gives $D_1(C)+2 = 10$. The result is **10**.
4. **$D_2(A)$ and $D_2(S)$.** They stay at 2 and 0, since no incoming edge improves them.

| $k$ | $S$ | $A$ | $B$ | $C$ | $T$ |
| --- | --- | --- | --- | --- | --- |
| 2 | 0 | 2 | 5 | 2 | 10 |

> [!question] Faded Step  
> Using row 2 above, compute row 3 for $B$, $C$ and $T$. Then compute $D_4(T)$ and say what you expect for $D_5(T)$ and why. Write the candidates for each cell, as in the worked example.

> [!check]- Answer & Why
>
> - $D_3(B) = \min(5,\ D_2(A)+3 = 5,\ D_2(S)+6 = 6) = \mathbf{5}$.
> - $D_3(C) = \min(2,\ D_2(B)-4 = 1,\ D_2(S)+8 = 8) = \mathbf{1}$. It uses row 2's $B=5$, the improvement found one row earlier.
> - $D_3(T) = \min(10,\ D_2(C)+2 = 4) = \mathbf{4}$.
> - $D_4(T) = \min(4,\ D_3(C)+2 = 3) = \mathbf{3}$.
>
> $D_5(T)$ should stay **3**. The improvement moves along the route one edge per row ($B$ improves, then $C$, then $T$). The best route to $T$ has $4 = V-1$ edges, and there is no negative cycle, so row $V-1=4$ is already final. Rows 3 and 4 are the last rows in which anything changes, and that matches the cap.

**Misconception 1: "Shortest paths always exist when edges may be negative."** False. A negative edge alone is harmless (Entry Prediction part (a) had one and was fine). What destroys the answer is a *negative cycle reachable from $S$*. Then every walk can be beaten by one more lap, and no minimum exists (part (b)). The table rows $D_k$ still exist for every $k$, but they keep falling forever as $k$ grows. A negative cycle that $S$ cannot reach is harmless, because no walk from $S$ ever uses it.

This is also where Dijkstra breaks. On the part (a) graph it settles $A$ at 4 as "closest", but the true distance is 2.

**Misconception 2: "Relaxing each edge once is enough."** False. One pass guarantees only row 1 quality (F3 with $k=1$). Whether it does better depends on the edge order. Run the code on our graph with edges listed in the order $C\to T,\ B\to C,\ A\to B,\ S\to A,\ S\to B,\ S\to C$, which is worst-case for this graph:

| After pass | $A$ | $B$ | $C$ | $T$ |
| --- | --- | --- | --- | --- |
| 0 | ∞ | ∞ | ∞ | ∞ |
| 1 | 2 | 6 | 8 | ∞ |
| 2 | 2 | 5 | 2 | 10 |
| 3 | 2 | 5 | 1 | 4 |
| 4 | 2 | 5 | 1 | 3 |
| 5 (check) | 2 | 5 | 1 | 3 |

Each pass reproduces exactly one DP row, because each edge is relaxed *before* its tail improves. Only pass 4 finishes the job. A lucky order ($S\to A,\ A\to B,\ B\to C,\ C\to T$ first) would finish in one pass, but no algorithm can count on being lucky. The check pass 5 changes nothing, which certifies "no reachable negative cycle".

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> (a) **Causal explanation.** In your own words, explain why pass $V$ can only improve something if a reachable negative cycle exists. Name the two facts you rely on.
>
> (b) **Novel application.** A currency market has direct trades with exchange rates $\text{USD}\to\text{EUR}=0.9$, $\text{EUR}\to\text{GBP}=0.9$, $\text{GBP}\to\text{USD}=1.3$. Start with 1 USD and go around the loop once, and you hold $0.9\times0.9\times1.3 = 1.053$ USD (a profit). Describe how to use Bellman-Ford to detect such a profit loop. In particular, what edge weight should each trade get, and why must it make products into sums?

> [!check]- Answer & Why  
> (a) Two facts do the work. First, if no reachable negative cycle exists, some cheapest walk to each vertex is a simple path with at most $V-1$ edges. Cycles can be cut out without raising the cost, so $D_{V-1}(v) = \delta(v)$. Second, after pass $V-1$, `d[v]` is squeezed between two bounds. It is never below $\delta(v)$, since it is the weight of a real walk. It is at most $D_{V-1}(v) = \delta(v)$, since pass $k$ realizes row $k$. So `d` equals the true distances, and for any edge, "reach $u$ then take the edge" is itself a walk, so $\delta(v)\le\delta(u)+w$. Then no edge can improve anything. Hence an improvement in pass $V$ means the premise (no reachable negative cycle) is false.
>
> (b) Make each trade $u\to v$ an edge with weight $-\log(\text{rate})$. Trading around a loop multiplies the rates. By the log laws, $\log(r_1 r_2 r_3) = \log r_1 + \log r_2 + \log r_3$, so the *sum* of the weights is $-\log(\text{total multiplier})$. A profit loop has multiplier $>1$, so its $\log$ is positive and its weight sum is negative. Here, using natural logs, the sum is $-\ln(1.053)\approx -0.05 < 0$.
>
> Bellman-Ford works with sums of weights (relaxation adds), so the log turns "maximize a product" into "minimize a sum". Run it from any currency in a market where every currency can be traded into every other. Then every cycle is reachable from the start, and an improvement in pass $V$ certifies an arbitrage loop. The cost is $O(VE)$.

### Retention Anchors

**Core primitives.**

- $D_k(v)$ is the cheapest walk to $v$ using at most $k$ edges. It always exists.
- Recurrence: $D_k(v)=\min\big(D_{k-1}(v),\ \min_{(u,v)}[D_{k-1}(u)+w(u,v)]\big)$, with $D_0(S)=0$ and $D_0(v)=\infty$ otherwise.
- Code invariant: every finite `d[v]` is a real walk's weight, `d[v]` never increases, and after pass $k$, `d[v]` $\le D_k(v)$.

**Causal edges.**

- The last edge splits a walk into "best walk to $u$ with fewer edges" plus one edge, which gives the recurrence (cut-and-paste).
- No reachable negative cycle means cycles can be cut out, so shortest simple paths of at most $V-1$ edges suffice, so $V-1$ passes suffice.
- Real walk weights bound `d` from below and the induction bounds it from above, so `d` equals $\delta$ after pass $V-1$.
- A stable `d` means every edge satisfies $d[v]\le d[u]+w$, and summing that around a cycle forces weight $\ge 0$. So pass $V$ changes something exactly when a reachable negative cycle exists.
- Cost is $V$ passes times $E$ edges, giving $O(VE)$.

**Boundary conditions.**

- A negative cycle unreachable from $S$ is harmless. A reachable one makes $\delta$ undefined.
- An undirected edge of negative weight is two directed edges forming a negative 2-cycle, so Bellman-Ford does not apply to it.
- With all weights non-negative, Dijkstra is faster. Bellman-Ford's price is $O(VE)$ versus $O((V+E)\log V)$.
- One pass is not enough in general. Only $V-1$ passes are guaranteed.

**Blank-page recipe.**

1. Define the subproblem as "cheapest walk with at most $k$ edges".
2. Write the recurrence by cases on the last edge, with base row 0.
3. Cap $k$ at $V-1$ using the cycle-removal argument.
4. Code the in-place passes plus one check pass.
5. Prove the pass invariant by induction on $k$, and prove the check by contrapositive.

**Next Steps.**

- Re-derive the pass-$k$ induction and the cycle-sum argument without looking.
- Next chapter: Randomized Algorithms, where cost is measured over the algorithm's own random choices.

**Related Topics.**

- Dijkstra's settle rule, which requires non-negative weights.
- Proving a DP correct (ch09.it03).
- Weighted paths and relaxation (ch10.it01).
