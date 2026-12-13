## Depth-first search, cycles, and topological order

### Advance Organizer

**Where you are.** You can store a graph as an **adjacency list**, which records for each vertex (dot) the vertices its edges (arrows) point to. This unit uses **directed** graphs, where every arrow is one-way.

**What you build on.**

- **Breadth-first search (BFS)** explores in layers using a queue, so it finds paths with the fewest edges.
- **Correctness by induction** means assuming smaller recursive calls work, then showing the current call works.
- **The call stack** holds every call that has started but not yet returned.

**The problem.** You have jobs, and some must be done before others. Is there a circular requirement that makes the work impossible? If not, in what order can you do the jobs?

**The tool.** **Depth-first search (DFS)** follows arrows as far as it can, and backs up only when there is nowhere new to go. Recording *when* it enters and leaves each vertex answers both questions.

> [!question] Entry Prediction  
> An arrow `X -> Y` means "X must be done before Y". Each list shows where a vertex's arrows point.
>
> 
>
```text
A: B, C, E
B: D
C: D
D: E
E: (none)
F: C
```
>
> Commit to answers before opening the block.
>
> 1. Starting at A and trying neighbours alphabetically, will DFS reach vertices in the same order as BFS?
> 2. Is there exactly one order of all six jobs that respects every arrow?

> [!check]- Answer & Why
>
> 1. **No.** DFS reaches A, B, D, E, C. BFS reaches A, B, C, E, D. DFS follows B onward to D before it returns to try C. BFS finishes all of A's direct neighbours first.
> 2. **No.** Both `F, A, C, B, D, E` and `A, F, B, C, D, E` respect every arrow. No chain of arrows links A and F in either direction, so nothing forces which comes first.

### Concrete-to-Abstract Model

#### A grounded case: setting up a small app

```mermaid
graph LR
  A["A: install tools"] --> B["B: create database"]
  A --> C["C: write config"]
  A --> E["E: run tests"]
  B --> D["D: load sample data"]
  C --> D
  D --> E
  F["F: get access key"] --> C
```

Two terms name what we want:

- A **cycle** is a route that follows arrows and returns to where it started. A directed graph with no cycle is called a **DAG** (directed acyclic graph).
- A **topological order** is a list of all vertices in which every arrow points from an earlier item to a later one.

#### The procedure: three colours and a clock

Each vertex has a colour that records its progress.

| Colour | Meaning | In call-stack terms |
| --- | --- | --- |
| White | Not yet discovered | No call made |
| Grey | Discovered, still exploring | Call is on the stack |
| Black | Finished | Call has returned |

A counter called `clock` ticks once when a vertex is discovered and once when it is finished. We call these two numbers $d[u]$ (discovery time) and $f[u]$ (finish time).

```python
def dfs(adj):
    color = {u: "white" for u in adj}
    d, f = {}, {}
    order = []
    has_cycle = False
    clock = 0

    def visit(u):
        nonlocal clock, has_cycle
        color[u] = "grey"
        clock += 1
        d[u] = clock                  # discovery time
        for v in adj[u]:
            if color[v] == "white":
                visit(v)              # go deeper first
            elif color[v] == "grey":
                has_cycle = True      # arrow into the current stack
        color[u] = "black"
        clock += 1
        f[u] = clock                  # finish time
        order.append(u)               # increasing finish time

    for u in adj:                     # restart until nothing is white
        if color[u] == "white":
            visit(u)
    order.reverse()                   # decreasing finish time
    return d, f, has_cycle, order     # order is valid only if no cycle
```

**Why it stops.** `visit` is called only on a white vertex, which immediately turns grey. The number of white vertices strictly decreases with every call.

**What it costs.** Each vertex is visited once and each adjacency list is scanned once, so the time is $\Theta(V+E)$. Here $V$ is the number of vertices and $E$ the number of arrows. No sorting step is needed, because vertices are appended as they finish.

#### The invariant: grey vertices form one path

Call an arrow `u -> v` a **tree edge** if it caused the call `visit(v)`.

> **Invariant.** At every moment, the grey vertices form a single chain of tree edges, from the starting vertex to the vertex currently being explored.

This holds because starting a call adds one vertex to the end of the chain, and returning removes the end vertex. It is the call stack drawn on the graph.

If `visit(v)` runs somewhere inside `visit(u)`, we call $v$ a **descendant** of $u$, and $u$ an **ancestor** of $v$.

**Nesting rule.** The time intervals $[d, f]$ of two vertices are either completely separate or one lies inside the other. They never partly overlap. The reason is that a call started inside `visit(u)` must return before `visit(u)` can return.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 200" width="100%" role="img" aria-label="DFS time intervals (svg_diagram)">  
<title>DFS time intervals (svg_diagram)</title>  
<text x="260" y="16" fill="currentColor" font-size="13" font-family="sans-serif" text-anchor="middle">DFS time intervals for the app graph (svg_diagram)</text>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="40" y="30" width="360" height="24" rx="4" />  
<rect x="80" y="62" width="200" height="24" rx="4" />  
<rect x="120" y="94" width="120" height="24" rx="4" />  
<rect x="160" y="126" width="40" height="24" rx="4" />  
<rect x="320" y="62" width="40" height="24" rx="4" />  
<rect x="440" y="30" width="40" height="24" rx="4" />  
<line x1="40" y1="166" x2="480" y2="166" />  
</g>  
<g fill="currentColor" font-size="11" font-family="sans-serif" text-anchor="middle">  
<text x="220" y="46">A 1–10</text>  
<text x="180" y="78">B 2–7</text>  
<text x="180" y="110">D 3–6</text>  
<text x="180" y="142">E 4–5</text>  
<text x="340" y="78">C 8–9</text>  
<text x="460" y="46">F 11–12</text>  
<text x="40" y="184">1</text>  
<text x="80" y="184">2</text>  
<text x="120" y="184">3</text>  
<text x="160" y="184">4</text>  
<text x="200" y="184">5</text>  
<text x="240" y="184">6</text>  
<text x="280" y="184">7</text>  
<text x="320" y="184">8</text>  
<text x="360" y="184">9</text>  
<text x="400" y="184">10</text>  
<text x="440" y="184">11</text>  
<text x="480" y="184">12</text>  
</g>  
</svg>

A bar sitting under another bar means "descendant of". Bars side by side mean neither call contains the other.

#### Four kinds of arrow

When `visit(u)` examines `u -> v`, the colour of $v$ decides the kind.

| $v$ is | Name | Meaning | Times | Finish times |
| --- | --- | --- | --- | --- |
| White | **Tree** | $v$ is newly discovered | $d[u]<d[v]<f[v]<f[u]$ | $f[v]<f[u]$ |
| Grey | **Back** | $v$ is an ancestor of $u$, or $u$ itself | $d[v]\le d[u]<f[u]\le f[v]$ | $f[v]\ge f[u]$ |
| Black, $d[u]<d[v]$ | **Forward** | $v$ is an already finished descendant | $d[u]<d[v]<f[v]<f[u]$ | $f[v]<f[u]$ |
| Black, $d[v]<d[u]$ | **Cross** | $v$ finished before $u$ was discovered | $d[v]<f[v]<d[u]<f[u]$ | $f[v]<f[u]$ |

The last column is the key fact of this unit: **only a back edge fails to have** $f[v]<f[u]$.

#### Claim 1: a directed graph has a cycle if and only if DFS finds a back edge

"If and only if" means we must prove both directions.

**Back edge ⇒ cycle.** Suppose `u -> v` is a back edge. Then $v$ is grey while $u$ is being explored. By the invariant, a chain of tree edges leads from $v$ to $u$. Adding the arrow `u -> v` closes a cycle.

**Cycle ⇒ back edge.** Take any cycle, and let $v$ be the **first** of its vertices that DFS discovers. Label the cycle

$$
v = w_0 \to w_1 \to \dots \to w_k = u \to v.
$$

We show by induction on $i$ that every $w_i$ is discovered before $v$ finishes.

- **Base case.** $w_0 = v$ is discovered during its own call.
- **Step.** Assume $w_i$ is discovered during `visit(v)`. By the nesting rule, $w_i$ also finishes within that call. Before finishing, it examines `w_i -> w_{i+1}`. If $w_{i+1}$ is white, it is discovered right then. If it is not white, it was discovered earlier, but after $d[v]$, since $v$ was first on the cycle. Either way the discovery happens during `visit(v)`.

So $u$ is discovered during `visit(v)`. When $u$ examines `u -> v`, the vertex $v$ is still grey. That arrow is a back edge. ∎

#### Claim 2: in a DAG, decreasing finish time is a topological order

Take any arrow `u -> v` in a DAG. A DAG has no cycle, so by Claim 1 it has no back edge. The arrow is therefore tree, forward or cross, and in all three cases $f[v]<f[u]$. Listing vertices from largest $f$ to smallest puts $u$ before $v$. This holds for every arrow. ∎

**The reverse fact.** A graph with a cycle has **no** topological order. The order would have to place $w_0$ before $w_1$, then before $w_2$, and eventually before $w_0$ itself.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: timestamps by hand

Use the app graph. Take start vertices and neighbours alphabetically.

| Clock | Event | Why | Grey chain afterwards |
| --- | --- | --- | --- |
| 1 | Discover A | First white vertex | A |
| 2 | Discover B | `A -> B`, B is white: tree | A, B |
| 3 | Discover D | `B -> D`, D is white: tree | A, B, D |
| 4 | Discover E | `D -> E`, E is white: tree | A, B, D, E |
| 5 | Finish E | E has no arrows | A, B, D |
| 6 | Finish D | No neighbours left | A, B |
| 7 | Finish B | No neighbours left | A |
| 8 | Discover C | `A -> C`, C is white: tree | A, C |
| — | Examine `C -> D` | D is black and older than C: **cross** | A, C |
| 9 | Finish C | No neighbours left | A |
| — | Examine `A -> E` | E is black and newer than A: **forward** | A |
| 10 | Finish A | No neighbours left | empty |
| 11 | Discover F | Restart at a white vertex | F |
| — | Examine `F -> C` | C is black and older than F: **cross** | F |
| 12 | Finish F | No neighbours left | empty |

```mermaid
graph TD
  A["A 1/10"] -->|tree| B["B 2/7"]
  B -->|tree| D["D 3/6"]
  D -->|tree| E["E 4/5"]
  A -->|tree| C["C 8/9"]
  A -.->|forward| E
  C -.->|cross| D
  F["F 11/12"] -.->|cross| C
```

**Read off the answers.** There is no back edge, so there is no cycle. Sorting by decreasing $f$ gives **F (12), A (10), C (9), B (7), D (6), E (5)**. Check one arrow of each unusual kind: A comes before E, C before D, and F before C.

#### Worked example 2: detecting a circular requirement

Now add the arrow `E -> B`, meaning "tests must pass before creating the database".

1. DFS runs as before through A, B, D, E. The grey chain is A, B, D, E.
2. E examines `E -> B`. B is **grey**, so this is a back edge.
3. Read the cycle from the chain: start at B, follow it to E, then take the back edge. The result is `B -> D -> E -> B`.

**Why A is not in the cycle.** A is on the stack, but it sits *before* B. Only the part of the chain from the back edge's target onward belongs to the cycle.

#### Faded step 1: finish the trace

> [!question] Complete the run
>
> 
>
```text
P: Q, R
Q: S
R: Q, T
S: (none)
T: P
```
>
> The first stamps are done: $d[P]=1$, $d[Q]=2$, $d[S]=3$, $f[S]=4$, $f[Q]=5$.
>
> 1. Fill in the remaining stamps.
> 2. Classify `R -> Q`, `R -> T` and `T -> P`.
> 3. Name any cycle. What goes wrong if you still sort by decreasing $f$?

> [!check]- Answer & Why
>
> 1. $d[R]=6$, $d[T]=7$, $f[T]=8$, $f[R]=9$, $f[P]=10$.
> 2. `R -> Q` is **cross**, because Q is black and was discovered before R. `R -> T` is **tree**, because T is white. `T -> P` is **back**, because P is still grey.
> 3. The cycle is `P -> R -> T -> P`. Decreasing $f$ gives P, R, T, Q, S. The arrow `T -> P` points from later to earlier. No list can satisfy all three arrows of a cycle.

#### Faded step 2: rebuild the topological-order proof

> [!question] Fill the three blanks  
> Let `u -> v` be any arrow in a DAG. Since the graph has no cycle, DFS finds no ____ edge. So when `u` examines `v`, the colour of `v` is ____ or ____. Now argue each of those two colours gives $f[v]<f[u]$.

> [!check]- Answer & Why  
> The blanks are **back**, **white** and **black**.
>
> - **White:** `visit(v)` runs inside `visit(u)`, so it returns first. Hence $f[v]<f[u]$.
> - **Black:** $v$ has already finished while $u$ has not. Hence $f[v]<f[u]$.
>
> This shorter split by colour is enough. The forward and cross cases are both inside "black".

#### Misconception repair

**"DFS visits vertices in the same order as BFS."**

| On the app graph, from A | BFS | DFS |
| --- | --- | --- |
| Holds pending work in | A queue (oldest first) | The call stack (newest first) |
| Discovery order | A, B, C, E, D | A, B, D, E, C |
| Route used to reach E | `A -> E` (1 edge) | `A -> B -> D -> E` (3 edges) |

The two orders can match on some graphs, such as a single chain, but nothing guarantees it. DFS also does **not** give fewest-edge paths. BFS order is not a safe job order either: it lists E before D although `D -> E`.

**"A DAG has exactly one topological order."** The app graph has at least two: `F, A, C, B, D, E` and `A, F, B, C, D, E`. DFS returns *one* valid order. Changing the order of start vertices or neighbours can return a different one.

**"Meeting an already visited vertex means there is a cycle."** In `C -> D`, D was already visited, yet there is no cycle. D was **black**, so it was not on the current chain. Only a **grey** target proves a cycle.

**"Discovery order works as well as finish order."** Increasing $d$ gives A, B, D, E, C, F. That puts D before C although `C -> D`. A vertex's discovery time says nothing about whether everything that must precede it has been listed.

### Exit Check (Production & Transfer)

> [!question] 1. From a blank page  
> Close the code. Write `visit(u)` with colours, both timestamps, cycle detection and the output list. Then say what the outer loop is for.

> [!check]- Answer & Why  
> The required steps, in order:
>
> 1. Colour `u` grey and stamp $d[u]$.
> 2. For each neighbour `v`: recurse if white, report a cycle if grey, do nothing if black.
> 3. Colour `u` black and stamp $f[u]$.
> 4. Append `u` to the list, and reverse the list after all calls end.
>
> The outer loop restarts DFS at every vertex still white. Without it, F in the app graph would never be visited when starting from A.

> [!question] 2. Explain the cause  
> Why must every prerequisite of a job appear before it when you sort by decreasing finish time? Say exactly where "no cycle" is used.

> [!check]- Answer & Why  
> For an arrow `u -> v`, `visit(u)` cannot finish while `v` is still white, because it either calls `visit(v)` or finds that `v` was already discovered. The danger is that `v` is discovered but unfinished (grey), since then `u` could finish first. A grey `v` means a chain leads from `v` to `u`, which with `u -> v` forms a cycle. "No cycle" rules out exactly this case. So `v` finishes before `u`, and `u` appears first in the reversed list.

> [!question] 3. New setting: spreadsheet formulas
>
> 
>
```text
A1 = 10
A2 = A1 * 2
B1 = A1 + C1
B2 = A2 + B1
C1 = 5
```
>
> Draw an arrow from X to Y when Y's formula uses X. Take cells and neighbours alphabetically.
>
> 1. Use DFS to find a calculation order.
> 2. Someone changes C1 to `= B2`. What does DFS report?

> [!check]- Answer & Why  
> The arrows are `A1 -> A2`, `A1 -> B1`, `A2 -> B2`, `B1 -> B2` and `C1 -> B1`.
>
> 1. The intervals are A1 1–8, A2 2–5, B2 3–4, B1 6–7 and C1 9–10. Decreasing finish time gives **C1, A1, B1, A2, B2**. Each cell comes after everything its formula reads.
> 2. The change adds `B2 -> C1`. The grey chain becomes A1, A2, B2, C1, B1. Then `B1 -> B2` hits a grey vertex. The circular reference is `B2 -> C1 -> B1 -> B2`, so no calculation order exists. A1 and A2 are on the stack but outside the cycle.

> [!question] 4. Prove something new  
> You have a topological order of a DAG. Show that it is the **only** one if and only if every pair of neighbouring items in the list is joined by an arrow. Then give a test that runs in $\Theta(V+E)$ time.

> [!check]- Answer & Why  
> **Arrows present ⇒ unique.** The arrows form one chain through all vertices. Every topological order must follow that chain.
>
> **An arrow missing ⇒ not unique.** Suppose `x` is immediately before `y` with no arrow `x -> y`. There is also no arrow `y -> x`, because the current order is valid. Swap them. Only the relative order of `x` and `y` changes, so every arrow still points forward. This gives a second valid order. It proves this direction by contrapositive.
>
> **Test.** Run DFS to get an order. For each neighbouring pair `x, y`, search `adj[x]` for `y`. Each adjacency list is searched at most once, so the total is $\Theta(V+E)$.

### Retention Anchors

**Core primitives**

- White means undiscovered, grey means on the stack, black means finished.
- $d[u]$ marks entering `visit(u)`, and $f[u]$ marks leaving it.
- Time intervals nest or stay separate.

**Causal edges**

- Recursion → grey vertices form one chain → a grey target closes a cycle.
- First discovered vertex on a cycle → the whole cycle is explored inside its call → a back edge appears.
- No back edge → every arrow has $f[v]<f[u]$ → decreasing $f$ is a topological order.

**Boundary conditions**

- A topological order exists exactly when the directed graph has no cycle.
- It is usually not unique.
- The "grey means cycle" test is for **directed** graphs. In an undirected graph stored as two arrows per edge, the arrow back to the vertex you just came from would be wrongly reported.
- A self-arrow `u -> u` is a back edge and a cycle.
- Very long chains can exceed Python's recursion limit, even though the algorithm itself is correct.
- DFS does not find fewest-edge paths. Use BFS for that.
