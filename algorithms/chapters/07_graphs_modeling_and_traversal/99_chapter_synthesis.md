## Chapter 7 Synthesis: Graphs: Modeling and Traversal

### Cross-Unit Mental Model Map

```mermaid
graph TD
  M["Modeling choice: what is a vertex, what is an edge, directed or not"]
  P["Paths, cycles, connectivity, trees"]
  R["Representation: matrix or adjacency list"]
  S["Input size: V and E"]
  C["Cost of any traversal"]
  B["BFS: queue, first in first out"]
  L["Layers: fewest-edge distances, -1 if unreachable"]
  D["DFS: recursion, white then grey then black"]
  G["Grey target means back edge means cycle"]
  T["No back edge: decreasing finish time gives topological order"]
  DIR["Direction of edges"]

  M --> P
  M --> R
  M --> DIR
  R --> S
  S --> C
  R -->|"lists: O(V+E), matrix: O(V^2)"| C
  C --> B
  C --> D
  B --> L
  D --> G
  G -->|"no cycle found"| T
  DIR -->|"follow arrows only"| B
  DIR -->|"cycle test is for directed graphs"| G
  DIR -->|"list entries: E, not 2E"| R
  P -->|"cycle defined by P"| G
  L -.->|"not for least weight"| M
```

**How to read the map:** Everything starts with the modeling choice. It decides which representation makes sense, what the traversals mean, and whether direction matters. The representation sets the cost of both traversals. The two traversals answer different questions: BFS gives distances, and DFS gives cycles and ordering.

### Side-by-Side Discrimination Table

| Choice | Use the first when… | Use the second when… | Common failure mode |
| --- | --- | --- | --- |
| **Adjacency list vs. matrix** | Graph has few edges compared to $V^2$ (sparse). You mostly list neighbors. Space $\Theta(V+E)$. | Graph is dense, or you constantly ask "is there an edge $u$–$v$?" (one cell lookup). | Using a matrix on a big sparse graph wastes $\Theta(V^2)$ cells and turns BFS into $O(V^2)$. Using lists and forgetting an edge test needs a search. |
| **BFS vs. DFS** | You need fewest-edge paths or distance layers. | You need to detect a directed cycle or build a topological order. | Using DFS for "shortest" (it finds *a* path, not the fewest-edge one). Using BFS layers to prove "no cycle." |
| **Directed vs. undirected cycle test** | Directed: a grey target (still on the stack) means a cycle. | Undirected: an edge is stored as two arrows, so ignore the arrow straight back to the vertex you came from. | Reporting a cycle in an undirected graph because the arrow back to the parent points at a grey vertex. |
| **Path vs. cycle vs. tree** | Path: vertices don't repeat, length counts edges. | Cycle: at least 3 vertices, closes back to the start. Tree: connected with no cycle. | Calling a two-vertex "there and back" a cycle. Calling a connected graph a tree without checking for cycles. |
| **Fewest edges vs. least weight** | BFS answers "fewest edges." | Least total weight needs a different method (not this chapter). | Using BFS distance as if it were kilometers or cost. |
| **Undirected loop vs. directed cycle** | Loop ignoring arrows: possible even when arrows never cycle. | Directed cycle: you can follow the arrows all the way around. | Concluding "no topological order" because you spotted a loop after ignoring arrows. |

### Interleaved Practice Set

> [!question] Problem 1: Getting dressed  
> Seven tasks: shirt, tie, trousers, belt, jacket, socks, shoes. The rules are "A must come before B" for these pairs: shirt→tie, tie→jacket, trousers→belt, belt→jacket, trousers→shoes, socks→shoes.  
> (a) Is this graph directed or undirected, and how many entries does an adjacency list hold in total? How many cells does a matrix have?  
> (b) Give one valid order.  
> (c) What happens if we add the rule jacket→shirt?

> [!check]- Answer & Why  
> (a) It's directed, because "A before B" does not force "B before A." There are $V=7$ vertices and $E=6$ arrows. A directed list holds one entry per edge, so **6 entries**. The matrix has $7\times7=$ **49 cells**, mostly empty.  
> (b) One valid order is socks, trousers, shoes, belt, shirt, tie, jacket. Every arrow points forward in it. Other orders also work, since topological orders are usually not unique.  
> (c) shirt→tie→jacket→shirt is a directed cycle. DFS would reach a grey vertex (shirt) from jacket, which is a back edge. With a cycle, **no valid order exists**.

> [!question] Problem 2: A small friend network  
> People A–F. Friendships (undirected): A–B, A–C, B–D, C–D, D–E. F has no friends listed.  
> (a) Give each person's degree and check the degree sum against $2E$.  
> (b) Run BFS from A and give each person's distance.  
> (c) Is the graph connected? Is it a tree?

> [!check]- Answer & Why  
> (a) Degrees: A=2, B=2, C=2, D=3, E=1, F=0. The sum is 10, and $E=5$, so $2E=10$ ✓ (each edge has two endpoints).  
> (b) A=0; B and C=1; D=2; E=3; F=−1 (unreachable, so it keeps the marker).  
> (c) It is **not connected**: F has no path from A, and one counterexample pair is enough. It is **not a tree** either: A–B–D–C–A is a cycle (also, a tree must be connected). Note that the BFS gave the evidence for connectivity, because F stayed at −1.

> [!question] Problem 3: The false alarm  
> A student stores an undirected graph with one edge X–Y as two arrows, X→Y and Y→X. They run the directed "grey means cycle" test starting at X. It visits Y, sees the arrow Y→X pointing at grey X, and reports a cycle. Explain what went wrong and how to fix it.

> [!check]- Answer & Why  
> Storing an undirected edge as two arrows (two records per edge) means every vertex has an arrow straight back to where it came from. That arrow lands on a grey vertex every time, so the test fires on any edge. But a two-vertex "there and back" is not a cycle, since a cycle needs at least 3 vertices. The grey-means-cycle test is meant for **directed** graphs. For an undirected graph, skip the one arrow that leads straight back to the vertex you just came from. Any *other* grey neighbor is a real cycle.

> [!question] Problem 4: Choosing a tool for a road map  
> A map has 1,000 towns and 1,200 two-way roads. Each road has a length in km.  
> (a) Compare storage: how many matrix cells, and how many list entries? Is the graph sparse?  
> (b) About what does BFS cost with lists versus a matrix?  
> (c) A traveler wants the route with the *fewest roads*. Another wants the *fewest kilometers*. Does BFS solve both?

> [!check]- Answer & Why  
> (a) Matrix: $1000^2 = 1{,}000{,}000$ cells. Lists: $2E = 2{,}400$ entries (two-way roads are undirected, so two records each), plus 1,000 lists. The most possible edges is $V(V-1)/2 = 499{,}500$, so 1,200 is tiny: **sparse** (average degree $2E/V = 2.4$).  
> (b) Lists: $O(V+E)$, about 2,200 steps. Matrix: $O(V^2)$, about 1,000,000.  
> (c) BFS solves only the first. It counts *edges*, so it finds the fewest roads. Fewest kilometers is least weight, which BFS does not measure.

### Novel Transfer Challenge

> [!question] The one-way museum  
> A museum has six rooms: Lobby (L), Hall (H), Gallery (G), Vault (V), Cafe (C), Exit (X). All doors are **one-way**: L→H, L→C, H→G, C→G, G→V, V→H, G→X.  
> (a) Identify the vertices, edges, and whether the graph is directed. Why?  
> (b) How many doors must a visitor pass through, at least, to get from L to X? Show the layers.  
> (c) Can a visitor wander in circles forever? Which DFS event reveals it?  
> (d) Can the rooms be put in a one-way "tour order" (every door goes forward in the order)?  
> (e) If the door V→H is removed, answer (d) again. Is there still a loop if you ignore the arrows?

> [!check]- Answer & Why  
> (a) Vertices are the 6 rooms; edges are the 7 doors. It is directed, because a door from $u$ to $v$ does not force a door back from $v$ to $u$.  
> (b) BFS from L: layer 0 = L; layer 1 = H, C; layer 2 = G; layer 3 = V, X. So **3 doors** (L→H→G→X). All rooms are reachable, so none keeps −1. BFS is the right tool because the question is "fewest edges."  
> (c) Yes: H→G→V→H is a directed cycle. DFS from L goes L, H, G, V, then sees the door V→H pointing at H, which is still grey. That **back edge** means a cycle.  
> (d) No. A topological order exists exactly when there is no directed cycle, and this graph has one.  
> (e) After removing V→H there is no directed cycle, so an order exists, for example L, H, C, G, V, X (every door goes forward). L–H–G–C–L is still a loop if you ignore the arrows, but it is **not** a directed cycle: you can't follow the arrows all the way around it. Direction matters for cycles.
