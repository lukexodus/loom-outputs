## Multi-Head Attention

### Advance Organizer

**Goal:** turn one causal self-attention calculation into several that run side by side, implement it with tensor reshapes, and prove it correct against a plain loop.

**Two refreshers:**

- **Scaled causal self-attention (ch06.it05):** each token's query is dot-multiplied with the keys of itself and earlier tokens, the scores are divided by $\sqrt{\text{key size}}$ and passed through softmax, and the weights average the values.
- **Strides, views, and copies (ch01.it04):** a stride says how many storage slots to jump to move one step along an axis, so `transpose` can swap strides without moving data, while `view` only works if the new shape fits the existing layout.

**When to use this:** you have a tensor of shape `(B, T, C)` (batch, tokens, numbers per token), and you want each token to gather information from earlier tokens in several different ways at once.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Head split and merge** | A **head** is one independent copy of the attention calculation. Splitting cuts `C` numbers into `h` groups of `d = C / h`. Merging places the groups side by side again. |
| **Per-head subspace** | Each head's own short list of `d` numbers, computed from the token's full `C` numbers, in which it compares tokens. |
| **Output projection** | One last weight matrix, `W_o`, that combines the numbers from all heads. ("Projection" here means multiplying by a weight matrix.) |

> [!question] Entry Prediction  
> A layer has width `C = 8`. You change it from `h = 2` heads to `h = 4` heads. Write down your guesses:
>
> 1. How many of the `T` tokens does each head read?
> 2. Does the number of weights go up, down, or stay the same?
> 3. After attention you have shape `(B, h, T, d)`. You call `.contiguous().view(B, T, C)` directly. Do you get an error?

> [!check]- Answer & Why
>
> 1. **All of them** (subject to the causal mask). The split cuts the number axis, not the token axis.
> 2. **Stays the same.** The four matrices are each `C × C`. More heads means each head gets a thinner slice.
> 3. **No error, but wrong numbers.** `view` checks that the element counts match and that the layout allows the reshape. It does not know which axis means "token".

### Conceptual Why + Worked Example

#### Why several heads?

One attention head produces **one** set of weights per token. If a token needs to look mostly at the previous token for one purpose and mostly at the first token for another, a single set of weights has to blend the two. With `h` heads, each token gets `h` separate sets of weights.

```mermaid
flowchart TD
    X["x : (B,T,C)"] --> Q["q = x W_q : (B,T,C)"]
    X --> K["k = x W_k : (B,T,C)"]
    X --> V["v = x W_v : (B,T,C)"]
    Q --> QS["split : (B,h,T,d)"]
    K --> KS["split : (B,h,T,d)"]
    V --> VS["split : (B,h,T,d)"]
    QS --> S["weights : (B,h,T,T)"]
    KS --> S
    S --> Z["weights times v : (B,h,T,d)"]
    VS --> Z
    Z --> M["merge : (B,T,C)"]
    M --> O["output = merged W_o : (B,T,C)"]
```

The `h` axis sits next to `B`, so batched matrix multiplication treats each head like an extra batch item. Heads never read each other until `W_o`.

#### Step 1: Split, traced with labeled numbers

Take `B=1, T=3, C=4, h=2`, so `d=2`. Let each number be `10 × token + position`, so you can see where it goes:

```
q, shape (1,3,4)          strides (12, 4, 1)
  token 0: [ 0,  1,  2,  3]
  token 1: [10, 11, 12, 13]
  token 2: [20, 21, 22, 23]
```

**`q.view(B, T, h, d)`** cuts each token's row into two pairs. Strides become `(12, 4, 2, 1)`.

**`.transpose(1, 2)`** moves the head axis in front of the token axis. Shape `(1,2,3,2)`, strides `(12, 2, 4, 1)`, no data copied:

```
head 0: [[ 0, 1], [10,11], [20,21]]   <- all three tokens
head 1: [[ 2, 3], [12,13], [22,23]]   <- all three tokens
```

**The trap:** `q.view(B, h, T, d)` gives the same shape in one step, but reads storage in the wrong order:

```
head 0: [[ 0, 1], [ 2, 3], [10,11]]
head 1: [[12,13], [20,21], [22,23]]   <- position 0 holds token 1
```

Rows no longer mean tokens, so the causal mask no longer protects the future. Always **view, then transpose**.

#### Step 2: Attend inside each head

Now use hand-picked `q`, `k`, `v` (the results after `W_q`, `W_k`, `W_v`), already split:

| Token | Head 0: q, k, v | Head 1: q, k, v |
| --- | --- | --- |
| 0 | `[0,0]`, `[1,0]`, `[3,0]` | `[100,0]`, `[1,0]`, `[1,2]` |
| 1 | `[0,0]`, `[0,1]`, `[6,3]` | `[100,0]`, `[0,1]`, `[5,7]` |
| 2 | `[0,0]`, `[1,1]`, `[0,6]` | `[0,100]`, `[0,0]`, `[9,4]` |

**Head 0:** every query is zero, so every allowed score is zero, and softmax gives equal weights. It computes a running average.

**Head 1:** a matching query and key give a score of $100/\sqrt{2} \approx 70.7$. A non-match gives 0. Softmax is then 1 on the match and about 0 elsewhere. It performs a lookup.

| Token | Head 0 weights | Head 0 output | Head 1 weights | Head 1 output |
| --- | --- | --- | --- | --- |
| 0 | `[1, 0, 0]` | `[3, 0]` | `[1, 0, 0]` | `[1, 2]` |
| 1 | `[½, ½, 0]` | `[4.5, 1.5]` | `[1, 0, 0]` | `[1, 2]` |
| 2 | `[⅓, ⅓, ⅓]` | `[3, 3]` | `[0, 1, 0]` | `[5, 7]` |

Same three tokens, two different patterns of attention.

#### Step 3: Merge

Undo the split in reverse order. `transpose(1, 2)` gives `(B,T,h,d)`, then join the last two axes:

```
token 0: [3.0, 0.0,  1, 2]
token 1: [4.5, 1.5,  1, 2]
token 2: [3.0, 3.0,  5, 7]
          head 0     head 1
```

The attention result is a new tensor stored in `(B,h,T,d)` order. After transposing it, the storage order no longer matches the shape, so `view` raises an error until you call `.contiguous()` (which makes a correctly ordered copy). `.reshape` does the same in one call.

#### Step 4: Output projection

After merging, head 0's results sit only in slots 0–1 and head 1's only in slots 2–3. `W_o` lets each output number draw on any head. With the convention `y = merged @ W_o`:

$$
W_o = \begin{bmatrix} 1 & 0 & 0 & 0.5 \\ 0 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 0 \end{bmatrix}
$$

For token 2, `merged = [3, 3, 5, 7]`. Dot it with each column:

- Output 0: $3 + 5 = 8$ (uses both heads)
- Output 1: $3 - 7 = -4$ (uses both heads)
- Output 2: $5$
- Output 3: $0.5 \times 3 = 1.5$

Result: `[8, -4, 5, 1.5]`.

#### What "per-head subspace" really means

Head $i$ computes its queries with its own `C × d` block of `W_q`:

$$
q^{(i)} = x\,W_q^{(i)}, \qquad W_q^{(i)} \in \mathbb{R}^{C \times d}
$$

Putting the `h` blocks side by side gives the single `C × C` matrix `W_q`. So one big multiplication followed by a split equals `h` small multiplications. **Each head reads all `C` input numbers** and boils them down to its own `d` numbers. The split cuts the *result* of `W_q`, not the input `x`.

"Subspace" does not promise that heads learn different things. Training is free to make them redundant, and pruning studies (for example Michel et al., 2019) found that many trained heads could be removed with little loss.

#### Two misconceptions, refuted

**"Each head processes a different subset of tokens."** False. In the trace, both heads held three rows, one per token, and the weights have shape `(B,h,T,T)`: a full `T × T` table for every head.

**"Doubling heads at fixed width doubles attention parameters."** False. Since $h \times d = C$, doubling `h` halves `d`. Without bias terms:

$$
\text{parameters} = 4C^2
$$

| `C=8` | d | Weights per head in q, k, v | All heads | Plus `W_o` | Total |
| --- | --- | --- | --- | --- | --- |
| `h=1` | 8 | 3×8×8 = 192 | 192 | 64 | **256** |
| `h=2` | 4 | 3×8×4 = 96 | 192 | 64 | **256** |
| `h=4` | 2 | 3×8×2 = 48 | 192 | 64 | **256** |

What **does** grow with `h` is the temporary weights tensor, which holds $B \times h \times T \times T$ numbers.

#### The complete implementation and its proof

PyTorch detail: `nn.Linear` stores its weight as `(out, in)` and computes `x @ weight.T`. So in this code, head `i` owns a block of **rows** of `.weight`.

```python
import math, torch
import torch.nn as nn

def causal_attend(q, k, v):                      # (..., T, d)
    T, d = q.shape[-2], q.shape[-1]
    scores = q @ k.transpose(-2, -1) / math.sqrt(d)   # d, not C
    future = torch.triu(torch.ones(T, T, dtype=torch.bool, device=q.device), diagonal=1)
    weights = scores.masked_fill(future, float("-inf")).softmax(dim=-1)
    return weights @ v, weights

def split_heads(t, h):                           # (B,T,C) -> (B,h,T,d)
    B, T, C = t.shape
    return t.view(B, T, h, C // h).transpose(1, 2)

def merge_heads(t):                              # (B,h,T,d) -> (B,T,C)
    B, h, T, d = t.shape
    return t.transpose(1, 2).contiguous().view(B, T, h * d)

class MultiHeadAttention(nn.Module):
    def __init__(self, C, h, bias=False):
        super().__init__()
        if C % h != 0:                           # fail early, with a clear message
            raise ValueError(f"C={C} must be divisible by h={h}")
        self.h = h
        self.W_q = nn.Linear(C, C, bias=bias)
        self.W_k = nn.Linear(C, C, bias=bias)
        self.W_v = nn.Linear(C, C, bias=bias)
        self.W_o = nn.Linear(C, C, bias=bias)

    def forward(self, x):                        # (B,T,C)
        q = split_heads(self.W_q(x), self.h)     # (B,h,T,d)
        k = split_heads(self.W_k(x), self.h)
        v = split_heads(self.W_v(x), self.h)
        z, _ = causal_attend(q, k, v)            # (B,h,T,d)
        return self.W_o(merge_heads(z))          # (B,T,C)

def loop_reference(m, x):                        # slow, obvious, bias=False only
    d = x.shape[-1] // m.h
    results = []
    for i in range(m.h):
        rows = slice(i * d, (i + 1) * d)         # this head's block
        q = x @ m.W_q.weight[rows].T             # (B,T,d), reads all C inputs
        k = x @ m.W_k.weight[rows].T
        v = x @ m.W_v.weight[rows].T
        z, _ = causal_attend(q, k, v)
        results.append(z)
    return m.W_o(torch.cat(results, dim=-1))     # cat = place side by side

torch.manual_seed(0)
x = torch.randn(2, 5, 8, dtype=torch.float64)
for h in (1, 2, 4, 8):
    m = MultiHeadAttention(8, h).double()
    assert m(x).shape == x.shape
    assert torch.allclose(m(x), loop_reference(m, x))
    assert sum(p.numel() for p in m.parameters()) == 4 * 8 * 8

    x2 = x.clone()
    x2[:, -1] += 1.0                             # change only the last token
    assert torch.allclose(m(x)[:, :-1], m(x2)[:, :-1])   # earlier ones unchanged
print("all checks passed")
```

The loop is the specification: it is easy to read and hard to get wrong. The reshaped version must agree with it.

### Faded Example

Settings: `B=2, T=5, C=12, h=3`. Fill blanks (a) to (g) before opening the key.

```python
d = ____                                             # (a)
q = self.W_q(x).view(2, 5, ____, ____).____          # (b) resulting shape: ____
# k and v are split the same way
scores = q @ k.____ / math.sqrt(____)                # (c) resulting shape: ____
# mask and softmax give `weights`
z = weights @ v                                      # (d) shape: ____
merged = z.____.____.view(2, 5, ____)                # (e)
y = self.W_o(merged)                                 # (f) shape: ____  weights in W_o: ____
```

> [!question] Faded step (g)  
> Suppose for batch 0, token 4, the heads produced `z[0,0,4] = [1,1,0,0]`, `z[0,1,4] = [2,2,0,0]`, and `z[0,2,4] = [3,3,0,0]`. What is `merged[0,4]`?

> [!check]- Answer & Why
>
> - **(a)** `d = 4`, because 12 numbers are shared by 3 heads.
> - **(b)** `.view(2, 5, 3, 4).transpose(1, 2)`, giving `(2,3,5,4)`. View cuts the number axis first, then transpose moves heads next to the batch axis.
> - **(c)** `k.transpose(-2, -1)` and `math.sqrt(4)`, giving `(2,3,5,5)`. The dot product adds `d` terms, not `C`, so the scale uses `d`.
> - **(d)** `(2,3,5,4)`.
> - **(e)** `z.transpose(1, 2).contiguous().view(2, 5, 12)`. Heads must be adjacent to `d` before the two can be joined.
> - **(f)** `(2,5,12)`, with `12 × 12 = 144` weights.
> - **(g)** `[1,1,0,0, 2,2,0,0, 3,3,0,0]`. Merging places heads in order. It does not add or average them.

### Boundary Conditions & Failure Modes

**Divisibility.** The standard design needs `C % h == 0`. With `C=10, h=4`, `d` would be 2.5. PyTorch's `nn.MultiheadAttention(10, 4)` rejects this with an error.

**Non-standard head size.** Some designs choose `d` independently, so `h × d` need not equal `C`. Then `W_q`, `W_k`, `W_v` map `C → h·d`, `W_o` maps `h·d → C`, and the count is $4Chd$. Here doubling `h` at fixed `d` **does** double the parameters. The refutation above depends on fixed width with `d = C/h`.

**Extremes.**

- `h = 1` is ordinary single-head attention followed by `W_o`.
- `h = C` gives `d = 1`. Each score is one number times one number. All queries with a positive value then rank the allowed keys identically, so each head can express very little.

**Identical heads stay identical.** If two heads start with the same weights in all four matrices (their `W_q`, `W_k`, `W_v` blocks and their `W_o` inputs), they receive the same gradients. Random initialization breaks this symmetry.

**Silent reshape bugs.** All three of these run and return the right shape:

| Bug | Last-token causality test | Loop comparison |
| --- | --- | --- |
| Split with `view(B,h,T,d)` only | fails | fails |
| Merge without `transpose` | fails | fails |
| **Both mistakes together** | **passes** | fails |

The two mistakes partly undo each other in position order, so no future information leaks, but every "head" works on mixed-up fragments. **A causality test alone is not enough.**

**Library default.** `nn.MultiheadAttention` expects `(T,B,C)` unless you pass `batch_first=True`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Write it from a blank file  
> Implement `multi_head(x, W_q, W_k, W_v, W_o, h)`. The four weights are raw `(C,C)` tensors with the math convention `q = x @ W_q`. Apply causal masking and no bias. Then write a one-head-at-a-time version and assert that the two agree for `C=12, h=3`. Before you start, decide whether head `i` owns rows or columns of `W_q`.

> [!check]- Answer & Why  
> Head `i` owns **columns** here. In `x @ W_q`, each column of `W_q` produces one output number. This is the transpose of how `nn.Linear` stores weights.
>
> 
>
```python
import math, torch

def attend(q, k, v):
    T, d = q.shape[-2:]
    scores = q @ k.transpose(-2, -1) / math.sqrt(d)
    future = torch.triu(torch.ones(T, T, dtype=torch.bool, device=q.device), diagonal=1)
    return scores.masked_fill(future, float("-inf")).softmax(-1) @ v

def multi_head(x, W_q, W_k, W_v, W_o, h):
    B, T, C = x.shape
    assert C % h == 0
    split = lambda t: t.view(B, T, h, C // h).transpose(1, 2)
    z = attend(split(x @ W_q), split(x @ W_k), split(x @ W_v))
    return z.transpose(1, 2).reshape(B, T, C) @ W_o

def looped(x, W_q, W_k, W_v, W_o, h):
    d = x.shape[-1] // h
    out = []
    for i in range(h):
        cols = slice(i * d, (i + 1) * d)
        out.append(attend(x @ W_q[:, cols], x @ W_k[:, cols], x @ W_v[:, cols]))
    return torch.cat(out, dim=-1) @ W_o

torch.manual_seed(1)
x = torch.randn(2, 5, 12, dtype=torch.float64)
Ws = [torch.randn(12, 12, dtype=torch.float64) for _ in range(4)]
assert torch.allclose(multi_head(x, *Ws, 3), looped(x, *Ws, 3))
```

> [!question] Problem 2: Predict before computing  
> `C = 768`, `h = 12`, with bias terms in all four layers.
>
> 1. How many parameters are there?
> 2. What changes if `h = 16`? What if `h = 10`?
> 3. For `B=8, T=1024`, stored as `float32`, how much memory does one weights tensor take at `h = 12` and at `h = 16`?

> [!check]- Answer & Why
>
> 1. $4 \times (768^2 + 768) = 2{,}362{,}368$. Each of the four layers has a `C × C` weight and a length-`C` bias.
> 2. `h=16` gives `d=48` and the **same** parameter count. `h=10` is invalid in the standard design because 768 is not divisible by 10.
> 3. At `h=12`: $8 \times 12 \times 1024 \times 1024 \times 4$ bytes $= 384$ MiB (1 MiB is $1024^2$ bytes). At `h=16`: 512 MiB. This tensor grows with `h` even though the parameters do not.

> [!question] Problem 3: Transfer to a new design  
> A model has `C = 512`, `h = 8`, and an independently chosen head size `d = 96`, with no bias.
>
> 1. Give the input and output widths of `W_q` and `W_o`, and the total parameter count.
> 2. What shape does the merge produce, and what is the score scale?
> 3. Does going to `h = 16` with the same `d` double the parameters?

> [!check]- Answer & Why
>
> 1. `W_q` maps `512 → 768` (as do `W_k` and `W_v`). `W_o` maps `768 → 512`. Total: $4 \times 512 \times 768 = 1{,}572{,}864$. The standard design would have $4 \times 512^2 = 1{,}048{,}576$.
> 2. The merge gives `(B,T,768)`, which is `h*d`, not `C`, and `W_o` returns it to 512. Scores are divided by $\sqrt{96}$. Code that writes `view(B,T,C)` in the merge would fail here.
> 3. **Yes**, to 3,145,728. Each new head adds its own `d`-wide blocks instead of making the others thinner.

### Retention Anchors

**Decision triggers**

- Splitting heads: **view** to `(B,T,h,d)`, then **transpose** to `(B,h,T,d)`.
- Merging heads: **transpose** to `(B,T,h,d)`, then **reshape** to `(B,T,h·d)`.
- Writing any vectorized attention: compare it with a per-head loop.

**Invariants**

- The split divides numbers per token. Every head sees every token.
- Weights have shape `(B,h,T,T)` and each row sums to 1.
- Scores are scaled by $\sqrt{d}$, the head size.
- At fixed width with `d = C/h`, the parameter count does not depend on `h`.

**Common error traps**

- A correct output shape proves very little about a reshape.
- `view(B,h,T,d)` straight from `(B,T,C)` scrambles tokens.
- `nn.Linear` gives head `i` rows of `.weight`. The `x @ W` convention gives it columns.
- A passing causality test does not show that the heads are built correctly.
