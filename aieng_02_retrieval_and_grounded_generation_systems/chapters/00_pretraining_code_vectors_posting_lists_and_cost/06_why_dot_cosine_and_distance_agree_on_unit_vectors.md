## Why Dot, Cosine, and Distance Agree on Unit Vectors

**Refresher:** cosine similarity is the dot product divided by both lengths, and unit normalization divides a vector by its length so that its new length is 1.

### Advance Organizer

You can already compute a dot product, a length, and a cosine. This unit adds a third way to compare two vectors, the **straight-line distance** between their tips, and asks when all three put documents in the same order.

This matters because a search program ranks documents by whichever score it is set to use. If you pick the wrong one, you get no error message, only a different list of documents.

| Score | Plain meaning | Better match is |
| --- | --- | --- |
| Dot product (also called **inner product**) | Multiply matching entries, then add | Larger |
| Cosine | How closely the directions agree | Larger |
| Distance | How far apart the two tips are | **Smaller** |

In this unit each document arrives with its vector already attached. Where vectors come from is left aside.

> [!question] Entry Prediction  
> A query has vector $q = (1, 0)$. Three documents have these vectors:
>
> - $S = (0.3, 0)$
> - $M = (0.8, 0.6)$
> - $L = (1.8, 2.4)$
>
> Which document ranks first by dot product? By cosine? By smallest distance? Write down three letters before opening the answer.

> [!check]- Answer & Why  
> Dot picks **L**, cosine picks **S**, and distance picks **M**. The same data gives three different winners.
>
> Dot rewards L for being long. Cosine ignores length, and S points exactly along $q$. Distance favors M because its tip sits closest to the tip of $q$.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the three scores disagree

**Squared distance** means: subtract the vectors entry by entry, square each difference, and add. It is Pythagoras applied to the gap between the two tips. It is written $\lVert q-d\rVert^2$, and its square root is the distance.

| Document | Length | Dot with $q$ | Cosine | Squared distance |
| --- | --- | --- | --- | --- |
| S | 0.3 | 0.3 | **1.0** | 0.49 |
| M | 1.0 | 0.8 | 0.8 | **0.40** |
| L | 3.0 | **1.8** | 0.6 | 6.40 |

- Order by dot: L, M, S
- Order by cosine: S, M, L
- Order by distance: M, S, L

#### Representational: see the lengths

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 450" width="100%" style="max-width:520px" role="img" aria-label="Query q, documents S, M, L, and the unit circle (svg_diagram)">  
<title>Raw vectors, gaps from q, and the unit circle (svg_diagram)</title>  
<line x1="40" y1="400" x2="500" y2="400" stroke="currentColor" opacity="0.35" />  
<line x1="80" y1="430" x2="80" y2="20" stroke="currentColor" opacity="0.35" />  
<path d="M 230 400 A 150 150 0 0 0 80 250" fill="none" stroke="currentColor" stroke-dasharray="7 5" opacity="0.6" />  
<line x1="80" y1="400" x2="350" y2="40" stroke="`#d97706`" stroke-width="2.5" />  
<line x1="80" y1="400" x2="200" y2="310" stroke="`#059669`" stroke-width="2.5" />  
<line x1="80" y1="400" x2="230" y2="400" stroke="`#2563eb`" stroke-width="3" />  
<line x1="230" y1="400" x2="200" y2="310" stroke="currentColor" stroke-dasharray="2 4" />  
<line x1="230" y1="400" x2="350" y2="40" stroke="currentColor" stroke-dasharray="2 4" />  
<line x1="125" y1="389" x2="230" y2="389" stroke="currentColor" stroke-dasharray="2 4" />  
<circle cx="350" cy="40" r="5" fill="`#d97706`" />  
<circle cx="170" cy="280" r="5" fill="none" stroke="`#d97706`" stroke-width="2" />  
<circle cx="200" cy="310" r="5" fill="`#059669`" />  
<circle cx="230" cy="400" r="5" fill="`#2563eb`" />  
<circle cx="125" cy="400" r="5" fill="`#7c3aed`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="362" y="45">L (1.8, 2.4)</text>  
<text x="148" y="275">L′</text>  
<text x="206" y="303">M (0.8, 0.6)</text>  
<text x="218" y="422">q (1, 0), also S′</text>  
<text x="92" y="422">S (0.3, 0)</text>  
<text x="150" y="384">0.70</text>  
<text x="221" y="355">0.63</text>  
<text x="303" y="220">2.53</text>  
<text x="86" y="242">unit circle: length 1</text>  
<text x="145" y="150">normalize: L → L′</text>  
</g>  
</svg>

The dotted gaps are distances from $q$. The dashed arc holds every tip of length 1 in this quarter of the plane. Normalizing slides each document along its own direction onto that arc: L moves in to $L' = (0.6, 0.8)$, and S moves out to $S' = (1, 0)$. M is already there.

#### Concrete again: after normalizing

| Document | Unit vector | Dot | Cosine | Squared distance |
| --- | --- | --- | --- | --- |
| S′ | (1, 0) | 1.0 | 1.0 | 0.0 |
| M | (0.8, 0.6) | 0.8 | 0.8 | 0.4 |
| L′ | (0.6, 0.8) | 0.6 | 0.6 | 0.8 |

All three scores now give **S, M, L**. Also look at the last column: each value equals $2 - 2 \times \text{dot}$.

#### Abstract: the invariant

When $a$ and $b$ both have length 1:

$$
\cos(a,b) = a\cdot b \qquad\text{and}\qquad \lVert a-b\rVert^2 = 2 - 2(a\cdot b)
$$

So "highest dot", "highest cosine", and "smallest distance" describe one ordering.

### First-Principles Mechanism & Misconceptions

#### Derivation, one line at a time

Here $a_i$ means entry number $i$ of $a$, and $\sum_i$ is the loop that adds over all entries.

**Line 1.** Write the definition of squared distance.

$$
\lVert a-b\rVert^2 = \sum_i (a_i-b_i)^2
$$

**Line 2.** Multiply out each square. For two numbers, $(x-y)(x-y) = x^2 - xy - yx + y^2 = x^2 - 2xy + y^2$.

$$
= \sum_i \left(a_i^2 - 2a_ib_i + b_i^2\right)
$$

**Line 3.** Addition can be done in any order, so one loop can become three running totals.

$$
= \sum_i a_i^2 \;-\; 2\sum_i a_ib_i \;+\; \sum_i b_i^2
$$

**Line 4.** Name each total. The first and third are squared lengths, and the middle is the dot product.

$$
= \lVert a\rVert^2 - 2(a\cdot b) + \lVert b\rVert^2
$$

**Line 5.** Now, and only now, use the fact that both lengths are 1.

$$
= 1 - 2(a\cdot b) + 1 = 2 - 2(a\cdot b)
$$

Lines 1 to 4 are true for **any** two vectors of the same size. The unit-length condition enters at line 5.

#### Why the order cannot change

Cosine is $a\cdot b$ divided by $1 \times 1$, so it is the same number as the dot product.

For distance, start with 2 and subtract twice the dot product. A larger dot product subtracts more and leaves a smaller result. Taking the square root keeps the order of numbers that are zero or more, so plain distance agrees too.

```mermaid
flowchart TD
    E["Expand squared distance: true for any vectors"] --> F["‖a−b‖² = ‖a‖² − 2(a·b) + ‖b‖²"]
    U["Both lengths equal 1"] --> C["cosine = a·b"]
    U --> G["‖a−b‖² = 2 − 2(a·b)"]
    F --> G
    C --> H["One ordering: high dot, high cosine, small distance"]
    G --> H
```

#### Worked example

Take $a = (0.6, 0.8)$ and $b = (0.8, 0.6)$.

| Step | Calculation | Why this step |
| --- | --- | --- |
| Check lengths | $0.36+0.64=1$ and $0.64+0.36=1$ | The shortcut is valid only for length 1 |
| Dot | $0.48+0.48=0.96$ | This is also the cosine |
| Difference | $(-0.2,\ 0.2)$ | The gap between the tips |
| Squared distance, directly | $0.04+0.04=0.08$ | Uses the definition |
| Squared distance, shortcut | $2-2(0.96)=0.08$ | Matches, as derived |

> [!question] Faded example: your turn  
> Let $q = (\tfrac23, \tfrac23, \tfrac13)$ and $d = (\tfrac13, \tfrac23, \tfrac23)$.
>
> 1. Are both of length 1?
> 2. What is $q\cdot d$?
> 3. Find the squared distance directly, then by the shortcut.

> [!check]- Answer & Why
>
> 1. Yes. Each has squares adding to $\tfrac49+\tfrac49+\tfrac19 = 1$, and the square root of 1 is 1.
> 2. $\tfrac29+\tfrac49+\tfrac29 = \tfrac89$.
> 3. The difference is $(\tfrac13, 0, -\tfrac13)$, so the squared distance is $\tfrac29$. The shortcut gives $2-\tfrac{16}{9} = \tfrac29$.
>
> The third entry changes nothing in the reasoning, because the loop in the derivation runs over any number of entries.

#### Length bias of the raw dot product

"Raw" means computed on the vectors as given, without normalizing. Rearranging the cosine formula shows what the raw dot product contains:

$$
q\cdot d = \lVert q\rVert \times \lVert d\rVert \times \cos(q,d)
$$

If you make a document vector 3 times longer without turning it, its dot product becomes 3 times larger and its cosine stays put. This pull from length is the **length bias** of the raw inner product. When the cosine is negative, extra length pushes the score further down.

> [!question] Faded example: the break-even length  
> Document X has length 1 and cosine 0.9 with the query. Document Y has cosine 0.3. The query has length 1. How long must Y be to beat X on raw dot product?

> [!check]- Answer & Why  
> Longer than **3**. X scores $1 \times 0.9 = 0.9$. Y scores $0.3k$ at length $k$. Solving $0.3k = 0.9$ gives $k = 3$, where they tie. Any greater length lets Y win despite its much worse direction.

#### Boundary conditions

| Situation | Is squared distance $= 2 - 2(\text{dot})$? | Same ranking from all three? |
| --- | --- | --- |
| Query and documents all length 1 | Yes | Yes |
| Documents share one nonzero length, query has any nonzero length | Not in general | **Yes** |
| Document lengths differ | Not in general | No guarantee |
| A vector is all zeros | Cosine is undefined | The comparison does not apply |

The second row follows from line 4. For one query, $\lVert q\rVert^2$ is the same for every document. If $\lVert d\rVert^2$ is also the same, only the dot product is left to tell documents apart.

A computer stores most decimals approximately, so a normalized length may come out as 0.9999999999999999. Two documents that are nearly tied can then swap places between scores. A tie-break by ID settles exact ties only.

#### Misconception: "Normalizing is always harmless"

**Predict.** Some vector-producing programs (often called **models**) are **trained**, meaning tuned on examples, so that the *raw* dot product ranks well. Suppose yours is one of them.

> [!question] Predict before reading on  
> With $q=(1,0)$, document G is $(2.4, 1.8)$ and document H is $(0.96, 0.28)$. You normalize "to be safe". Does the top result change?

> [!check]- Answer & Why  
> Yes. Raw scores are G = 2.4 and H = 0.96, so G wins. G has length 3, so it normalizes to $(0.8, 0.6)$. H already has length 1. The new scores are G = 0.8 and H = 0.96, so **H wins**.

**Refute.** Normalizing replaces the score the model was built for with cosine. It also discards information: $(2.4, 1.8)$ and $(0.8, 0.6)$ become identical, so the normalized vector alone cannot tell you the old length. If the model uses length to signal something useful, such as how substantial a document is, that signal is gone.

**Repair.** Follow these steps:

1. Read which score the vectors were built for, and use that score.
2. Normalize when the instructions call for cosine or for unit vectors.
3. If the instructions are missing, try both on queries whose correct documents you already know, and compare the fraction each gets right.

A longer vector is not automatically better or worse. Its meaning depends on how the vectors were produced.

#### Run it yourself

Save this as a text file ending in `.py`. Before running it, predict the six printed lists.

```python
import math

def dot(a, b):
    total = 0
    for i in range(len(a)):
        total += a[i] * b[i]
    return total

def normalize(v):
    length = math.sqrt(dot(v, v))
    out = []
    for x in v:
        out.append(x / length)
    return out

def squared_distance(a, b):
    total = 0
    for i in range(len(a)):
        total += (a[i] - b[i]) ** 2
    return total

def show(query, docs):
    by_dot, by_cos, by_dist = [], [], []
    for doc_id in docs:
        d = docs[doc_id]
        by_dot.append((-dot(query, d), doc_id))   # minus: largest sorts first
        by_cos.append((-dot(normalize(query), normalize(d)), doc_id))
        by_dist.append((squared_distance(query, d), doc_id))
    for name, rows in [("dot", by_dot), ("cosine", by_cos), ("distance", by_dist)]:
        order = []
        for score, doc_id in sorted(rows):
            order.append(doc_id)
        print(name, order)

q = [1, 0]
docs = {"S": [0.3, 0], "M": [0.8, 0.6], "L": [1.8, 2.4]}
show(q, docs)

unit_docs = {}
for doc_id in docs:
    unit_docs[doc_id] = normalize(docs[doc_id])
show(q, unit_docs)
```

> [!question] What does it print?  
> Write the six orders first.

> [!check]- Answer & Why  
> First call: dot `L, M, S`; cosine `S, M, L`; distance `M, S, L`.
>
> Second call: `S, M, L` three times. The cosine order did not move, because cosine already ignored length. Dot and distance moved to agree with it.

### Contrasting Cases

All three cases use $q = (1, 0)$.

|  | Example 1: unit vectors | Example 2: shared length 5 | Non-example: mixed lengths |
| --- | --- | --- | --- |
| Documents | $A=(0.8,0.6)$, $B=(0.6,0.8)$ | $P=(4,3)$, $R=(3,4)$ | $X=(2,0)$, $Y=(1,0)$ |
| Dot | A 0.8, B 0.6 | P 4, R 3 | X 2, Y 1 |
| Cosine | A 0.8, B 0.6 | P 0.8, R 0.6 | X 1, Y 1 (tie) |
| Squared distance | A 0.4, B 0.8 | P 18, R 20 | X 1, Y 0 |
| Winner | A, A, A | P, P, P | X by dot, tie by cosine, Y by distance |
| What to notice | Shortcut and ranking both hold | Ranking holds, shortcut fails | Only length differs, yet dot and distance reverse |

In Example 2, the shortcut would give $2 - 2(4) = -6$. A squared distance can never be negative, so this shows the shortcut being used outside its condition.

One more trap: the **query's** length never changes a dot or cosine ranking, but it can change a distance ranking when document lengths differ. With the Entry Prediction documents and $q = (10, 0)$, the squared distances are S 94.09, M 85.0, and L 73.0. The distance winner moves from M to L.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Derive $\lVert a-b\rVert^2 = 2 - 2(a\cdot b)$ on a blank page. Mark the line that needs unit length, then explain why the rankings match.

> [!check]- Answer & Why
>
> $$
> \begin{aligned}\lVert a-b\rVert^2 &= \sum_i (a_i-b_i)^2\\ &= \sum_i (a_i^2 - 2a_ib_i + b_i^2)\\ &= \lVert a\rVert^2 - 2(a\cdot b) + \lVert b\rVert^2\\ &= 2 - 2(a\cdot b)\quad\text{(needs unit length)}\end{aligned}
> $$
>
> A larger dot product gives a smaller distance, and cosine equals the dot product when both lengths are 1.

> [!question] 2. Discrimination  
> Which setups **guarantee** that all three scores rank documents the same way?
>
> - A. Only the query is normalized, and document lengths vary.
> - B. Only the documents are normalized, and the query has length 12.
> - C. Nothing is normalized, but every document has length 7.
> - D. Everything is normalized except one new document of length 4.

> [!check]- Answer & Why  
> **B and C.** Both give every document the same length, which leaves the dot product as the only thing separating them.
>
> A leaves the document lengths unequal, so length bias remains. In D, a single document of a different length is enough to break the guarantee.

> [!question] 3. Build a counterexample  
> With $q = (0, 1)$, invent two documents for which dot and cosine choose different winners. Which one does distance choose in your example?

> [!check]- Answer & Why  
> One solution is $P = (0, 1)$ and $R = (4, 3)$. Dot gives P = 1 and R = 3, so R wins. Cosine gives P = 1 and R = 0.6, so P wins. Squared distance gives P = 0 and R = 20, so P wins.
>
> Any valid answer needs unequal document lengths, with the worse-aligned document long enough to overtake on dot. The distance winner depends on the numbers you chose.

> [!question] 4. Novel transfer  
> A tool compares unit vectors and reports **plain** distance, not squared. (a) It reports 0.6. What is the cosine? (b) You want cosine of at least 0.92. Which distances qualify?

> [!check]- Answer & Why  
> (a) Square first: $0.36 = 2 - 2c$, so $c = 0.82$.
>
> (b) At $c = 0.92$, the squared distance is $2 - 1.84 = 0.16$, so the distance is $0.4$. Keep distances of **0.4 or less**. The inequality points this way because closer means a higher cosine.

> [!question] 5. Diagnose a change  
> A teammate adds normalization to vectors documented as "rank by raw dot product". No error appears, but long-vector documents drop down the results. What happened, and what do you do?

> [!check]- Answer & Why  
> Normalizing turned the ranking into cosine and removed the effect of length that the vectors were built to use. Restore the original vectors and raw dot scoring. If there is doubt, compare both versions on queries with known correct documents. A script that runs without errors does not show that its ranking is right.

> [!question] 6. Spiral link: length, dot, and normalization  
> Normalize $u = (-3, 4)$. Then compare it with $v = (0.6, 0.8)$: find the cosine and the squared distance.

> [!check]- Answer & Why  
> The length of $u$ is $\sqrt{9+16} = 5$, so its unit vector is $(-0.6, 0.8)$. The cosine equals the dot product: $-0.36 + 0.64 = 0.28$. The squared distance is $2 - 0.56 = 1.44$.
>
> Checking directly, the difference is $(-1.2, 0)$, and its square is 1.44.

### Retention Anchors

**Primitives**

- $\lVert a-b\rVert^2 = \lVert a\rVert^2 - 2(a\cdot b) + \lVert b\rVert^2$ for any two vectors of the same size.
- $a\cdot b = \lVert a\rVert\,\lVert b\rVert \cos(a,b)$ for nonzero vectors.

**Causal edges**

- Both lengths 1 → cosine equals dot, and squared distance equals $2 - 2(\text{dot})$.
- Larger dot → smaller distance → the same ordering.
- All documents share a nonzero length → same ordering, even if the values differ.
- Document lengths differ → length can change the winner.

**Refuted misconception**

- "Normalizing is always harmless." It can reverse the ranking when the vectors were built to use their lengths.

**Anchor picture:** on the unit circle, turning further away from the query lowers the dot product and widens the gap together.
