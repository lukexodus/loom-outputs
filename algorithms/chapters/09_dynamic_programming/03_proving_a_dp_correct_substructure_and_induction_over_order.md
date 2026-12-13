## Proving a DP correct: substructure and induction over order

### Advance Organizer

**Where you are.** In the last unit you found a recurrence by listing every first or last choice. This unit asks the next question: how do you know the recurrence is right?

**What you already hold.**

- *ch09.it02:* a recurrence comes from enumerating every choice for the last step and reducing it to a smaller subproblem.
- *ch08.it03:* greedy needs two things, a greedy-choice property and optimal substructure.
- *ch00.it13:* strong induction proves a claim for $k$ by assuming it for every smaller case.

**The problem this unit solves.** A recurrence that matches your examples can still be wrong. A DP is correct only if you can prove three things:

1. The best whole solution is built from best partial solutions.
2. The recurrence tries every possible last choice.
3. The values are computed in an order where every value a step needs is already correct.

**Terms we will use.**

- *Subproblem:* a smaller instance of the same question.
- *Optimal substructure:* in some best solution to a problem, each piece is a best solution to its own subproblem.
- *Path:* a sequence of vertices where each consecutive pair is joined by an edge and no vertex appears twice.
- *Length of a path:* its number of edges.

> [!question] Entry Prediction  
> Take four vertices $q, r, s, t$ joined by two-way edges $q\text{–}r$, $r\text{–}t$, $q\text{–}s$, $s\text{–}t$, so they form a square. A longest path from $q$ to $t$ is $q \to r \to t$, with 2 edges.
>
> **Predict:** the first part of that path, from $q$ to $r$, is just the single edge $q\text{–}r$. Is that a *longest* path from $q$ to $r$? Commit to yes or no and give a one-line reason before opening the answer.
>
> > [!check]- Answer & Why  
> > **No.** The path $q \to s \to t \to r$ also goes from $q$ to $r$ and has 3 edges, so it beats the single edge. The best whole path $q \to r \to t$ does not contain a best part. The natural idea "a best whole is made of best parts" is not automatic, and the rest of the unit finds out when it holds and how to prove it.

### Concrete-to-Abstract Model

#### Grounded case: course prerequisites

Four courses $a, b, c, d$. An arrow $a \to b$ means "take $a$ before $b$". Arrows: $a\to b$, $b\to c$, $c\to d$, $a\to d$.

A chain is a path along arrows. The longest chain ending at $d$ tells you the fewest semesters you need before $d$, if you take one course per semester. A vertex $u$ with an arrow $u \to v$ is a **predecessor** of $v$.

Define two things:

- $\mathrm{OPT}(v)$ is the **truth**: the maximum number of edges in any path ending at $v$.
- $L(v)$ is what the **recurrence computes**:

$$
L(v)=\begin{cases}0 & \text{if } v \text{ has no incoming edge}\\[2pt] 1+\max\limits_{u\to v} L(u) & \text{otherwise}\end{cases}
$$

The final answer lives at $\max_v L(v)$, because the best chain can end anywhere.

#### Structural diagram

```mermaid
graph LR
  a["a: L=0"] --> b["b: L=1"]
  b --> c["c: L=2"]
  c --> d["d: L=3"]
  a --> d
```

Reading it: $d$ has two possible last edges, $c\to d$ and $a\to d$. The first gives $1+L(c)=3$ and the second gives $1+L(a)=1$. The recurrence takes the larger.

The edge $c \to d$ together with a best chain *to $c$* gives the best chain to $d$.

#### The invariant, and the three-part proof

Computing bottom-up means a loop over vertices in **topological order**: a listing of the vertices where every edge points from an earlier position to a later one. Such a listing exists for any directed graph with no cycle (a DAG). The loop has this invariant:

> *Before processing position $k$, every vertex at a position earlier than $k$ has table value equal to $\mathrm{OPT}$.*

This is the same induction you used for loop invariants. The proof splits into three parts:

| Part | Claim | Tool | If it is missing |
| --- | --- | --- | --- |
| **A. Choice + optimal sub-solutions** | Fixing the last edge $u\to v$, the best path is $\mathrm{OPT}(u)$ plus one edge | Cut-and-paste | You may be combining pieces that cannot legally be combined |
| **B. All choices covered** | Every path ending at $v$ has some last edge, or is the single vertex $v$ | Case split | You miss the true optimum |
| **C. Induction over order** | Every value the formula reads was already proven correct | Strong induction on topological position | The proof is circular |

### Worked → Faded Practice + Misconception Repair

#### Worked example: proving $L(v)=\mathrm{OPT}(v)$ for every vertex of a DAG

**Step 1: the cut-and-paste lemma (Part A).**

*Lemma.* Let $P$ be a longest path ending at $v$, with last edge $u\to v$. Then $P$ without its last edge is a longest path ending at $u$.

*Proof.* Suppose not. Then some path $Q$ ending at $u$ has more edges than $P$ minus its last edge.

- **Cut** the first part of $P$ out.
- **Paste** $Q$ in its place and re-attach the edge $u\to v$.

Is the result a legal path? A repeated vertex could only be $v$ itself. If $v$ were in $Q$, then $Q$ would contain a piece going from $v$ to $u$, and with the edge $u\to v$ that closes a cycle. A DAG has no cycle, so $v \notin Q$ and the result is a path.

The new path ends at $v$ and has more edges than $P$. This contradicts the choice of $P$. $\square$

*Why each part of the proof is there:*

- The contradiction shows that a better piece would yield a better whole.
- The legality check is where the DAG property is used. Everything else in the argument would work on any graph.

**Step 2: the same paste move, used in the other direction.** For *every* predecessor $u$ of $v$, take a best path to $u$ and attach $u\to v$. By the legality check above this is a real path, so $1+\mathrm{OPT}(u)\le \mathrm{OPT}(v)$ for every predecessor $u$.

**Step 3: all choices covered (Part B).** Suppose $v$ has an incoming edge. A path ending at $v$ either is the single vertex $v$ (0 edges) or has a last edge $u\to v$ for some predecessor $u$. The single-vertex path loses, because a one-edge path already beats it. So some optimal path has a last edge $u^*\to v$, and the Lemma gives $\mathrm{OPT}(v)=1+\mathrm{OPT}(u^*)$. Combined with Step 2:

$$
\mathrm{OPT}(v)=1+\max_{u\to v}\mathrm{OPT}(u).
$$

If $v$ has no incoming edge, no path with an edge can end at $v$, so $\mathrm{OPT}(v)=0$.

**Step 4: induction over order (Part C).** Let $P(k)$ be "$L(v)=\mathrm{OPT}(v)$ for the vertex $v$ at position $k$". Use strong induction: assume $P(j)$ for every $j<k$.

- *No incoming edge:* $L(v)=0=\mathrm{OPT}(v)$. This includes position 0, since an edge into position 0 would have to come from an earlier position that does not exist. No separate base case is needed.
- *Has incoming edges:* every predecessor $u$ sits at an earlier position, so $L(u)=\mathrm{OPT}(u)$ by the hypothesis. Then

  $$
  L(v)=1+\max_{u\to v} L(u)=1+\max_{u\to v}\mathrm{OPT}(u)=\mathrm{OPT}(v).
  $$

The hypothesis is used exactly once, to swap $L(u)$ for $\mathrm{OPT}(u)$.

**Step 5: cost.** There is one state per vertex, and the work per state is its number of predecessors. Total work is the sum of in-degrees, which equals $E$, so the whole table costs $O(V+E)$.

> [!question] Faded step  
> In Step 4, the hypothesis needs $L(u)=\mathrm{OPT}(u)$ for every predecessor $u$ of $v$. Fill in the blanks:
>
> "Because the order lists every edge from an earlier position to a later one, each predecessor $u$ of $v$ has position **____** than $k$. Strong induction (not ordinary induction) is needed because **____**."
>
> > [!check]- Answer & Why  
> > **Smaller / earlier.** An edge $u\to v$ points forward, so $u$ comes before $v$.
> >
> > Strong induction is needed because the predecessors can sit at *any* earlier positions, not only position $k-1$. Ordinary induction hands you only $P(k-1)$, which may not cover the predecessors that $v$ actually reads. The topological order is what makes the dependency structure well-founded: positions are non-negative integers, so they cannot descend forever.

#### Misconception 1: "It matches my samples, so it's right"

A learner proposes a shortcut: *use only the first-listed predecessor*, so $L(v)=1+L(u_{\text{first}})$.

On the course graph, list the edges as $a\to b,\ b\to c,\ c\to d,\ a\to d$. The first-listed predecessor of $d$ is $c$, and the rule gives $L(d)=3$, which matches the truth.

> [!question] Predict  
> List the **same graph** in a different order: $a\to d,\ a\to b,\ b\to c,\ c\to d$. What does the shortcut output for $d$? What should the answer be?
>
> > [!check]- Answer & Why  
> > The first-listed predecessor of $d$ is now $a$, so the shortcut gives $L(d)=1+0=1$. The truth is still 3, because the graph did not change, only the order we wrote its edges in.
> >
> > The shortcut passed one sample by luck. It fails Part B: it does not consider every last choice. Tests expose bugs but never prove their absence, and only the three-part argument rules out *every* instance.

#### Misconception 2: "Every optimization problem has optimal substructure"

Return to the square from the Entry Prediction. We want the longest path (no repeated vertices) from $q$ to $t$.

```mermaid
graph LR
  q --- r
  r --- t
  q --- s
  s --- t
```

Try the DAG method. The best path to $t$ ends with $r\text{–}t$, so we would combine a best path from $q$ to $r$ with the edge $r\text{–}t$. A best path from $q$ to $r$ is $q\to s\to t\to r$. Attaching $r\text{–}t$ gives $q\to s\to t\to r\to t$, which visits $t$ twice, so it is not a path.

Two separate things break, both exactly where the DAG proof used its assumption:

- **Part A fails.** The paste is not legal. The best piece for $r$ uses vertex $t$, which the rest of the path also needs, so the subproblems are not independent. The prefix of the optimal path ($q\text{–}r$) really is not optimal for its own subproblem.
- **Part C fails.** On an undirected graph, the value for $r$ would depend on $t$, and the value for $t$ would depend on $r$. There is no earlier-to-later order, so the induction would be circular.

Longest simple path is widely known to be hard on general graphs, and no fast algorithm is known. The failure above is a visible symptom of that, not a proof of it.

Optimal substructure is therefore a property you must verify. It depends on the problem and on how you define the subproblems.

> **Spiral link to greedy (ch08.it03).** Greedy needs optimal substructure *plus* a greedy-choice property that lets you commit to one choice. DP drops the second requirement by trying every choice (Part B), and it keeps the first. Part A is the substructure half of the greedy proof, now with an exhaustive search over the choice.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In one or two sentences, explain *why* the cut-and-paste step is valid for longest path in a DAG but invalid in the square graph. Name the specific property that decides it.
>
> > [!check]- Answer & Why  
> > In a DAG, pasting a best path to $u$ onto the edge $u\to v$ cannot repeat $v$. If $v$ were already on that path, the path to $u$ would contain a route from $v$ to $u$, and with the edge $u\to v$ that is a cycle, which a DAG forbids. So the paste always yields a legal path and no better sub-solution can break the whole.
> >
> > In the square, cycles exist, so the best path to $r$ can run through $t$. Pasting then reuses $t$. The decisive property is whether a sub-solution can *interfere with* the rest of the solution. This is called independence of subproblems.

> [!question] Novel application  
> A DAG has an integer score on every vertex, and scores may be **negative**. Define $S(v)$ as the largest total score of any path that ends at $v$ and may start anywhere. Someone proposes:
>
> $$
> S(v)=\text{score}(v)+\max_{u\to v}S(u)\quad(\text{and } S(v)=\text{score}(v)\text{ if no predecessor}).
> $$
>
> Test it on $a\to b$ with $\text{score}(a)=-5$, $\text{score}(b)=3$. Which of the three parts (A, B, C) is broken? Write the corrected recurrence.
>
> > [!check]- Answer & Why  
> > The proposal gives $S(a)=-5$ and $S(b)=3+(-5)=-2$. The true best path ending at $b$ is just $b$ alone, with score $3$. So the proposal is wrong.
> >
> > **Part B is broken.** It forgets the choice "start a new path at $v$". When every predecessor value is negative, that choice wins, and the formula never considers it. Parts A and C are fine: the paste is legal for the same acyclic reason, and the topological order still makes every $S(u)$ available.
> >
> > Corrected:
> >
> > $$
> > S(v)=\text{score}(v)+\max\Big(0,\ \max_{u\to v}S(u)\Big).
> > $$
> >
> > The $0$ stands for the single-vertex path, and the inner max over an empty set of predecessors is taken as $0$. Check: $S(b)=3+\max(0,-5)=3$. ✓ The answer is $\max_v S(v)$.

### Retention Anchors

**Core primitives**

- *Optimal substructure:* a best whole solution contains best solutions to its subproblems.
- *Cut-and-paste:* assume a piece is not optimal, swap in a better piece, and check that the new whole is **legal** and better.
- *Three-part DP proof:* (A) choice plus best sub-solutions, (B) all choices covered, (C) induction over a well-founded order.

**Causal edges**

- A legal paste needs independent subproblems, and in a DAG acyclicity guarantees that.
- Bottom-up order is the induction order. Computing in topological order is what lets you apply the hypothesis to every value the formula reads.
- Skipping a choice (Part B) gives wrong answers that can still pass some tests.
- Matching samples never replaces the proof.

**Boundary conditions**

- Optimal substructure is not universal: longest simple path in a graph with cycles fails it. Check legality of the paste before trusting a recurrence.
- Substructure depends on how you define the subproblem, not only on the problem.
- DP needs substructure and exhaustive choices. Greedy additionally needs a greedy-choice property.

**Next:** one-dimensional DP, where you will apply this three-part proof to a new family of recurrences (ch09.it04).
