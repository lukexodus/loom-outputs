## HNSW: Layers, M, and ef

### Advance Organizer

**Failure case.** A support assistant holds 1,000,000 chunks. A user asks a question, and an exact brute-force scan ranks the correct chunk first. The fast graph index returns a different chunk, and the language model answers from the wrong evidence. No error is raised.

You need to know why this happens and which setting can fix it.

| Where you are | Idea |
| --- | --- |
| Brute force | Score every vector. Exact, but the work grows with $N \times d$ ($N$ vectors, $d$ numbers each). |
| IVF-PQ | Search a few cells, using compressed codes. |
| Previous unit | Walk a **proximity graph**, where each vector (a **node**) is linked to nearby vectors. |
| **This unit** | **HNSW** (Hierarchical Navigable Small World): a proximity graph with layers, plus three settings that control it. |

**Refresher:** greedy search keeps moving to the neighbor closest to the query, while beam search keeps the best `ef` candidates found so far, so it can get past some dead ends.

> [!question] Entry Prediction  
> A carefully built graph index returns the wrong nearest chunk for one query. Commit to two answers before reading on:
>
> 1. Can a well-built graph do this, or does it prove a bug?
> 2. Can you try to fix it without building the graph again?

> [!check]- Answer & Why
>
> 1. A well-built graph can do this. The search follows links and scores only the nodes it reaches, so it can stop before seeing the true nearest one.
> 2. Often, yes. A wider search (`efSearch`) explores more of the same stored links. It is a query-time setting, so the graph stays as it is.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: long roads, then local streets

To drive to a house in another province, you take a highway, then a main road, then local streets. Using only local streets would take many turns.

HNSW does the same with **layers**. Layer 0 holds every node. Each higher layer holds a smaller subset, so its links span longer distances.

The analogy breaks in two places. An upper-layer hop is not "faster" in itself; it only covers more ground. And closeness here means closeness between vectors, not between places on a map.

#### Representational: one small graph, three layers

Eight chunks are drawn as 2-D points. Query **Q** sits near **T**, its true nearest neighbor. The number beside each node on layer 0 is its distance to Q. The links are hand-chosen to make the behavior visible.

**Layered search on a toy graph (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 540" role="img" aria-label="Three graph layers. The search jumps from A to D on layer 2, from D to P on layer 1, and on layer 0 a wider search goes from P through R to T." font-family="sans-serif" font-size="13">  
<rect x="0" y="0" width="720" height="540" fill="`#ffffff`" />  
<rect x="10" y="40" width="700" height="140" rx="8" fill="`#f4f6fb`" stroke="`#c5ccdc`" />  
<rect x="10" y="200" width="700" height="140" rx="8" fill="`#f4f6fb`" stroke="`#c5ccdc`" />  
<rect x="10" y="360" width="700" height="140" rx="8" fill="`#f4f6fb`" stroke="`#c5ccdc`" />  
<text x="360" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111111`">Coarse jumps on top, fine steps at the bottom</text>  
<text x="22" y="60" fill="`#111111`" font-weight="bold">Layer 2</text>  
<text x="22" y="220" fill="`#111111`" font-weight="bold">Layer 1</text>  
<text x="22" y="380" fill="`#111111`" font-weight="bold">Layer 0 (all nodes)</text>  
<line x1="110" y1="98" x2="418" y2="68" stroke="`#d9730d`" stroke-width="4" />  
<line x1="110" y1="258" x2="418" y2="228" stroke="`#8a93a8`" stroke-width="2" />  
<line x1="418" y1="228" x2="544" y2="273" stroke="`#d9730d`" stroke-width="4" />  
<g stroke="`#8a93a8`" stroke-width="2">  
<line x1="110" y1="418" x2="215" y2="478" />  
<line x1="110" y1="418" x2="285" y2="394" />  
<line x1="215" y1="478" x2="285" y2="394" />  
<line x1="285" y1="394" x2="418" y2="388" />  
<line x1="418" y1="388" x2="516" y2="397" />  
<line x1="516" y1="397" x2="544" y2="433" />  
</g>  
<line x1="544" y1="433" x2="551" y2="472" stroke="`#1a7f4b`" stroke-width="4" />  
<line x1="551" y1="472" x2="635" y2="457" stroke="`#1a7f4b`" stroke-width="4" />  
<line x1="418" y1="82" x2="418" y2="214" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="544" y1="287" x2="544" y2="419" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="6 5" />  
<g fill="`#ffffff`" stroke="`#22304f`" stroke-width="2">  
<circle cx="110" cy="98" r="13" /><circle cx="418" cy="68" r="13" />  
<circle cx="110" cy="258" r="13" /><circle cx="418" cy="228" r="13" /><circle cx="544" cy="273" r="13" />  
<circle cx="110" cy="418" r="13" /><circle cx="215" cy="478" r="13" /><circle cx="285" cy="394" r="13" /><circle cx="418" cy="388" r="13" /><circle cx="516" cy="397" r="13" /><circle cx="544" cy="433" r="13" /><circle cx="551" cy="472" r="13" /><circle cx="635" cy="457" r="13" />  
</g>  
<g text-anchor="middle" fill="`#111111`" font-weight="bold">  
<text x="110" y="103">A</text><text x="418" y="73">D</text>  
<text x="110" y="263">A</text><text x="418" y="233">D</text><text x="544" y="278">P</text>  
<text x="110" y="423">A</text><text x="215" y="483">B</text><text x="285" y="399">C</text><text x="418" y="393">D</text><text x="516" y="402">U</text><text x="544" y="438">P</text><text x="551" y="477">R</text><text x="635" y="462">T</text>  
</g>  
<g fill="`#c0262d`">  
<circle cx="600" cy="128" r="6" /><circle cx="600" cy="288" r="6" /><circle cx="600" cy="448" r="6" />  
<text x="610" y="124" font-weight="bold">Q</text><text x="610" y="284" font-weight="bold">Q</text><text x="600" y="436" text-anchor="middle" font-weight="bold">Q</text>  
</g>  
<g fill="`#333333`" font-size="12" text-anchor="middle">  
<text x="110" y="446">70.7</text><text x="245" y="482">55.9</text><text x="285" y="374">48.5</text><text x="418" y="368">32.8</text><text x="516" y="377">20.8</text><text x="568" y="424">9.4</text><text x="518" y="490">10.6</text><text x="666" y="461">5.8</text>  
</g>  
<text x="360" y="525" text-anchor="middle" fill="`#111111`">Orange: greedy descent. Green: the extra path a wider layer-0 search takes.</text>  
</svg>

#### Worked example: trace the query ($k = 1$)

The search starts at a fixed **entry point**, a node on the top layer (here A).

| Step | Layer | Standing at | Neighbors compared | Action and reason |
| --- | --- | --- | --- | --- |
| 1 | 2 | A (70.7) | D 32.8 | Move to D: it is closer. |
| 2 | 2 | D (32.8) | A 70.7 | Nothing is closer, so drop a layer at D. |
| 3 | 1 | D (32.8) | A 70.7, P 9.4 | Move to P. |
| 4 | 1 | P (9.4) | D 32.8 | Nothing is closer, so drop a layer at P. |
| 5 | 0 | P (9.4) | U 20.8, R 10.6 | The result now depends on `efSearch`. |

On layer 0 the search keeps a list of the best `efSearch` nodes seen. It **expands** (looks at the neighbors of) the closest node not yet expanded, and stops when every node in the list has been expanded.

| Setting | What happens on layer 0 | Returns | Distinct nodes scored |
| --- | --- | --- | --- |
| `efSearch = 1` | The list is [P]. U and R are both worse than P, so neither is kept. Stop. | **P (wrong)** | 5 |
| `efSearch = 2` | The list becomes [P, R]. Expanding R reveals T, giving [T, P]. | **T (correct)** | 6 |

R is slightly *farther* from Q than P, yet it is the way to T. A wider list keeps that detour alive.

For comparison, a greedy walk from A using layer 0 alone goes A → C → D → U → P. It scores 7 nodes and still returns P. Brute force scores all 8.

#### Faded example: your turn

A new query Q2 has these distances: A 22.4, B 11.2, C 18.7, D 31.2. All other nodes are farther than 40.

> [!question] Finish the trace  
> On layer 2 the search starts at A, and D is farther, so it drops at A. Complete layers 1 and 0 with `efSearch = 1`. Did the upper layers help?

> [!check]- Answer & Why
>
> - **Layer 1:** A's only neighbor is D (31.2), which is farther. Drop at A.
> - **Layer 0:** A sees B (11.2) and C (18.7), and moves to B. B's neighbors, A and C, are both farther. Return **B**, which is the true nearest.
>
> The upper layers added little because the entry point was already in the right region. Their value is in long trips, which matter for most queries in a large collection.

#### Abstract: the invariant rule

1. Every node is on layer 0. A node on a higher layer is also on every layer below it.
2. On upper layers, search greedily (width 1) to find a good starting point.
3. On layer 0, search with a beam of width `efSearch`, then return the best $k$.

---

### First-Principles Mechanism & Misconceptions

#### Why upper layers are sparse

During building, each node draws its highest layer at random. In the setting recommended by the original HNSW paper (Malkov and Yashunin), the chance of reaching layer $\ell$ or higher is:

$$
P(\text{top layer} \ge \ell) = \left(\frac{1}{M}\right)^{\ell}
$$

With $M = 16$ and $N = 1{,}000{,}000$, the expected sizes are:

| Layer | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Nodes (about) | 1,000,000 | 62,500 | 3,906 | 244 | 15 |

Each layer is about $M$ times smaller than the one below, so the number of layers grows roughly with the logarithm of $N$. With few nodes spread over the same space, a node's neighbors on an upper layer are far apart. That produces the long jumps.

#### The three settings

- **M** is the number of links a new node makes on each of its layers. Every node also has a cap on how many links it can hold. Common implementations allow $M$ on upper layers and $2M$ on layer 0.
- **efConstruction** is the beam width used *while building*, to find candidate neighbors for each new node.
- **efSearch** is the beam width used *while answering a query*, on layer 0.

**Build and query paths**

```mermaid
flowchart TD
  subgraph BUILD["Build: once per inserted vector"]
    B1["Draw the node's top layer at random"] --> B2["Descend greedily to that layer"]
    B2 --> B3["On that layer and each one below:<br/>beam search, width efConstruction"]
    B3 --> B4["Link to up to M candidates and<br/>trim neighbors that exceed their cap"]
  end
  subgraph QUERY["Query: once per request"]
    Q1["Start at the entry point"] --> Q2["Greedy walk on upper layers"]
    Q2 --> Q3["Beam search on layer 0, width efSearch"]
    Q3 --> Q4["Return the k closest"]
  end
  BUILD -->|"stored links"| QUERY
```

The simplest linking rule takes the $M$ closest candidates. The original paper also gives a rule that favors neighbors in different directions, which helps keep separate regions connected.

#### Counting the memory

This applies the bytes-counting habit from the start of the course. **[Inference]** The estimate assumes 4-byte node IDs and space reserved up to each cap, and it ignores other per-node overhead. Real libraries differ.

- Layer 0 takes $2M \times 4 = 8M$ bytes per node.
- A node sits on $\frac{1}{M-1}$ upper layers on average, adding $\frac{4M}{M-1}$ bytes.

For $M = 16$, that is $128 + 4.3 \approx 132$ bytes per node, or about **132 MB** for a million nodes. For $M = 32$, it is about **260 MB**.

The vectors are stored as well. At $d = 768$ with 4-byte numbers, they take about 3.07 GB. For short vectors, the links are a much larger share of the total.

#### Predict how each setting moves

| Raise this | Recall | Memory | Build time | Query latency | New build needed? |
| --- | --- | --- | --- | --- | --- |
| `M` | Usually up, with diminishing gains | **Up** | Up | Usually up at the same `efSearch` (more neighbors to score) | Yes |
| `efConstruction` | Usually up, with diminishing gains | About the same | **Up** | About the same at the same `efSearch` | Yes |
| `efSearch` | Up or unchanged | Stored index unchanged | Unchanged | **Up** | **No** |

**[Inference]** Under the stop rule described above, on a fixed graph, a larger `efSearch` explores everything the smaller one did before going further. So the same query does not get worse, apart from tie-breaking or library-specific shortcuts.

Measure both sides: index recall against exact results, and p95 latency (the time within which 95% of requests finish).

#### Misconception 1: "A well-built HNSW graph returns exact results"

> [!question] Predict  
> You raise `M` and `efConstruction` to very large values. Is exact top-$k$ now guaranteed?

> [!check]- Answer & Why  
> **Refute:** No. Better links make misses rarer, but the search still scores only the nodes it reaches. In the toy graph, the walk stopped at P although T was two links away.
>
> **Repair:** Treat HNSW as approximate. Measure index recall@k against brute force on real queries. If you require a guarantee of exact results, score every eligible vector.

#### Misconception 2: "Changing efSearch requires rebuilding the index"

> [!question] Predict  
> Between the `efSearch = 1` and `efSearch = 2` traces, which stored links changed?

> [!check]- Answer & Why  
> **Refute:** None. Only the length of the temporary candidate list changed.
>
> **Repair:** `M` and `efConstruction` shape the stored links. `efSearch` shapes one search over them, so you can change it between requests. To apply a new `M` or `efConstruction` to existing nodes, build the graph again.

#### Boundary conditions

- **`efSearch` should be at least $k$.** Depending on the library, a smaller value is raised automatically or you get fewer than $k$ results.
- **Width cannot reach what is unreachable.** A node with no path from where the search starts will not be found.
- **Index recall is not relevance recall.** HNSW only approximates dense retrieval. If the encoder confuses two look-alike part numbers, exact search inherits that confusion. BM25 still covers exact identifiers.
- **HNSW settings do not enforce permissions.** If you filter by access-control list (ACL) after top-$k$, you may keep fewer than $k$ results, or none. A larger `efSearch` and a longer candidate list guarantee neither enough permitted results nor tenant safety. Restricted text must be excluded before it reaches any later stage.

---

### Contrasting Cases

The numbers below are illustrative.

| Case | Observation | Sensible first move | Why |
| --- | --- | --- | --- |
| **A** | Index recall@10 is 0.82, and p95 latency has spare room. | Raise `efSearch`. | It is cheap to try and needs no new build. |
| **B** | Index recall stays near 0.90 even after raising `efSearch` several times. | Build a test graph with higher `efConstruction` or `M`. | The stored links are probably limiting the search. |
| **C** | Recall is fine, but the index barely fits in memory. | Consider a lower `M`, then check recall again. | `M` changes link storage; `efSearch` does not. |
| **Non-example** | Exact search *also* misses the gold evidence span. | Inspect chunking, the encoder and lexical retrieval. | The graph can at best imitate exact dense search. |

The non-example is the key split. First compare HNSW with exact search, then compare exact search with the gold evidence.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, describe a query's path from entry point to result. What search width applies on each layer?

> [!check]- Answer & Why  
> Start at the entry point on the top layer. Walk greedily (width 1) on each upper layer, dropping down at the same node when no neighbor is closer. On layer 0, run a beam search of width `efSearch` and return the best $k$. Upper layers only need to find the right region, while layer 0 holds every node and needs the careful search.

> [!question] 2. Discrimination  
> Which changes need a new graph build, and which one clearly increases stored index memory?  
> (a) `efSearch` 40 → 200 (b) `M` 16 → 32 (c) `efConstruction` 100 → 400 (d) $k$ 5 → 10

> [!check]- Answer & Why  
> (b) and (c) need a new build because they determine which links are stored. Only (b) clearly increases memory, since each node can hold more links. (a) and (d) are query-time choices, though `efSearch` must be at least the new $k$.

> [!question] 3. Novel transfer: trace  
> One layer, entry E, $k = 1$. Distances to the query: E 30, F 12, G 18, H 16, J 4. Links: E–F, E–G, F–H, G–J. What is returned at `efSearch = 2` and at `efSearch = 3`?

> [!check]- Answer & Why  
> **Width 2 returns F.** Expanding E gives [F, G]. Expanding F finds H (16), which pushes G (18) off the list: [F, H]. H leads nowhere new, so J is never seen.
>
> **Width 3 returns J.** G stays on the list: [F, H, G]. Expanding G reveals J (4).
>
> A wider beam than greedy is not automatically wide enough.

> [!question] 4. Novel transfer: memory  
> Using the estimate above, how much link storage do 5,000,000 nodes need at $M = 24$?

> [!check]- Answer & Why  
> Per node: $8 \times 24 + \frac{4 \times 24}{23} \approx 192 + 4.2 = 196.2$ bytes. In total: $196.2 \times 5{,}000{,}000 \approx$ **0.98 GB**, on top of the vectors. Layer 0 accounts for nearly all of it.

> [!question] 5. Spiral link and diagnosis  
> Index recall@10 against exact search is 0.99. A query containing an error code still misses its gold chunk. A teammate proposes multiplying `efSearch` by ten. What do you predict, in results and in cost?

> [!check]- Answer & Why  
> First run exact search for *this* query, since 0.99 is an average. If exact search also misses the chunk, a wider beam is unlikely to help: the problem lies upstream, in chunking or in the dense representation. Check that the chunk is intact, then check whether BM25 finds the code.
>
> The cost is more expansions and distance calculations, so latency rises. It need not rise by exactly ten times.

---

### Retention Anchors

**Primitives**

- **Layers:** all nodes at the bottom, sparser subsets above for long jumps.
- **M:** links per new node, stored in the index.
- **efConstruction:** how widely the builder looks for neighbors.
- **efSearch:** how widely one query searches layer 0.

**Causal edges**

- Sparse layer → neighbors farther apart → longer jumps
- Higher `M` → more links → more memory and usually better recall
- Higher `efConstruction` → more candidates → better links and a slower build
- Higher `efSearch` → more nodes explored → recall same or better, and slower queries

**Refuted**

- "A good graph is exact." It can stop before reaching the true nearest neighbor.
- "`efSearch` needs a new build." It is a query-time setting.
