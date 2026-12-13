## Overlap, memoization, tabulation, and cost

### Advance Organizer

**Where we are.** Chapter 9 begins Dynamic Programming. The idea is to solve a problem by combining answers to smaller versions of itself, while making sure each *distinct* smaller version is solved only once. This unit covers only that "only once" machinery, using one simple function. Finding the right subproblems for harder problems is the next unit's job.

**Prerequisites, one line each.**

- **Recurrences beyond the template (ch04.it07):** a recurrence like $T(n) = T(n-1) + T(n-2) + 1$ does not fit $aT(n/b) + f(n)$, so we guess a growth rate and verify it by induction.
- **Depth-first search and topological order (ch07.it04):** DFS explores recursively and records a finish time for each vertex. In a directed acyclic graph (a graph with arrows and no cycles), listing vertices by *decreasing* finish time puts every arrow's start before its end.
- **Loops and arrays (ch00.it04):** a loop can fill an array one index at a time, each entry computed from entries already written.

**The problem.** Here is Fibonacci's recursive definition:

$$
\text{fib}(0)=0,\quad \text{fib}(1)=1,\quad \text{fib}(n)=\text{fib}(n-1)+\text{fib}(n-2)\ \text{ for } n\ge 2.
$$

Translated directly into code, it is correct but needs about $4\times 10^{10}$ function calls for $n = 50$. A loop with 49 additions gets the same answer. This unit explains where the gap comes from and gives two ways to close it.

**New ideas (four):** overlapping subproblems, memoization (remembering answers), bottom-up tabulation (filling a table in a safe order), and cost as number of subproblems times work per subproblem.

> [!question] Entry Prediction  
> The naive program is below. Let $C(n)$ be the total number of calls made when we run `fib(n)`, counting the first call. Recursion makes `fib(31)` need the calls of `fib(30)` and `fib(29)`, plus one more. If `fib(30)` makes about 2.7 million calls, **roughly how many does `fib(31)` make?** Commit to one: (a) about 2.7 million + 1, (b) about 2.7 million + 30, (c) about 1.6 × 2.7 million, (d) about 2 × 2.7 million.
>
> 
>
```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

> [!check]- Answer & Why  
> **(c)** is the best answer, about 4.36 million calls (a ratio near 1.62). Each call's cost is *the cost of two smaller calls plus one*: $C(n) = C(n-1) + C(n-2) + 1$. So $C(31)$ is the sum of the two previous counts, and a sum of two terms that are themselves growing by a fixed factor grows by a fixed factor. Adding a constant (a) or a number proportional to $n$ (b) would describe a loop. (d) overshoots because $C(29)$ is smaller than $C(30)$. The key point is that one extra unit of input *multiplies* the work, which is the signature of exponential growth.

### Concrete-to-Abstract Model

#### Concrete: count the calls for `fib(5)` by hand

`fib(5)` calls `fib(4)` and `fib(3)`. `fib(4)` calls `fib(3)` and `fib(2)`. Keep expanding until every call is `fib(1)` or `fib(0)`, which return immediately.

#### Representational: the call tree

The tree below has one node per call. The two shaded nodes are separate calls to `fib(3)`, and each one rebuilds the same subtree from scratch.

```mermaid
graph TD
  F5["fib(5)"] --> F4["fib(4)"]
  F5 --> F3["fib(3)"]
  F4 --> F3a["fib(3)"]
  F4 --> F2a["fib(2)"]
  F3 --> F2b["fib(2)"]
  F3 --> F1a["fib(1)"]
  F3a --> F2c["fib(2)"]
  F3a --> F1b["fib(1)"]
  F2a --> F1c["fib(1)"]
  F2a --> F0a["fib(0)"]
  F2b --> F1d["fib(1)"]
  F2b --> F0b["fib(0)"]
  F2c --> F1e["fib(1)"]
  F2c --> F0c["fib(0)"]
  classDef dup fill:#fde68a,stroke:#b45309
  class F3,F3a dup
```

Counting nodes gives 15 calls. But only six *different arguments* ever appear: 5, 4, 3, 2, 1, 0. Call the arguments that appear **states** (for now, a state is just one distinct subproblem; the next unit sharpens what a state should record). **Overlapping subproblems** means the same state is requested from several places in the tree. The same state, requested again, produces the same answer.

| $n$ | 2 | 3 | 4 | 5 | 30 |
| --- | --- | --- | --- | --- | --- |
| calls $C(n)$ | 3 | 5 | 9 | 15 | 2,692,537 |
| distinct states $n+1$ | 3 | 4 | 5 | 6 | 31 |

The gap between those two rows is wasted work.

#### Abstract: the call recurrence and its growth

Since a call to `fib(n)` for $n\ge 2$ is one call plus the calls of its two children,

$$
C(0)=C(1)=1,\qquad C(n)=C(n-1)+C(n-2)+1 \quad (n\ge 2).
$$

This is a "cost of a call = local work + costs of recursive calls" recurrence of the kind you read off in ch04, but with the *subtractive* shape. We now prove it is exponential.

**Claim.** $C(n)\ge 2^{\lfloor n/2\rfloor}$ for all $n\ge 0$.

1. **Base cases (two, because the step reaches back two).** $C(0)=1\ge 2^0$ and $C(1)=1\ge 2^0$.
2. **Monotone fact.** $C(n-1)\ge C(n-2)$ for $n\ge 2$. Since $C(m)=1+C(m-1)+C(m-2)>C(m-1)$ for $m\ge 2$, and $C(1)=C(0)$, the sequence never decreases.
3. **Inductive step (strong induction).** Take $n\ge 2$ and assume the claim for $n-1$ and $n-2$:

   $$
   C(n)\ \ge\ C(n-1)+C(n-2)\ \ge\ 2\,C(n-2)\ \ge\ 2\cdot 2^{\lfloor (n-2)/2\rfloor}=2^{\lfloor n/2\rfloor}.
   $$

   The hypothesis is used on $C(n-2)$ only. The second inequality uses step 2 to replace $C(n-1)$ by something no bigger than itself.

So the calls double at least every two increments of $n$. Also $C(n)\le 2^n$ by a similar induction, so the growth is exponential. (A checkable fact, not proved here: $C(n)=2\,\text{fib}(n+1)-1$, which matches the table, e.g. $C(5)=2\cdot 8-1=15$.)

**The structural invariant.** *The number of calls is huge only because the number of distinct states is small.* That gap is what we can remove.

### Worked -> Faded Practice + Misconception Repair

#### Fix 1: memoization (remember answers)

To **memoize** is to store (cache) the answer for each argument the first time it is computed and look it up on later requests. A **dictionary** (a table keyed by argument) does the remembering.

```python
def fib_memo(n, memo=None):
    if memo is None:
        memo = {}
    if n in memo:                # already answered: no work
        return memo[n]
    if n <= 1:
        result = n
    else:
        result = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    memo[n] = result             # remember before returning
    return result
```

**Worked trace of `fib_memo(5)`, with the reason for each step.**

1. Calls go down the *left* spine: 5, 4, 3, 2, then `fib(1)`, which returns 1 and is stored. Nothing is cached yet on the way down, so all must be computed.
2. `fib(2)` asks for `fib(0)`, gets 0, and finishes with 1, stored. Now states 0, 1, 2 are cached.
3. Back in `fib(3)`, the second request is for `fib(1)`. It is in `memo`, so the call returns instantly. This is the work the naive tree repeated.
4. Likewise `fib(4)`'s second request, `fib(2)`, is a cache hit, and `fib(5)`'s second request, `fib(3)`, is a cache hit.

Total calls: 9 (the 6 that run a body, plus 3 immediate hits), versus 15 naively.

**Why the saving is guaranteed.** A body runs only the first time an argument is requested, because it stores its answer before returning. Each body makes two calls. So the total is at most $1 + 2\cdot(\text{number of bodies})$. For $n=30$, the 29 bodies for $n=2,\dots,30$ give $1+2\cdot 29=59$ calls instead of $2{,}692{,}537$.

> [!question] Misconception 1: "Recursion is inherently inefficient."  
> `fib_memo` is still recursive. What, then, was the real source of the slowdown, and what would a recursive algorithm look like that has *no* such problem?

> [!check]- Answer & Why  
> The slowdown came from **identical subproblems being re-solved**, not from recursion. `fib_memo` has the same recursive shape and runs in $O(n)$ calls. Merge sort is recursive, and its two half-size subproblems are *different pieces of the input* that never repeat, so there is nothing to cache. Recursion is a way of *writing* the definition; whether it is expensive depends on whether the same states recur.

#### Fix 2: bottom-up tabulation (fill a table in a safe order)

**Tabulation** means no recursion: allocate an array indexed by the state and fill it with a loop.

```python
def fib_table(n):
    table = [0] * (n + 1)
    if n >= 1:
        table[1] = 1
    for i in range(2, n + 1):    # ascending: i-1 and i-2 are already filled
        table[i] = table[i - 1] + table[i - 2]
    return table[n]
```

The loop is safe because **fill order must respect dependencies**. Draw an arrow from each state to the states it needs (the figure below shows the six states, collapsing the 15-node tree):

```mermaid
graph LR
  f5["state 5"] -->|needs| f4["state 4"]
  f5 -->|needs| f3["state 3"]
  f4 --> f3
  f4 --> f2["state 2"]
  f3 --> f2
  f3 --> f1["state 1"]
  f2 --> f1
  f2 --> f0["state 0"]
```

A state's entry may be computed only after every state it points to is complete.

> [!question] Misconception 2: "The bottom-up fill order can be chosen arbitrarily."  
> Suppose the loop were `for i in range(n, 1, -1):`, filling from large to small. What goes wrong for $n=5$? Then connect the correct order to your DFS knowledge: which DFS output gives a valid fill order for this arrow graph?

> [!check]- Answer & Why  
> `table[5] = table[4] + table[3]` would read two entries still holding their initial 0, so it stores 0 (the true value is 5). Every later entry is also wrong, and no error is raised. The order is forced by the arrows, not by taste.
>
> The connection to DFS: the arrows above point from a state *to what it needs*. A topological order lists each arrow's start before its end, which here puts a state *before* its dependencies. We need the reverse: **dependencies first**. That is *increasing* DFS finish time, since a vertex finishes only after everything it points to. Memoized recursion is exactly a DFS on this graph: a cache hit is "already visited," and returning is "finishing." Any order in which every dependency precedes its user works; ascending $i$ is the simplest one here.

#### Cost = states × work per state

Each state is computed once, and computing it costs its own local work (additions and lookups, not counting recursive calls, which belong to other states). So

$$
\text{total cost}=\sum_{\text{states}}\text{work for that state}\ =\ (\text{number of states})\times(\text{work per state})\ \text{ when all are equal.}
$$

For Fibonacci: $(n+1)\times O(1)=O(n)$ additions. **Boundary condition:** this counts each addition as one unit step. The number $\text{fib}(n)$ has about $0.69\,n$ bits, so on very large $n$ each addition really costs $O(n)$ bit operations and the bit-level total is $O(n^2)$.

#### Faded example (you complete the last steps)

Let $g(0)=g(1)=g(2)=1$ and $g(n)=g(n-1)+g(n-3)$ for $n\ge 3$. Computing a table for $n=6$:

- $g(3)=g(2)+g(0)=2$ (done)
- $g(4)=g(3)+g(1)=3$ (done)
- $g(5)=\ ?$ $g(6)=\ ?$

> [!question] Faded Step  
> (a) Finish $g(5)$ and $g(6)$. (b) For general $n$, what should the loop's starting index and direction be, and why? (c) State the number of states and total cost of a tabulated version.

> [!check]- Answer & Why  
> (a) $g(5)=g(4)+g(2)=3+1=4$; $g(6)=g(5)+g(3)=4+2=6$.  
> (b) Start at $i=3$ and go **ascending**. Indices 0, 1, 2 are the base cases (filled directly), and each $g(i)$ needs $g(i-1)$ and $g(i-3)$, both smaller, so both are filled before they are read. A descending loop would read unfilled entries, as in Misconception 2.  
> (c) There are $n+1$ states, each needing one addition and two lookups ($O(1)$), so the total is $O(n)$.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> A classmate says: "Memoization speeds up Fibonacci because it replaces the slow recursion with fast storage." Write a corrected explanation (3–4 sentences) that names *what repeats*, *why the naive count is exponential*, and *what bounds the memoized count*.

> [!check]- Answer & Why  
> The naive recursion asks for the same argument many times (e.g., `fib(3)` twice and `fib(2)` three times in `fib(5)`), and each request rebuilds its whole subtree. Because a call costs two smaller calls plus one, $C(n)=C(n-1)+C(n-2)+1$, which grows exponentially, even though only $n+1$ distinct arguments exist. Memoization keeps the recursion but runs each argument's body once, so the number of calls is at most $1+2\times(\text{distinct arguments})=O(n)$. The speedup comes from *removing repeated subproblems*, not from removing recursion.

> [!question] Exit Check 2: Novel application  
> Define $h(0)=1$ and, for $n\ge 1$, $h(n)=h(0)+h(1)+\dots+h(n-1)$.  
> (a) Write the recurrence for the number of calls $N(n)$ of the naive recursive program, and say what it grows like.  
> (b) How many states does a memoized or tabulated version have, how much work does state $i$ need, and what is the total?  
> (c) Give a safe fill order.

> [!check]- Answer & Why  
> (a) $N(0)=1$ and $N(n)=1+\sum_{k=0}^{n-1}N(k)$. Subtracting the same equation for $n-1$ gives $N(n)-N(n-1)=N(n-1)$, i.e. $N(n)=2N(n-1)$, so $N(n)=2^n$. This is exponential because the same small arguments are requested over and over from every larger call.  
> (b) There are $n+1$ states. State $i\ge 1$ adds $i$ stored values, so its work is $i$, which is **not constant**, so we sum rather than multiply: $\sum_{i=1}^{n} i=\frac{n(n+1)}{2}=\Theta(n^2)$. This shows why "states × work per state" must be read as a sum when the work varies.  
> (c) Ascending $i=0,1,\dots,n$, since state $i$ depends only on states $0,\dots,i-1$ (the arrows all point to smaller indices, so any ascending order has dependencies first).

### Retention Anchors

**Core primitives**

- **Overlapping subproblems:** the same state (distinct argument) is requested from several places in the call tree. Calls $\gg$ distinct states.
- **Memoization:** top-down recursion plus a cache, storing each answer before returning. Each state's body runs once.
- **Tabulation:** bottom-up loop filling an array so every dependency is filled before it is read.
- **Cost:** $\sum_{\text{states}}$ (work per state), which is (number of states) × (work per state) when the work is uniform.

**Causal edges**

- Two-way recursive splitting with overlap → $C(n)=C(n-1)+C(n-2)+1$ → exponential calls.
- Cache hit prevents re-running a body → calls $\le 1+2\cdot(\text{bodies})$ → $O(n)$ for Fibonacci.
- Dependency arrows → fill order must put dependencies first (increasing DFS finish time on the "needs" graph).

**Boundary conditions**

- Merge sort is recursive with no overlap, so caching would not help. Recursion is not the culprit.
- Unit-cost additions are an assumption: $\text{fib}(n)$ has $\Theta(n)$ bits, so bit-level cost is $O(n^2)$.
- Memoized recursion has depth $O(n)$ on the call stack; the table version does not recurse.
- This unit assumed the states were handed to us. **Choosing** them for a new problem is the next unit (ch09.it02).
