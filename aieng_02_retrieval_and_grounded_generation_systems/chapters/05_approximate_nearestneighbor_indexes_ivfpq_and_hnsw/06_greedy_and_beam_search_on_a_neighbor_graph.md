## Greedy and Beam Search on a Neighbor Graph

### Advance Organizer

**Goal.** You will implement a search that follows links between nearby vectors, and show why keeping several candidates can find a chunk that a one-step-at-a-time walk misses.

**What you need first**

- Records can be stored in a dictionary by ID, and **top-k** means sort and keep the first $k$, with a rule for ties.
- An approximate index may miss results that exact search finds, and **index recall** is the share of the exact results it still returns.

**A failure to start from.** A support bot is asked about a refund rule. The correct chunk, T, is stored and indexed. Exhaustive (flat) search ranks it first. The faster index returns a different chunk, A, and the language model answers from A. The answer is wrong, so it *looks* like the model made a mistake. In fact, T never reached the prompt.

**Why use a faster index at all?** Flat search computes a distance to every stored vector. A graph lets you compute distances to only some of them.

**New words**

- A **graph** is a set of items (**nodes**) joined by links (**edges**). Two linked nodes are **neighbors**.
- A **proximity graph** has one node per chunk vector, and links mostly join vectors that are close together.
- The **entry point** is the node where a search starts.

In code, the graph is a dictionary from each node ID to a list of neighbor IDs.

**When this applies:** you have too many vectors to score them all within your latency limit, and you can accept that a result is sometimes missed.

### The Example Graph

Real embeddings have hundreds of numbers. Here each vector has two, so you can see it. The query is $q = (8, 0)$. Closeness is squared distance, $d^2$, so smaller is better.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 470" role="img" style="max-width:100%;height:auto">  
<title>(svg_diagram) Proximity graph with entry E, query q, and no link from A to T</title>  
<rect x="0" y="0" width="640" height="470" fill="`#ffffff`" />  
<g stroke="`#555555`" stroke-width="2.5">  
<line x1="60" y1="300" x2="360" y2="300" />  
<line x1="60" y1="300" x2="240" y2="60" />  
<line x1="60" y1="300" x2="300" y2="420" />  
<line x1="360" y1="300" x2="300" y2="420" />  
<line x1="240" y1="60" x2="480" y2="60" />  
<line x1="480" y1="60" x2="540" y2="240" />  
</g>  
<line x1="360" y1="300" x2="540" y2="240" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="6 6" />  
<g fill="`#1f5f99`">  
<circle cx="60" cy="300" r="10" />  
<circle cx="360" cy="300" r="10" />  
<circle cx="240" cy="60" r="10" />  
<circle cx="480" cy="60" r="10" />  
<circle cx="540" cy="240" r="10" />  
<circle cx="300" cy="420" r="10" />  
</g>  
<path d="M540 288 L552 300 L540 312 L528 300 Z" fill="`#d35400`" />  
<g font-family="sans-serif" font-size="16" fill="`#111111`">  
<text x="20" y="335">E (entry) 64</text>  
<text x="340" y="330">A 9</text>  
<text x="215" y="38">B 41</text>  
<text x="465" y="38">C 17</text>  
<text x="558" y="245">T 1</text>  
<text x="280" y="450">D 20</text>  
<text x="558" y="306">q</text>  
<text x="420" y="255" fill="`#c0392b`">no link</text>  
<text x="20" y="25">(svg_diagram) number = d² to q</text>  
</g>  
</svg>

| Node | Position | $d^2$ to $q$ | Neighbors |
| --- | --- | --- | --- |
| E | (0, 0) | 64 | A, B, D |
| A | (5, 0) | 9 | E, D |
| B | (3, 4) | 41 | E, C |
| C | (7, 4) | 17 | B, T |
| T | (8, 1) | 1 | C |
| D | (4, −2) | 20 | E, A |

> [!question] Entry Prediction  
> Start at E. Follow this rule: look at the neighbors of your current node, move to the one closest to $q$, and stop when no neighbor is closer than where you stand. Where do you stop? Is that the closest node in the graph?

> [!check]- Answer & Why  
> You stop at **A** ($d^2 = 9$). E's neighbors score 9, 41, and 20, so you move to A. A's neighbors, E (64) and D (20), are both worse than 9.
>
> A is not the closest node: T scores 1. The rule only sees neighbors of the current node, and T is not a neighbor of A.

### Conceptual Why + Worked Example

#### Step 1: The greedy walk and its dead end

The rule you just followed is a **greedy walk**: always take the best immediate step, and never go back.

A **local dead end** is a node with no neighbor closer to the query, even though a closer node exists elsewhere. A is one.

This refutes a tempting belief: *"if I always step to the closest neighbor, I will reach the nearest point."* Each step only proves that you got closer. Stopping only proves that **this node's neighbors** are no better.

Think of walking downhill in fog. You stop in a small hollow because every step goes up, although a deeper valley lies over the ridge. The hollow is node A, and the ridge is node B. The comparison breaks in one way: on land you can only walk to adjacent ground, while a graph link can join any two nodes its builder chose.

#### Step 2: The candidate beam

The only route to T is E → B → C → T. B looks bad (41), so the greedy walk throws it away.

The fix is to remember more than one option. The **candidate beam** is a sorted list of the best nodes found so far, holding at most `ef` of them. `ef` is the conventional name for this width.

To **expand** a node means to score its neighbors. The search repeats one action: expand the closest node in the beam that has not been expanded yet. This is called **best-first search**.

```mermaid
flowchart TD
    S["Put the entry point in the beam"] --> Q{"Any unexpanded node in the beam?"}
    Q -- "No" --> R["Return the k closest in the beam"]
    Q -- "Yes" --> P["Expand the closest unexpanded node"]
    P --> N["Score each neighbor not seen before and add it"]
    N --> T["Sort, then keep only the ef closest"]
    T --> Q
```

#### Step 3: Trace with ef = 3

Numbers in brackets are $d^2$. A ✓ means already expanded.

| Step | Expand | Newly scored | Beam after trimming | Why |
| --- | --- | --- | --- | --- |
| 0 | none | E(64) | E(64) | Start at the entry |
| 1 | E | A(9), B(41), D(20) | A(9), D(20), B(41) | E is fourth best, so it drops out. **B survives** |
| 2 | A | none | A✓, D(20), B(41) | Dead end, but the search has other options |
| 3 | D | none | A✓, D✓, B(41) | Nothing new here either |
| 4 | B | C(17) | A✓, C(17), D✓ | The fallback pays off. B drops out |
| 5 | C | T(1) | T(1), A✓, C✓ | T enters at the front |
| 6 | T | none | T✓, A✓, C✓ | All expanded, so stop |

With $k = 1$, the result is **T**.

Notice that step 4 expands B, which is farther from $q$ than the node where the greedy walk stopped. Accepting a temporarily worse position is what gets past the dead end.

#### Step 4: Width matters

With `ef = 2`, step 1 keeps only A(9) and D(20). B is scored and then discarded. Expanding A and D finds nothing new, so the search returns A.

| Method | Distances computed | Returns | Index recall@1 |
| --- | --- | --- | --- |
| `ef = 1` (same as greedy) | 4 | A | 0 |
| `ef = 2` | 4 | A | 0 |
| `ef = 3` | 6 | T | 1 |
| Flat search | 6 | T | 1 |

On six nodes, `ef = 3` costs as much as flat search. The saving appears only when the graph is far larger than the part the search visits. A wider beam usually means better index recall and more latency.

On a **fixed** graph, entry point, and tie rule, raising `ef` in this algorithm never makes the returned distances worse. It expands the same nodes in the same order and only stops later. It still may not improve anything.

#### Step 5: Implement it

```python
def dist2(a, b):
    # zip pairs up the matching numbers in the two vectors
    return sum((x - y) ** 2 for x, y in zip(a, b))

def beam_search(graph, vectors, query, entry, ef, k):
    if k > ef:
        raise ValueError("k cannot be larger than ef")
    beam = [(dist2(vectors[entry], query), entry)]  # (distance, ID)
    seen = {entry}        # already scored: never score twice
    expanded = set()      # neighbors already looked at
    while True:
        waiting = [node for _, node in beam if node not in expanded]
        if not waiting:
            break
        current = waiting[0]          # beam is sorted, so this is closest
        expanded.add(current)
        for nb in graph[current]:
            if nb not in seen:
                seen.add(nb)
                beam.append((dist2(vectors[nb], query), nb))
        beam.sort()                   # by distance, then ID for ties
        beam = beam[:ef]              # keep the ef closest
    return beam[:k]

graph = {"E": ["A", "B", "D"], "A": ["E", "D"], "B": ["E", "C"],
         "C": ["B", "T"], "T": ["C"], "D": ["E", "A"]}
vectors = {"E": [0, 0], "A": [5, 0], "B": [3, 4],
           "C": [7, 4], "T": [8, 1], "D": [4, -2]}

for ef in (1, 2, 3):
    print(ef, beam_search(graph, vectors, [8, 0], "E", ef, k=1))
```

Expected output:

```
1 [(9, 'A')]
2 [(9, 'A')]
3 [(1, 'T')]
```

### Faded Example

A new graph. You are given $d^2$ directly. The entry is S.

| Node | $d^2$ to query | Neighbors |
| --- | --- | --- |
| S | 50 | P, Q |
| P | 20 | S, R |
| Q | 35 | S, U |
| R | 26 | P |
| U | 4 | Q |

> [!question] Fill the missing steps (ef = 3)
>
| Step | Expand | Newly scored | Beam after trimming |
| --- | --- | --- | --- |
| 1 | S | P(20), Q(35) | P(20), Q(35), S(50) |
| 2 | P | R(26) | ____ |
| 3 | ____ | none | ____ |
| 4 | ____ | ____ | ____ |
| 5 | ____ | ____ | ____ |
>
> Then predict: what does `ef = 2` return?

> [!check]- Answer & Why
>
| Step | Expand | Newly scored | Beam after trimming |
| --- | --- | --- | --- |
| 2 | P | R(26) | P✓, R(26), Q(35) |
| 3 | R | none | P✓, R✓, Q(35) |
| 4 | Q | U(4) | U(4), P✓, R✓ |
| 5 | U | none | U✓, P✓, R✓ |
>
> The result for $k = 1$ is **U**. S drops out at step 2 because three nodes are better. R is closer than Q, so R is expanded first.
>
> With **`ef = 2`** the result is **P**. After step 2 the beam holds only P(20) and R(26), so Q is pushed out by a node found *later*. Q was the only route to U.

### Boundary Conditions & Failure Modes

#### Limits of the search itself

- **No path.** If no chain of links leads from the entry to the target, no `ef` can find it.
- **Entry point.** In the first graph, a greedy walk starting at C reaches T immediately. A search cannot count on starting that close.
- **`ef` too small for `k`.** The beam cannot return more items than it holds.
- **`ef` very large.** The search approaches the cost of flat search, plus bookkeeping. For a small collection, use flat search.

#### Permissions and tenants

Suppose the user may read T but not B or C.

| Filtering method | What happens | Problem |
| --- | --- | --- |
| Filter after top-k | Search picks k results, then removes forbidden ones | May return fewer than k, or nothing. Restricted chunks can reach later stages if a stage runs before the filter |
| Skip forbidden nodes while walking | B and C are never entered | The only path to T is cut, although T is allowed |
| Walk through, but only admit allowed nodes to results | B and C guide the route; T is returned | Restricted vectors still steer the search, and rare permissions can require much wider searching |
| Separate graph per tenant | Another tenant's nodes are absent | More indexes to manage |

A defensible default: use **a separate graph for each tenant**. Inside a tenant, apply document permissions when admitting results, keeping a result list separate from the beam. No forbidden text may leave the search. If a user may read only a small set, run flat search over that set.

#### Is the graph really the cause?

A graph search is a shortcut to the flat dense ranking. Matching that ranking is the best it can do. Check the stages in order, using your trace records.

| Check | If it fails here | Where to look |
| --- | --- | --- |
| Is the gold evidence intact in one chunk? | Chunking | Structural boundaries, table headers. A larger `ef` cannot repair a value cut from its header, which is why fixed-size splitting is not a safe default |
| Does flat dense search put it in the top k? | Dense retrieval or ranking | The encoder, or lexical search. Dense vectors do not replace BM25 for exact identifiers |
| Does graph search return it too? | **Index recall** | `ef`, graph links, entry point |
| Is it still there after permission checks? | Filtering | Permission data and filter placement |
| It reached the prompt, but the answer is wrong | Generation | Grounding, citation, and abstention behavior |

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: Implement and trace  
> Each vector has one number, and the query is `[0]`. The entry is E, and $k = 2$.
>
| Node | Vector | Neighbors |
| --- | --- | --- |
| E | [10] | F, G |
| F | [6] | E, H |
| G | [7] | E, J |
| H | [4] | F, I |
| I | [5] | H |
| J | [8] | G, K |
| K | [1] | J, L |
| L | [2] | K |
>
> 1. Where does a greedy walk stop?
> 2. Give the results and index recall@2 for `ef = 4` and `ef = 5`.
> 3. Write `beam_search` from a blank file and confirm your answers.

> [!check]- Answer & Why  
> Squared distances are E 100, F 36, G 49, H 16, I 25, J 64, K 1, L 4. The exact top 2 is **K, L**.
>
> 1. Greedy goes E → F → **H**. H's neighbors score 36 and 25, both worse than 16.
> 2. **`ef = 4`** returns H and I, so index recall@2 is **0/2**. After H is expanded, the beam is H, I, F, G. Expanding G scores J (64), which is worse than all four, so J is dropped. The route to K is lost.
> 3. **`ef = 5`** returns K and L, so index recall@2 is **2/2**. The fifth slot keeps J. Expanding J finds K, and expanding K finds L.
>
> The route passes through nodes that look progressively worse (49, then 64) before improving sharply. For your code, check that it scores each node once, expands the closest waiting node, and trims after adding neighbors.

> [!question] Problem 2: Two new failure reports  
> **Report A.** A legal search system skips forbidden nodes during its graph walk. Flat search over the *allowed* chunks ranks a certain clause first, but graph search misses it even after `ef` rises from 32 to 512.
>
> **Report B.** A user searches for invoice `INV-20418`. Flat dense search ranks its chunk 40th, behind look-alike invoices, and $k = 5$. A teammate proposes `ef = 1000`.
>
> Diagnose each and propose a fix.

> [!check]- Answer & Why  
> **Report A:** the likely cause is that skipping forbidden nodes cut every path to the clause. A wider beam cannot cross a missing link. Confirm by checking whether the clause can be reached from the entry using allowed nodes only. Fix it by using flat search over a small allowed set, or by walking through forbidden nodes and admitting only allowed results. If those nodes belong to another tenant, give each tenant its own graph instead.
>
> **Report B:** this is not an index recall problem. Flat search already ranks the chunk 40th, and a graph search only approximates that ranking. Add lexical BM25 retrieval with tokenization that keeps the full identifier intact.

### Retention Anchors

**Decision triggers**

- Flat search finds it and graph search does not → inspect `ef`, links, entry point, and filtering.
- Flat search also misses it → leave `ef` alone and inspect chunking or retrieval method.
- Raising `ef` changes nothing → suspect a missing path, though a still-too-small `ef` is also possible.

**Invariants**

- The beam is sorted and holds at most `ef` nodes.
- Each node is scored once and expanded at most once.
- $k \le$ `ef`.
- The search stops when every node in the beam has been expanded.

**Error traps**

- "Each step got closer, so the final node is nearest." It may be a local dead end.
- "Trim before looking at distances." Always score, add, sort, then trim.
- "Any node worse than my current one is useless." It may be the only route to the answer.
- "Perfect index recall means the retrieved chunk is relevant." It only means the graph matched flat search.
