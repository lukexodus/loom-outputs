## Decision problems, polynomial time, and certificates

### Advance Organizer

**Where this fits.** Through the first eleven chapters, every problem got an algorithm and a cost function $T(n)$. Chapter 12 asks a different question: for problems where our best algorithms are slow, how do we say precisely what "hard" means? This unit builds three words for that: **decision problem**, **P**, and **NP**.

**Four refreshers you will need:**

- *Cost model* (ch01.it02): we count primitive steps as a function of the input size.
- *Knapsack* (ch09.it06): the dynamic program runs in $\Theta(nW)$, which is polynomial in the *number* $W$ but exponential in the number of *bits* of $W$ (pseudo-polynomial).
- *Specifications* (ch03.it01): a contract of precondition and postcondition, where tests can expose bugs but cannot prove their absence. A verifier needs such a contract with correctness in both directions.
- *Graphs* (ch07.it01): vertices joined by edges. A graph is a model, and a path or set of vertices is a claim about it.

**The problem this unit solves.** Some problems seem to have the property that checking a proposed answer is quick, while finding one looks like searching an astronomical space. We need a vocabulary that captures "quick to check" and "quick to solve" separately, so we can ask whether they are the same.

> [!question] Entry Prediction  
> Six guests sit around a round table, numbered $0,\dots,5$. Neighbours (including $5$ and $0$) quarrel. You want to invite a group in which *no two guests quarrel*. Such a group is called an **independent set**.
>
> Predict, before reading on: (a) a friend hands you the group $\{0,2,4\}$ and says it works. Roughly how many things must you check? (b) With no hint, you must decide whether a valid group of size $4$ exists. If the table had $100$ guests instead of $6$, how would the work of (a) and the work of a brute-force answer to (b) each grow?

> [!check]- Answer & Why  
> (a) You check each of the $6$ quarrel pairs once to see whether both ends are in the group. That is a handful of steps, and with $100$ guests it is about $100$ pair checks, so it grows gently with the input. (b) Brute force tries every subset of guests. By the product rule (each guest is in or out) there are $2^{6}=64$ subsets here but $2^{100}\approx 1.3\times 10^{30}$ for $100$ guests. Checking is cheap, while this particular way of searching explodes. Whether a *cleverer* search exists is exactly the open question this chapter circles.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

The round table is a graph. Guests are **vertices**, and a quarrel between neighbours is an **edge**. Using 0-based labels, the edges are $(0,1),(1,2),(2,3),(3,4),(4,5),(5,0)$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 225" role="img" aria-labelledby="t1" style="max-width:320px;width:100%;height:auto">  
<title id="t1">(svg_diagram) Six-cycle graph on vertices 0 to 5 with vertices 0, 2, 4 highlighted as an independent set</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="150" y1="30" x2="219" y2="70" />  
<line x1="219" y1="70" x2="219" y2="150" />  
<line x1="219" y1="150" x2="150" y2="190" />  
<line x1="150" y1="190" x2="81" y2="150" />  
<line x1="81" y1="150" x2="81" y2="70" />  
<line x1="81" y1="70" x2="150" y2="30" />  
</g>  
<g stroke="currentColor" stroke-width="2">  
<circle cx="150" cy="30" r="16" fill="`#2563eb`" />  
<circle cx="219" cy="70" r="16" fill="none" />  
<circle cx="219" cy="150" r="16" fill="`#2563eb`" />  
<circle cx="150" cy="190" r="16" fill="none" />  
<circle cx="81" cy="150" r="16" fill="`#2563eb`" />  
<circle cx="81" cy="70" r="16" fill="none" />  
</g>  
<g font-family="sans-serif" font-size="14" text-anchor="middle">  
<text x="150" y="35" fill="`#ffffff`">0</text>  
<text x="219" y="75" fill="currentColor">1</text>  
<text x="219" y="155" fill="`#ffffff`">2</text>  
<text x="150" y="195" fill="currentColor">3</text>  
<text x="81" y="155" fill="`#ffffff`">4</text>  
<text x="81" y="75" fill="currentColor">5</text>  
<text x="150" y="220" fill="currentColor" font-size="12">Filled vertices: the group S = {0, 2, 4}</text>  
</g>  
</svg>

#### Step 2: Representational check

To confirm $S=\{0,2,4\}$, walk the edge list and ask "are both ends in $S$?"

| Edge | Ends in $S$? | Verdict |
| --- | --- | --- |
| (0,1) | 0 yes, 1 no | fine |
| (1,2) | 1 no, 2 yes | fine |
| (2,3) | 2 yes, 3 no | fine |
| (3,4) | 3 no, 4 yes | fine |
| (4,5) | 4 yes, 5 no | fine |
| (5,0) | 5 no, 0 yes | fine |

No edge has both ends inside $S$, so $S$ is independent.

#### Step 3: Abstract definitions

- An **independent set** of a graph $G$ is a set of vertices with no edge between any two of them.
- A **decision problem** is a question whose answer is only *yes* or *no*, asked about an **instance** (a specific input). The problem is the family of all instances.

### Worked Example A: recasting an optimization problem as a decision problem

**Optimization version.** *Input:* a graph $G$. *Output:* the size of the largest independent set. The answer is a number, so this is not a decision problem.

**Decision version (Independent Set).** *Input:* a graph $G$ **and a number $k$**. *Question:* does $G$ have an independent set with at least $k$ vertices? Answer yes or no.

**Why $k$ moves into the input.** A yes/no question needs a threshold to compare against. The threshold is written in bits, so it counts toward the input size.

**Why we lose almost nothing.** Two causal facts connect the versions:

1. Any subset of an independent set is independent (removing vertices cannot create an edge). So if the answer for $k$ is *yes*, it is *yes* for every smaller $k$. The answers look like $\text{yes},\dots,\text{yes},\text{no},\dots,\text{no}$ as $k$ runs from $0$ to $n$.
2. That monotone shape lets us binary search the boundary. With $n+1$ candidate values of $k$, halving needs at most $\lfloor\log_2(n+1)\rfloor+1$ decision calls.

Conversely, anyone who can compute the largest size answers a decision query with a single comparison. The two versions are therefore within a modest factor of each other, so we study the yes/no form. (Recovering the set itself, not just its size, takes extra care that we set aside.)

### Worked Example B: tracing a verifier

A **certificate** is a piece of evidence handed over with a claim ("here is a group that works"). A **verifier** is an algorithm that receives the instance *and* the certificate and answers accept or reject. For Independent Set, the instance is $(G,k)$ and the certificate is a list $S$ of vertices.

```
verify_IS(V, edges, k, S):
    inS = array of V booleans, all False
    count = 0
    for v in S:                       # phase 1: read the certificate
        if v < 0 or v >= V: return False
        if not inS[v]:
            inS[v] = True
            count += 1
    if count < k: return False        # too few distinct vertices
    for (u, w) in edges:              # phase 2: test every edge
        if inS[u] and inS[w]: return False
    return True
```

**Trace** on $V=6$, $k=3$, $S=[0,2,4]$:

- Phase 1 marks $0,2,4$ and gets `count = 3`, so `count < k` is false and we continue.
- Phase 2 tests the six edges. By the table above, none has both ends marked, so the function returns `True`.

**Cost.** Phase 1 is $O(|S|)$, the array setup is $O(V)$, and phase 2 is $O(E)$. Total: $O(|S|+V+E)$, which is polynomial in the input size.

**Why it is correct.** In phase 2, the loop invariant is "no edge among the first $i$ processed has both ends in $S$". It holds before the loop (nothing processed) and is maintained (the next edge either passes or we return `False`). At exit, all edges were processed, so $S$ is independent.

#### Faded Example 1

> [!question] Faded Step: a failing certificate  
> Run `verify_IS` on the same graph with $k=3$ and certificate $S=[0,1,3]$. (1) What is `count` after phase 1? (2) At which edge does phase 2 stop, and what is returned? (3) Does this rejection prove that *no* independent set of size $3$ exists?

> [!check]- Answer & Why  
> (1) `count = 3`, because the three vertices are distinct and valid, so phase 1 passes. (2) Phase 2 reads edges in order. The very first edge $(0,1)$ has both ends marked, so the function returns `False` immediately. (3) No. The rejection says only that *this* certificate is bad. The earlier certificate $[0,2,4]$ shows a size-$3$ set exists. A verifier is sound when a *yes*-instance has some accepted certificate, and it only claims that *no* certificate is accepted for *no*-instances.

#### Faded Example 2

> [!question] Faded Step: a verifier for decision Knapsack  
> Decision Knapsack: given item weights and values, a capacity $W$, and a target value $T$, is there a set of items with total weight $\le W$ and total value $\ge T$? Items (weight, value): $(4,10),(3,7),(5,12)$; $W=8$, $T=17$. Take the certificate "items $\{0,1\}$". (1) Write the verifier's steps. (2) Does it accept? What about certificate $\{0,2\}$? (3) If every number has at most $b$ bits, what is the verifier's cost?

> [!check]- Answer & Why  
> (1) Add the chosen weights, add the chosen values, then accept exactly when weight $\le W$ and value $\ge T$. (2) $\{0,1\}$: weight $4+3=7\le 8$ and value $10+7=17\ge 17$, so accept. $\{0,2\}$: weight $4+5=9>8$, so reject. (3) At most $n$ additions of $b$-bit numbers, plus two comparisons, so $O(nb)$. This is polynomial in the *bit length* of the input. That is why checking a Knapsack answer is fast even though the $\Theta(nW)$ dynamic program is not polynomial in bits (shown below).

### First-Principles Mechanism & Misconceptions

#### Class P: measured in input bits

**P** is the set of decision problems that have an algorithm whose worst-case running time is $O(N^c)$ for some fixed constant $c$, where $N$ is the **input size in bits**. Reachability ("is there a path from $s$ to $t$?") is in P: a queue-driven search costs $O(V+E)$, which is at most proportional to the length of the graph's written description. Checking whether an array is sorted is also in P.

The words "in bits" matter because a number is not its own size. The number $W$ is *written* with about $\log_2 W$ bits. Adding one bit to the encoding can double the value.

#### Class NP: verifiable in polynomial time

**NP** is the set of decision problems $D$ with a verifier $V$ such that:

- *(Fast.)* $V(x,c)$ runs in time polynomial in the size of $x$, and certificates are of length polynomial in the size of $x$.
- *(Yes-instances.)* $x$ is a yes-instance $\iff$ **there exists** a certificate $c$ with $V(x,c)=\text{accept}$.
- *(No-instances.)* Negating the quantifier: $x$ is a no-instance $\iff$ **for all** certificates $c$, $V(x,c)=\text{reject}$.

The quantifier order is the whole definition. The certificate is chosen *after* $x$, and only one good certificate is needed.

```mermaid
flowchart LR
  subgraph Solving["Solving: input is only the instance"]
    I1["Instance x"] --> S["Find the answer: brute force searches up to 2^n candidates"]
    S --> A1["yes / no"]
  end
  subgraph Verifying["Verifying: input is instance plus one candidate"]
    I2["Instance x"] --> V["Verifier V: polynomial time"]
    C["Certificate c: one candidate"] --> V
    V --> A2["accept / reject"]
  end
```

**P is inside NP.** If a problem is solvable in polynomial time, the verifier can ignore $c$ and just solve $x$ itself. So $\text{P}\subseteq\text{NP}$. Whether the two are *equal* is unresolved. Most researchers believe they differ, but that is a belief, not a theorem.

#### Verify versus solve

Verifying means handling **one** candidate. Brute-force solving means handling **all** $2^n$ candidates (each vertex in or out). At $10^9$ checks per second, $2^{100}$ checks take about $1.3\times10^{21}$ seconds, roughly $4\times10^{13}$ years. This does *not* prove the problem is hard, since a cleverer algorithm might exist. For Independent Set, no polynomial-time algorithm is known, and nobody has proved none exists. So "easy to verify" does **not obviously** mean "easy to solve", and it does not obviously mean the opposite either.

#### Misconception 1: "NP means not polynomial"

> [!question] Predict  
> Reachability is in P. Using only the definition of NP above, is Reachability in NP? If "NP" meant "not polynomial", what would that predict?

> [!check]- Answer & Why (Refute and Repair)  
> **Refute.** Reachability has a verifier: certificate = a path, verifier = check each consecutive pair is an edge, in polynomial time. So it is in NP *and* in P. If NP meant "not polynomial", no problem could be in both, so that reading contradicts the facts. **Repair.** NP is a historical abbreviation for "nondeterministic polynomial time", a machine model we do not need here. What the definition says is: *a yes-answer has a short, quickly checkable proof*. NP *contains* P. Do not read the letters as "not polynomial".

#### Misconception 2: "Pseudo-polynomial time counts as polynomial time"

> [!question] Predict  
> Knapsack's dynamic program takes about $nW$ steps. With $n=50$ items and $W=2^{40}\approx 10^{12}$ (a number that takes only $40$ bits to write), is this polynomial time? What happens to the step count if the encoding grows by one bit?

> [!check]- Answer & Why (Refute and Repair)  
> **Refute.** The step count is about $50\cdot 2^{40}\approx 5.5\times10^{13}$. One extra bit doubles $W$, so the time doubles with each added bit. By the *doubling test*, a cost that doubles per bit of input is exponential in the input size, i.e. like $2^{b}$ for a $b$-bit $W$. **Repair.** "Pseudo-polynomial" means polynomial in the numeric *value* $W$ but exponential in its bit length. P is defined in bits. So the DP does not show decision Knapsack is in P. No polynomial-time algorithm in bits is known for it, though it *is* in NP by Faded Example 2.

### Contrasting Cases

| Case | Decision question | Certificate | Verifier cost | Known algorithm status |
| --- | --- | --- | --- | --- |
| **Reachability** | Is there a path from $s$ to $t$? | the path (could even be empty) | $O(V+E)$ | in P (BFS in $O(V+E)$) |
| **Independent Set** | Does $G$ have an independent set of size $\ge k$? | the set $S$ | $O(\lvert S\rvert+V+E)$ | in NP; no polynomial algorithm known |
| **Knapsack (decision)** | Items with weight $\le W$ and value $\ge T$? | the chosen items | $O(nb)$ for $b$-bit numbers | in NP; DP is only pseudo-polynomial |
| *Non-example 1* | "What is the *largest* independent set size?" | n/a | n/a | not a decision problem (answer is a number), so neither P nor NP as defined |
| *Non-example 2* | "Is it true that *no* independent set of size $k$ exists?" | none known | n/a | no short checkable proof is known; that is *not* the same as one provably not existing |

**What varies and what stays fixed.** The three rows have different shapes (empty certificate, a vertex set, an item set) and different algorithmic status. The fixed element is the *form* of the guarantee: a yes-answer comes with something short that a polynomial-time check accepts. Non-example 2 reverses the question and the guarantee disappears, because the verifier would need to rule out *all* sets at once.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State, in your own words, the three conditions a verifier must satisfy for a decision problem to be in NP. Then say why "this graph has *no* independent set of size 4" does not automatically fit.

> [!check]- Answer & Why  
> (i) The verifier runs in polynomial time and certificates have polynomial length. (ii) Every yes-instance has *some* certificate it accepts. (iii) For every no-instance, *every* certificate is rejected. The "no independent set" claim fails to fit because we would need a short piece of evidence for a universal statement ("every size-4 subset contains an edge"). Checking each of the exponentially many subsets is not a quick check, and no short alternative evidence is known.

> [!question] 2. Discrimination  
> An algorithm decides whether the number $N$ (written with $b$ bits) is prime: `for d = 2 to N-1: if N mod d == 0, return "composite"`; otherwise return "prime". It uses about $N$ iterations. Is this a polynomial-time algorithm in the sense of P? Does it show primality is not in P?

> [!check]- Answer & Why  
> It is not polynomial in the input size. $N\approx 2^{b}$, so about $2^{b}$ iterations, and each extra bit doubles the work. It does *not* show primality is outside P, because that only describes this one algorithm. (A different algorithm, from 2002, does decide primality in polynomial time, which illustrates why a slow algorithm proves nothing about the problem.) The trap is the same as pseudo-polynomial time: counting steps in the *value* of a number instead of its bit length.

> [!question] 3. Novel transfer  
> From the DP chapter, *longest simple path* is the optimization problem "find the longest path that never repeats a vertex". (a) Write its decision version. (b) Give a certificate. (c) Describe a verifier and its cost.

> [!check]- Answer & Why  
> (a) Input: a graph $G$ and a number $k$. Question: is there a simple path with at least $k$ edges? The threshold $k$ enters the input exactly as in Independent Set. (b) The certificate is the sequence of vertices $v_0,v_1,\dots,v_m$. (c) The verifier checks that $m\ge k$, that no vertex appears twice (mark an array, $O(V+m)$), and that every consecutive pair $(v_i,v_{i+1})$ is an edge ($O(E)$ with a scan, or $O(m)$ with a matrix). Total is polynomial, so the problem is in NP. Nothing here says it is solvable quickly: the DP chapter showed the problem lacks optimal substructure.

> [!question] 4. Spiral link (Knapsack and the cost model)  
> In two sentences, explain why decision Knapsack is in NP, even though the $\Theta(nW)$ dynamic program does not put it in P. Use input size in bits.

> [!check]- Answer & Why  
> The verifier only adds up $n$ chosen weights and values and compares, which costs $O(nb)$ for $b$-bit numbers, polynomial in the bit length. The DP's table has about $W=2^{b}$ rows, so its cost doubles per extra bit of $W$, which is exponential in the input size measured in bits even though it is polynomial in the value $W$.

### Retention Anchors

**Lean primitives**

- *Decision problem*: an instance in, yes/no out. Optimization recasts as decision by adding a threshold $k$ to the input.
- *P*: solvable in time $O(N^c)$, $N$ measured in **bits**.
- *Certificate*: short evidence attached to a yes-claim. *Verifier*: polynomial-time check of (instance, certificate).
- *NP*: yes-instances have a short certificate a polynomial-time verifier accepts, and no-instances have none.

**Causal edges**

- Subsets of an independent set are independent $\Rightarrow$ yes/no answers are monotone in $k$ $\Rightarrow$ binary search gives the optimum with $\lfloor\log_2(n+1)\rfloor+1$ decision calls.
- A solver can ignore the certificate $\Rightarrow$ $\text{P}\subseteq\text{NP}$.
- Verifying handles one candidate; brute-force solving handles $2^n$. Whether a cleverer search exists is open, so "easy to verify" does not obviously mean "easy to solve".

**Refuted misconceptions**

- NP does **not** mean "not polynomial": it contains P, and the name comes from a machine model.
- Pseudo-polynomial time is **not** polynomial time: one extra bit doubles $W$, so $\Theta(nW)$ is exponential in the bit length.
