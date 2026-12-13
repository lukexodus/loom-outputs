## Polynomial-time reductions: direction and two-way correctness

### Advance Organizer

**Where you are.** You can describe a **decision problem** (every input gets a yes or no answer), and you know the class **P** (problems solvable in time polynomial in the input length in bits). This unit compares two problems with each other.

**The problem it solves.** Suppose you can't find a fast algorithm for a problem, and you can't prove that none exists. You can still prove a *relative* statement: "a fast algorithm for this one would give a fast algorithm for that one."

**What you reuse.** You need implication and contrapositive, "there exists" and "for all", and graphs. In this unit a graph has vertices and undirected edges, with no self-loops or repeated edges. Two vertices are **adjacent** if an edge joins them.

**One word to fix now.** An **instance** is one concrete input to a problem, such as one particular graph together with one particular number.

> [!question] Entry Prediction  
> Problem **Old** is widely believed to have no polynomial-time algorithm. You want to show that problem **New** is just as hard. You may write a fast translator that rewrites instances of one problem into instances of the other, keeping the yes/no answer the same.
>
> Which translator do you write: **New → Old** or **Old → New**? Say what a fast solver for New would then let you do.

> [!check]- Answer & Why  
> **Old → New.** With that translator, a fast solver for New solves Old: translate the Old instance, then run the New solver. So if Old really has no fast algorithm, New can't have one either.
>
> The translator New → Old shows that a fast solver for *Old* would solve New. That is an upper limit on how hard New is, and it says nothing about New being hard.

---

### Concrete-to-Abstract Model

#### Concrete: picking a team

Five people are A, B, C, D, E. These pairs are in conflict: A–B, B–C, C–D, D–E, B–D. You want 3 people with **no** conflict among them.

Your only tool finds groups in which **every** pair is joined by an edge. So you draw a second graph whose edges mean "these two are *not* in conflict", and you give that graph to the tool.

```mermaid
graph LR
    subgraph G["G: edge means conflict"]
        A1((A)) --- B1((B))
        B1 --- C1((C))
        C1 --- D1((D))
        D1 --- E1((E))
        B1 --- D1
    end
    subgraph H["Complement of G: edge means compatible"]
        A2((A)) --- C2((C))
        C2 --- E2((E))
        A2 --- E2
        A2 --- D2((D))
        B2((B)) --- E2
    end
```

The group {A, C, E} has no edges inside it in the first graph, and it forms a full triangle in the second.

#### Representational: name the pieces

| Term | Meaning |
| --- | --- |
| **Independent set** in $G$ | A set of vertices with no two adjacent |
| **Clique** in $H$ | A set of vertices with every two distinct ones adjacent |
| **Complement** $\overline{G}$ | Same vertices; distinct $u, v$ are adjacent in $\overline{G}$ exactly when they are **not** adjacent in $G$ |

The two decision problems are:

- **Independent Set:** given $(G, k)$, does $G$ have an independent set of size at least $k$?
- **Clique:** given $(H, k)$, does $H$ have a clique of size at least $k$?

#### Abstract: what a reduction is

A **polynomial-time reduction** from $A$ to $B$, written $A \le_p B$, is a function $f$ such that:

1. $f$ turns every instance $x$ of $A$ into an instance $f(x)$ of $B$.
2. $f$ is computable in polynomial time.
3. $x$ is a yes-instance of $A$ **if and only if** $f(x)$ is a yes-instance of $B$.

```mermaid
flowchart LR
    X["x: instance of A"] --> F["translator f<br/>(polynomial time)"]
    F --> Y["f(x): instance of B"]
    Y --> S["solver for B"]
    S --> R["yes / no"]
    R -->|"returned unchanged"| O["answer for x"]
```

**The invariant:** the answer to $x$ in $A$ equals the answer to $f(x)$ in $B$. The solver's output is returned as is, so this equality is all that makes the pipeline correct.

#### Why the direction follows

**Claim:** if $A \le_p B$ and $B$ is in P, then $A$ is in P.

**Why.** Let $n$ be the length of $x$, and let $f$ take at most $p(n)$ steps. A program writes at most a fixed amount per step, so the length of $f(x)$ is also bounded by a polynomial; take it to be at most $p(n)$. If the solver for $B$ takes at most $q(m)$ steps on inputs of length $m$ (with $q$ nondecreasing), the total is at most

$$
p(n) + q(p(n)).
$$

A polynomial of a polynomial is still a polynomial. For example, $p(n) = n^2$ and $q(m) = m^3$ give $n^2 + n^6$.

Now take the **contrapositive**: if $A$ is **not** in P, then $B$ is **not** in P.

| Given $A \le_p B$ and... | You may conclude | You may **not** conclude |
| --- | --- | --- |
| $B$ is easy (in P) | $A$ is easy |  |
| $A$ is hard (not in P) | $B$ is hard |  |
| $A$ is easy |  | anything about $B$ |
| $B$ is hard |  | anything about $A$ |

Read $A \le_p B$ as "$A$ is **no harder than** $B$, up to polynomial overhead."

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Independent Set $\le_p$ Clique

**Step 0: fix the direction.** We want to carry hardness from Independent Set to Clique. So the input to the translator is an Independent Set instance, and its output is a Clique instance.

*Why first:* a flawless proof in the wrong direction proves the wrong theorem.

**Step 1: build the translator.** Set $f(G, k) = (\overline{G}, k)$.

*Why:* independent means "all pairs non-adjacent" and clique means "all pairs adjacent". Complementing swaps those two, and the group size doesn't change.

```text
F(G = (V, E), k):              // vertices numbered 0 .. |V|-1
    M = |V| x |V| table, all false
    for each edge {u, v} in E:
        M[u][v] = M[v][u] = true
    E2 = empty list
    for each pair u < v:
        if not M[u][v]: append {u, v} to E2
    return ((V, E2), k)
```

**Step 2: bound the time.** Building the table and checking all pairs takes $\Theta(|V|^2)$. There are at most $|V|(|V|-1)/2$ edges to mark, and copying $k$ is linear in its length. The total is polynomial in the input length.

*Why:* without this bound, the direction argument above breaks.

**Step 3: yes maps to yes.** Suppose $(G, k)$ is a yes-instance. Then **there exists** $S$ with $|S| \ge k$ that is independent in $G$. Take **any** distinct $u, v \in S$. They are not adjacent in $G$, so they are adjacent in $\overline{G}$. Hence $S$ is a clique in $\overline{G}$ of size at least $k$.

*Why this shape:* to prove "there exists", you exhibit a witness. Here the same $S$ works.

**Step 4: yes pulls back to yes.** Suppose $(\overline{G}, k)$ is a yes-instance. Then there exists $T$ with $|T| \ge k$ that is a clique in $\overline{G}$. Take any distinct $u, v \in T$. They are adjacent in $\overline{G}$, so they are not adjacent in $G$. Hence $T$ is independent in $G$ and has size at least $k$.

*Why a separate step:* here you start from a solution of the **new** instance and must recover one for the original. This rules out the translator creating solutions that had no counterpart.

**Step 5: conclude.** Independent Set $\le_p$ Clique. Therefore, *if* Independent Set has no polynomial-time algorithm, neither does Clique. Nobody has proved that "if" part, although it is widely believed.

**Trace on the team example.** With $k = 3$, both instances are yes, witnessed by {A, C, E}. With $k = 4$, both are no: four people would have to include A, C, E and one of B or D, and each of B and D conflicts with one of A, C, E.

#### Faded practice: Clique $\le_p$ Independent Set

> [!question] Fill in the blanks
>
> - **Translator:** $f(H, k) = (\overline{H}, k)$.
> - **Time:** $\Theta(|V|^2)$, as before.
> - **Yes maps to yes:** let $S$ be a clique in $H$ with $|S| \ge k$. Then distinct $u, v \in S$ are ______ in $\overline{H}$, so ______.
> - **Yes pulls back:** write this direction yourself, starting from the correct object.

> [!check]- Answer & Why
>
> - **Yes maps to yes:** $u, v$ are **not adjacent** in $\overline{H}$, so $S$ is an independent set in $\overline{H}$ of size at least $k$.
> - **Yes pulls back:** let $T$ be an independent set **in $\overline{H}$** with $|T| \ge k$. Distinct $u, v \in T$ are not adjacent in $\overline{H}$, so they are adjacent in $H$. Hence $T$ is a clique in $H$ of size at least $k$.
>
> **Why start in $\overline{H}$:** the backward direction assumes the *translated* instance is yes. If you start again from a clique in $H$, you have only re-proved the forward direction.
>
> Together with the worked example, this shows each of the two problems is no harder than the other. That is a special feature of this pair; a reduction in one direction doesn't automatically give the reverse.

#### Misconception repair 1: "To prove $B$ is hard, reduce $B$ to a known hard problem"

**Counterexample.** Let $B$ be "is the integer $x$ even?" Let $G_1$ be the graph with one vertex. Define:

- if $x$ is even, $f(x) = (G_1, 1)$, which is a yes-instance of Independent Set;
- if $x$ is odd, $f(x) = (G_1, 2)$, which is a no-instance.

This is a correct polynomial-time reduction from Evenness to Independent Set. Evenness is still trivially easy: you check one bit.

**Repair:** reduce **from** the known hard problem **to** the one you're studying. You may solve an easy problem in a needlessly expensive way, and that tells you nothing about the easy problem.

#### Misconception repair 2: "Showing yes maps to yes is enough"

**Counterexample.** Translate $(G, k)$ into (the **complete** graph on the same vertices, $k$), where complete means every pair is adjacent. If $G$ has an independent set of size at least $k$, then $k \le |V|$, so the complete graph has a clique of size $k$. Yes maps to yes.

Now let $G$ be a triangle and $k = 2$. The original answer is **no**, but the translated answer is **yes**. The translator is wrong.

| $x$ in $A$ | $f(x)$ in $B$ | Allowed? | Ruled out by |
| --- | --- | --- | --- |
| yes | yes | ✅ |  |
| no | no | ✅ |  |
| yes | no | ❌ | yes maps to yes |
| no | yes | ❌ | yes pulls back to yes |

**Logic link.** "If $f(x)$ is yes, then $x$ is yes" is the contrapositive of "if $x$ is no, then $f(x)$ is no". You may prove either form. Neither one is the same as "yes maps to yes", which is its **converse**.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> You have $A \le_p B$ and a polynomial-time solver for $B$. Explain why your combined solver for $A$ is (a) never wrong when it says yes, (b) never wrong when it says no, and (c) polynomial.

> [!check]- Answer & Why  
> (a) If it says yes, then $f(x)$ is a yes-instance of $B$. **Yes pulls back**, so $x$ is a yes-instance of $A$.
>
> (b) If it says no, then $f(x)$ is a no-instance. Had $x$ been yes, **yes maps to yes** would make $f(x)$ yes, a contradiction. So $x$ is no.
>
> (c) $f$ takes polynomial time, so its output has polynomial length. The solver for $B$ is polynomial in that length, and a polynomial of a polynomial is polynomial.

> [!question] 2. Transfer to a new problem  
> **Set Packing:** given a list of sets $S_0, \dots, S_{m-1}$ and a number $k$, can you choose at least $k$ different positions in the list whose sets are pairwise disjoint (no two share an element)?
>
> (a) Show that Set Packing is at least as hard as Independent Set: choose the direction, build $f$, bound its time, and prove both directions.
>
> (b) A classmate instead gives a correct reduction from Set Packing to Independent Set. What has the classmate shown?
>
> *Hint: what could two adjacent vertices be forced to share?*

> [!check]- Answer & Why  
> **(a) Direction:** Independent Set $\le_p$ Set Packing, from the problem believed hard to the problem being studied.
>
> **Translator:** make one list position per vertex $v$, with $S_v$ equal to the set of edges touching $v$. Keep $k$.
>
> **Time:** even scanning every edge once per vertex costs $O(|V| \cdot |E|)$, which is polynomial.
>
> **Key fact:** for $u \ne v$, the sets $S_u$ and $S_v$ share an element exactly when $\{u, v\}$ is an edge, and the shared element is that edge.
>
> **Yes maps to yes:** take an independent set of size at least $k$. No two of its vertices are adjacent, so their sets are pairwise disjoint.
>
> **Yes pulls back:** take at least $k$ positions with pairwise disjoint sets, and look at the corresponding vertices. If two were adjacent, their sets would share that edge, which is impossible. So the vertices are independent.
>
> Vertices with no edges all get the empty set. They still occupy different positions, which is why the problem is stated over a list.
>
> **(b)** Only that Set Packing is **no harder than** Independent Set: a fast Independent Set solver would solve Set Packing. It gives no evidence that Set Packing is hard.

---

### Retention Anchors

**Core primitives**

- $A \le_p B$: a polynomial-time $f$ with ($x$ yes for $A$) ⇔ ($f(x)$ yes for $B$).
- Three obligations: polynomial time, yes maps to yes, yes pulls back to yes.
- Complement graph: swaps adjacent and non-adjacent for distinct vertices, so it swaps independent sets and cliques.

**Causal edges**

- Fast $f$ + fast solver for $B$ → fast solver for $A$.
- Therefore $B$ easy → $A$ easy, and $A$ hard → $B$ hard.
- To show your problem is hard, reduce **known hard → yours**.

**Boundary conditions**

- A reduction transfers hardness. It doesn't create it: you need a source problem that is hard, or assumed to be.
- The polynomial limit matters. A translator allowed exponential time could solve $A$ itself (for problems solvable in that time) and then output a fixed yes- or no-instance.
- The translator never needs to know the answer. It only has to preserve it.
- In the backward proof, start from **any** solution of $f(x)$, not only from one you built in the forward proof.
