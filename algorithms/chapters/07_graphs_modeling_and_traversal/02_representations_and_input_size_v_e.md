## Representations and input size (V, E)

### Advance Organizer

**Where you are:** Chapter 7 (Graphs: Modeling and Traversal), Unit 47 of 71.

**What you bring:**

- **Graphs as models:** vertices are things, edges are connections between them, and paths and trees are patterns built from edges.
- **Cost model:** we count primitive (unit-cost) steps as a function of the input's size.
- **Summation notation:** $\sum_{i=0}^{n-1} a_i$ adds the terms $a_0$ through $a_{n-1}$.

**The problem:** a program cannot look at a drawing of a graph. The graph must be stored in memory, and the way you store it decides how much space you use and how long basic questions take. The next unit, on breadth-first search, repeatedly asks "which vertices are next to this one?", so that cost matters.

**Conventions for this unit:** graphs are **undirected** and **simple** (no edge from a vertex to itself, no edge listed twice) unless stated otherwise. $V$ means the *number* of vertices, numbered $0$ to $V-1$, and $E$ means the *number* of edges. A graph's input size therefore has two parts, not a single $n$.

> [!question] Entry Prediction  
> A social network has $V = 1{,}000{,}000$ users, and each user has exactly $100$ friends. You can store either (A) a full yes/no grid with one cell for every pair of users, or (B) for each user, a list of just their friends.
>
> Before reading on, commit to answers: roughly how many times more cells does (A) use than (B)? Which one prints a given user's friends faster, and why?

> [!check]- Answer & Why  
> (A) uses $10^6 \times 10^6 = 10^{12}$ cells. (B) uses $10^6$ lists holding $10^6 \times 100 = 10^8$ entries, about $1.01 \times 10^8$ cells in total. So (A) is roughly **10,000 times larger**.
>
> (B) also prints friends faster: it reads $100$ entries, while (A) must check all $10^6$ cells in the user's row.
>
> **Why:** the grid spends space and time on every *possible* friendship. The lists spend them only on friendships that *exist*.

---

### Concrete-to-Abstract Model

#### A grounded case

Five towns are numbered $0$ to $4$. There are roads $0\text{–}1$, $0\text{–}2$, $1\text{–}2$ and $2\text{–}3$. Town $4$ has no road, so it is an **isolated** vertex.

```mermaid
graph LR
    v0((0)) --- v1((1))
    v0 --- v2((2))
    v1 --- v2
    v2 --- v3((3))
    v4((4))
```

The written list of roads, `[(0,1), (0,2), (1,2), (2,3)]`, is called an **edge list**. It never mentions town $4$, so $V = 5$ must be given separately.

A **neighbor** of $u$ is a vertex joined to $u$ by an edge. The **degree** of $u$, written $\deg(u)$, is how many neighbors it has.

#### Two ways to store it

An **adjacency matrix** is a $V \times V$ grid `A`, where `A[u][v] = 1` if there is an edge between $u$ and $v$, and $0$ otherwise.

| `A` | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| **0** | 0 | 1 | 1 | 0 | 0 |
| **1** | 1 | 0 | 1 | 0 | 0 |
| **2** | 1 | 1 | 0 | 1 | 0 |
| **3** | 0 | 0 | 1 | 0 | 0 |
| **4** | 0 | 0 | 0 | 0 | 0 |

The grid is **symmetric** (`A[u][v] = A[v][u]`) because a road goes both ways. The diagonal cells `A[u][u]` are $0$ because no town has a road to itself.

An **adjacency list** is an array `adj` of $V$ lists, where `adj[u]` holds exactly the neighbors of $u$.

| `u` | `adj[u]` | $\deg(u)$ |
| --- | --- | --- |
| 0 | [1, 2] | 2 |
| 1 | [0, 2] | 2 |
| 2 | [0, 1, 3] | 3 |
| 3 | [2] | 1 |
| 4 | [ ] | 0 |

The matrix has $25$ cells. The lists have $5$ list slots plus $8$ entries. Notice that $8$ is twice the number of roads.

#### The invariant: degree sum equals $2E$

Draw each **edge as its own box**, with a line to each of its two endpoints.

```mermaid
graph LR
    v0((0)) --- a["edge a: 0-1"]
    v1((1)) --- a
    v0 --- b["edge b: 0-2"]
    v2((2)) --- b
    v1 --- c["edge c: 1-2"]
    v2 --- c
    v2 --- d["edge d: 2-3"]
    v3((3)) --- d
    v4((4))
```

You can count the lines in this picture in two ways. From the vertex side, each vertex $v$ has $\deg(v)$ lines. From the edge side, each edge has exactly $2$ lines. Counting one collection in two ways, then setting the results equal, is called **double counting**.

The same count as a table (rows are vertices, columns are edges, and $1$ means "is an endpoint"):

|  | a | b | c | d | row sum |
| --- | --- | --- | --- | --- | --- |
| **0** | 1 | 1 | 0 | 0 | 2 |
| **1** | 1 | 0 | 1 | 0 | 2 |
| **2** | 0 | 1 | 1 | 1 | 3 |
| **3** | 0 | 0 | 0 | 1 | 1 |
| **4** | 0 | 0 | 0 | 0 | 0 |
| **column sum** | 2 | 2 | 2 | 2 | **8** |

This $V \times E$ table is only a proof device. It is *not* the $V \times V$ adjacency matrix.

**General proof.** Let $I(v,e)$ be $1$ if vertex $v$ is an endpoint of edge $e$, and $0$ otherwise.

$$
\sum_{v} \deg(v) \;=\; \sum_{v}\sum_{e} I(v,e) \;=\; \sum_{e}\sum_{v} I(v,e) \;=\; \sum_{e} 2 \;=\; 2E
$$

| Step | Why it is allowed |
| --- | --- |
| First equality | $\deg(v)$ counts the edges that have $v$ as an endpoint. |
| Swap the sums | A finite table has the same total whether added by rows or by columns. |
| Inner sum is $2$ | Every edge has two different endpoints. |
| Last equality | Adding $2$ once per edge gives $2E$. |

#### How large can $E$ be?

Number the vertices and count, for each vertex $i$, the possible edges back to smaller-numbered vertices. There are $i$ of them, and every possible edge is counted exactly once:

$$
0 \le E \le \sum_{i=0}^{V-1} i = \frac{V(V-1)}{2}
$$

So $E$ can be anything from $0$ to about $V^2/2$.

- A family of graphs is usually called **sparse** when $E$ is far below $V^2$, typically when $E$ is at most a constant times $V$.
- It is called **dense** when $E$ is at least a constant fraction of $V^2$.

These words describe how edge counts grow across a family of graphs. There is no exact cutoff for a single small graph.

#### Costs in $V$ and $E$

| Question | Matrix | Adjacency list |
| --- | --- | --- |
| Space | $\Theta(V^2)$ | $\Theta(V+E)$ |
| Build from edge list | $\Theta(V^2)$ | $\Theta(V+E)$ |
| List neighbors of $u$ | $\Theta(V)$ | $\Theta(1+\deg(u))$ |
| Is $u\text{–}v$ an edge? | $\Theta(1)$ | $O(1+\deg(u))$ |

The reasons:

- **Matrix:** it has $V^2$ cells whatever $E$ is. Listing neighbors scans a whole row of $V$ cells, including the zeros. An edge test reads one cell.
- **List space:** there are $V$ list slots and, by the degree sum, $2E$ entries. Since $V+E \le V+2E \le 2(V+E)$, this is $\Theta(V+E)$.
- **List queries:** you read only `adj[u]`. The "$1+$" covers the one step needed to discover that a list is empty. An edge test may stop early, but a missing edge forces a scan of the whole list.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: build both from an edge list

**Precondition:** each edge appears once, its endpoints differ, and both lie between $0$ and $V-1$.

```python
def build_matrix(V, edges):
    A = [[0] * V for _ in range(V)]   # V rows of V zeros
    for (u, v) in edges:
        A[u][v] = 1
        A[v][u] = 1                   # same edge, other direction
    return A

def build_lists(V, edges):
    adj = [[] for _ in range(V)]      # V empty lists
    for (u, v) in edges:
        adj[u].append(v)
        adj[v].append(u)
    return adj
```

**Trace of `build_lists` on the five towns:**

| Edge processed | Change | Total entries |
| --- | --- | --- |
| start | all five lists empty | 0 |
| (0,1) | add 1 to `adj[0]`, add 0 to `adj[1]` | 2 |
| (0,2) | add 2 to `adj[0]`, add 0 to `adj[2]` | 4 |
| (1,2) | add 2 to `adj[1]`, add 1 to `adj[2]` | 6 |
| (2,3) | add 3 to `adj[2]`, add 2 to `adj[3]` | 8 |

**Why it is correct.** The loop invariant is: after $k$ edges, the lists describe exactly the graph made of those $k$ edges, with $2k$ entries in total.

1. **Initialization:** with $k=0$, all lists are empty, which matches a graph with no edges.
2. **Maintenance:** the next edge $u\text{–}v$ is new, so adding $v$ to `adj[u]` and $u$ to `adj[v]` records it once in each direction and adds $2$ entries.
3. **Exit:** $k=E$, so the lists describe the whole graph and hold $2E$ entries.

**Why the costs are what they are.**

- `build_lists` creates $V$ lists and does $2E$ appends. Each append is $O(1)$ amortized (averaged over the whole sequence of appends, using array doubling). The total is $\Theta(V+E)$.
- `build_matrix` does $V^2$ writes of zero and then $2E$ writes of one. Since $2E \le V(V-1)$, the total is between $V^2$ and $2V^2$, which is $\Theta(V^2)$.

#### Faded Example 1

> [!question] Complete the build  
> Take $V=4$ and edges `[(0,3), (1,3), (2,3)]`. The first edge gives `A[0][3] = A[3][0] = 1`, `adj[0] = [3]` and `adj[3] = [0]`.
>
> Finish both structures, list the four degrees, check the degree sum, and compare the cell counts.

> [!check]- Answer & Why  
> Matrix rows $0$ to $3$: `0001`, `0001`, `0001`, `1110`.
>
> Lists: `adj[0]=[3]`, `adj[1]=[3]`, `adj[2]=[3]`, `adj[3]=[0,1,2]`.
>
> Degrees are $1,1,1,3$, with sum $6 = 2 \times 3$. The matrix uses $16$ cells. The lists use $4 + 6 = 10$.
>
> **Why:** each edge writes two records, one for each endpoint. Vertex $3$ is an endpoint of all three edges, so it receives three of the six records.

#### Worked Example 2: costs on a path

A **path graph** is a chain $0\text{–}1\text{–}2\text{–}\cdots\text{–}(V-1)$. Take $V = 1{,}000{,}000$.

1. **Count edges.** Consecutive vertices give $E = V-1$. This is needed because both list costs depend on edges or degrees.
2. **Space.** The matrix uses $V^2 = 10^{12}$ cells. The lists use $V + 2E \approx 3 \times 10^6$.
3. **Degrees.** Every vertex has degree $1$ or $2$. Query time depends on the degree of the vertex asked about, not on $E$ as a whole.
4. **List neighbors.** The matrix reads $10^6$ cells. The list reads at most $2$ entries.
5. **Edge test.** The matrix reads $1$ cell. The list reads at most $2$ entries, which is also constant.

#### Faded Example 2: costs on a star

> [!question] Fill in the steps  
> A **star** has one center joined to each of the other $V-1$ vertices (the leaves).
>
> 1. $E = \,?$
> 2. List space $= \,?$
> 3. Cost to list neighbors of a leaf, and of the center, in each representation: $?$
> 4. How can the list version test a center–leaf edge in constant time?

> [!check]- Answer & Why
>
> 1. $E = V-1$, one edge per leaf.
> 2. $V + 2(V-1) = 3V-2$, which is $\Theta(V)$.
> 3. Leaf: $\Theta(V)$ with the matrix, $\Theta(1)$ with lists. Center: $\Theta(V)$ with **both**.
> 4. Search the *leaf's* list, which has one entry. This works because an undirected edge is recorded at both ends and a list's length is available in one step.
>
> **Why:** a sparse graph can still contain a vertex of very high degree. Sparseness limits the *total* of the degrees, not each individual degree.

#### Misconception repair 1: "The matrix is always better because edge lookup is constant"

**The flaw:** this judges a representation by one operation.

**Counterexample:** the million-vertex path above. The matrix needs $10^{12}$ cells against about $3 \times 10^6$, and it reads $10^6$ cells to find at most $2$ neighbors. Its lookup advantage is negligible there, because the lists need at most $2$ checks.

**Repair:** compare **space** and **the operations your algorithm performs most**. A matrix earns its cost when the graph is dense or small and edge tests are frequent.

#### Misconception repair 2: "$E$ is proportional to $V$"

A **complete graph** has every possible edge.

| $V$ | 10 | 20 | 1,000 | 2,000 |
| --- | --- | --- | --- | --- |
| $E = V(V-1)/2$ | 45 | 190 | 499,500 | 1,999,000 |

Doubling $V$ roughly **quadruples** $E$.

**Disproof:** the claim says some constant $c$ gives $E \le cV$ for every graph. To negate it, show that for every $c>0$ some graph has $E > cV$. Choose a complete graph with $V > 2c+1$. Then $(V-1)/2 > c$, so $E = V(V-1)/2 > cV$.

**Repair:** $V$ and $E$ are separate measures of input size. Proportionality holds for some families, such as paths and stars, but not for graphs in general. Keep both in your bounds unless a stated property of the graph links them.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why do adjacency lists take $\Theta(V+E)$ space? Where does a factor of $2$ appear, and why can neither $V$ nor $E$ be dropped?

> [!check]- Answer & Why  
> There is one list slot per vertex ($V$) and one entry per endpoint of each edge ($2E$). The factor of $2$ comes from each undirected edge being stored at both ends, and constant factors vanish inside $\Theta$.
>
> $V$ cannot be dropped: with $E=0$ you still store $V$ empty lists. $E$ cannot be dropped: in a complete graph, the entries number $V(V-1)$, far more than any constant times $V$.

> [!question] 2. Transfer: a new proof  
> Can $7$ computers each be cabled directly to exactly $3$ of the others? Then prove the general rule: in every undirected graph, the number of odd-degree vertices is even.

> [!check]- Answer & Why  
> **No.** The degree sum would be $7 \times 3 = 21$, but it must equal $2E$, which is even.
>
> **General proof:** split the degree sum into the even degrees and the odd degrees. The total $2E$ is even, and the even-degree part is even, so the odd-degree part is even too. Modulo $2$, each odd degree contributes $1$, so a sum of $k$ odd numbers has the same parity as $k$. Therefore $k$ is even.
>
> **Why it works:** the edge-side count forces an even total, and that restricts which degree lists are possible.

> [!question] 3. Transfer: choose a representation  
> A graph has $V=2{,}000$ and $E = 1{,}500{,}000$. A program will run $10^9$ edge tests, spread evenly over the vertices, and will never change the graph. The lists are unsorted. Which representation do you choose? Justify it with space and time.

> [!check]- Answer & Why  
> **Choose the matrix.**
>
> - **Density:** the maximum is $1{,}999{,}000$ edges, so about $75\%$ of all possible edges exist. This graph is dense.
> - **Space:** the matrix uses $4 \times 10^6$ cells. The lists use $2{,}000 + 3 \times 10^6 \approx 3 \times 10^6$. These are comparable.
> - **Time:** the average degree is $2E/V = 1{,}500$. A failed list test scans a whole list, so $10^9$ tests can need on the order of $10^{12}$ entry checks. The matrix needs $10^9$ cell reads.
>
> **Why:** the lists save little space on a dense graph but pay heavily on each test.

---

### Retention Anchors

**Core primitives**

- **Matrix:** a $V \times V$ grid with one cell per ordered pair of vertices.
- **Adjacency list:** one list of neighbors per vertex.
- **Degree sum:** $\sum_v \deg(v) = 2E$, so the average degree is $2E/V$.
- **Range of $E$:** from $0$ to $V(V-1)/2$.

**Causal edges**

- Each edge has two endpoints → two records per edge → $2E$ list entries.
- The matrix stores absent edges too → $\Theta(V^2)$ space and $\Theta(V)$ neighbor listing.
- Lists store only existing edges → $\Theta(V+E)$ space and $\Theta(1+\deg(u))$ listing.
- Lists have no direct cell for a pair → an edge test requires a search.

**Boundary conditions**

- **Directed graphs:** the matrix need not be symmetric, `adj[u]` holds the vertices that edges from $u$ point to, and the number of list entries is $E$, not $2E$. The maximum without self-loops is $V(V-1)$.
- **Self-loops and repeated edges:** these need an explicit convention. A plain 0/1 matrix cannot record repeated edges.
- **Cells versus bits:** these bounds count cells. A matrix cell can be a single bit, while a list entry must hold a vertex number, so a bit-packed matrix can use less actual memory on dense graphs.
- **Sorted lists:** binary search can speed up an edge test to $O(1+\log \deg(u))$ when $\deg(u) \ge 1$, but keeping lists sorted adds building or updating work.
