## NP-completeness and a chain of reductions

### Advance Organizer

**Where we are.** Last unit showed that a reduction $A \le_p B$ turns every instance of $A$ into an instance of $B$ in polynomial time, with yes mapping to yes and no to no. So if $B$ is easy then $A$ is easy, and if $A$ is hard then $B$ is hard.

**The problem this unit solves.** Hardness only travels along reductions, so we need a starting point and a method for extending it. The starting point is a problem that is hard for the whole class NP. The method is to build one gadget reduction at a time.

**The one new definition.** A decision problem $B$ is **NP-complete** when both halves hold:

1. **Membership:** $B$ is in NP, so a yes-answer has a certificate that a polynomial-time verifier can check.
2. **Hardness:** every problem $A$ in NP satisfies $A \le_p B$.

We take as given that SAT is NP-complete (the Cook–Levin theorem) and that its restricted form 3-SAT, defined below, is too. The unit's chain is:

$$
\text{3-SAT} \;\le_p\; \text{Independent Set} \;\le_p\; \text{Vertex Cover}
$$

> [!question] Entry Prediction  
> A **3-SAT** instance is a formula that is an AND of **clauses**, where each clause is an OR of three **literals**. A literal is a variable $x$ or its negation $\neg x$. The question is whether some true/false assignment makes every clause true.
>
> You want to turn such a formula into a graph question of the form "does a set of $k$ vertices exist with no edge between any two of them?" Predict two things:  
> (a) what the vertices should be and what $k$ should be, and  
> (b) what the edges must prevent, so that picking vertices behaves like choosing which literals are true.
>
> > [!check]- Answer & Why  
> > **(a)** Make one vertex per literal occurrence, grouped by clause, and set $k$ to the number of clauses $m$. A satisfying assignment needs at least one true literal in every clause, so "one chosen vertex per clause" is the natural target.
> >
> > **(b)** Two things must be prevented. First, two vertices from the same clause must not both be chosen, or one clause could use up the budget $k$ while another gets nothing. Second, $x$ and $\neg x$ must not both be chosen, because no assignment makes both true. Edges forbid exactly these choices, since an independent set cannot contain both ends of an edge. The rest of the unit builds this prediction out.

### Concrete-to-Abstract Model

#### Concrete: the two graph problems on a tiny graph

Take the path $P - Q - R - S$ (three edges).

- **Independent Set (IS):** given a graph $G$ and a number $k$, is there a set of exactly $k$ vertices with no edge between any two of them? Here $\{P, R\}$ works. Any subset of an independent set is still independent, so "exactly $k$" and "at least $k$" ask the same question.
- **Vertex Cover (VC):** given $G$ and $k$, is there a set of exactly $k$ vertices such that every edge has at least one endpoint in the set? Here $\{Q, S\}$ works.

Notice that $\{Q, S\}$ is exactly the set of vertices *left out* of $\{P, R\}$. We will explain why that is not a coincidence.

#### Representational: the 3-SAT to IS gadget on a real formula

Use $\varphi = (x \vee y \vee z) \wedge (\neg x \vee \neg y \vee z) \wedge (\neg x \vee y \vee \neg z)$, with $m = 3$ clauses.

- **Clause gadget:** for each clause, make a triangle with one vertex per literal. Any two triangle vertices are adjacent, so at most one vertex per triangle can be chosen.
- **Conflict edges:** join every vertex labelled $x$ to every vertex labelled $\neg x$ in other clauses.
- **Target:** $k = m = 3$.

```mermaid
graph LR
  subgraph C1["Clause 1: x or y or z"]
    a1["x"] --- a2["y"]
    a2 --- a3["z"]
    a3 --- a1
  end
  subgraph C2["Clause 2: not x or not y or z"]
    b1["¬x"] --- b2["¬y"]
    b2 --- b3["z"]
    b3 --- b1
  end
  subgraph C3["Clause 3: not x or y or not z"]
    c1["¬x"] --- c2["y"]
    c2 --- c3["¬z"]
    c3 --- c1
  end
  a1 -.- b1
  a1 -.- c1
  a2 -.- b2
  c2 -.- b2
  a3 -.- c3
  b3 -.- c3
```

Solid edges are triangle edges (9 in total). Dotted edges are conflict edges (6 in total).

#### Abstract: the invariant behind the gadget

**Claim.** $\varphi$ is satisfiable if and only if the graph $G_\varphi$ has an independent set of size $m$.

| Gadget | What it enforces | What breaks without it |
| --- | --- | --- |
| Triangle per clause | At most one pick per clause, so $m$ picks means exactly one per clause | A single clause could supply two picks while another clause gets none |
| Conflict edge $x \leftrightarrow \neg x$ | The picked literals never contradict each other | You could "make $x$ and $\neg x$ both true" |
| $k = m$ | Every clause is forced to contribute a pick | Picking nothing would "succeed" |

**Transfer lemma.** If $C$ is NP-complete, $C \le_p B$, and $B$ is in NP, then $B$ is NP-complete. Take any $A$ in NP. Hardness of $C$ gives $A \le_p C$ by some map $f$, and we have $C \le_p B$ by a map $g$. Then $g \circ f$ sends yes-instances of $A$ to yes-instances of $B$ and no-instances to no-instances. It runs in polynomial time because $f$'s output is at most polynomially large, and $g$ is polynomial in that size.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the whole chain on $\varphi$

**Step 1, build.** $G_\varphi$ has $3m = 9$ vertices, 9 triangle edges and 6 conflict edges, with $k = 3$. *Rationale:* every piece comes from a rule applied locally, so the construction never has to search for an assignment.

**Step 2, yes maps to yes (satisfiable ⇒ independent set).** Take the assignment $x = F, y = T, z = F$.

- Clause 1 is true via $y$, clause 2 via $\neg x$, and clause 3 via $\neg x$.
- Choose one true-literal vertex from each triangle: $y$ in clause 1, $\neg x$ in clause 2 and $\neg x$ in clause 3.
- They are in different triangles, so no triangle edge joins them.
- No conflict edge joins them either. A conflict edge would need a chosen $v$ and a chosen $\neg v$, and both cannot be true under one assignment.
- So we have an independent set of size 3.

**Step 3, yes pulls back (independent set ⇒ satisfiable).** Take the independent set $\{z \text{ in clause 1},\ \neg x \text{ in clause 2},\ y \text{ in clause 3}\}$.

- Two vertices in one triangle would be adjacent, so each triangle holds at most one chosen vertex.
- We have 3 chosen vertices and 3 triangles, so each triangle holds exactly one.
- Set every chosen literal to true: $z = T$, $x = F$, $y = T$. This is consistent, because a chosen $v$ together with a chosen $\neg v$ would have been joined by a conflict edge.
- Every clause now has a true literal: clause 1 via $z$, clause 2 via $\neg x$, clause 3 via $y$.
- Variables not mentioned by any chosen literal may be set arbitrarily.

**Step 4, cost.** There are $3m$ vertices and at most $\binom{3m}{2}$ edges. Writing them out takes time polynomial in the formula's length.

**Step 5, membership.** IS is in NP. The certificate is the set of $k$ vertices, and the verifier checks every pair against the edge list in polynomial time. With Steps 2–4 and the transfer lemma, **IS is NP-complete**.

**Step 6, IS to VC by complement.** For a graph with vertex set $V$ and $|V| = n$, a set $S$ is independent exactly when no edge has both endpoints in $S$. That holds exactly when every edge has an endpoint outside $S$, which says that $V \setminus S$ is a vertex cover. So the reduction maps $(G, k)$ to $(G, n - k)$.

- On $G_\varphi$ we have $n - k = 9 - 3 = 6$.
- The independent set $\{y_1, \neg x_2, \neg x_3\}$ from Step 2 has the other six vertices as its cover. Spot-check the dotted edge $y_1 - \neg y_2$: $\neg y_2$ is in the cover.
- VC is in NP, since the certificate is the vertex set and the verifier checks every edge. So **VC is NP-complete**.

#### Faded practice

> [!question] Faded Step  
> Let $\psi = (a \vee b \vee c) \wedge (\neg a \vee \neg b \vee \neg c)$.  
> (i) Give the vertex count, the number of triangle edges, the conflict edges, and $k$ for $G_\psi$.  
> (ii) Pick an independent set of size $k$ and read off an assignment.  
> (iii) State the vertex-cover target $k'$.
>
> > [!check]- Answer & Why  
> > (i) There are 6 vertices and $2 \times 3 = 6$ triangle edges. The conflict edges are $a_1 - \neg a_2$, $b_1 - \neg b_2$ and $c_1 - \neg c_2$, 3 in total, where the subscript is the clause number. Since $m = 2$, we have $k = 2$.
> >
> > (ii) Choose $\{a_1, \neg b_2\}$. They sit in different triangles and no conflict edge joins them, because $a$ and $\neg b$ are different variables. Read off $a = T$, $b = F$ and set $c$ arbitrarily. Clause 1 is true via $a$ and clause 2 via $\neg b$.
> >
> > (iii) $k' = n - k = 6 - 2 = 4$. The complement $\{b_1, c_1, \neg a_2, \neg c_2\}$ covers all 9 edges.
> >
> > *Why:* each step reuses the rule from the worked example, and the $k' = n - k$ arithmetic is the only new calculation.

#### Misconception repair

**"A problem in NP is automatically NP-complete."** Membership is only the first half of the definition. Every problem solvable in polynomial time is also in NP, because the verifier can ignore the certificate and solve the problem itself. For example, "is this list sorted?" is in NP. If it were NP-complete, every NP problem would reduce to it, and the polynomial-time sorted-check would then solve every NP problem in polynomial time. That would settle P = NP in the affirmative, which is an open question and widely believed to be false. So the hardness half needs its own evidence, namely a reduction from a known NP-complete problem.

**"NP-complete problems can never be solved, so exact search and heuristics are pointless."** NP-completeness is a statement about *all inputs of growing size*. No polynomial-time algorithm is known for any NP-complete problem, and whether one exists is the P versus NP question. It does not say that individual instances are out of reach.

- Brute force over $2^{20} \approx 10^6$ subsets is instant.
- Backtracking with pruning solves many large instances.
- Modern SAT solvers routinely handle large practical formulas.
- Restricted inputs can be easy: independent set on a tree is solvable in polynomial time by dynamic programming over tree nodes.

What NP-completeness tells you is to stop hunting for a clean polynomial algorithm that works on every input. Spend the effort on pruned exact search, special structure, or approximate answers instead.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Direction  
> A classmate "proves" that Independent Set is NP-complete by building, from any graph $G$ and number $k$, a 3-SAT formula that is satisfiable exactly when $G$ has an independent set of size $k$. They show it runs in polynomial time and is correct in both directions. Explain what this reduction does and does not establish, and say which reduction direction would be needed.
>
> > [!check]- Answer & Why  
> > It shows IS $\le_p$ 3-SAT. That means that if 3-SAT were easy, then IS would be easy, so IS is *no harder than* 3-SAT. It says nothing new about IS being hard. In fact, since 3-SAT is NP-complete, every NP problem, IS included, already reduces to it, so this reduction was guaranteed to exist.
> >
> > To prove IS is hard, you must reduce *from* a known NP-complete problem *to* IS, as in 3-SAT $\le_p$ IS. Only then does "IS easy" imply "3-SAT easy", which would make all of NP easy.

> [!question] Exit Check 2: Novel application  
> **Clique** asks: given a graph $G$ and a number $k$, are there $k$ vertices that are *all pairwise adjacent*? The **complement graph** $\overline{G}$ has the same vertices, with two vertices adjacent in $\overline{G}$ exactly when they are *not* adjacent in $G$. Using only the NP-completeness of Independent Set, write a complete proof that Clique is NP-complete.
>
> > [!check]- Answer & Why  
> > **1. Membership.** The certificate is the $k$ vertices. The verifier checks all $\binom{k}{2}$ pairs against the edge list in polynomial time.
> >
> > **2. Source problem.** Independent Set, which is NP-complete from the chain above.
> >
> > **3. Map.** $(G, k) \mapsto (\overline{G}, k)$.
> >
> > **4. Yes ⇒ yes.** If $S$ is independent in $G$ with $|S| = k$, then every pair in $S$ is non-adjacent in $G$, so every pair is adjacent in $\overline{G}$. Hence $S$ is a clique of size $k$ in $\overline{G}$.
> >
> > **5. Yes pulls back.** If $S$ is a clique of size $k$ in $\overline{G}$, then every pair in $S$ is non-adjacent in $G$, so $S$ is independent in $G$.
> >
> > **6. Cost.** Writing out $\overline{G}$ means examining each of the $\binom{n}{2}$ vertex pairs once, which is polynomial.
> >
> > *Why this is complete:* the transfer lemma applies because Clique is in NP and an NP-complete problem reduces to it. The reduction runs *from* the known hard problem *to* the new one, with both directions argued separately.

### Retention Anchors

**Core primitives**

- **NP-complete** = in NP (membership) and every NP problem reduces to it (hardness).
- **Gadget reduction:** triangles force one pick per clause, conflict edges force consistency, and $k = m$ forces every clause to be served.
- **Complement trick:** $S$ is independent in $G$ iff $V \setminus S$ is a vertex cover, so $(G, k) \mapsto (G, n - k)$.

**Causal edges**

- Hardness flows *along* the reduction arrow, from the known-hard problem to the new one. The transfer lemma holds because polynomial maps compose into polynomial maps.
- Triangles plus conflict edges make "independent set of size $m$" and "satisfying assignment" correspond in both directions.
- Membership in NP, via a certificate and verifier, is a separate obligation from the reduction. Both are required.

**The proof checklist (to prove $B$ NP-complete)**

1. Show $B$ is in NP: state the certificate and a polynomial-time verifier.
2. Choose a known NP-complete problem $C$.
3. Define a map from instances of $C$ to instances of $B$.
4. Prove yes ⇒ yes.
5. Prove yes pulls back (a yes-instance of $B$'s image gives a yes-instance of $C$).
6. Show the map runs in polynomial time.
7. Conclude by the transfer lemma.

**Boundary conditions**

- Being in NP does not make a problem NP-complete. Easy problems are in NP too, and a reduction is needed for hardness.
- NP-complete describes worst-case growth over all inputs. It does not mean that every instance is intractable or that heuristics are pointless.
- Reducing *to* a known-hard problem proves nothing about hardness. Reduce *from* it.
