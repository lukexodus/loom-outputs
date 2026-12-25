## Product Quantization: Shrinking Vectors

### Advance Organizer

You can now search vectors two ways: a flat index scores every vector, and an inverted file (IVF) scores only those in the cells it probes. IVF reduces **how many vectors you score**. It does not reduce **how big each one is**.

Two refreshers:

- **Counting cost (ch00.it08):** total vector memory is the number of vectors times the bytes per vector.
- **k-means (ch05.it02):** it alternates between assigning points to their nearest centroid and moving each centroid to the average of its points.

**The failure.** A document system holds 10,000,000 chunks. Each chunk has a 768-number vector stored as **float32**, a number format that uses 4 bytes per number. (A **byte** is 8 on/off switches, called bits.)

$$
10{,}000{,}000 \times 768 \times 4 = 30{,}720{,}000{,}000 \text{ bytes} \approx 30.7 \text{ GB}
$$

Here 1 GB means $10^9$ bytes. A server with 16 GB of working memory (RAM) cannot hold these vectors. IVF does not help, because it keeps every vector and adds centroids and ID lists on top.

**Quantization** means replacing a precise value with a choice from a short, fixed list. **Product quantization (PQ)** applies this to a vector piece by piece.

> [!question] Entry Prediction  
> A 3,072-byte vector is stored by PQ in 96 bytes. What happened to its 768 numbers?
>
> - **A.** 24 of them were kept exactly and the other 744 deleted.
> - **B.** All 768 were packed tightly and can be unpacked exactly.
> - **C.** Each group of 8 was replaced by the ID of a similar, pre-chosen group.

> [!check]- Answer & Why  
> **C.** Every group of positions is still represented, but only approximately. A would ignore whatever the deleted positions said. B cannot be right, because 96 bytes cannot distinguish every possible set of 768 float32 numbers.

### Intuition to Formalism

#### Concrete: encode a tiny vector by hand

Take $x = [0.9,\ 0.2,\ 0.1,\ 0.7]$. Three ideas do all the work:

1. **Slice:** a run of neighboring positions. We cut $x$ into two slices of two numbers.
2. **Codebook:** a numbered list of short sample vectors, one list **per slice**. k-means builds each list from that slice of many training vectors, and its centroids become the entries.
3. **Code:** the ID of the chosen entry. A **byte code** stores that ID in one byte, which can name $2^8 = 256$ entries (IDs 0 to 255).

Our toy codebooks have only 4 entries each:

| Code | Codebook 1 (positions 1–2) | Codebook 2 (positions 3–4) |
| --- | --- | --- |
| 0 | [0.1, 0.1] | [0.8, 0.8] |
| 1 | [0.8, 0.3] | [0.7, 0.1] |
| 2 | [0.2, 0.9] | [0.2, 0.6] |
| 3 | [0.9, 0.9] | [0.0, 0.0] |

#### Worked example

**Step 1: split.** The slices are $[0.9, 0.2]$ and $[0.1, 0.7]$. Each codebook describes only its own positions, so each slice must go to its own list.

**Step 2: measure.** Compute the squared distance from each slice to every entry in its codebook. This is the same closeness measure k-means used to build the lists.

| Entry | Slice 1 to codebook 1 | Slice 2 to codebook 2 |
| --- | --- | --- |
| 0 | 0.65 | 0.50 |
| 1 | **0.02** | 0.72 |
| 2 | 0.98 | **0.02** |
| 3 | 0.49 | 0.50 |

**Step 3: keep only the winners' IDs.** The stored code is $[1, 2]$. The IDs are labels, so code 2 is not "twice" code 1.

**Step 4: decode.** Look up each ID and join the entries end to end. This rebuilt vector is called the **reconstruction**.

| Position | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Original | 0.9 | 0.2 | 0.1 | 0.7 |
| Reconstruction | 0.8 | 0.3 | 0.2 | 0.6 |
| Squared error | 0.01 | 0.01 | 0.01 | 0.01 |

The total squared error is 0.04. Storage fell from $4 \times 4 = 16$ bytes to 2 bytes, not counting the codebooks.

#### Your turn: faded example

> [!question] Finish the encoding  
> Encode $z = [0.1,\ 0.8,\ 0.6,\ 0.2]$. Slice 1, $[0.1, 0.8]$, is nearest to code 2. Find the code for slice 2, then the reconstruction and total squared error.

> [!check]- Answer & Why  
> Slice 2 is $[0.6, 0.2]$. Its squared distances to codebook 2 are 0.40, **0.02**, 0.32 and 0.40, so the code is $[2, 1]$.
>
> The reconstruction is $[0.2, 0.9, 0.7, 0.1]$. Each position is off by 0.1, so the total squared error is $4 \times 0.01 = 0.04$. You must use codebook 2 here, because code IDs only have meaning within their own slice's list.

#### Representational: the full-size version

For 768 numbers, a common choice is 96 slices of 8 numbers, with 256 entries per codebook.

```mermaid
flowchart LR
    V["One vector<br/>768 float32 = 3,072 bytes"] --> S1["Slice 1<br/>numbers 1 to 8"]
    V --> S2["Slice 2<br/>numbers 9 to 16"]
    V --> SM["Slices 3 to 96<br/>8 numbers each"]
    S1 --> B1["Codebook 1<br/>256 entries"]
    S2 --> B2["Codebook 2<br/>256 entries"]
    SM --> BM["Codebooks 3 to 96<br/>256 entries each"]
    B1 -->|"1 byte"| C["Stored code<br/>96 bytes"]
    B2 -->|"1 byte"| C
    BM -->|"94 bytes"| C
```

The work happens in two phases:

- **Training (before encoding):** cut a sample of vectors into slices, then run k-means with 256 centroids separately on each slice position.
- **Encoding (on the offline ingestion path):** for each chunk vector, pick the nearest entry in each codebook and store the 96 IDs.

#### Abstract: the rule

Let $d$ be the numbers per vector and $m$ the number of slices, so each slice holds $d/m$ numbers.

$$
\text{code}_j = \text{ID of the entry in codebook } j \text{ nearest to slice } j
$$

With float32 input and one-byte codes:

$$
\text{compression ratio} = \frac{4d \text{ bytes}}{m \text{ bytes}}
$$

For $d = 768$ and $m = 96$, that is $3072 / 96 = 32$. In words, each 32-byte slice (8 numbers × 4 bytes) becomes 1 byte.

### First-Principles Mechanism & Misconceptions

#### Why slice at all?

Suppose one codebook of 256 entries covered the whole vector. Each vector would shrink to 1 byte, but 10,000,000 chunks could have only 256 different reconstructions. That is about 39,000 chunks per reconstruction on average.

With 96 slices, any entry from one codebook can combine with any entry from the others. That gives $256^{96} = 2^{768}$ possible codes from only $96 \times 256 = 24{,}576$ stored entries. No computer could store $2^{768}$ whole-vector centroids. The "product" in product quantization refers to this multiplying of choices.

#### Why choosing slice by slice works

Squared distance is a sum over positions, and each position belongs to exactly one slice. The total error is therefore the sum of the slice errors. A choice in one slice cannot change the error in another, so picking the nearest entry in each slice gives the best code **for those codebooks**. It does not guarantee that the codebooks themselves fit your data well.

#### Count the whole cost

The codebooks are stored once and shared by all vectors:

$$
96 \times 256 \times 8 \times 4 = 786{,}432 \text{ bytes} \approx 0.79 \text{ MB}
$$

For 10,000,000 chunks, the codes take 0.96 GB, and the codebooks bring the total to about 0.961 GB, down from 30.72 GB. IDs, chunk text and tenant or ACL metadata are not included, and PQ does not shrink them.

#### Misconception: "PQ drops some dimensions and keeps the rest exact"

> [!question] Predict  
> In the worked example, which of the four numbers in $x$ survived exactly?

> [!check]- Answer & Why  
> **None.** All four changed by 0.1.
>
> **Refute:** no position was dropped, and no position was protected.
>
> **Repair:** PQ keeps a rough description of **every group** of positions. A value comes back exactly only when the codebook entry happens to match it.

The loss can also make different vectors identical. Take $y = [0.7, 0.4, 0.3, 0.5]$. It encodes to $[1, 2]$, the same code as $x$. The picture shows slice 1 only.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 340" width="360" role="img" aria-label="Slice 1 plane with four codebook entries. The slices of x and y are different points, and both snap to code 1.">  
<title>(svg_diagram) Slice 1: two different points receive code 1</title>  
<text x="180" y="18" text-anchor="middle" font-size="12" fill="currentColor">(svg_diagram) Slice 1: x and y both get code 1</text>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<line x1="50" y1="300" x2="340" y2="300" />  
<line x1="50" y1="300" x2="50" y2="30" />  
<line x1="302" y1="248" x2="274" y2="222" stroke-dasharray="4 3" />  
<line x1="246" y1="196" x2="274" y2="222" stroke-dasharray="4 3" />  
<circle cx="302" cy="248" r="5" />  
<circle cx="246" cy="196" r="5" />  
</g>  
<g fill="currentColor">  
<rect x="73" y="269" width="10" height="10" />  
<rect x="269" y="217" width="10" height="10" />  
<rect x="101" y="61" width="10" height="10" />  
<rect x="297" y="61" width="10" height="10" />  
</g>  
<g fill="currentColor" font-size="12">  
<text x="88" y="278">code 0</text>  
<text x="284" y="220">code 1</text>  
<text x="116" y="70">code 2</text>  
<text x="302" y="52" text-anchor="middle">code 3</text>  
<text x="302" y="268" text-anchor="middle">x (0.9, 0.2)</text>  
<text x="238" y="190" text-anchor="end">y (0.7, 0.4)</text>  
<text x="195" y="322" text-anchor="middle">first number in slice</text>  
<text x="22" y="165" text-anchor="middle" transform="rotate(-90 22 165)">second number in slice</text>  
</g>  
</svg>

Squares are codebook entries and circles are original slices. Once only the ID is stored, nothing records which side of the square each point was on.

#### What this does to retrieval

For now, picture search as comparing the query with the reconstructions. The next unit covers how this is done efficiently.

Small errors can swap neighbors, and two chunks with identical codes receive identical scores. Look-alike identifiers, already weak for dense retrieval, can become harder still to separate. BM25 works from terms, so PQ does not affect it.

Measure the loss with **index recall against exact results**, using flat search on the original vectors. If PQ returns 7 of the exact top 10, index recall@10 is 0.7. Check relevance recall against gold evidence separately.

#### Boundary conditions

- **Divisibility:** equal slices require $m$ to divide $d$ evenly.
- **Training fit:** codebooks learned mostly from council minutes may describe scanned tax forms poorly.
- **Model version:** codebooks belong to the vector space of one embedding model version.
- **Unit length:** reconstructions of length-1 vectors need not have length 1, so identical cosine and distance rankings are no longer guaranteed on them.
- **Tiny collections:** below 265 vectors, the codebooks in our 768-number setup cost more bytes than the codes save.
- **Security:** PQ is not encryption. Codes plus codebooks reveal approximate vectors, and tenant and ACL rules must still be enforced.

#### Build it

```python
def squared_distance(a, b):
    total = 0.0
    for i in range(len(a)):
        total += (a[i] - b[i]) ** 2
    return total

def encode(vector, codebooks):
    assert len(vector) % len(codebooks) == 0
    size = len(vector) // len(codebooks)
    codes = []
    for j, book in enumerate(codebooks):      # j is the slice number, from 0
        piece = vector[j * size:(j + 1) * size]
        best_code = 0
        best_dist = squared_distance(piece, book[0])
        for code in range(1, len(book)):
            dist = squared_distance(piece, book[code])
            if dist < best_dist:              # a tie keeps the lower ID
                best_code, best_dist = code, dist
        codes.append(best_code)
    return bytes(codes)                       # one byte per slice

def decode(codes, codebooks):
    rebuilt = []
    for j, code in enumerate(codes):
        rebuilt.extend(codebooks[j][code])
    return rebuilt
```

With the two toy codebooks, `list(encode([0.9, 0.2, 0.1, 0.7], codebooks))` gives `[1, 2]`.

### Contrasting Cases

All rows start from 768 float32 numbers (3,072 bytes). Byte counts exclude shared codebooks.

| Scheme | Stored per vector | Bytes | Shrink | What is lost |
| --- | --- | --- | --- | --- |
| PQ, 96 slices of 8 | 96 codes | 96 | 32-fold | Detail within every slice |
| PQ, 48 slices of 16 | 48 codes | 48 | 64-fold | Typically more than with 96 slices |
| PQ, 192 slices of 4 | 192 codes | 192 | 16-fold | Typically less than with 96 slices |
| **Not PQ:** keep first 24 numbers | 24 float32 | 96 | 32-fold | 744 positions entirely |
| **Not PQ:** round each number separately to 256 levels (scalar quantization) | 768 one-byte levels | 768 | 4-fold | Fine detail of each number |

The first and fourth rows have the same size but lose information differently. Some embedding models are specially trained to tolerate cutting off dimensions, but that is a separate technique.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain why 96 one-byte codes shrink a 768-number float32 vector 32-fold. What does each byte mean?

> [!check]- Answer & Why  
> The original takes $768 \times 4 = 3072$ bytes, and $3072 / 96 = 32$. Each byte is the ID of one entry in that slice's codebook, standing in for 8 numbers. The ratio covers per-vector data only, since the shared codebooks take extra space.

> [!question] 2. Discrimination  
> System A stores, for each group of 8 numbers, the ID of a similar group from that position's list. System B stores every eighth number exactly. Both use 96 bytes. Which is PQ, and how do their errors differ?

> [!check]- Answer & Why  
> **A** is PQ. It represents all 768 positions approximately. B stores 24 exact float32 values ($24 \times 4 = 96$ bytes) and discards the other 744. Equal size does not mean equal method.

> [!question] 3. Novel transfer  
> You have 5,000,000 vectors of 1,536 float32 numbers. Codes plus codebooks must fit in 1.2 GB. You may use 96, 192 or 384 slices, each with 256 entries. Which do you try first?

> [!check]- Answer & Why  
> The codebooks take $256 \times 1536 \times 4 \approx 1.57$ MB for any of these choices.
>
| Slices | Codes plus codebooks | Fits? |
| --- | --- | --- |
| 96 | about 482 MB | yes |
| 192 | about 962 MB | yes |
| 384 | about 1,922 MB | no |
>
> Try **192 slices** (8 numbers each, 32-fold). It is the finest slicing that fits, so it will typically have the least error. Confirm this by measuring index recall on your own queries.

> [!question] 4. Failure diagnosis  
> A query for receipt number OR-0048213 found the right chunk with flat dense search. After switching to PQ, dense top-5 misses it. The chunk text and embeddings are unchanged, and BM25 still finds it. Where do you look?

> [!check]- Answer & Why  
> Look at **index recall**. Compare the PQ and flat top-5 on the same vectors, then check whether the missing chunk's code matches or closely resembles those of chunks that outranked it. Chunking is unchanged, so it is not the cause of this new miss. This is a retrieval failure, so changing the generator would not repair the dense results.

> [!question] 5. Spiral link  
> IVF and PQ both use k-means. What is clustered in each, and which cost from ch00.it08 does each mainly reduce?

> [!check]- Answer & Why  
> IVF clusters **whole vectors** into cells, so a query scores fewer of them. This mainly reduces operations and therefore can reduce latency, at the risk of cell-boundary misses.
>
> PQ clusters **each slice position separately** into codebooks. This mainly reduces bytes per stored vector, at the risk of reconstruction error. They address different costs, so one does not replace the other.

### Retention Anchors

**Primitives**

- **Slice:** a run of neighboring positions.
- **Codebook:** one numbered list of entries for each slice position.
- **Byte code:** the ID of the nearest entry, not a measured value.

**Causal edges**

- Slicing → choices combine across codebooks → many possible codes from few stored entries.
- One byte replaces each slice → much less memory → approximate vectors.
- Approximation → neighbors can swap or collide → index recall can drop.
- 768 float32 numbers and 96 one-byte codes → $3072 / 96 = 32$.

**Refuted**

- "PQ keeps some dimensions exact and drops the rest." It describes every slice approximately.
