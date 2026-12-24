## Giving Attention a Sense of Order

### Advance Organizer

**Domain map:** tokens → embeddings → self-attention → **position information (this unit)** → Transformer block (next chapter).

**Two quick refreshers:**

- **Scaled causal self-attention:** each token makes a query $q$, key $k$ and value $v$, scores its query against keys by dot product, divides by $\sqrt{d_k}$, blocks later tokens with a causal mask, applies softmax, and averages the values with those weights.
- **Matrix multiplication:** entry $(i,j)$ of $AB$ is the dot product of row $i$ of $A$ with column $j$ of $B$, so the inner dimensions must match.

**The problem:** "dog bites man" and "man bites dog" use the same words and mean different things. Nothing in the dot-product formula asks *where* a token sits. This unit shows exactly what is lost, then repairs it in two ways:

1. **Learned positional embeddings:** add a trainable vector for each position.
2. **Rotary position embedding (RoPE):** turn queries and keys by an angle that depends on position.

---

### Entry Prediction

> [!question] Commit before reading on  
> One causal self-attention layer has **no position information**. You feed it two four-token inputs, where `.` is a token too:
>
> - A: `dog bites man .`
> - B: `man bites dog .`
>
> Is the layer's output at the final `.` (i) identical, (ii) slightly different, or (iii) very different? Write down your reason.

> [!check]- Answer & Why  
> **(i) Identical** (up to tiny floating-point rounding). The `.` token sees the same collection of keys and values in both inputs, only listed in a different order. A weighted sum does not depend on the order of its terms. The worked example below shows the numbers.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete trace

Each token gets a hand-picked key and value. The query of the final `.` is $q = [\ln 2, 0]$. This toy skips the $/\sqrt{2}$ scaling to keep numbers clean. Scaling shrinks all scores by the same factor and does not affect the order argument.

| Token | Key $k$ | Value $v$ | Score $q\cdot k$ | $e^{\text{score}}$ | Weight | Weight × $v$ |
| --- | --- | --- | --- | --- | --- | --- |
| dog | [1, 0] | [6, 0] | ln 2 | 2 | 2/6 | [2, 0] |
| bites | [1, 1] | [3, 3] | ln 2 | 2 | 2/6 | [1, 1] |
| man | [0, 1] | [0, 6] | 0 | 1 | 1/6 | [0, 1] |
| . | [0, 0] | [0, 0] | 0 | 1 | 1/6 | [0, 0] |

The output at `.` is the sum of the last column: **[3, 2]**.

For input B, swap the `dog` and `man` rows. The last column holds the same four vectors, so the sum is still **[3, 2]**.

#### Step 2: The general pattern

A **permutation** is a reordering. We can write it as a matrix $Z$ with exactly one 1 in every row and column (a stack of one-hot rows). $ZX$ reorders the rows of $X$.

$$
Z=\begin{bmatrix}0&0&1\\0&1&0\\1&0&0\end{bmatrix},\qquad Z\begin{bmatrix}\text{dog}\\\text{bites}\\\text{man}\end{bmatrix}=\begin{bmatrix}\text{man}\\\text{bites}\\\text{dog}\end{bmatrix}
$$

Reordering and then undoing it changes nothing: $Z^\top Z = I$. Here $^\top$ is the **transpose** (rows become columns), and $I$ is the **identity matrix**, which leaves whatever it multiplies unchanged.

Now remove the mask and shuffle the input $X$ of shape $(T, d)$:

| Quantity | Original | After shuffling $X \to ZX$ |
| --- | --- | --- |
| Queries, keys, values | $Q, K, V$ | $ZQ,\ ZK,\ ZV$ |
| Scores $(T,T)$ | $S = QK^\top/\sqrt{d_k}$ | $ZSZ^\top$ (rows and columns both reordered) |
| Weights | $A=\text{softmax}(S)$ | $ZAZ^\top$ (each row holds the same numbers, reordered) |
| Output | $AV$ | $ZAZ^\top ZV = Z(AV)$ |

#### Step 3: The invariant rule

$$
\text{Attn}(ZX) = Z\,\text{Attn}(X)\qquad\text{(no mask, no position information)}
$$

This is the **permutation symmetry of attention**: shuffle the inputs and you get the same outputs, shuffled the same way. The precise name is *permutation equivariance*. Compare translation equivariance in CNNs, where shifting the input shifts the output. Here *any* reordering carries through.

#### Step 4: What the causal mask changes

The mask is tied to row numbers and does **not** move with the tokens. So the full equation above no longer holds: a token moved earlier now sees fewer tokens.

But the **order among the visible tokens** is still invisible. The final token sees everything, so shuffling the earlier tokens leaves its output unchanged.

---

### First-Principles Mechanism & Misconceptions

#### Misconception 1: "Attention knows token order from the tensor index"

> [!question] Predict  
> `dog` is stored at `X[:, 0]` and `man` at `X[:, 2]`. Does the number 0 or 2 enter the score $q\cdot k$?

> [!check]- Answer & Why  
> **No.** The index decides *where a result is written*, not *what value it has*. $q\cdot k$ reads only the entries of $q$ and $k$.

**Refute:** run this. It uses $Q=K=V=X$ (identity projections) to keep it short.

```python
import torch

torch.manual_seed(0)
X = torch.randn(1, 5, 8, dtype=torch.float64)          # (B, T, d)
mask = torch.triu(torch.ones(5, 5, dtype=torch.bool), diagonal=1)

def attn(X, causal):
    S = X @ X.transpose(-2, -1) / X.shape[-1] ** 0.5   # (B, T, T)
    if causal:
        S = S.masked_fill(mask, float("-inf"))
    return S.softmax(dim=-1) @ X                       # (B, T, d)

perm = [3, 0, 4, 1, 2]
assert torch.allclose(attn(X[:, perm], False), attn(X, False)[:, perm])

early = [2, 0, 3, 1, 4]                                # last token stays last
assert torch.allclose(attn(X[:, early], True)[:, -1], attn(X, True)[:, -1])
assert not torch.allclose(attn(X[:, early], True), attn(X, True)[:, early])
```

**Repair:** the tensor index gives *you* the order. The model learns it only if order changes the numbers that attention reads, or changes which tokens are visible.

**Boundary:** the causal-mask blindness is exact for **one** layer. With stacked causal layers, earlier outputs depend on which tokens each could see, so some order information leaks into later layers. Causal language models trained with no position signal have been measured to pick up some positional information (Haviv et al., 2022). That leak is indirect, so we usually supply position explicitly.

---

#### Repair A: Learned positional embeddings

Make a second lookup table, $E_{pos}$, indexed by **position** instead of token ID. Row $p$ is a trainable vector for "being at position $p$". Add it to the token vector:

$$
x_p = E_{tok}[\text{id}_p] + E_{pos}[p]
$$

**Worked example.** Let `dog` = [1,0], `man` = [0,1], $E_{pos}[0]=[0,0]$ and $E_{pos}[1]=[1,0]$. Set keys and values equal to $x$, and hold a later query fixed at $q=[\ln 2, 0]$.

| Step | Order `dog man` | Why |
| --- | --- | --- |
| Add positions | $x_0=[1,0]$, $x_1=[1,1]$ | each token gets its slot's vector |
| Scores | ln 2, ln 2 | dot with $q$ |
| Weights | 0.5, 0.5 | $e^{\ln 2}=2$ for both |
| Output | **[1, 0.5]** | $0.5[1,0]+0.5[1,1]$ |

> [!question] Faded Example  
> Do the order `man dog`: find $x_0, x_1$, the scores, the weights and the output.

> [!check]- Answer & Why  
> $x_0=[0,1]+[0,0]=[0,1]$ and $x_1=[1,0]+[1,0]=[2,0]$. Scores are $0$ and $2\ln 2=\ln 4$, so the exponentials are 1 and 4, and the weights are 0.2 and 0.8. Output: $0.2[0,1]+0.8[2,0]=$ **[1.6, 0.2]**.
>
> It differs from [1, 0.5] because swapping the tokens changed *which vectors exist*, not just their listing order.

**In PyTorch:**

```python
class TokenPlusPosition(torch.nn.Module):
    def __init__(self, vocab_size, T_max, d):
        super().__init__()
        self.tok = torch.nn.Embedding(vocab_size, d)
        self.pos = torch.nn.Embedding(T_max, d)          # (T_max, d)

    def forward(self, ids):                              # ids: (B, T)
        p = torch.arange(ids.shape[1], device=ids.device)  # (T,)
        return self.tok(ids) + self.pos(p)               # (B,T,d) + (T,d) -> (B,T,d)
```

**Autograd link:** `self.pos(p)` is broadcast over the batch, so the gradient for position row $p$ is the upstream gradient **summed over the batch axis**.

**Boundaries:**

- The table has $T_{max}\times d$ numbers. For 1024 × 768 that is 786,432 values, about 3 MiB in float32.
- Position $T_{max}$ has no row, so indexing it fails.
- Rows that training rarely used are poorly learned.

---

#### Repair B, part 1: 2-D rotation

A 2-D vector $[x,y]$ is an arrow from the origin. **Rotation** turns the arrow counterclockwise by an angle $\theta$ ("theta") without changing its length.

Angles can be in degrees or **radians**, the unit PyTorch uses: $180^\circ=\pi$ radians. The functions **cos** and **sin** give the horizontal and vertical parts of a length-1 arrow at angle $\theta$.

$$
R(\theta)=\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix},\qquad R(\theta)\begin{bmatrix}x\\y\end{bmatrix}=\begin{bmatrix}x\cos\theta-y\sin\theta\\x\sin\theta+y\cos\theta\end{bmatrix}
$$

Quarter turns need no calculator:

| Turn | $[x,y]$ becomes | $[2,1]$ becomes |
| --- | --- | --- |
| 0° or 360° | $[x,y]$ | [2, 1] |
| 90° | $[-y,x]$ | [−1, 2] |
| 180° | $[-x,-y]$ | [−2, −1] |
| 270° (same as −90°) | $[y,-x]$ | [1, −2] |

Two facts do all the work:

1. **Turns add:** $R(a)R(b)=R(a+b)$.
2. **Transpose reverses the turn:** $R(a)^\top=R(-a)$. Transposing swaps the two sine entries, which flips their signs.

---

#### Repair B, part 2: Rotary position embedding

**Rule:** turn the query at position $p$ by $p\theta$. Turn the key at position $s$ by $s\theta$. Then take the dot product as usual. Leave values alone.

**Worked example** with $\theta=90^\circ$, $q=[2,1]$, $k=[3,1]$:

| Step | Query pos 1, key pos 0 | Query pos 3, key pos 2 |
| --- | --- | --- |
| Angles | $q$: 90°, $k$: 0° | $q$: 270°, $k$: 180° |
| Rotated $q$ | [−1, 2] | [1, −2] |
| Rotated $k$ | [3, 1] | [−3, −1] |
| Score | −3 + 2 = **−1** | −3 + 2 = **−1** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" width="100%" role="img" aria-label="Same gap, same score (svg_diagram)">  
<title>Same gap, same score (svg_diagram)</title>  
<text x="260" y="18" text-anchor="middle" font-size="14" fill="currentColor">Same gap, same score (svg_diagram)</text>  
<path d="M30 130H230M130 40V220M290 130H490M390 40V220" stroke="currentColor" stroke-opacity="0.35" fill="none" />  
<line x1="130" y1="130" x2="100" y2="70" stroke="`#2f7ed8`" stroke-width="3" marker-end="url(#ropeQ)" />  
<line x1="130" y1="130" x2="220" y2="100" stroke="`#e0701b`" stroke-width="3" marker-end="url(#ropeK)" />  
<line x1="390" y1="130" x2="420" y2="190" stroke="`#2f7ed8`" stroke-width="3" marker-end="url(#ropeQ)" />  
<line x1="390" y1="130" x2="300" y2="160" stroke="`#e0701b`" stroke-width="3" marker-end="url(#ropeK)" />  
<text x="76" y="64" font-size="13" fill="`#2f7ed8`">q</text>  
<text x="226" y="98" font-size="13" fill="`#e0701b`">k</text>  
<text x="426" y="204" font-size="13" fill="`#2f7ed8`">q</text>  
<text x="284" y="178" font-size="13" fill="`#e0701b`">k</text>  
<text x="130" y="244" text-anchor="middle" font-size="12" fill="currentColor">query 1, key 0: score −1</text>  
<text x="390" y="244" text-anchor="middle" font-size="12" fill="currentColor">query 3, key 2: score −1</text>  
</svg>

The right picture is the left one turned by 180° as a rigid pair. Lengths and the angle *between* the arrows are unchanged, so the dot product is unchanged.

**Why this holds in general.** Use $(AB)^\top=B^\top A^\top$, then the two rotation facts:

$$
\big(R(p\theta)q\big)^\top\big(R(s\theta)k\big)=q^\top R(-p\theta)\,R(s\theta)\,k=q^\top R\big((s-p)\theta\big)k
$$

Only the **gap** $p-s$ survives. The score depends on the content of $q$ and $k$ and on their relative distance, not on where the pair sits.

> [!question] Faded Example  
> Let $\theta=90^\circ$, $q=[1,1]$, $k=[2,0]$, query position 2, key position 1.
>
> 1. What are the two angles?
> 2. What are the rotated $q$ and $k$?
> 3. What is the score?
> 4. What is the score at query position 12 and key position 11? Do not rotate anything.

> [!check]- Answer & Why
>
> 1. 180° for $q$, 90° for $k$.
> 2. $q\to[-1,-1]$ and $k\to[0,2]$.
> 3. $(-1)(0)+(-1)(2)=-2$.
> 4. **−2**, because the gap is still 1.

#### The gap pattern

For $q=[2,1]$, $k=[3,1]$ at every position, the scores (before scaling and masking) are:

| query $p$ \ key $s$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| 0 | 7 | 1 | −7 | −1 |
| 1 | −1 | 7 | 1 | −7 |
| 2 | −7 | −1 | 7 | 1 |
| 3 | 1 | −7 | −1 | 7 |

Each diagonal is constant. Note two things. The score is **not** simply "nearer is higher". And with 90° steps, gaps 0 and 4 look identical.

#### More than two dimensions

For a head of size $d_k$ (an even number), split $q$ and $k$ into $d_k/2$ pairs. Pair $i$ gets its own step angle, in radians:

$$
\theta_i = 10000^{-2i/d_k},\qquad i=0,\dots,d_k/2-1
$$

For $d_k=4$ the steps are 1 and 0.01 radians. The fast pair separates neighboring positions. The slow pair changes gradually and helps distinguish distant ones. The total score is the sum over pairs, so it still depends only on the gap. These angles are fixed, not trained.

#### Where each method enters

```mermaid
flowchart TD
  subgraph L["Learned positional embeddings"]
    T1["token vectors (B,T,d)"] --> S1(("+"))
    P1["position rows (T,d)"] --> S1
    S1 --> Q1["project to Q, K, V"]
    Q1 --> A1["causal attention"]
  end
  subgraph R["Rotary position embedding"]
    T2["token vectors (B,T,d)"] --> Q2["project and split heads"]
    Q2 -->|"Q, K (B,H,T,d_k)"| R2["rotate pair i by position × θ_i"]
    Q2 -->|"V unchanged"| A2["causal attention"]
    R2 --> A2
  end
```

```python
def rope_thetas(d_k, base=10000.0):
    assert d_k % 2 == 0
    return base ** (-torch.arange(0, d_k, 2).float() / d_k)   # (d_k/2,)

def rotate_pairs(x, theta):                                   # x: (B, H, T, d_k)
    p = torch.arange(x.shape[-2], device=x.device).float()    # (T,)
    ang = torch.outer(p, theta.to(x.device))                  # (T, d_k/2)
    c, s = ang.cos().to(x.dtype), ang.sin().to(x.dtype)
    a, b = x[..., 0::2], x[..., 1::2]                         # (B, H, T, d_k/2)
    out = torch.stack((a * c - b * s, a * s + b * c), dim=-1) # (B, H, T, d_k/2, 2)
    return out.flatten(-2)                                    # (B, H, T, d_k)

# Reproduce the table above (theta = 90 degrees)
theta = torch.tensor([torch.pi / 2])
q = torch.tensor([2.0, 1.0]).expand(1, 1, 4, 2)
k = torch.tensor([3.0, 1.0]).expand(1, 1, 4, 2)
S = rotate_pairs(q, theta) @ rotate_pairs(k, theta).transpose(-2, -1)
expected = torch.tensor([[ 7.,  1., -7., -1.],
                         [-1.,  7.,  1., -7.],
                         [-7., -1.,  7.,  1.],
                         [ 1., -7., -1.,  7.]])
assert torch.allclose(S[0, 0], expected, atol=1e-5)
```

In a real head, rotate `q` and `k`, then scale, mask, softmax and multiply by `v` as before. During backpropagation, the gradient reaching the unrotated vector is the upstream gradient multiplied by $R^\top$, which means **rotated backward**.

#### Misconception 2: "RoPE adds a position vector to the token embedding"

> [!question] Predict  
> At 90°, what would you have to *add* to $[1,0]$ to get its rotation? Would the same addition work for $[0,1]$?

> [!check]- Answer & Why  
> $[1,0]\to[0,1]$ needs $+[-1,1]$. But $[0,1]\to[-1,0]$ needs $+[-1,-1]$. **No** single position vector does both.

**Refute:** the change made by rotation depends on the vector being rotated. Rotation also preserves length, which adding a vector generally does not.

**Repair:** RoPE **multiplies** each 2-D pair of $q$ and $k$ by a position-dependent rotation matrix, inside attention, after projection. The token embedding and the values are not rotated.

#### Boundary conditions

- **Longer than training:** RoPE's formula computes any position, but training only exercised gaps up to the training length. Larger gaps produce unfamiliar score patterns, and **quality can degrade**. Methods such as position interpolation (Chen et al., 2023) compress positions and then continue training briefly to adapt.
- **"Depends only on the gap"** describes a raw score for *fixed* $q$ and $k$. The softmax weight also depends on the competing keys.
- **Pairing convention:** some code pairs entry 0 with 1, while other code pairs entry $i$ with $i+d_k/2$. Both are valid, but a trained model must run with the convention it was trained with.

---

### Contrasting Cases

| Design | What attention reads | Order signal | Depends only on gap? |
| --- | --- | --- | --- |
| No position, no mask | content | none | no position to depend on |
| No position, causal mask | content of visible tokens | only which tokens are visible | no |
| Learned positions | content + slot vector | absolute position | not guaranteed |
| RoPE | rotated $q$, $k$; plain $v$ | relative gap in each score | yes, for fixed content |
| **Non-example:** same angle $\phi$ for every token | $R(\phi)q$, $R(\phi)k$ | **none**, since $R(\phi)q\cdot R(\phi)k=q\cdot k$ | no position to depend on |

The last row shows that rotation alone does nothing. The information comes from **different positions getting different angles**.

---

### Exit Check (Unassisted Production)

Close the material above and answer on paper first.

> [!question] 1. Mechanism recall  
> Without a mask or position signal, why does shuffling the inputs only shuffle the outputs? Trace queries, keys, scores, weights and output.

> [!check]- Answer & Why  
> Each token carries its own $q,k,v$ with it, so these are reordered by $Z$. Scores become $ZSZ^\top$. Row-wise softmax keeps the same numbers in each row, giving $ZAZ^\top$. The output is $ZAZ^\top ZV=ZAV$ because $Z^\top Z=I$. No step reads a position number.

> [!question] 2. Discrimination  
> Which of these give each score information about the *key's* position?  
> (a) Rotate every $q$ and $k$ by 30°.  
> (b) Rotate $q$ by $p\theta$ and $k$ by $s\theta$.  
> (c) Rotate only $q$ by $p\theta$.  
> (d) Add a learned row $E_{pos}[p]$ to each token vector.

> [!check]- Answer & Why  
> **(b) and (d).**
>
> - (a) The common rotation cancels.
> - (b) The score depends on $p-s$.
> - (c) The score knows the query's position but nothing about the key's: two identical keys at different positions score the same.
> - (d) Identical tokens in different slots get different vectors, assuming the learned rows differ.

> [!question] 3. Novel transfer  
> The same word occurs at positions 0 and 1, so both have key $[3,1]$. A query $[2,1]$ sits at position 2, with $\theta=90^\circ$. Compute both scores (skip scaling). Which occurrence gets more weight, and by what factor? What happens without RoPE?

> [!check]- Answer & Why  
> For key 0 the gap is 2: $q\cdot R(-180^\circ)k = [2,1]\cdot[-3,-1]=-7$. For key 1 the gap is 1: $[2,1]\cdot[1,-3]=-1$.
>
> The occurrence at position 1 gets $e^{-1}/e^{-7}=e^{6}\approx 403$ times more weight. Softmax's shared denominator cancels in this ratio. Without RoPE both score 7 and get equal weight, even though they occupy different places.

> [!question] 4. Boundary  
> A model was trained on sequences of up to 512 tokens. You give it 600. What happens with (a) a learned table with 512 rows, and (b) RoPE?

> [!check]- Answer & Why  
> (a) Positions 512–599 have no rows, so the lookup fails unless the input is cut or the table is extended and trained. (b) The code can run because angles come from a formula. Running is not evidence of good quality: gaps beyond 511 never appeared in training. Measure it on held-out long inputs.

> [!question] 5. Spiral link: soft lookup and matrices  
> (a) In the "attention as soft lookup" view, why does listing the (key, value) entries in another order not change the result?  
> (b) Write the learned position lookup for $T$ positions as one matrix product and give the shapes.

> [!check]- Answer & Why  
> (a) The result is a weighted **sum** over entries, and addition ignores order. Position must therefore be inside the keys, queries or values, or control visibility.
>
> (b) $O\,E_{pos}$, where $O$ has shape $(T, T_{max})$ with one-hot rows and $E_{pos}$ has shape $(T_{max}, d)$. The result is $(T,d)$. The inner dimension $T_{max}$ matches, just as in token embedding lookup.

---

### Retention Anchors

**Primitives**

- Permutation: a reordering.
- Learned position: add row $E_{pos}[p]$.
- Rotation: turns a 2-D pair and preserves its length.
- RoPE: rotate $q$ by $p\theta_i$ and $k$ by $s\theta_i$, pair by pair.

**Causal edges**

- No position read → attention carries a shuffle straight through.
- Causal mask → visibility depends on index, but order among visible tokens stays unseen within one layer.
- Different rotations → the score becomes $q^\top R((s-p)\theta)k$ → it depends on the gap.
- Lengths beyond training → unfamiliar positions or gaps → possible quality loss.

**Refuted**

- ✗ "The tensor index tells attention the order." The math must read it through values or visibility.
- ✗ "RoPE adds a position vector to the embedding." It rotates queries and keys.
