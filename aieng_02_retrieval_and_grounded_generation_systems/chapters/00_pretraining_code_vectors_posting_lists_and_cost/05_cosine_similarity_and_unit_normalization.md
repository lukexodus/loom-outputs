## Cosine Similarity and Unit Normalization

### Advance Organizer

**Where you are:** Chapter 0, Unit 5. You are building the arithmetic for a program that searches documents and puts the best matches first.

**Refresher:** The dot product multiplies matching entries of two vectors and adds the results, and a vector's length (its norm) is the square root of the sum of its squared entries.

**The problem:** A search program needs a **score**, one number per document, so it can sort the documents from highest to lowest. The dot product is a natural first choice, but it mixes two things:

- **Direction:** the proportions among the entries, such as "4 parts of this to 3 parts of that".
- **Length:** how big the entries are overall.

This unit shows how to remove length from the score when you care only about proportions.

**The running example:** Each piece of text is described by two counts:

$$
[\text{times it says "refund"},\ \text{times it says "invoice"}]
$$

The **query** is the text you are searching with. Counts are used here because you can check every number by hand.

> [!question] Entry Prediction  
> A customer's message (the query) and two documents have these counts:
>
> - Query $q = [4, 3]$
> - Document A, a refund note: $A = [8, 6]$
> - Document B, a billing manual mostly about invoices: $B = [5, 12]$
>
> Which document gets the higher dot product with $q$? Is it the one whose mix of the two words matches the query? Commit to both answers before opening.

> [!check]- Answer & Why  
> $q \cdot A = 4 \times 8 + 3 \times 6 = 50$
>
> $q \cdot B = 4 \times 5 + 3 \times 12 = 56$
>
> **B wins on dot product, but A has the matching mix.** A is exactly the query doubled, so its proportion is still 4 to 3. B leans heavily toward "invoice". B scores higher because its large entry, 12, adds a lot to the sum even though the proportions are off.

### Concrete-to-Abstract Model

#### The concrete repair

The dot product grows when a vector gets longer. To cancel that, divide by both lengths.

| Document | Dot with $q$ | Length of $q$ | Length of document | Dot ÷ both lengths |
| --- | --- | --- | --- | --- |
| A = [8, 6] | 50 | 5 | 10 | 50 / 50 = **1.000** |
| B = [5, 12] | 56 | 5 | 13 | 56 / 65 ≈ **0.862** |

Now A ranks first. This new score is called **cosine similarity**.

#### The picture

Draw each vector as an arrow from zero. In the right panel, every arrow has been shrunk or stretched to length 1 without turning it. The little hat, as in $\hat{q}$, marks a length-1 version.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 400" width="100%" role="img" font-family="sans-serif" font-size="14">  
<title>Arrows before and after normalization (svg_diagram)</title>  
<text x="70" y="18" fill="currentColor" font-weight="bold">Before: raw counts (svg_diagram)</text>  
<text x="470" y="18" fill="currentColor" font-weight="bold">After: every length is 1</text>  
<path d="M40,30 L40,360 L305,360" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="250" y="382" fill="currentColor">refund</text>  
<text x="46" y="42" fill="currentColor">invoice</text>  
<line x1="40" y1="360" x2="240" y2="210" stroke="`#1c7ed6`" stroke-width="3" marker-end="url(#cs5-a)" />  
<line x1="40" y1="360" x2="140" y2="285" stroke="`#d9480f`" stroke-width="6" marker-end="url(#cs5-q)" />  
<line x1="40" y1="360" x2="165" y2="60" stroke="`#2b8a3e`" stroke-width="3" marker-end="url(#cs5-b)" />  
<text x="146" y="303" fill="`#d9480f`">q = [4, 3]</text>  
<text x="246" y="207" fill="`#1c7ed6`">A = [8, 6]</text>  
<text x="173" y="62" fill="`#2b8a3e`">B = [5, 12]</text>  
<path d="M420,100 L420,360 L680,360" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M650,360 A230,230 0 0 0 420,130" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 5" />  
<line x1="420" y1="360" x2="604" y2="222" stroke="`#1c7ed6`" stroke-width="7" marker-end="url(#cs5-a)" />  
<line x1="420" y1="360" x2="604" y2="222" stroke="`#d9480f`" stroke-width="3" stroke-dasharray="9 7" marker-end="url(#cs5-q)" />  
<line x1="420" y1="360" x2="508.5" y2="147.7" stroke="`#2b8a3e`" stroke-width="3" marker-end="url(#cs5-b)" />  
<text x="580" y="207" fill="currentColor">q̂ and Â coincide</text>  
<text x="515" y="143" fill="`#2b8a3e`">B̂</text>  
<text x="640" y="382" fill="currentColor">1</text>  
<text x="404" y="134" fill="currentColor">1</text>  
</svg>

A points exactly the same way as $q$. B points somewhere else. Cosine similarity reads that difference in direction and ignores how far each arrow reaches.

#### The invariant

For two vectors that are not all zeros, where $\lVert q \rVert$ means "the length of $q$":

$$
\cos(q, d) = \frac{q \cdot d}{\lVert q \rVert \times \lVert d \rVert}
$$

"Cos" is short for cosine, a term from trigonometry that describes the angle between two arrows. You need no trigonometry to compute it.

**Why length drops out:** Multiply every entry of $d$ by a positive number $c$. The dot product becomes $c$ times bigger, and so does the length of $d$:

$$
\frac{c \times (q \cdot d)}{\lVert q \rVert \times c \times \lVert d \rVert} = \frac{q \cdot d}{\lVert q \rVert \times \lVert d \rVert}
$$

The two copies of $c$ cancel. That is what **direction-only score** means.

| Cosine value | What it says about the arrows |
| --- | --- |
| 1 | Same direction |
| 0 | At right angles (for counts: no word in common) |
| −1 | Opposite directions (needs negative entries) |

#### The second concept: L2 normalization

**L2** is the name for the length you get from Pythagoras. **L2 normalization** means dividing every entry of a vector by that length:

$$
\hat{d} = \frac{d}{\lVert d \rVert}
$$

For A: $[8, 6] / 10 = [0.8, 0.6]$. Check the new length: $\sqrt{0.64 + 0.36} = 1$. A vector of length 1 is called a **unit vector**.

This gives two routes to the same score:

```mermaid
flowchart TD
    V["Two vectors q and d"] --> L["Measure both lengths"]
    V --> D["Route 1: take the dot product"]
    D --> C["Divide it by both lengths"]
    L --> C
    L --> N["Route 2: divide each vector by its own length"]
    N --> U["Take the dot product of the two unit vectors"]
    C --> S["Same number: cosine similarity"]
    U --> S
```

**Why the routes agree:** In the dot product of $\hat{q}$ and $\hat{d}$, every term in the adding loop is divided by the same two lengths. You can therefore add first and divide once:

$$
\hat{q} \cdot \hat{d} = \sum_i \frac{q_i}{\lVert q \rVert} \times \frac{d_i}{\lVert d \rVert} = \frac{\sum_i q_i d_i}{\lVert q \rVert \times \lVert d \rVert} = \cos(q, d)
$$

So **for unit vectors, the dot product is the cosine**.

### Worked → Faded Practice + Misconception Repair

#### Worked example

Find the cosine of $q = [1, 2, 2]$ and $d = [2, 3, 6]$ by both routes.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Length of $q$ | $\sqrt{1 + 4 + 4} = 3$ | Needed to remove the size of $q$ |
| 2. Length of $d$ | $\sqrt{4 + 9 + 36} = 7$ | Needed to remove the size of $d$ |
| 3. Dot product | $2 + 6 + 12 = 20$ | Measures agreement, with size still mixed in |
| 4. Route 1 | $20 / (3 \times 7) = 20/21$ | Divides both sizes out |
| 5. Normalize | $\hat{q} = [1/3, 2/3, 2/3]$, $\hat{d} = [2/7, 3/7, 6/7]$ | Removes size before comparing |
| 6. Route 2 | $2/21 + 6/21 + 12/21 = 20/21$ | Confirms the same number, about 0.952 |

#### The same thing in code

Save this as a file and run it.

```python
def dot(a, b):
    total = 0
    for i in range(len(a)):
        total += a[i] * b[i]
    return total

def length(a):
    return dot(a, a) ** 0.5   # dot(a, a) adds the squares; ** 0.5 is square root

def normalize(a):
    n = length(a)
    if n == 0:
        raise ValueError("a zero vector has no direction")
    result = []
    for x in a:
        result.append(x / n)
    return result

q = [1, 2, 2]
d = [2, 3, 6]
print(dot(q, d) / (length(q) * length(d)))   # route 1
print(dot(normalize(q), normalize(d)))       # route 2
```

A vector of all zeros has length 0, so cosine would divide by zero. This code stops with an error. Computers round decimals, so in general compare two cosine results by checking that they are very close, not exactly equal.

#### Faded example

> [!question] Complete steps 2 to 4  
> Let $q = [3, 4]$ and $d = [24, 7]$.
>
> 1. Lengths (done for you): $\lVert q \rVert = 5$ and $\lVert d \rVert = 25$.
> 2. Cosine by route 1: ____
> 3. The unit vectors $\hat{q}$ and $\hat{d}$: ____
> 4. Cosine by route 2: ____

> [!check]- Answer & Why  
> 2. $q \cdot d = 72 + 28 = 100$, so the cosine is $100 / (5 \times 25) = 0.8$.  
> 3. $\hat{q} = [0.6, 0.8]$ and $\hat{d} = [0.96, 0.28]$. Each vector is divided by **its own** length.  
> 4. $0.6 \times 0.96 + 0.8 \times 0.28 = 0.576 + 0.224 = 0.8$.
>
> The routes agree because dividing the entries first or dividing the total afterwards applies the same two divisions.

#### Misconception repair

> **Misconception:** "Cosine and the raw inner product always rank results the same way."

("Raw inner product" means the dot product of the vectors as they are, without normalizing.)

**It is false, and you have already seen a counterexample:**

| Score | Document A | Document B | Ranked first |
| --- | --- | --- | --- |
| Raw dot product | 50 | 56 | **B** |
| Cosine | 1.000 | 0.862 | **A** |

**The cause:** Rearrange the cosine formula to isolate the dot product:

$$
q \cdot d = \cos(q, d) \times \lVert q \rVert \times \lVert d \rVert
$$

When you score many documents against one query, $\lVert q \rVert$ stays fixed, but $\lVert d \rVert$ changes from document to document. B's length of 13 against A's length of 10 is enough to outweigh B's lower cosine.

The two scores can agree on a particular set of documents, which makes the mistake easy to miss. One agreement does not prove "always", while one disagreement disproves it.

**Which score should you use?** It depends on whether size carries information you want. Cosine deliberately throws size away.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> You paste a document's full text into itself, so every count doubles. What happens to its dot product with a query, and to its cosine? Explain why.

> [!check]- Answer & Why  
> The **dot product doubles**, because every product $q_i \times d_i$ contains one doubled entry.
>
> The **cosine stays the same**, because the document's length also doubles. The factor of 2 appears above and below the division line and cancels. The proportions among the counts have not changed, so the direction has not changed.

> [!question] 2. Apply it to new documents  
> A search uses counts of three words. The query is $q = [2, 1, 2]$, with documents $X = [4, 4, 7]$ and $Z = [2, 6, 9]$. Which ranks first by raw dot product, and which by cosine?

> [!check]- Answer & Why  
> Dot products: $q \cdot X = 8 + 4 + 14 = 26$ and $q \cdot Z = 4 + 6 + 18 = 28$. **Z ranks first.**
>
> Lengths are 3 for $q$, 9 for $X$ and 11 for $Z$. Cosines: $26/27 \approx 0.963$ and $28/33 \approx 0.848$. **X ranks first.**
>
> Z's larger size lifts its dot product, but its mix of words is further from the query's mix.

> [!question] 3. Diagnose a bug  
> A teammate saved every document as a unit vector but forgot to normalize the query. With $q = [2, 1, 2]$, the program reports a "cosine" of about 2.89 for document X. Why is this impossible for a cosine, and how do you fix it without changing the saved documents?

> [!check]- Answer & Why  
> A cosine always lies between −1 and 1. The program computed $q \cdot \hat{X}$, which still includes the query's length:
>
> $$
> q \cdot \hat{X} = \lVert q \rVert \times \cos(q, X)
> $$
>
> **Fix:** normalize the query before taking the dot product. Its length is 3, and $2.89 / 3 \approx 0.963$. Both vectors must have length 1 for their dot product to equal the cosine.

### Retention Anchors

**Core primitives**

- **Cosine similarity:** the dot product divided by both lengths.
- **L2 normalization:** every entry divided by the vector's own length, giving length 1.

**Causal edges**

- A longer document vector in the same direction → bigger dot product → unchanged cosine.
- Both vectors normalized → both lengths are 1 → dot product equals cosine.
- Document lengths differ → raw dot product and cosine **can** put documents in different orders.

**Boundary conditions**

- A zero vector has no direction, so its cosine is undefined.
- Multiplying a vector by a positive number leaves cosine unchanged. A negative number flips the sign.
- A cosine of 1 means the same direction, not necessarily the same vector or the same text.
- Cosine compares only the numbers you put in the vectors. It does not read or understand the text.
- If size should count toward the score, cosine removes something you need.
