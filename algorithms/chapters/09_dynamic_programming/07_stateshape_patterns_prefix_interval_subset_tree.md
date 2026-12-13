## State-shape patterns: prefix, interval, subset, tree

### Advance Organizer

**Where this fits.** So far every dynamic programming (DP) table in this chapter was indexed by a *prefix*: "the first $j$ intervals" in weighted interval scheduling, "the first $i$ and first $j$ characters" in longest common subsequence, and "the first $i$ items with $w$ capacity left" in knapsack. A reminder on knapsack: its $\Theta(nW)$ cost is polynomial in the *number* $W$ but exponential in the number of *bits* needed to write $W$, which is what "pseudo-polynomial" means. A reminder on depth-first search (DFS): it explores recursively and records finish times, and a cycle-free directed graph has a topological order given by decreasing finish time.

**The problem this unit solves.** After enough prefix examples, it is tempting to believe that "DP means a table indexed by a prefix." That belief fails on the first unfamiliar problem. You need a way to *derive* the state instead of recalling a name.

**The one question.** After making one decision, *what is left to decide?* The shape of the leftover is the shape of the state. This unit introduces three ideas:

- **Prefix and suffix states** (one index): the leftover is one shorter piece of a sequence.
- **Interval states** (two indices): the leftover is one or more pieces cut from the middle of a sequence.
- **Subset and tree-node states**: the leftover is an unordered collection, or the part of a hierarchy below a node.

---

> [!question] Entry Prediction  
> **Setup.** A *matrix* is a rectangular grid of numbers. A $p \times q$ matrix has $p$ rows and $q$ columns. Three facts are all you need:
>
> 1. A $p\times q$ matrix can be multiplied by a $q\times r$ matrix (the inner numbers must match). The result is $p \times r$.
> 2. That multiplication costs $p \cdot q \cdot r$ unit-cost steps (each step multiplies two numbers).
> 3. Multiplication is *associative*: $(AB)C$ and $A(BC)$ give the same grid, so only the *cost* depends on where the parentheses go.
>
> Take $A$ of size $10\times100$, $B$ of size $100\times5$, and $C$ of size $5\times50$.
>
> **(a)** Compute the cost of $(AB)C$ and of $A(BC)$. Roughly how many times more expensive is the worse order?  
> **(b)** For a chain of $n$ matrices, you want a table whose entry $f(k)$ is "the cheapest cost to multiply the first $k$ matrices". Commit to a guess: will a one-index table like this be enough to find the best order for the whole chain?

> [!check]- Answer & Why  
> **(a)** $(AB)C$: $AB$ costs $10\cdot100\cdot5 = 5000$ and is a $10\times5$ matrix. Then $(AB)C$ costs $10\cdot5\cdot50 = 2500$. Total $7500$.  
> $A(BC)$: $BC$ costs $100\cdot5\cdot50 = 25000$ and is $100\times50$. Then $A(BC)$ costs $10\cdot100\cdot50 = 50000$. Total $75000$.  
> The bad order is **10 times** more expensive. The result is identical either way, so choosing the order is a pure optimization problem.
>
> **(b)** Most learners guess "yes" because every earlier table was a prefix table. It is **not enough**. The last multiplication splits the chain into a left piece and a right piece. The right piece is a *suffix*, not a prefix, and a prefix-only table never records its cost. The Misconceptions section below shows a numeric failure.

---

### Intuition to Formalism (Concreteness Fading)

#### Shape 1: prefix and suffix states

**Concrete.** In weighted interval scheduling you sort intervals by finish time and decide about the last interval $j$: take it or skip it. Skipping leaves "the first $j-1$ intervals". Taking it leaves "the first $p(j)$ intervals", where $p(j)$ is the last interval that ends before $j$ starts. Both leftovers are *the same problem on a shorter front part of the list*.

**Representational.** The table has one row of $n+1$ cells. Cell $j$ depends only on cells to its left.

| $j$ | 0 | 1 | 2 | … | $n$ |
| --- | --- | --- | --- | --- | --- |
| leftover after deciding about item $j$ | – | prefix of 0 | prefix of 1 | … | prefix of $n-1$ |

**Abstract rule.** If a decision *peels one item off one end* of a sequence, what remains is again a contiguous piece anchored at the *other* end. A single index names it:

- peel from the back and you get a **prefix** state $f(j)$;
- peel from the front and you get a **suffix** state $g(j)$.

The two are mirror images, so choose whichever makes the recurrence read naturally. With two sequences, as in longest common subsequence, you get one index per sequence. With a resource as well, as in knapsack, you add one index for it.

> [!warning] Boundary  
> Prefix states work only when every decision touches an *end*. If a decision acts on the *middle* of the sequence, the leftover has two pieces, and one index cannot name two pieces.

---

#### Shape 2: interval states (matrix-chain ordering)

**Concrete.** Let $A_1, A_2, A_3, A_4$ be matrices with $A_i$ of size $d_{i-1}\times d_i$. Take $d = (d_0,d_1,d_2,d_3,d_4) = (4,10,3,12,20)$, so $A_1$ is $4\times10$, $A_2$ is $10\times3$, $A_3$ is $3\times12$, and $A_4$ is $12\times20$. Neighboring sizes always match, so the chain is multipliable.

Ask the one question. *Decide which multiplication happens last.* It multiplies a left group $A_i\cdots A_k$ by a right group $A_{k+1}\cdots A_j$. Everything inside each group was settled by earlier multiplications. The leftover is **two separate smaller chains**, each cut from the middle of the original.

```mermaid
flowchart TD
  R["m(i,j): cheapest way to multiply A_i ... A_j"] -->|"last product splits at k"| L["m(i,k): left chain A_i ... A_k"]
  R -->|"last product splits at k"| Rt["m(k+1,j): right chain A_(k+1) ... A_j"]
  R -->|"plus one final product"| F["cost d_(i-1) * d_k * d_j"]
```

**State and recurrence.** Define $m(i,j)$ as the cheapest cost to multiply $A_i\cdots A_j$. The left group yields a $d_{i-1}\times d_k$ matrix and the right group yields a $d_k\times d_j$ matrix, so the final product costs $d_{i-1}d_kd_j$. This holds *however each group was parenthesized*, because a group's result size depends only on its end dimensions. Enumerating every split point $k$ gives:

$$
m(i,i)=0,\qquad m(i,j)=\min_{i\le k<j}\Big[m(i,k)+m(k+1,j)+d_{i-1}\,d_k\,d_j\Big]\quad(i<j).
$$

The answer lives in $m(1,n)$.

---

#### Worked Example: filling the interval table

Each cell needs *shorter* intervals, so fill by increasing length $L=j-i+1$.

**Length 2.** One split each:

- $m(1,2)=4\cdot10\cdot3=120$
- $m(2,3)=10\cdot3\cdot12=360$
- $m(3,4)=3\cdot12\cdot20=720$

**Length 3.** Two splits each:

- $m(1,3)$:
  - $k=1$: $0+m(2,3)+d_0d_1d_3=360+480=840$
  - $k=2$: $m(1,2)+0+d_0d_2d_3=120+144=264$
  - So $m(1,3)=264$.
- $m(2,4)$:
  - $k=2$: $0+m(3,4)+d_1d_2d_4=720+600=1320$
  - $k=3$: $m(2,3)+0+d_1d_3d_4=360+2400=2760$
  - So $m(2,4)=1320$.

**Length 4.** Three splits:

- $k=1$: $0+1320+d_0d_1d_4=1320+800=2120$
- $k=2$: $120+720+d_0d_2d_4=840+240=1080$
- $k=3$: $264+0+d_0d_3d_4=264+960=1224$
- So $m(1,4)=\mathbf{1080}$, achieved by $(A_1A_2)(A_3A_4)$.

| $i \backslash j$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| 1 | 0 | 120 | 264 | **1080** |
| 2 | – | 0 | 360 | 1320 |
| 3 | – | – | 0 | 720 |
| 4 | – | – | – | 0 |

**Cost.** There are $n(n+1)/2$ states. The number of (state, split) pairs is $\sum_{L=2}^{n}(n-L+1)(L-1)=\frac{n^3-n}{6}$, which is 10 for $n=4$. That matches the ten candidates we just evaluated. Each costs $O(1)$, so the total is $\Theta(n^3)$ (states times work per state).

---

#### Why the recurrence is correct

**Claim.** The recurrence computes the true minimum cost.

**Proof (strong induction on $L=j-i+1$).**

- *Base* ($L=1$): a single matrix needs no multiplication, so $m(i,i)=0$.
- *Step.* Assume the recurrence is correct for every interval shorter than $L$. Take any full parenthesization of $A_i\cdots A_j$. It has exactly one last multiplication, at some split $k$ with $i\le k<j$. Its cost is $\text{cost}(P)+\text{cost}(Q)+d_{i-1}d_kd_j$, where $P$ parenthesizes the left group and $Q$ the right group.
  - ($\ge$) $\text{cost}(P)\ge m(i,k)$ and $\text{cost}(Q)\ge m(k+1,j)$, because those are minima. They are correct *by the induction hypothesis*, since both intervals are shorter.
  - ($\le$) For the best $k$, plug in an optimal $P$ and $Q$. The total equals the formula.

**Cut-and-paste view.** If $P$ inside an optimal solution were *not* optimal for its group, swap in a cheaper $P'$. The total drops, which is a contradiction. This works only because the final product's cost does not depend on $P$ or $Q$. That independence is what makes the pieces separate subproblems.

---

#### Shape 3: subset states (assignment)

**Concrete.** Three workers (0, 1, 2) must each take a different one of three tasks (0, 1, 2). Entry $c[w][t]$ is the cost if worker $w$ does task $t$:

$$
c=\begin{pmatrix}9&2&7\\6&4&3\\5&8&1\end{pmatrix}
$$

Greedy fails here. Worker 0 grabs task 1 (cost 2). Worker 1 then grabs the cheaper remaining task 2 (cost 3). Worker 2 is stuck with task 0 (cost 5). Total $10$, but the optimum is $9$.

Ask the one question. *Decide which task worker $w$ takes.* The leftover is "the tasks nobody has taken yet", and they sit in **no order**. After worker 0 takes task 1, the leftover is $\{0,2\}$: not a prefix, not a suffix, not an interval. It is an arbitrary **subset**.

**Representing a subset.** Store a subset $S$ of $\{0,\dots,n-1\}$ as an $n$-bit binary number whose bit $t$ is 1 exactly when task $t$ is in $S$. This is a *bitmask*, and it gives $2^n$ possible states. Let $f(S)$ be the cheapest way for workers $0,\dots,|S|-1$ to cover exactly the tasks in $S$. The worker index is the number of 1-bits in $S$, so it needs no separate variable.

$$
f(\varnothing)=0,\qquad f(S)=\min_{t\in S}\Big[f(S\setminus\{t\})+c[\,|S|-1\,][t]\Big].
$$

The answer is $f(\{0,\dots,n-1\})$.

---

#### Worked Example: assignment on three tasks

Fill by increasing $|S|$. For each $S$, the last worker is $|S|-1$.

| $S$ | candidates (last worker takes $t$) | $f(S)$ |
| --- | --- | --- |
| $\{0\}$ | $c[0][0]=9$ | 9 |
| $\{1\}$ | $c[0][1]=2$ | 2 |
| $\{2\}$ | $c[0][2]=7$ | 7 |
| $\{0,1\}$ | $t{=}0$: $f(\{1\})+c[1][0]=2+6=8$; $t{=}1$: $f(\{0\})+c[1][1]=9+4=13$ | 8 |
| $\{0,2\}$ | $t{=}0$: $7+6=13$; $t{=}2$: $9+3=12$ | 12 |
| $\{1,2\}$ | $t{=}1$: $7+4=11$; $t{=}2$: $2+3=5$ | 5 |
| $\{0,1,2\}$ | $t{=}0$: $f(\{1,2\})+c[2][0]=5+5=10$; $t{=}1$: $12+8=20$; $t{=}2$: $f(\{0,1\})+c[2][2]=8+1=9$ | **9** |

The result $9$ matches the best of all six assignments, and the trace-back gives worker 0 → task 1, worker 1 → task 0, worker 2 → task 2.

**Cost.** There are $2^n$ states and at most $n$ choices of $t$ per state. Counting the 1-bits of $S$ takes at most $n$ more steps. Total: $O(n\cdot2^n)$. That is far better than the $n!$ orderings, but it is *exponential*, and it grows fast: $n=20$ gives $2^{20}=1{,}048{,}576$ states, while $n=40$ gives about $10^{12}$.

---

#### Shape 4: tree-node states

**Concrete.** A *rooted tree* is a tree with one node chosen as the *root*. Every other node has one *parent* (its neighbor toward the root), and the nodes hanging below a node are its *children*. Each node $v$ has a value $w(v)$. Choose nodes to maximize total value, but never choose a node together with its parent.

Ask the one question. *Decide whether to choose node $v$.* The leftover is the **subtrees under $v$'s children**. Different children's subtrees share no edges, so they are independent subproblems. The only way $v$'s decision reaches into a child is through one fact: *is $v$ chosen?* So the state is the node plus one yes/no flag.

**State and recurrence.** Let $\text{in}(v)$ be the best total inside $v$'s subtree when $v$ is chosen, and $\text{out}(v)$ the best when $v$ is not chosen:

$$
\text{in}(v)=w(v)+\sum_{c\in\text{children}(v)}\text{out}(c),\qquad \text{out}(v)=\sum_{c\in\text{children}(v)}\max\big(\text{in}(c),\text{out}(c)\big).
$$

A leaf has no children, so both sums are empty (equal to 0) and $\text{in}=w$, $\text{out}=0$. The answer is $\max(\text{in}(\text{root}),\text{out}(\text{root}))$.

---

#### Worked Example: a five-node tree

Root $r$ (value 5) has children $a$ (4) and $b$ (3). Node $a$ has children $c$ (6) and $d$ (1).

| node | in | out |
| --- | --- | --- |
| $c$ (leaf) | 6 | 0 |
| $d$ (leaf) | 1 | 0 |
| $b$ (leaf) | 3 | 0 |
| $a$ | $4+0+0=4$ | $\max(6,0)+\max(1,0)=7$ |
| $r$ | $5+\text{out}(a)+\text{out}(b)=5+7+0=12$ | $\max(4,7)+\max(3,0)=10$ |

The answer is $\max(12,10)=\mathbf{12}$, from $\{r,c,d\}$. No chosen node is the parent of another.

**Order of evaluation.** Each value needs its children's values first. Direct every edge from parent to child. A tree has no cycle, so this graph has no cycle and DFS finds no back edge. DFS from the root finishes every child before its parent, so processing nodes by *increasing* finish time (the reverse of the topological order) always has the needed values ready.

**Cost.** Each node does work proportional to its number of children. Every node except the root is a child exactly once, so the total is $O(n)$.

---

> [!question] Faded Example 1: matrix chain, you finish it  
> Dimensions $d=(2,5,4,3)$, so $A_1$ is $2\times5$, $A_2$ is $5\times4$, and $A_3$ is $4\times3$. Fill in:
>
> 1. $m(1,2)=d_0d_1d_2=\,?$ and $m(2,3)=d_1d_2d_3=\,?$
> 2. For $m(1,3)$, evaluate $k=1$ and $k=2$.
> 3. State the best $k$ and the parenthesization it gives.

> [!check]- Answer & Why
>
> 1. $m(1,2)=2\cdot5\cdot4=40$ and $m(2,3)=5\cdot4\cdot3=60$.
> 2. $k=1$: $m(1,1)+m(2,3)+d_0d_1d_3=0+60+2\cdot5\cdot3=90$. $k=2$: $m(1,2)+m(3,3)+d_0d_2d_3=40+0+2\cdot4\cdot3=64$.
> 3. The best is $k=2$ with cost $64$, i.e. $(A_1A_2)A_3$. Each term has a reason: $m(i,k)$ and $m(k+1,j)$ are the independent left and right chains, and $d_{i-1}d_kd_j$ is the final product, whose size depends only on the end dimensions.

> [!question] Faded Example 2: tree selection, you finish it  
> A path-shaped tree rooted at $x$: $x$ (value 2) has one child $y$ (value 5), and $y$ has one child $z$ (value 2). Compute $\text{in}$ and $\text{out}$ for $z$, then $y$, then $x$, and give the answer. Why must $z$ be handled before $x$?

> [!check]- Answer & Why
>
> - $z$: $\text{in}=2,\ \text{out}=0$.
> - $y$: $\text{in}=5+\text{out}(z)=5$, $\text{out}=\max(2,0)=2$.
> - $x$: $\text{in}=2+\text{out}(y)=4$, $\text{out}=\max(5,2)=5$.
> - Answer: $\max(4,5)=5$, choosing $y$ alone. This beats $\{x,z\}=4$, which is the tempting "take the ends" choice.
>
> $x$'s values read $y$'s values, which read $z$'s. In dependency terms, edges point from parent to child, so children must be finished first. That is the finish-time order from DFS.

---

### First-Principles Mechanism & Misconceptions

**Why the one question works.** A DP state is *the information the remaining decisions depend on*. After a decision, the remaining decisions form a smaller instance of the same problem. The shape of that instance (one piece at an end, two pieces from the middle, an unordered leftover, or independent subtrees) tells you which labels are enough to name it. A state is *sufficient* when two partial solutions that reach it have **identical futures**: the same options with the same future costs.

```mermaid
flowchart TD
  D["Make one decision"] --> Q{"What is left to decide?"}
  Q -->|"one shorter piece, anchored at an end"| P["Prefix or suffix state: one index"]
  Q -->|"two independent pieces cut from the middle"| I["Interval state: indices i and j"]
  Q -->|"an unordered leftover collection"| S["Subset state: a bitmask, 2^n states"]
  Q -->|"independent subtrees below a node"| T["Tree-node state: node plus a flag"]
```

**Boundary conditions.**

- *Base cases* are the smallest leftovers: a one-matrix interval ($m(i,i)=0$), the empty set ($f(\varnothing)=0$), and a leaf (empty sums).
- *The answer lives* at the *largest* leftover: $m(1,n)$, the full set, or the root.
- *Evaluation order* must follow dependencies. Intervals go by increasing length, subsets by increasing size, and trees children-first.

---

#### Misconception 1: "Every DP is a table indexed by a prefix"

> [!question] Predict  
> A student reasons: "DP means $f(k)$ over the first $k$ items. For matrix chains, let $f(k)$ be the best cost to multiply $A_1\cdots A_k$. Then $f(k)=f(k-1)+d_0\,d_{k-1}\,d_k$: multiply the running result by $A_k$." Run this on $d=(4,10,3,12,20)$. Does it return the correct $1080$?

> [!check]- Answer & Why (Refute)  
> $f(1)=0$, $f(2)=0+4\cdot10\cdot3=120$, $f(3)=120+4\cdot3\cdot12=264$, $f(4)=264+4\cdot12\cdot20=\mathbf{1224}\neq1080$.
>
> The recurrence only ever multiplies "everything so far" by the next matrix, so it considers a single order, $((A_1A_2)A_3)A_4$. It is the $k=3$ candidate we already saw. The optimum $(A_1A_2)(A_3A_4)$ multiplies a left group by a right group *that is itself a multi-matrix chain*. A prefix table has no entry for $A_3A_4$.

**Repair.** The decision "which product is last" leaves two pieces, so the state must name both ends: $(i,j)$. A prefix is just the special case $i=1$.

---

#### Misconception 2: "Adding more state variables is free"

> [!question] Predict  
> For assignment, a student proposes the state "(set of tasks used, worker index, and a flag for each task's cost)". Another says: "Just the set of used tasks is enough." Is the extra bookkeeping harmless? Compare how many states the bitmask has for $n=20$ and $n=30$.

> [!check]- Answer & Why (Refute)  
> It is not free. State counts **multiply**: if one variable takes $a$ values and another takes $b$, the table needs up to $a\cdot b$ cells. A subset variable alone has $2^n$ values. $n=20$ gives $1{,}048{,}576$ states. $n=30$ gives $2^{30}\approx1.07\times10^9$, which is a thousand times more, and every extra independent variable multiplies again.
>
> The exception is a variable that is a *function of the others*. The worker index is the number of 1-bits in $S$, so it adds no new states.

**Repair.** Add a variable only when the future *genuinely depends on it*, and delete any variable another one determines. Compare the typical sizes:

| State shape | Typical number of states |
| --- | --- |
| prefix | $n+1$ |
| two prefixes (LCS) | $(m+1)(n+1)$ |
| interval | $n(n+1)/2$ |
| tree node + flag | $2n$ |
| subset | $2^n$ |

A state that is too small gives *wrong answers* (Misconception 1). A state that is too large gives *correct but infeasible* algorithms (Misconception 2). The sufficiency test sits between them.

---

### Contrasting Cases

| Problem | Decision | What remains | State | # states | Verdict |
| --- | --- | --- | --- | --- | --- |
| Weighted interval scheduling | take or skip last interval | one shorter front part | prefix $j$ | $n+1$ | works |
| Matrix-chain ordering | which product is last | two independent chains | interval $(i,j)$ | $\approx n^2/2$ | works |
| Assignment | which task worker $w$ takes | unordered unused tasks | subset $S$ | $2^n$ | works, exponential |
| Tree selection | choose $v$ or not | independent child subtrees | node $v$ + flag | $2n$ | works, linear |
| **Non-example A:** matrix chain with prefix $k$ only | last product | right piece is not a prefix | $k$ | $n$ | **wrong** (1224 vs 1080) |
| **Non-example B:** assignment with worker index only | task for worker $w$ | *which tasks are taken* matters | $w$ | $n$ | **wrong**: two histories reach the same $w$ with different futures |

**What the contrast shows.**

- The first four rows differ in *shape*, yet each follows the same procedure: decision, then leftover, then labels.
- Both non-examples use a state that is too small, so two partial solutions share it but have *different futures*. The sufficiency test catches them.
- The interval and subset rows both need more than one index, but one is polynomial and the other is not. What matters is the *count of distinct leftovers*, not the number of variables.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, write the recurrence for $m(i,j)$ and its base case. State (a) what fixes the cost of the final product, and (b) why the two sides can be optimized independently.

> [!check]- Answer & Why  
> $m(i,i)=0$ and $m(i,j)=\min_{i\le k<j}[m(i,k)+m(k+1,j)+d_{i-1}d_kd_j]$.  
> (a) The final product multiplies a $d_{i-1}\times d_k$ result by a $d_k\times d_j$ result. A group's result size depends only on its end dimensions, so the cost is $d_{i-1}d_kd_j$ whatever happened inside the groups.  
> (b) Total cost = left cost + right cost + a term not depending on either. So a cheaper left parenthesization lowers the total without changing anything else, and the cut-and-paste argument forces each side to be optimal.

> [!question] 2. Discrimination  
> Name the state shape and the number of states (in terms of $n$) for each:  
> (a) A row of $n$ boxes with values $v_1,\dots,v_n$. On turn $t$ ($t=1,\dots,n$) you remove the leftmost or rightmost box and earn $t\cdot$value. Maximize the total.  
> (b) A company org chart (a rooted tree): invite a set of employees so nobody is invited together with their direct boss, maximizing total fun.  
> (c) Assign $n$ jobs to $n$ machines, one job per machine, with arbitrary pair costs.

> [!check]- Answer & Why  
> (a) **Interval** $(i,j)$, about $n^2/2$ states. After each removal, what remains is a contiguous run. The turn number is $t=n-(j-i)$, determined by $(i,j)$, so it is not an extra variable. The recurrence is $g(i,j)=\max\big(t\,v_i+g(i+1,j),\ t\,v_j+g(i,j-1)\big)$. This is an interval state *without* a split point, because each decision peels an end.  
> (b) **Tree node + flag**, $2n$ states: the same structure as the selection example.  
> (c) **Subset**, $2^n$ states: the leftover machines are an unordered set, as in assignment.

> [!question] 3. Novel transfer  
> Files with sizes $s_1,\dots,s_n$ sit in a row. A step merges two *adjacent* files into one whose size is the sum, and costs that sum. Find the cheapest total cost to merge everything into one file. Define the state, give the recurrence with base case, and compute the answer for sizes $(3,1,2)$. (Hint: let $P(t)=s_1+\dots+s_t$.)

> [!check]- Answer & Why  
> **State.** $g(i,j)$ is the cheapest cost to merge files $i..j$ into one. Asking "which merge is last?" leaves a left group and a right group, so the state is an **interval**.  
> **Recurrence.** $g(i,i)=0$ and
>
> $$
> g(i,j)=\min_{i\le k<j}\big[g(i,k)+g(k+1,j)\big]+S(i,j),\qquad S(i,j)=s_i+\dots+s_j=P(j)-P(i-1).
> $$
>
> The final merge always produces a file of total size $S(i,j)$ regardless of $k$, so $S$ sits outside the min. Computing $P$ once as an accumulator makes $S$ an $O(1)$ lookup, so the cost is $\Theta(n^3)$.  
> **Example $(3,1,2)$.** $S(1,3)=6$ and $g(2,3)=1+2=3$.
>
> - $k=1$: $0+g(2,3)+6=9$.
> - $k=2$: $g(1,2)+0+6=4+6=10$.  
>   The answer is $9$: merge $1$ and $2$ first (cost 3), then merge the result with $3$ (cost 6).

> [!question] 4. Spiral link (finding the state by enumerating choices; DFS and topological order)  
> (a) In the matrix-chain recurrence, why does a memoized recursive version never loop forever, even though $m(i,j)$ calls other $m$ values? (b) What would break if some state's recurrence referred back to *itself*? Connect your answer to cycles and topological order from DFS.

> [!check]- Answer & Why  
> (a) Every call from $m(i,j)$ goes to an interval of **strictly smaller length** $L=j-i+1$. Length is a nonnegative integer that strictly decreases along every call chain, i.e. a *variant*. By well-ordering it cannot decrease forever, so the recursion terminates at length 1.  
> (b) Draw each state as a vertex and each "needs the value of" relation as a directed edge. A self-reference or any dependency cycle means no state in the cycle can be computed first, so there is no valid evaluation order. Memoized recursion is a DFS on this dependency graph, and a back edge would reveal the cycle. When the graph is acyclic, decreasing DFS finish time is a topological order, and computing in *increasing* finish time produces dependencies first. That is exactly "by increasing length", "by increasing subset size", and "children before parents".  
> Choosing the state by *enumerating the last choice* is what guarantees the references point to smaller instances.

---

### Retention Anchors

**Lean primitives**

- State = the information the remaining decisions depend on; the **one question** is "what is left after one decision?"
- Prefix/suffix: one piece anchored at an end gives one index. Interval: two pieces from the middle give $(i,j)$. Subset: an unordered leftover gives a bitmask with $2^n$ states. Tree node: independent subtrees give node + flag.
- Matrix chain: $m(i,j)=\min_{i\le k<j}[m(i,k)+m(k+1,j)+d_{i-1}d_kd_j]$, with $\Theta(n^3)$ time.
- Cost = states × work per state.

**Causal edges**

- A decision in the middle *splits* the leftover in two, so one index is not enough, so the state becomes an interval.
- The final product's cost is independent of the inside parenthesization, so the sides are independent subproblems, so cut-and-paste proves optimal substructure.
- Every call goes to a strictly smaller leftover, so the dependency graph has no cycle, so a valid order exists (length, subset size, children-first).

**Refuted misconceptions**

- "Every DP is a prefix table" is false: prefix-only matrix chain returns $1224$ instead of $1080$ because the right group is not a prefix.
- "More state variables are free" is false: state counts multiply, and one subset variable alone costs $2^n$. Add a variable only if the future depends on it, and drop any variable that others determine.
