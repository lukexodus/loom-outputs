## Weighted paths and relaxation

### Advance Organizer

**Where this fits.** In the breadth-first search unit you found routes with the fewest edges. That treats every edge as costing the same, one step. Real networks rarely work that way. Roads take different times, flights cost different amounts, and network links have different delays. This chapter asks for the *cheapest* route, not the *shortest-looking* one.

**What this unit does.** It introduces three ideas and no full algorithm yet:

1. **Path weight and shortest-path distance** say what "cheapest" means.
2. **Relaxation** is the one small move for improving a guess.
3. **The upper-bound invariant** says our guesses can never be too optimistic. You will prove it by induction.

**Two prerequisites, in one sentence each.**

- *BFS layers:* BFS labels each vertex with its layer number, the fewest edges from the start, because every edge counts as exactly 1.
- *Inequality chains:* if $a \le b$ and $b \le c$ then $a \le c$, and adding the same number to both sides of an inequality keeps its direction.

We need the first because we are about to see that "fewest edges" stops being the right measure once edges differ in cost. We need the second because the correctness proof is a chain of inequalities.

**Defaults for this unit.** Graphs are finite and directed, and each edge has a non-negative number called its *weight*. There is one fixed starting vertex, called the **source** $s$.

> [!question] Entry Prediction  
> Roads are one-way, and the numbers are driving hours: S→A is 2, S→B is 7, A→B is 3, A→C is 8, B→C is 1.
>
> Before reading on, commit to a guess. Which route from S to C do you expect to be quickest, and does it have the fewest roads?

> [!check]- Answer & Why  
> The quickest route is S→A→B→C at 2 + 3 + 1 = **6 hours**, and it uses **three** roads. The two-road routes cost 10 (S→A→C) and 8 (S→B→C). If you guessed a two-road route, that is the exact trap this unit is built around: the number of roads and the total hours are different quantities.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Here is the road map from the prediction.

```mermaid
graph LR
  S((S)) -->|2| A((A))
  S -->|7| B((B))
  A -->|3| B
  A -->|8| C((C))
  B -->|1| C
```

#### Step 2: Representational table

Listing every route from S to C:

| Route | Edges used | Total weight |
| --- | --- | --- |
| S→A→C | 2 | 2 + 8 = 10 |
| S→B→C | 2 | 7 + 1 = 8 |
| S→A→B→C | 3 | 2 + 3 + 1 = 6 |

The route with the fewest edges is not the route with the smallest total.

#### Step 3: Abstract definitions

The **weight of a path** $P$ is the sum of the weights of its edges:

$$
w(P) = \sum_{e \in P} w(e)
$$

The **shortest-path distance** from $s$ to $v$, written $\delta(s,v)$, is the smallest $w(P)$ over all paths from $s$ to $v$. If no path exists, we set $\delta(s,v) = \infty$. With non-negative weights a smallest value exists, and we take that for granted here.

From the table, $\delta(S,C) = 6$. The other distances are $\delta(S,S) = 0$, $\delta(S,A) = 2$ and $\delta(S,B) = \min(7,\ 2+3) = 5$.

> [!question] Quick checkpoint  
> Suppose every edge in a graph has weight 1. What does $w(P)$ equal, and how does $\delta(s,v)$ relate to BFS layers?

> [!check]- Answer & Why  
> $w(P)$ equals the number of edges in $P$, since you add 1 once per edge. So $\delta(s,v)$ is the fewest edges from $s$ to $v$, which is exactly the BFS layer number. BFS is the special case where "fewest edges" and "smallest weight" coincide. With unequal weights they come apart.

### Relaxation: improving a guess through one edge

We cannot see all routes at once on a big graph, so we keep a running guess for each vertex.

**Estimate.** $d[v]$ is our current best-known route weight from $s$ to $v$. At the start, $d[s] = 0$ and every other $d[v] = \infty$, meaning "no route found yet".

**Relaxation of an edge $(u,v)$ with weight $w$.** Ask whether going to $u$ and then taking this edge beats our current guess for $v$.

- Test: is $d[u] + w < d[v]$?
- If yes, set $d[v] = d[u] + w$.
- If no, do nothing.

Here $\infty + w = \infty$, so an edge out of a not-yet-reached vertex never changes anything.

#### Worked example (every step explained)

The relaxation order below is deliberately clumsy.

| Step | Relax edge | Test | Result | $d[S], d[A], d[B], d[C]$ |
| --- | --- | --- | --- | --- |
| 0 | (start) |  |  | 0, ∞, ∞, ∞ |
| 1 | S→B (7) | 0+7 = 7 < ∞ ✔ | $d[B]=7$ | 0, ∞, 7, ∞ |
| 2 | B→C (1) | 7+1 = 8 < ∞ ✔ | $d[C]=8$ | 0, ∞, 7, 8 |
| 3 | S→A (2) | 0+2 = 2 < ∞ ✔ | $d[A]=2$ | 0, 2, 7, 8 |
| 4 | A→C (8) | 2+8 = 10 < 8 ✘ | unchanged | 0, 2, 7, 8 |
| 5 | A→B (3) | 2+3 = 5 < 7 ✔ | $d[B]=5$ | 0, 2, 5, 8 |
| 6 | B→C (1) | 5+1 = 6 < 8 ✔ | $d[C]=6$ | 0, 2, 5, 6 |

**Why each step behaves as it does.**

- **Step 2** is allowed even though $d[B]=7$ was not yet its best. The value 8 is the weight of a real route (S→B→C), so it is a legitimate guess for C.
- **Step 4** changes nothing, because the route through A costs 10 and we already hold 8.
- **Step 6** reuses edge B→C. B's estimate improved at step 5, so the same edge now offers a better deal than at step 2.

The final row, $(0, 2, 5, 6)$, matches the true distances. Notice that every estimate stayed at or above its true distance throughout. For example, $d[C]$ went ∞, 8, 6, and $\delta(S,C) = 6$.

#### Faded example (you complete it)

Same graph, new order: (S→A), (A→C), (A→B), (B→C), (S→B). The first two rows are done for you.

| Step | Relax edge | Result | $d[S], d[A], d[B], d[C]$ |
| --- | --- | --- | --- |
| 1 | S→A (2) | $d[A]=2$ | 0, 2, ∞, ∞ |
| 2 | A→C (8) | $d[C]=10$ | 0, 2, ∞, 10 |
| 3 | A→B (3) | ? | ? |
| 4 | B→C (1) | ? | ? |
| 5 | S→B (7) | ? | ? |

> [!question] Fill in rows 3 to 5  
> For each, show the test $d[u]+w < d[v]$ and say whether it fires.

> [!check]- Answer & Why
>
> - **Step 3:** 2+3 = 5 < ∞ ✔, so $d[B]=5$. The row is 0, 2, 5, 10.
> - **Step 4:** 5+1 = 6 < 10 ✔, so $d[C]=6$. The row is 0, 2, 5, 6.
> - **Step 5:** 0+7 = 7 < 5 ✘, so nothing changes. The row stays 0, 2, 5, 6.
>
> Here the earlier A→C relaxation wrote a poor guess (10) that was later improved. Both traces end at the true distances, but this unit does not claim that every order does. Which orders guarantee it is a question for the next unit.

### First-Principles Mechanism & Misconceptions

#### The upper-bound invariant

**Claim.** At every moment, for every vertex $v$: $d[v] \ge \delta(s,v)$.

In words, a guess can be too high, but it can never be too low.

**Tool: the triangle inequality.** For every edge $(u,v)$ of weight $w$:

$$
\delta(s,v) \le \delta(s,u) + w
$$

*Why it is true.* If $\delta(s,u) = \infty$, the right side is $\infty$ and there is nothing to prove. Otherwise take a best path to $u$, which has weight $\delta(s,u)$, and add the edge $(u,v)$ at the end. That gives a path to $v$ of weight $\delta(s,u) + w$. Since $\delta(s,v)$ is the smallest weight over all paths to $v$, it is at most this one.

**Proof by induction on the number of relaxations performed.**

- **Base case (nothing relaxed yet).** $d[s] = 0 = \delta(s,s)$, because the empty path has weight 0 and weights are non-negative, so nothing is cheaper. Every other $d[v] = \infty \ge \delta(s,v)$.
- **Inductive step.** Assume the claim holds before relaxing $(u,v)$ with weight $w$. Only $d[v]$ can change. If the test fails, nothing changes and the claim still holds. If the test passes, the new value is

$$
d[u] + w \;\ge\; \delta(s,u) + w \;\ge\; \delta(s,v).
$$

The first inequality uses the **induction hypothesis** for $u$, plus "add $w$ to both sides". The second is the triangle inequality. So the claim holds after the step. ∎

*Boundary condition:* the invariant gives only "$\ge$", not "$=$". After step 2 of the worked example, $d[C]=8$ satisfies the invariant but is not yet the distance 6.

#### Misconception 1: "Fewest edges means smallest weight"

[Inference] Learners who have just finished BFS often expect the fewest-edge route to also be the cheapest, since BFS taught them that.

- **Predict.** Which route to C is cheapest, the 2-edge or the 3-edge one?
- **Refute.** The 2-edge routes cost 10 and 8. The 3-edge route costs 6.
- **Repair.** Edge count equals weight only when every weight is 1, as in BFS. Otherwise, count weights, not edges.

#### Misconception 2: "A relaxation can push an estimate below the true distance"

[Inference] It can feel as if "improving" an estimate repeatedly might overshoot the truth.

- **Predict.** Could some sequence of relaxations make $d[C] = 5$?
- **Refute.** Any write to $d[C]$ is $d[A] + 8$ or $d[B] + 1$. By the invariant, $d[A] \ge 2$, so the first is at least 10. Also $d[B] \ge 5$, so the second is at least 6. Neither can reach 5, and $\delta(S,C) = 6$.
- **Repair.** A relaxation writes a sum built from an existing estimate plus a real edge weight. The induction above shows that sum can never fall below the true distance.

### Contrasting Cases

|  | **Case A: improving relaxation** | **Case B: non-improving relaxation** | **Non-example: "shortcut" guess** |
| --- | --- | --- | --- |
| Example | Step 5: A→B | Step 4: A→C | Writing $d[C]=5$ by hand |
| Test | 2+3 = 5 < 7 | 2+8 = 10 < 8 fails | no edge gives it |
| Effect | $d[B]$ drops 7→5 | nothing changes | would break $d[C] \ge 6$ |
| Invariant | preserved | preserved | **violated** |
| Lesson | lowers a too-high guess | edges can be useless right now | only the relaxation rule is a legal update |

The side-by-side shows that relaxation is cautious: it only ever lowers an estimate, and only to a value justified by a real route. That is why the invariant survives.

### Exit Check (Unassisted Production)

**Mechanism recall.**

> [!question] Q1  
> State the relaxation rule for edge $(u,v)$ of weight $w$. Then name the two facts used in the inductive step of the invariant proof.

> [!check]- Answer & Why  
> **Rule:** if $d[u] + w < d[v]$, set $d[v] = d[u] + w$. **Facts:** (1) the induction hypothesis $d[u] \ge \delta(s,u)$ and (2) the triangle inequality $\delta(s,u) + w \ge \delta(s,v)$. Chaining them gives the new $d[v] \ge \delta(s,v)$. Without the hypothesis you could not trust the old $d[u]$. Without the triangle inequality you could not relate the new value to $v$'s true distance.

**Discrimination.**

> [!question] Q2  
> A friend claims: "S→A→C has only 2 edges, so it beats S→A→B→C." Which word is ambiguous, and what is the correct statement about these two routes? Separately, can $d[B]=4$ ever appear in a trace on the S, A, B, C graph?

> [!check]- Answer & Why  
> "Beats" is ambiguous, since it could mean fewer edges or smaller weight. S→A→C has fewer edges but weight 10, while S→A→B→C has more edges but weight 6, so it is cheaper. $d[B]=4$ is impossible: $\delta(S,B)=5$, so the invariant forces $d[B] \ge 5$ at all times.

**Novel transfer.**

> [!question] Q3  
> New graph with edges S→X (1), S→Y (4), X→Y (2), Y→Z (1), X→Z (5). Start with $d[S]=0$ and the rest ∞. Relax in this order: S→Y, Y→Z, S→X, X→Y, Y→Z, X→Z. Report $(d[X], d[Y], d[Z])$ after each step, then compute the true distances by listing routes and confirm the invariant held.

> [!check]- Answer & Why
>
> - **S→Y:** 0+4 < ∞, so Y=4. The state is (∞, 4, ∞).
> - **Y→Z:** 4+1 = 5 < ∞, so Z=5. The state is (∞, 4, 5).
> - **S→X:** 0+1 < ∞, so X=1. The state is (1, 4, 5).
> - **X→Y:** 1+2 = 3 < 4, so Y=3. The state is (1, 3, 5).
> - **Y→Z:** 3+1 = 4 < 5, so Z=4. The state is (1, 3, 4).
> - **X→Z:** 1+5 = 6 < 4 fails, so nothing changes. The state is (1, 3, 4).
>
> The true distances are $\delta(S,X)=1$, $\delta(S,Y)=\min(4,\ 1+2)=3$ and $\delta(S,Z)=\min(3+1,\ 1+5)=4$. Every estimate stayed at or above its true distance throughout, and the final values equal the distances. As in the first graph, the cheapest route to Z (S→X→Y→Z, 3 edges) is not the fewest-edge route.

**Spiral link.**

> [!question] Q4  
> (a) In BFS, a vertex first discovered from $u$ gets layer $d[u]+1$. Which relaxation weight does that match? (b) In the proof chain $d[u] \ge \delta(s,u) \Rightarrow d[u]+w \ge \delta(s,u)+w$, which inequality rule is used?

> [!check]- Answer & Why  
> (a) It matches relaxing an edge of weight $w=1$: the arithmetic is $d[u]+1$. That is the same all-weights-equal-1 special case as in the earlier checkpoint. (b) Adding the same number $w$ to both sides of an inequality preserves its direction (no sign flip, since we add rather than multiply by a negative).

### Retention Anchors

- **Path weight:** $w(P)=\sum_{e\in P} w(e)$. **Distance:** $\delta(s,v)$ is the minimum $w(P)$ over paths, or $\infty$ if there are none.
- **Estimate:** $d[v]$ is a running best-known guess, with $d[s]=0$ and all others starting at $\infty$.
- **Relaxation:** if $d[u]+w<d[v]$, set $d[v]=d[u]+w$. It only ever lowers an estimate.
- **Invariant:** $d[v]\ge\delta(s,v)$ always. The proof is by induction on relaxations, using the induction hypothesis and the triangle inequality $\delta(s,v)\le\delta(s,u)+w$.
- **Causal edge:** estimate written = old estimate + real edge weight ≥ true distance to $u$ + $w$ ≥ true distance to $v$.
- **Refuted:** fewest edges ≠ smallest weight, unless all weights are 1. And relaxation cannot undershoot the true distance.
- **Limit:** the invariant gives "$\ge$", not "$=$". Which order of relaxations makes estimates exact is the question for the next unit.
