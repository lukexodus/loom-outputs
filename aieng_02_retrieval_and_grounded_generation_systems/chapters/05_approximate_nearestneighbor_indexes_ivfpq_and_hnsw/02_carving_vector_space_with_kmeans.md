## Carving Vector Space with k-Means

### Advance Organizer

A flat index scores a query against every stored vector. With 1,000,000 chunks and 768 numbers per vector, one query costs 768,000,000 multiplications. The approximation bargain from the previous unit accepts some lost index recall in exchange for less work.

To skip vectors at search time, you first have to **organize them before any query arrives**. This unit builds that organization on the offline ingestion path.

**Goal:** write k-means from scratch on 2D points, then turn its result into a list of vector IDs for each region.

**Refreshers**

- A vector is an ordered list of numbers, and the squared distance between two vectors is the sum of the squared gaps in each position.
- A posting list maps one term to the IDs of the documents that contain it.
- Index recall is the share of the exact top-k results that an approximate index also returns.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Centroid** | The average point of a group: average each coordinate separately |
| **Assign-then-update loop** | Put each point with its nearest centroid, move each centroid to its group's average, repeat |
| **Inverted file (IVF)** | A lookup from each centroid's number to the IDs of the vectors in its group |

The loop is called **k-means**. You choose $k$, the number of groups, and "means" refers to the averages. The region of space closer to one centroid than to any other is its **cell**.

**When it applies:** you have many vectors, scanning them all is too slow, and squared distance is a sensible way to compare them.

> [!question] Entry Prediction  
> Six points: A(1,1), B(2,1), C(1,2), D(6,5), E(7,6), F(6,7). By eye there are two groups. You start the two centroids badly, on A and on B, both in the lower-left group.
>
> If you assign every point to its nearest centroid **once** and stop, which list does each point join? Can repeating the process repair it?

> [!check]- Answer & Why  
> One pass gives centroid 0 the points A and C, and centroid 1 the points B, D, E and F. B is filed with the far group only because a starting centroid happened to sit on it.
>
> Repeating repairs it in this case. The far points drag centroid 1's average toward them, and B then finds centroid 0 closer. A bad start is **not always** repaired, as you will see under failure modes.

### Conceptual Why + Worked Example

#### The score the loop improves

Add up each point's squared distance to the centroid of its list. Call this the **total squared distance**. Smaller means points sit closer to their centroids.

$$
\text{total}=\sum_{\text{points } x}\ \lVert x-c_{\text{list of }x}\rVert^2
$$

Each half of the loop can lower this total or leave it unchanged.

- **Assign** holds the centroids still. Each point picks the nearest one, so its own term cannot grow.
- **Update** holds the lists still. The average is the position with the smallest total squared distance to a group. For points at 1 and 5, a centre at 3 scores $4+4=8$, while a centre at 2 scores $1+9=10$.

Why the average always wins: for $n$ numbers with average $m$, and any other centre $c$,

$$
\sum (x-c)^2=\sum (x-m)^2+n\,(m-c)^2
$$

The last term is zero only when $c=m$. This works one coordinate at a time, so it holds in any number of dimensions.

There are only finitely many ways to split the points into $k$ lists. With a fixed tie-break, the loop therefore reaches a round where nothing changes.

```mermaid
flowchart TD
    S["Choose k starting centroids"] --> A["Assign: each vector joins its nearest centroid"]
    A --> Q{"Did any vector change list?"}
    Q -- "yes" --> U["Update: each centroid moves to its members' average"]
    U --> A
    Q -- "no" --> I["Store IVF: centroid number to vector IDs"]
```

#### Round 1

Start with $c_0=(1,1)$ and $c_1=(2,1)$. A tie goes to the lower number.

| Point | Squared distance to $c_0$ | Squared distance to $c_1$ | Joins |
| --- | --- | --- | --- |
| A(1,1) | 0 | 1 | 0 |
| B(2,1) | 1 | 0 | 1 |
| C(1,2) | 1 | 2 | 0 |
| D(6,5) | 41 | 32 | 1 |
| E(7,6) | 61 | 50 | 1 |
| F(6,7) | 61 | 52 | 1 |

**Update**, because each centroid should now represent its actual members:

- $c_0$ = average of A and C = $(1,\ 1.5)$
- $c_1$ = average of B, D, E and F = $\left(\tfrac{21}{4},\ \tfrac{19}{4}\right)=(5.25,\ 4.75)$

#### Rounds 2 and 3

**Assign again**, because the centroids moved and old choices may no longer be nearest. B is now at squared distance 1.25 from $c_0$ and about 24.6 from $c_1$, so **B switches to list 0**. No other point moves.

**Update:** $c_0=\left(\tfrac43,\tfrac43\right)$ from A, B, C, and $c_1=\left(\tfrac{19}{3},6\right)$ from D, E, F.

**Round 3** assigns every point to the same list as before, so the loop stops.

| Moment | Total squared distance |
| --- | --- |
| Round 1, after assign | 135 |
| Round 1, after update | 36 |
| Round 2, after assign | 12.625 |
| Round 2, after update | 4 |

The total never rises. If yours does, you have a bug.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 420" role="img" aria-label="Six points split into two cells, showing centroid movement">  
 <title>k-means on six points (svg_diagram)</title>  
 <rect x="0" y="0" width="480" height="420" fill="`#ffffff`" />  
 <line x1="50" y1="390" x2="440" y2="390" stroke="`#555555`" />  
 <line x1="50" y1="390" x2="50" y2="20" stroke="`#555555`" />  
 <g font-family="sans-serif" font-size="12" fill="`#333333`">  
 <text x="47" y="407">0</text><text x="137" y="407">2</text><text x="227" y="407">4</text><text x="317" y="407">6</text><text x="407" y="407">8</text>  
 <text x="34" y="304">2</text><text x="34" y="214">4</text><text x="34" y="124">6</text><text x="34" y="34">8</text>  
 <text x="150" y="20" font-size="14">k-means on six points (svg_diagram)</text>  
 </g>  
 <line x1="50" y1="40" x2="377" y2="390" stroke="`#888888`" stroke-width="1.5" stroke-dasharray="7 5" />  
 <polyline points="140,345 286,176 335,120" fill="none" stroke="`#c2570c`" stroke-width="2" stroke-dasharray="3 4" />  
 <g fill="`#1d4ed8`">  
 <circle cx="95" cy="345" r="6" /><circle cx="140" cy="345" r="6" /><circle cx="95" cy="300" r="6" />  
 </g>  
 <g fill="`#c2570c`">  
 <rect x="314" y="159" width="12" height="12" /><rect x="359" y="114" width="12" height="12" /><rect x="314" y="69" width="12" height="12" />  
 </g>  
 <g fill="none" stroke="`#111111`" stroke-width="1.5">  
 <path d="M95 333 L107 345 L95 357 L83 345 Z" />  
 <path d="M140 333 L152 345 L140 357 L128 345 Z" />  
 </g>  
 <g stroke="`#111111`" stroke-width="3">  
 <path d="M104 324 L116 336 M116 324 L104 336" />  
 <path d="M329 114 L341 126 M341 114 L329 126" />  
 </g>  
 <g font-family="sans-serif" font-size="13" fill="`#111111`">  
 <text x="72" y="368">A</text><text x="155" y="368">B</text><text x="76" y="298">C</text>  
 <text x="302" y="182">D</text><text x="377" y="124">E</text><text x="302" y="70">F</text>  
 <text x="118" y="322">c0 final</text><text x="280" y="112">c1 final</text>  
 <text x="220" y="262">path of c1</text>  
 <text x="345" y="260">◇ start</text>  
 <text x="345" y="280">✕ final centroid</text>  
 <text x="345" y="300">- - cell border</text>  
 </g>  
</svg>

The grey dashed line is where the two final centroids are equally near. Each side of it is one cell.

#### Code: plain Python, no libraries

```python
def squared_distance(p, q):
    total = 0.0
    for a, b in zip(p, q):
        total += (a - b) ** 2
    return total

def nearest(point, centroids):
    best = 0
    for i in range(1, len(centroids)):
        # strict "<" means a tie keeps the lower number
        if squared_distance(point, centroids[i]) < squared_distance(point, centroids[best]):
            best = i
    return best

def mean(points):
    dims = len(points[0])
    return [sum(p[d] for p in points) / len(points) for d in range(dims)]

def kmeans(vectors, start, max_rounds=100):
    centroids = [list(c) for c in start]      # copy: do not edit the input
    previous = None
    for _ in range(max_rounds):               # safety cap
        assignment = {vid: nearest(v, centroids) for vid, v in vectors.items()}
        if assignment == previous:            # nothing switched
            break
        for i in range(len(centroids)):
            members = [vectors[vid] for vid, cell in assignment.items() if cell == i]
            if members:                       # an empty list has no average
                centroids[i] = mean(members)
        previous = assignment

    # Build the IVF against the FINAL centroids, even if the cap was hit
    ivf = {i: [] for i in range(len(centroids))}
    for vid, v in vectors.items():
        ivf[nearest(v, centroids)].append(vid)
    return centroids, ivf

vectors = {"A": (1, 1), "B": (2, 1), "C": (1, 2),
           "D": (6, 5), "E": (7, 6), "F": (6, 7)}
centroids, ivf = kmeans(vectors, start=[(1, 1), (2, 1)])

# Hand-computed golden test
assert ivf == {0: ["A", "B", "C"], 1: ["D", "E", "F"]}
```

#### The IVF is a cousin of the posting list

|  | Inverted index (lexical) | Inverted file (dense) |
| --- | --- | --- |
| Key | A term | A centroid number |
| Value | IDs of documents containing the term | IDs of vectors nearest that centroid |
| How often an item appears | In one list per distinct term it contains | In exactly one list |
| Who creates the keys | The tokenizer, from the text | k-means, from coordinates |

Both are derived copies built so that you can look things up by group. The IVF built here does not answer queries yet. That is the next unit.

### Faded Example

Points: P(1,1), Q(3,1), R(5,3), S(9,3), T(11,5). Start with $c_0=(1,1)$ and $c_1=(3,1)$.

**Round 1 is done for you.** P joins list 0, and Q, R, S, T join list 1. The update gives $c_0=(1,1)$ and $c_1=(7,3)$.

> [!question] Fill the missing steps
>
> 1. In round 2, which list do Q and R join? Show both squared distances for each.
> 2. Compute both new centroids.
> 3. In round 3, check R. Does the loop stop?
> 4. Write the IVF as a Python dictionary.

> [!check]- Answer & Why
>
> 1. Q: 4 to $c_0$ and 20 to $c_1$, so list 0. R: 20 to $c_0$ and 4 to $c_1$, so list 1. P, S and T do not move.
> 2. $c_0=(2,1)$ from P and Q. $c_1=\left(\tfrac{25}{3},\tfrac{11}{3}\right)\approx(8.33, 3.67)$ from R, S, T.
> 3. R: 13 to $c_0$ and about 11.56 to $c_1$, so it stays in list 1. P, Q, S and T also stay, so the loop stops. R is worth checking because both centroids moved and its two distances are now close.
> 4. `{0: ["P", "Q"], 1: ["R", "S", "T"]}`

### Boundary Conditions & Failure Modes

#### Failure 1: "k-means found our topics"

It did not. The loop sees only coordinates and squared distance. It never reads a word of text.

Take eight evenly spaced numbers, 1 through 8, with no natural groups at all. Ask for $k=2$ starting at 1 and 2, and you still get two lists: 1–4 and 5–8. **You asked for $k$ lists, so you got up to $k$ lists.**

With real chunks, one cell may hold leave forms and travel reimbursements together, and one subject may be spread over several cells. A cell number is a **storage address**, not a category. The encoder shapes which vectors are close, and k-means only divides up that space.

#### Failure 2: A stable result that is poor

Take four corners of a wide rectangle: (0,0), (0,1), (4,0), (4,1).

| Starting centroids | Final lists | Total squared distance |
| --- | --- | --- |
| (0,0) and (4,0) | left pair, right pair | **1** |
| (0,0) and (0,1) | bottom pair, top pair | **16** |

Both runs stop because nothing changes. "Stopped" does not mean "best". The usual remedy is to try several random starts and keep the lowest total.

```python
import random

def total_squared_distance(vectors, centroids, ivf):
    return sum(squared_distance(vectors[vid], centroids[cell])
               for cell, ids in ivf.items() for vid in ids)

def best_of(vectors, k, tries=10, seed=0):
    rng = random.Random(seed)     # a fixed seed makes runs repeatable
    runs = []
    for _ in range(tries):
        start = rng.sample(list(vectors.values()), k)
        centroids, ivf = kmeans(vectors, start)
        runs.append((total_squared_distance(vectors, centroids, ivf), centroids, ivf))
    return min(runs, key=lambda run: run[0])
```

Compare totals only between runs with the same data and the same $k$.

#### Failure 3: Empty and lopsided lists

- If two starting centroids are identical, the tie-break sends every candidate to the lower number. The other list stays empty. The code above avoids dividing by zero but does not rescue that centroid. Start from distinct values, or move an empty centroid onto a far-off point and continue.
- k-means does not force equal list sizes. Print `len(ids)` for every list, because one crowded region can hold most of your vectors.

#### Failure 4: The distance does not match your scoring

For vectors normalized to length 1, squared distance and cosine rank two **vectors** identically. Their averages are shorter than 1, however. The average of (1,0) and (0,1) is (0.5, 0.5), with length about 0.71.

If your system compares by cosine, normalize each average back to length 1 after the update. Otherwise, nearest centroid by distance and highest dot product can disagree.

#### Failure 5: Expecting the index to fix other problems

- **Permissions:** tenant and ACL never enter the distance, so one list can hold two tenants' vectors. A list is not a permission boundary. Keep ACL metadata with every ID and enforce it before restricted text can reach a later stage. Trimming only after top-k can both leave you short of results and expose restricted candidates on the way.
- **Identifiers:** grouping vectors does not cure identifier blur. Exact IDs still need lexical retrieval such as BM25.
- **Chunking:** a table value severed from its header stays severed in whichever list it lands.
- **Changes:** the IVF is a derived copy. Add a new vector's ID to its nearest centroid's list and remove deleted IDs. Until you do, there is a staleness window.
- **Encoder versions:** centroids from one model version are meaningless for vectors from another.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Close the worked code first.
>
> 1. Write `kmeans(vectors, start)` yourself so that it returns the centroids and the IVF.
> 2. By hand, run it on v1(0,0), v2(0,2), v3(3,1), v4(8,1), v5(10,1), starting at (0,0) and (3,1).
> 3. Give the final centroids, IVF and total squared distance.
> 4. A new vector v6(6,1) arrives. Without rerunning k-means, which list does it join?

> [!check]- Answer & Why  
> **Round 1:** v1 and v2 join list 0; v3, v4, v5 join list 1. Centroids become (0,1) and (7,1).
>
> **Round 2:** v3 is now at squared distance 9 from $c_0$ and 16 from $c_1$, so it switches. Centroids become (1,1) and (9,1).
>
> **Round 3:** nothing changes.
>
> - IVF: `{0: ["v1", "v2", "v3"], 1: ["v4", "v5"]}`
> - Total: $2+2+4+1+1=10$
> - v6 is at squared distance 25 from $c_0$ and 9 from $c_1$, so it joins **list 1**. Adding an ID to a list does not by itself move the centroid.
>
> Your code should reproduce this result. If v3 stays in list 1, check that you reassign after every update.

> [!question] Transfer  
> A teammate labels cell 3 "Procurement" after reading five of its chunks. They propose showing that label to users as each document's category and using the cell number as an access group. What is wrong, and what should they do instead?

> [!check]- Answer & Why
>
> - **Category:** five chunks do not describe a whole list. The cell was formed from vector positions, with no topic rule. A different start or $k$, or new data with a fresh run, can change both membership and numbering. If users need categories, store them as document metadata assigned by a defined rule or a reviewed classifier.
> - **Access group:** this is a security defect. Geometry knows nothing about who may read a chunk, and a sensitive chunk can share a cell with a public one. Permissions must come from the document's ACL, which chunks inherit.

### Retention Anchors

**Stage contract**

| Part | Content |
| --- | --- |
| Input | Vectors with IDs, $k$, starting centroids |
| Output | $k$ centroids and one ID list per centroid |
| Invariant | Each ID is in exactly one list: that of its nearest stored centroid, with ties broken the same way every time |

**Decision triggers**

- Exhaustive scan too slow → organize the vectors offline, then measure what the approximation costs in index recall.
- Total squared distance rises between steps → look for a bug.
- Result looks poor but stable → try more starting points.
- Comparing by cosine → normalize the vectors and the centroids.

**Error traps**

- Assigning once and never updating.
- Reading a cell number as a topic or a permission.
- Averaging an empty list.
- Saving the IVF as JSON and forgetting that number keys come back as text.

**One sentence to keep:** *assign to the nearest, move to the average, repeat until nothing switches, then file each ID under its centroid.*
