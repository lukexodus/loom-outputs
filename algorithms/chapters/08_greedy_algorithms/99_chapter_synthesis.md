## Chapter 8 Synthesis: Greedy Algorithms

The chapter asks one question in several forms: **when is it safe to make a choice and never take it back?** A greedy rule is only a guess until you either break it with a small input or prove it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Greedy rule: commit once, never undo"] --> Q{"Optimal for this problem?"}
    Q -->|"one bad input"| REF["Refuted: 0/1 knapsack by density, valued intervals"]
    Q -->|"prove it"| SA["Stays-ahead: induction on k"]
    Q -->|"prove it"| EX["Exchange: edit without worsening"]

    SA --> IS["Interval scheduling: earliest finish"]
    EX --> EDF["Maximum lateness: earliest deadline"]
    EX --> GCP["Greedy-choice property"]
    EX --> CUT["Cut property: a light edge is safe"]

    GCP --> IND["Choice + substructure + strong induction"]
    SUB["Optimal substructure"] --> IND
    IND --> OK["Greedy is correct"]

    CUT --> INV["Invariant: F lies inside some MST"]
    INV --> K["Kruskal"]
    INV --> PR["Prim"]
    UF["Union-find with union by size"] -->|"cycle test"| K
    H["Min-heap of crossing edges"] -->|"finds a light edge"| PR
    K --> C["O(E log V)"]
    PR --> C
```

Notice the two separate threads. **Proofs** (stays-ahead, exchange, cut property) tell you the answer is right. **Data structures** (union-find, heap) make it fast.

### Side-by-Side Discrimination Table

| Confusable pair | Use or think of the first when | Use or think of the second when | Failure if mixed up |
| --- | --- | --- | --- |
| Stays-ahead vs. exchange | Choices can be compared step by step (the $k$-th finish time) | A rival solution can be edited toward greedy (swap a neighbouring pair) | Forcing a comparison that has no natural "$k$-th position" |
| Greedy-choice property vs. optimal substructure | Asking "can the *first pick* belong to an optimal solution?" | Asking "is what *remains* a smaller instance of the same problem?" | Proving substructure only, then trusting a wrong rule |
| Valid vs. optimal output | Checking that no constraint is broken | Checking that nothing valid is better | A compatible but too-small schedule passes as "correct" |
| Earliest finish vs. earliest deadline | Maximizing the **number** of fixed-time intervals | Minimizing **maximum lateness** of jobs you can place in time | Using a key that was proved for a different goal |
| Fractional vs. 0/1 knapsack | Items can be cut, so capacity can be exchanged exactly | Items are whole, so a swap may leave wasted space | Applying the density rule to indivisible items |
| Kruskal vs. Prim | Growing many components, using sorted edges and union-find | Growing one tree, using a heap of edges leaving it | Using the wrong cut in the proof |
| Root size vs. item size | Always, in `union`: compare `size[rx]` and `size[ry]` | Never: `size` of a non-root is stale | Wrong attachment, broken groups, or lost depth bound |
| Amortized doubling vs. union-find doubling | Averaging rare expensive resizes over many operations | Capping how often one item can get deeper | Calling the $O(\log n)$ `find` bound "amortized" when it is worst-case |

### Interleaved Practice Set

Before solving each one, decide **which idea applies**. That choice is part of the exercise.

> [!question] Problem 1: The token counter  
> Coins have values $\{1, 3, 4\}$ and you must make 6 using as few coins as possible. A classmate says: "Take the largest coin that fits. After taking a 4, what remains is a smaller version of the same problem, and I solve that optimally. So greedy is correct." Is the rule correct? Which step of the argument is missing?

> [!check]- Answer & Why  
> **Not correct.** Greedy gives $4 + 1 + 1$ (3 coins), but $3 + 3$ uses 2.
>
> The classmate has argued from **optimal substructure**: once a coin is chosen, the rest should be made optimally. That is true. What is missing is the **greedy-choice property**: some optimal solution must contain the 4. Here no optimal solution for 6 does.
>
> An exchange proof would get stuck, because you cannot swap a 4 into $\{3, 3\}$ without making the solution worse.

> [!question] Problem 2: Six routers  
> Connect vertices A to F at minimum total cost. Edges: AB 1, CD 2, EF 3, AC 4, BD 5, DE 6, CE 7, BF 8. Run Kruskal with union by size. On a tie in size, hang the second endpoint's root under the first's.
>
> 1. Which edges are accepted, and what is the total?
> 2. Why exactly is BD rejected?
> 3. Name a cut that shows DE is safe at the moment it is chosen.
> 4. When processing DE, what goes wrong if you compare `size[D]` with `size[E]` and link D directly to E?

> [!check]- Answer & Why  
> **1.** Accepted: AB, CD, EF, AC, DE. Total $1+2+3+4+6 = 16$. That is $V - 1 = 5$ edges, so you can stop.
>
| Edge | Roots (sizes) | Action |
| --- | --- | --- |
| AB | A(1), B(1) | B under A |
| CD | C(1), D(1) | D under C |
| EF | E(1), F(1) | F under E |
| AC | A(2), C(2) | C under A |
| BD | A, A | reject |
| DE | A(4), E(2) | E under A |
>
> **2.** `find(B)` and `find(D)` both return A. They are already connected, so BD would close a cycle.
>
> **3.** $S = \{A, B, C, D\}$. No accepted edge crosses it, so it respects $F$. The crossing edges are DE 6, CE 7 and BF 8, and DE is the lightest.
>
> **4.** `size[D]` is stale (it still says 1), so D would be hung under E. That **moves D out of A's tree**. D leaves C, A and B behind, although CD was already accepted, and the two groups are never merged.
>
> The correct forest has maximum depth 2, within $\lfloor \log_2 6 \rfloor = 2$.

> [!question] Problem 3: One machine, three goals  
> All jobs are ready at time 0 and run without interruption. P takes 3 (deadline 9), Q takes 2 (deadline 3), R takes 4 (deadline 7).
>
> 1. Minimize the maximum lateness.
> 2. Instead, minimize the **sum of finish times** (ignore deadlines). Find the sorting key and justify it with a swap.
> 3. Separately, a room receives fixed bookings [0,6), [1,3), [3,5), [5,8), [7,9). Accept as many as possible.

> [!check]- Answer & Why  
> **1. Earliest deadline:** Q, R, P finish at 2, 6, 9. Nobody is late, so $L = 0$.
>
> **2. Shortest job first.** Take neighbouring jobs $i$ then $j$, starting at time $s$. Their finish times add to $2s + 2t_i + t_j$. Swapped, they add to $2s + 2t_j + t_i$. The swap saves $t_i - t_j$, which is positive when the longer job was first. Other jobs are unaffected.
>
> So the order is Q, P, R with finishes $2, 5, 9$ and sum 16. Earliest-deadline order gives $2 + 6 + 9 = 17$. But shortest-first makes R 2 units late. **Different goals need different keys.**
>
> **3. Earliest finish:** accept [1,3), [3,5), [5,8), so 3 bookings. [7,9) overlaps [5,8). Touching endpoints are allowed because the intervals are half-open.

> [!question] Problem 4: The "simpler" union  
> A teammate deletes the size comparison and always hangs `x`'s root under `y`'s root (still skipping equal roots). Is Kruskal still correct? Is it still $O(E \log V)$? Support your answer with a sequence of unions.

> [!check]- Answer & Why  
> **Still correct, but the time bound is lost.** `find` still returns the same representative exactly when two items share a group, so Kruskal accepts the same edges.
>
> Now run `union(1,2)`, `union(1,3)`, …, `union(1,n)`. Each time, the current root of 1's group is hung under the new single item. The result is a chain $1 \to 2 \to \dots \to n$, and `find(1)` costs $n - 1$ steps.
>
> A `find` can now be $\Theta(V)$, so the worst-case guarantee for Kruskal weakens to $O(E V)$. Correctness comes from the contract, while speed comes from the size rule.

### Novel Transfer Challenge

> [!question] The heaviest truck  
> A relief operation has towns A to E. Each road has a **load limit** in tonnes: AB 10, BC 8, AC 5, CD 3, BD 7, DE 6, CE 2. A truck can use a route only if its weight is within the limit of *every* road on it. Budget allows you to maintain just 4 roads.
>
> 1. Which 4 roads keep the best possible truck weight between **every** pair of towns?
> 2. What is the heaviest truck that can travel from A to E?
> 3. Prove that your choice works.
> 4. Would these roads also give the shortest trips?

> [!check]- Answer & Why  
> **1.** Build a **maximum** spanning tree: run Kruskal with limits in decreasing order. Accept AB 10, BC 8, BD 7, DE 6. Then stop. AC 5 and the rest are not needed.
>
> **2.** The route is A-B-D-E, with limit $\min(10, 7, 6) = 6$ tonnes. A and E first become connected in union-find when the 6 is added.
>
> **3.** Take any two towns $u, v$, and let $f$ be the weakest road on their tree path, with limit $w$.
>
> - Removing $f$ splits the tree into two sides, with $u$ on one and $v$ on the other. This is a cut.
> - No road crossing that cut has a limit above $w$. If one did, swapping it in for $f$ would give a heavier spanning tree, which is impossible (**exchange argument**, the cut property reversed).
> - **Every** route from $u$ to $v$ must cross the cut, so no route can carry more than $w$. The tree path carries exactly $w$.
>
> **4.** **Not necessarily.** The tree optimizes the weakest road on a route, not total distance, and we were not even given distances. The same warning applies to ordinary MSTs: with edges AB 2, BC 2, AC 3, the MST drops AC, so the tree route from A to C costs 4 instead of 3.
>
> **The transferable habit:** name the objective, choose a key for it, then prove that key. Kruskal's machinery carried over, but the direction of sorting and the claim being proved both had to be rechecked.
