## Trees, Directed Graphs and Cycles

**One-line refresher:** pseudocode is code-like English that you read line by line, where indented lines belong to the line above them.

### Advance Organizer

This unit is still pre-training. It gives you two pictures for two kinds of question:

| Question | Picture | Where you meet it |
| --- | --- | --- |
| What sits under what? | A **tree** | Folders on disk. Later, sorted keys arranged so that a lookup reads only a few blocks. |
| What must happen before what? | A **directed graph** | Setup steps in a script, or any tasks that wait on each other. |

The problem to solve: given a pile of "this comes before that" rules, **can all of them be obeyed at once?** You will learn to answer by hand.

Both pictures are built from the same two parts. A **node** is one thing, drawn as a box. An **edge** is a connection between two nodes. A **graph** is a collection of nodes and edges.

> [!question] Entry Prediction  
> You are writing a setup script for your resettable database. An arrow `X → Y` means "X must finish before Y starts".
>
> - `S → D` (start the server, then create the database)
> - `D → P` and `D → C` (create the database, then load products and load customers)
> - `P → R` and `C → R` (load both, then run the report)
>
> The lines among D, P, R and C make a closed four-sided shape. Commit to an answer: **is it possible to put all five steps in a working order?** Why?

> [!check]- Answer & Why  
> **Yes.** `S, D, P, C, R` works, and so does `S, D, C, P, R`.
>
> The shape looks closed, but you cannot travel all the way around it while obeying the arrows. From D you can reach R by two routes, and nothing leads from R back to D. No step ends up waiting for itself.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: a folder tree

Here is a small folder that holds everything needed to reset a practice database. Each arrow means "contains".

```mermaid
graph TD
    K["reset-kit"] --> S["setup"]
    K --> Da["data"]
    K --> Rd["README.txt (1 KiB)"]
    S --> T["tables.sql (4 KiB)"]
    S --> X["reset.sql (2 KiB)"]
    Da --> P["products.csv (12 KiB)"]
    Da --> C["customers.csv (30 KiB)"]
```

| Term | Meaning | In this picture |
| --- | --- | --- |
| **Root** | The single starting node, with no edge coming into it | `reset-kit` |
| **Child** | A node directly below another | `setup` is a child of `reset-kit` |
| **Parent** | The node directly above | `data` is the parent of `products.csv` |
| **Leaf** | A node with no children | `README.txt`, `tables.sql` and the other files |

A leaf is defined by having no children, not by its depth. `README.txt` sits one step below the root and is still a leaf.

#### 2. Worked example: walking the tree two ways

To **walk** a tree is to visit its nodes by following edges. The choice that matters is **when you do your work on a node**: before its children, or after them.

```
show_paths(node, path_so_far):          # top-down
    path = path_so_far + "/" + node.name
    print path                          # work happens BEFORE the children
    for each child of node:
        show_paths(child, path)

total_size(node):                       # bottom-up
    if node has no children:
        return node.size
    sum = 0
    for each child of node:
        sum = sum + total_size(child)
    return sum                          # answer is ready AFTER the children
```

Each function calls itself on every child. This is called **recursion**: the same job, repeated on a smaller piece, until it reaches a leaf.

**Top-down** (`show_paths(reset-kit, "")`), taking children left to right:

| Order | Printed | Why it can be printed now |
| --- | --- | --- |
| 1 | `/reset-kit` | The root needs nothing from above. |
| 2 | `/reset-kit/setup` | The parent's path is already known. |
| 3 | `/reset-kit/setup/tables.sql` | Same reason. This is a leaf, so the walk backs up. |
| 4 | `/reset-kit/setup/reset.sql` | Next child of `setup`. |
| 5 to 8 | `data`, `products.csv`, `customers.csv`, `README.txt` | Each is printed with its parent's path in front. |

**Bottom-up** (`total_size(reset-kit)`):

| Finishes | Calculation | Why it could not finish earlier |
| --- | --- | --- |
| `setup` | $4 + 2 = 6$ KiB | It needs both of its files first. |
| `data` | $12 + 30 = 42$ KiB | It needs both of its files first. |
| `reset-kit` | $6 + 42 + 1 = 49$ KiB | It needs all three children first. |

The rule for choosing: if information flows **from parent to child** (a path prefix), work top-down. If it flows **from children to parent** (a total), work bottom-up.

#### 3. Faded example: your turn on a new tree

```mermaid
graph TD
    R["R"] --> A["A"]
    R --> B["B"]
    A --> C["C (5)"]
    A --> D["D (7)"]
    B --> E["E"]
    B --> H["H (3)"]
    E --> F["F (2)"]
    E --> G["G (9)"]
```

> [!question] Fill the blanks  
> The numbers are leaf sizes. The first step is done for you.
>
> 1. `A` = 5 + 7 = **12**
> 2. `E` = ___
> 3. `B` = ___
> 4. `R` = ___
> 5. Top-down: the nodes passed on the way from the root to `G` are ___

> [!check]- Answer & Why  
> 2. `E` = 2 + 9 = **11**.  
> 3. `B` = 11 + 3 = **14**. `B` has to wait for `E`, which in turn waited for `F` and `G`.  
> 4. `R` = 12 + 14 = **26**.  
> 5. **R, B, E, G**. There is no other way down to `G`.

#### 4. Representational: directed edges and paths

A **directed edge** is an edge with an arrowhead. `X → Y` goes *from* X *to* Y, and it does not let you go from Y to X. A graph made of directed edges is a **directed graph**.

A **path** follows edges head to tail, always in the arrow direction. (In this course a path may visit a node again. Some books call that a "walk".)

The arrow's meaning is something **you declare**. In the folder picture it meant "contains". In the setup script it means "must happen before", and a graph of such rules is called a **dependency graph**.

```mermaid
graph LR
    S["S: start server"] --> D["D: create database"]
    D --> P["P: load products"]
    D --> C["C: load customers"]
    P --> R["R: run report"]
    C --> R
    R --> E["E: export report"]
```

| Question | Answer |
| --- | --- |
| Is there a path from D to E? | Yes: D, P, R, E. Also D, C, R, E. |
| Is there a path from E to D? | No. No arrow leaves E. |
| Is there a path from P to C? | No. It would mean going backward along `D → P`. |

#### 5. Abstract: cycles and valid orderings

A **cycle** is a path of one or more edges that starts and ends at the same node.

A **valid ordering** lists every node once so that **for every** edge `X → Y`, X appears before Y. A set of nodes has no order of its own, so the ordering is something extra that you construct.

> **Invariant:** a finite directed graph has a valid ordering **exactly when it has no cycle**.

And a **tree** is the special, stricter case: there is a root with **exactly one path** from it to each node.

#### 6. Worked example: deciding by hand

The method is to repeatedly take a step that is waiting for nothing.

1. Count the incoming arrows of every node.
2. Pick any node whose count is 0. Write it down.
3. For each arrow leaving that node, subtract 1 from the count at its head.
4. Repeat from step 2 until no unwritten node has a count of 0.

On the six-node setup graph:

| Action | S | D | P | C | R | E | Why this node was allowed |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Start | 0 | 1 | 1 | 1 | 2 | 1 |  |
| Write S | done | 0 | 1 | 1 | 2 | 1 | S waited for nothing. |
| Write D |  | done | 0 | 0 | 2 | 1 | Its only requirement, S, is written. |
| Write P |  |  | done | 0 | 1 | 1 | P and C were both ready, so either could go. |
| Write C |  |  |  | done | 0 | 1 | R now has both requirements met. |
| Write R |  |  |  |  | done | 0 |  |
| Write E |  |  |  |  |  | done |  |

All six nodes were written, so there is **no cycle**, and `S, D, P, C, R, E` is a valid ordering.

> [!question] Faded example: one rule added  
> Someone adds `E → P` ("export before loading products"). The starting counts are now S=0, D=1, **P=2**, C=1, R=2, E=1.
>
> 1. Which nodes can you write, in order?
> 2. When you get stuck, what are the counts of the unwritten nodes?
> 3. Name the cycle.

> [!check]- Answer & Why
>
> 1. **S, D, C.** After D, the count of C drops to 0, but P only drops to 1 because it still waits for E.
> 2. **P=1, R=1, E=1.** Writing C lowered R from 2 to 1. None is 0, so nothing can move.
> 3. **P → R → E → P.** P waits for E, E waits for R, and R waits for P.
>
> To find a cycle when stuck, start at any unwritten node and step **backward** to an unwritten node that points at it. Repeat until you see a node twice: E ← R ← P ← E. Then read it in the forward direction.

---

### First-Principles Mechanism & Misconceptions

#### Why the invariant holds

**A cycle rules out every ordering.** Take `P → R → E → P`. P must come before R, R before E, and E before P. Chaining these says P must come before P, which no list can do.

**Getting stuck proves there is a cycle.** A node's remaining count is the number of arrows still coming from unwritten nodes. If you are stuck, every unwritten node has at least one such arrow. So you can always step backward to another unwritten node. There are finitely many nodes, so you must eventually repeat one, and that loop is a cycle.

**A tree cannot contain a cycle.** Suppose node X lies on a cycle. The root has a path to X. Follow that path, then go once around the cycle: you have a second, longer path to X. That breaks "exactly one path".

#### Boundaries: when each idea applies

| Situation | What holds |
| --- | --- |
| A node has two parents | It is **not a tree**, but it may still have a valid ordering. |
| Several nodes are ready at once | Several valid orderings exist. Any of them is correct. |
| Nodes are left over when you get stuck | A cycle exists, but **not every leftover node is necessarily on it**. Some may only be waiting downstream of it. |
| Arrows mean "depends on" instead of "comes before" | Every arrow points the other way. Cycles stay cycles, but your ordering must be read in reverse. |
| A tree walk is run on a graph that is not a tree | A shared node gets visited twice and counted twice. A reachable cycle makes these two functions call forever. |

#### Misconception 1: "Two connected nodes form a cycle"

> [!question] Predict  
> A graph has two nodes and one edge, `A → B`. Is there a cycle?

> [!check]- Answer & Why  
> **Refute:** there is no cycle. Start at A and you reach B, where no arrow leaves. Start at B and you cannot move at all. The order `A, B` obeys the only rule.
>
> **Repair:** connection is not enough. A cycle is a **round trip that obeys the arrows**. Two nodes form one only with two edges, `A → B` and `B → A`.

#### Misconception 2: "Direction does not matter when looking for a cycle"

```mermaid
graph LR
    subgraph G1["Graph 1"]
        A1["A"] --> B1["B"]
        A1 --> C1["C"]
        B1 --> D1["D"]
        C1 --> D1
    end
    subgraph G2["Graph 2"]
        A2["A"] --> B2["B"]
        B2 --> D2["D"]
        D2 --> C2["C"]
        C2 --> A2
    end
```

> [!question] Predict  
> Both graphs connect the same pairs: A with B, A with C, B with D, and C with D. Do they both have a cycle, neither, or only one?

> [!check]- Answer & Why  
> **Only Graph 2.**
>
> **Refute:** in Graph 1, A starts with count 0, so you can write `A, B, C, D`. In Graph 2 every node starts with count 1, so you are stuck immediately: A → B → D → C → A.
>
> **Repair:** erasing the arrowheads makes the two graphs identical, yet one can be ordered and the other cannot. Always trace a cycle **with** the arrows.

---

### Contrasting Cases

Assume A is the intended root in each row.

| Edges | Tree? | Cycle? | Valid ordering? | What makes it different |
| --- | --- | --- | --- | --- |
| `A→B`, `B→C` | Yes | No | `A, B, C` | A straight chain is still a tree. |
| `A→B`, `A→C` | Yes | No | `A, B, C` or `A, C, B` | Branching creates a choice of order. |
| `A→B`, `A→C`, `B→D`, `C→D` | **No** | No | `A, B, C, D` | Two paths reach D. |
| `A→C`, `B→C` | **No** | No | `A, B, C` | B cannot be reached from A, so there is no single root. |
| `A→B`, `B→C`, `C→B`, `C→D` | **No** | **Yes** | None | D is stuck but is not on the cycle. |
| `A→A` | **No** | **Yes** | None | A node that waits for itself is a one-edge cycle. |
| Node `A` alone, plus `B→C`, `C→B` | **No** | **Yes** | None | B and C have one parent each, but A cannot reach them. |

The last row shows why counting parents is not a sufficient tree test. You need one root, one parent for every other node, **and** a path from the root to all of them.

---

### Exit Check (Unassisted Production)

Close the sections above and write your answers before opening any key.

> [!question] 1. Mechanism recall  
> In your own words: why does a cycle make ordering impossible, and why does getting stuck in the counting method prove that a cycle exists?

> [!check]- Answer & Why  
> Around a cycle, each node must come before the next, so chaining the rules forces a node to come before itself.
>
> When you are stuck, each unwritten node still has an arrow from another unwritten node. You can keep stepping backward forever, but there are only finitely many nodes, so one repeats. That repetition closes a cycle.
>
> A complete answer needs both **"always another step back"** and **"finitely many nodes"**.

> [!question] 2. Discrimination  
> For each graph, say whether it is a tree rooted at A, and whether it has a valid ordering.
>
> - G1: `A→B`, `A→C`, `C→D`
> - G2: `A→B`, `A→C`, `B→C`
> - G3: `A→B`, `B→C`, `C→B`

> [!check]- Answer & Why
>
> - **G1:** a tree. Exactly one path reaches each node. One ordering is `A, B, C, D`.
> - **G2:** not a tree, because C is reached by `A→C` and by `A→B→C`. It still has an ordering, `A, B, C`, since no arrow leads back.
> - **G3:** not a tree and no ordering. B and C form a cycle. A is outside it and can be written, after which you are stuck.

> [!question] 3. Novel transfer: a spreadsheet  
> Five cells are defined from other cells. A1 is a typed number.
>
> - B1 = A1 × 2
> - C1 = B1 + D1
> - D1 = C1 − 5
> - E1 = A1 + 1
> - F1 = D1 + 1
>
> Draw arrows meaning "must be computed first". Which cells can be computed? Which are stuck? Which are actually on a cycle?

> [!check]- Answer & Why  
> **Edges:** `A1→B1`, `B1→C1`, `D1→C1`, `C1→D1`, `A1→E1`, `D1→F1`.
>
> **Computable:** A1, then B1 and E1.
>
> **Stuck:** C1, D1 and F1.
>
> **On the cycle:** only C1 and D1, which each need the other. F1 is stuck because it waits downstream of the cycle, but no path leads from F1 back to F1.
>
> Algebra does not rescue the order. Substituting D1 into C1 gives C1 = B1 + C1 − 5. That forces B1 = 5 and leaves C1 undetermined, and in any case no cell-by-cell order can compute it.

> [!question] 4. Novel transfer: choosing a walk  
> A folder can be deleted only when it is empty. To delete all of `reset-kit`, do you work top-down or bottom-up? Give one valid deletion order, and say which way the "must happen before" arrows point compared with the "contains" arrows.

> [!check]- Answer & Why  
> **Bottom-up.** A parent depends on its children being gone first.
>
> One order: `tables.sql, reset.sql, setup, products.csv, customers.csv, data, README.txt, reset-kit`.
>
> The "before" arrows point from child to parent, the **reverse** of the "contains" arrows. Other orders are valid too, as long as every child precedes its parent.

> [!question] 5. Spiral link: binary search  
> You run binary search on the sorted keys `3, 8, 12, 17, 21, 30, 44`. Draw an edge from each probed key to each key that could be probed next. What is the root, what are the leaves, is it a tree, and which keys are probed when searching for 21?

> [!check]- Answer & Why  
> **Edges:** `17→8`, `17→30`, `8→3`, `8→12`, `30→21`, `30→44`.
>
> **Root:** 17, the first middle key. **Leaves:** 3, 12, 21, 44.
>
> **It is a tree:** each comparison sends you into one half, and the halves share no keys, so exactly one path reaches each key.
>
> **Searching for 21:** 17, then 30, then 21. Three probes, which is one path from the root downward.

**Pass standard:** you answer 1 to 3 correctly without looking back, including the difference between "stuck" and "on the cycle". If not, redo both faded examples and then retry.

---

### Retention Anchors

**Primitives**

- **Root:** the starting node of a tree. **Child:** directly below a node. **Leaf:** has no children.
- **Directed edge:** a one-way connection. **Path:** edges followed in arrow direction.
- **Cycle:** a path of at least one edge that returns to its start.
- **Tree:** exactly one path from the root to each node.

**Causal edges**

- Information flows downward → work **top-down**.
- A parent needs its children's results → work **bottom-up**.
- A cycle → some node must precede itself → **no valid ordering**.
- No cycle → some unwritten node is always ready → **an ordering can be built**.

**Refuted**

- ✗ "Connected means cyclic." A cycle needs a way back along the arrows.
- ✗ "Direction does not matter." The same lines can be orderable or impossible depending on the arrowheads.
