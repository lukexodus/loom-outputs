## Scaled Causal Self-Attention

### Advance Organizer

**Goal.** By the end, you can write causal self-attention from a blank file and test that editing a future token leaves earlier outputs unchanged.

**When it applies.** Use it when the output at each position may depend only on that position and earlier ones. Next-token prediction is the main case. With inputs `the cat sat` and shifted targets `cat sat down`, the output at `cat` must predict `sat`. If it can look ahead at the input `sat`, it simply reads the answer.

**What you need first:**

- **Attention as soft lookup:** each token's query is compared with keys by dot product, softmax turns the scores into weights, and the output is a weighted average of values.
- **Batched matrix multiplication:** `@` multiplies the last two axes separately for each batch item, and `einsum` names the axes explicitly.
- **Variance:** the average squared distance from the mean. Its square root is the standard deviation.
- **Softmax and reductions:** `softmax(dim=-1)` works along the last axis, making each row positive with sum 1.

**Words used here:**

| Term | Meaning |
| --- | --- |
| **Self-attention** | Queries, keys and values all come from the same sequence |
| **Causal** | Output $i$ depends only on inputs at positions $\le i$ |
| **Mask** | A True/False grid saying who may look at whom |
| `B`, `T` | Number of sequences in the batch, number of tokens per sequence |
| `d_model` | Length of each token's input vector |
| `d_k`, `d_v` | Length of each query and key, length of each value |

Positions count from 0. We build in this order because each step needs the one before: **scores → scaling → mask → softmax → test**.

All printed results below were checked by running the code with PyTorch 2.5.1 on a CPU.

> [!question] Entry Prediction  
> Token 0 has scores $[0, 0, \ln 2]$ toward tokens 0, 1 and 2. A programmer applies softmax to all three, then sets the future weights to zero.
>
> 1. What weight does token 0 put on itself?
> 2. If only token 2 changes, so its score becomes $\ln 8$, does token 0's weight change?

> [!check]- Answer & Why
>
> 1. **0.25, not 1.** Softmax computes $e^{\text{score}}$, giving $[1,1,2]$, and divides by the total 4. Zeroing afterward leaves $[0.25, 0, 0]$.
> 2. **Yes, it drops to 0.1.** The total is now $1+1+8=10$. The future weights are hidden, but the future score is still in the denominator. Information leaked.

### Conceptual Why + Worked Example

#### Step 1: Build all the scores at once (the batched T×T score matrix)

The input `x` has shape `(B, T, d_model)`. Three affine layers without bias turn **each position separately** into a query, a key and a value.

We need every query compared with every key. One matrix product does it:

```python
scores = Q @ K.transpose(-2, -1)   # (B, T, d_k) @ (B, d_k, T) -> (B, T, T)
# same as: torch.einsum("bik,bjk->bij", Q, K)
```

`scores[b, i, j]` is the dot product of query `i` with key `j` in sequence `b`. **Rows are who is looking. Columns are who is being looked at.**

```mermaid
flowchart TD
    X["x : (B, T, d_model)"] --> Q["Q : (B, T, d_k)"]
    X --> K["K : (B, T, d_k)"]
    X --> V["V : (B, T, d_v)"]
    Q --> S["scores = Q K-transpose : (B, T, T)"]
    K --> S
    S --> D["divide by sqrt(d_k)"]
    D --> M["set future scores to -inf"]
    M --> W["softmax over keys, dim=-1 : (B, T, T)"]
    W --> O["weights @ V : (B, T, d_v)"]
    V --> O
```

> [!question] Checkpoint: shapes  
> `B=2, T=5, d_k=3`. What is the shape of `scores`? What does `scores[1, 4, 0]` mean, and is it allowed under causality?

> [!check]- Answer & Why  
> The shape is `(2, 5, 5)`, because `d_k` is summed away by the dot product. The entry is, in the second sequence, the query of token 4 against the key of token 0. It is allowed because token 0 comes before token 4.

#### Step 2: Scale by the square root of the key size

**Concrete case first.** Suppose every query and key entry is $+1$ or $-1$ by independent fair coin flips. With `d_k = 2`, the dot product is:

| Score | $-2$ | $0$ | $+2$ |
| --- | --- | --- | --- |
| Probability | 1/4 | 1/2 | 1/4 |

The mean is 0 and the variance is $\tfrac14(4) + \tfrac12(0) + \tfrac14(4) = 2$. The variance equals `d_k`.

**The general rule.** Assume all entries of $q$ and $k$ are independent, with mean 0 and variance 1. Each product $z_m = q_m k_m$ then also has mean 0 and variance 1. So:

$$
\operatorname{Var}\Big(\sum_m z_m\Big) = \sum_m \mathbb{E}[z_m^2] + \sum_{m \ne n} \mathbb{E}[z_m]\,\mathbb{E}[z_n] = d_k + 0
$$

The typical score size therefore grows like $\sqrt{d_k}$. Dividing a random quantity by $c$ divides its variance by $c^2$, so dividing by $\sqrt{d_k}$ brings the variance back to 1.

This is an assumption about the starting situation. Training is free to move queries and keys away from it.

#### Why large scores hurt: refuting "scaling is cosmetic"

Scaling keeps the *order* of the scores, but softmax is sensitive to their *size*:

| Scores | Weights | $p(1-p)$ for the top weight |
| --- | --- | --- |
| $[0,1,2]$ | $[0.090, 0.245, 0.665]$ | 0.223 |
| $[0,10,20]$ | $[0.000000002, 0.000045, 0.999955]$ | 0.000045 |

That last column is a slope. Since $\log p_i = s_i - \log\sum_m e^{s_m}$, the chain rule gives:

$$
\frac{\partial p_i}{\partial s_j} = p_i(\delta_{ij} - p_j)
$$

Here $\delta_{ij}$ is 1 when $i=j$ and 0 otherwise. When one weight is near 1 and the rest near 0, **every** such slope is near 0, so little gradient reaches the queries and keys.

Compare cross-entropy: its log cancels the $p_i$ factor, leaving $p - y$, which stays large when the model is confidently wrong. Attention takes no log after softmax, so nothing cancels.

#### Run it: does this happen with random vectors?

```python
import math, torch
torch.manual_seed(0)
for d in (4, 64, 1024):
    q = torch.randn(2000, 1, d)
    k = torch.randn(2000, 10, d)
    s = (q @ k.transpose(-2, -1)).squeeze(1)      # 2000 rows of 10 scores
    for name, z in (("raw", s), ("scaled", s / math.sqrt(d))):
        p = z.softmax(dim=-1)
        print(d, name, z.std().item(),
              p.max(dim=-1).values.mean().item(),
              (1 - (p**2).sum(dim=-1)).mean().item())
```

The last number, "responsiveness", is the sum of the slopes $p_i(1-p_i)$ across one row.

| `d_k` | Version | Score std | Average largest weight | Responsiveness |
| --- | --- | --- | --- | --- |
| 4 | raw | 2.03 | 0.495 | 0.639 |
| 4 | scaled | 1.02 | 0.306 | 0.808 |
| 64 | raw | 7.93 | 0.867 | 0.190 |
| 64 | scaled | 0.99 | 0.317 | 0.808 |
| 1024 | raw | 31.94 | 0.962 | 0.054 |
| 1024 | scaled | 1.00 | 0.320 | 0.805 |

Without scaling, a larger `d_k` pushes attention toward picking a single key. With scaling, the behavior stays about the same across sizes.

> [!question] Checkpoint: scaling  
> Under the same assumptions with `d_k = 256`, what is the standard deviation of a raw score? Why not divide by 256?

> [!check]- Answer & Why  
> It is $\sqrt{256}=16$. Dividing by 16 gives standard deviation 1. Dividing by 256 gives $1/16$, which squeezes all scores close together and makes the weights nearly equal.

#### Step 3: Apply the causal mask before softmax

For `T = 3`, the mask of allowed pairs is **lower-triangular**:

| Looking token ↓ / looked-at → | 0 | 1 | 2 |
| --- | --- | --- | --- |
| **0** | ✅ | ❌ | ❌ |
| **1** | ✅ | ✅ | ❌ |
| **2** | ✅ | ✅ | ✅ |

The diagonal is allowed: token `i` may see itself, since its target is token `i+1`.

We set forbidden **scores** to $-\infty$. Because $e^{-\infty}=0$, a forbidden key adds nothing to the numerator **or the denominator**.

#### Worked example by hand

Take `d_k = 4`, so we divide by 2. These numbers are chosen so that the fractions come out exactly.

```python
K = torch.tensor([[1.,0,0,0], [0,1,0,0], [0,0,1,0]])
Q = 2 * torch.tensor([[1.,1,2,1], [1,3,4,1], [2,1,1,1]]).log()   # log(1) = 0
V = torch.tensor([[8.,0], [0,8], [4,4]])

S = Q @ K.T / math.sqrt(4)                        # one sequence, so no batch axis
allowed = torch.ones(3, 3, dtype=torch.bool).tril()
W = S.masked_fill(~allowed, -math.inf).softmax(dim=-1)
print(W @ V)                                      # [[8,0], [2,6], [5,3]]
```

| Row | $e^{S}$ | After mask | Weights | Output, and why |
| --- | --- | --- | --- | --- |
| 0 | [1, 1, 2] | [1, 0, 0] | [1, 0, 0] | [8, 0]: only itself is visible |
| 1 | [1, 3, 4] | [1, 3, 0] | [¼, ¾, 0] | [2, 6]: divide by 4, not 8 |
| 2 | [2, 1, 1] | [2, 1, 1] | [½, ¼, ¼] | [5, 3]: everything is past or present |

#### Misconception: "zeroing after softmax is the same thing"

| Row | Mask before softmax | Zero after softmax | Sum of zeroed row |
| --- | --- | --- | --- |
| 0 | [8, 0] | [2, 0] | 0.25 |
| 1 | [2, 6] | [1, 3] | 0.5 |
| 2 | [5, 3] | [5, 3] | 1.0 |

The rows no longer sum to 1, and the missing amount depends on future scores.

If you zero **and then divide each row by its new sum**, the result is mathematically equal to the $-\infty$ method, because the full denominator cancels. It can still fail in floating point. For scores `[0, 200]` with the second one forbidden, the first probability underflows to 0 in `float32`, giving $0/0$ = `nan`. The $-\infty$ method returns `[1, 0]`.

#### The complete module and its test

**Why is it causal?** Output $i$ is $\sum_{j \le i} w_{ij} v_j$, and each $w_{ij}$ uses only $q_i$ and keys $k_m$ with $m \le i$. Each of those vectors was computed from its own position alone. No future input appears anywhere.

```python
import math, torch
from torch import nn

class CausalSelfAttention(nn.Module):
    def __init__(self, d_model, d_k):
        super().__init__()
        self.q = nn.Linear(d_model, d_k, bias=False)
        self.k = nn.Linear(d_model, d_k, bias=False)
        self.v = nn.Linear(d_model, d_k, bias=False)    # here d_v = d_k

    def forward(self, x):                               # (B, T, d_model)
        Q, K, V = self.q(x), self.k(x), self.v(x)       # each (B, T, d_k)
        scores = Q @ K.transpose(-2, -1) / math.sqrt(K.size(-1))   # (B, T, T)
        T = x.size(1)
        allowed = torch.ones(T, T, dtype=torch.bool, device=x.device).tril()
        scores = scores.masked_fill(~allowed, float("-inf"))  # (T,T) broadcasts over B
        weights = scores.softmax(dim=-1)                # each row sums to 1
        return weights @ V                              # (B, T, d_k)

def assert_causal(layer, d_model, B=2, T=6, t=3):
    layer.eval()                                        # no random dropout
    x = torch.randn(B, T, d_model)
    x_edit = x.clone()
    x_edit[:, t:] = torch.randn(B, T - t, d_model)      # change only the future
    with torch.no_grad():
        y, y_edit = layer(x), layer(x_edit)
    assert torch.allclose(y[:, :t], y_edit[:, :t], rtol=0, atol=1e-6), "future leaked"
    assert not torch.allclose(y[:, t:], y_edit[:, t:]), "edit changed nothing"

torch.manual_seed(0)
assert_causal(CausalSelfAttention(8, 4), d_model=8)     # passes silently
```

The second assert matters. A layer that always returns zeros passes the first one.

### Faded Example

> [!question] Part A: by hand  
> After scaling, row 1 of a 3-token score matrix is $[\ln 3,\ 0,\ \ln 6]$. The values are `V = [[4,0], [0,8], [100,100]]`. Find the weights and output for token 1.

> [!check]- Answer & Why  
> Exponentiate to get $[3,1,6]$. Token 2 is in the future, so it leaves $[3,1,0]$. Divide by 4 to get $[0.75, 0.25, 0]$. The output is $0.75[4,0]+0.25[0,8] = [3,2]$. If anything near 100 appears in your answer, the future leaked.

> [!question] Part B: fill the six blanks
>
> 
>
```python
def causal_attention(Q, K, V):       # (B,T,d_k), (B,T,d_k), (B,T,d_v)
    B, T, d_k = Q.shape
    scores = torch.einsum(____, Q, K)                  # (1) want (B,T,T)
    scores = scores / ____                             # (2)
    future = torch.triu(torch.ones(T, T, dtype=torch.bool,
                        device=Q.device), diagonal=____)   # (3)
    scores = scores.masked_fill(____, float("-inf"))   # (4)
    weights = scores.softmax(dim=____)                 # (5)
    return torch.einsum(____, weights, V)              # (6) want (B,T,d_v)
```

> [!check]- Answer & Why
>
> 1. `"bik,bjk->bij"`: `k` is shared and dropped, so it is summed. `i` indexes queries and `j` indexes keys.
> 2. `math.sqrt(d_k)`: this restores unit variance under the assumptions above.
> 3. `1`: `triu` with `diagonal=1` marks entries **strictly above** the diagonal, which are the future.
> 4. `future`: here True already means forbidden, so there is no `~`.
> 5. `-1`: normalize across keys, within each query's row.
> 6. `"bij,bjd->bid"`: sum over source positions `j`, keeping the value features `d`.

### Boundary Conditions & Failure Modes

#### When not to use a causal mask

Suppose you label the meaning of `bank` in `the bank of the river`, and the whole sentence is available. The clue `river` comes **later**. A causal output at `bank` cannot use it. For such tasks, remove the causal mask and keep the scaling.

#### Bugs and what you will see

| Mistake | What happens |
| --- | --- |
| `tril(-1)` (diagonal blocked) | Row 0 has no allowed key, so it becomes `nan` |
| `tril(1)` | Each token except the last sees one future token |
| `softmax(dim=-2)` | Columns are normalized over later queries, so the future leaks |
| Dropout left in training mode | The test can fail falsely, since two calls drop different entries |
| Batch normalization across the sequence before attention | Leaks in training mode, even with a correct mask |

The last row deserves care. Training-mode batch normalization computes its statistics over all batch items **and positions**, mixing future into past. `assert_causal` calls `eval()`, so it **misses this leak**. A test certifies only the mode and the code path it ran.

#### Cost

The score matrix holds `B × T × T` numbers. For `B=8`, `T=4096` in `float32`, that is $8 \times 4096^2 \times 4$ bytes = **512 MiB** for one such tensor. Doubling `T` multiplies it by four.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: blank file  
> Without looking back, write `CausalSelfAttention(d_model, d_k)` and a test showing that editing tokens `t` onward leaves outputs before `t` unchanged. Your test must also reject a layer that always returns zeros. Then run it with `tril(1)` in place of `tril()` and confirm that it fails.

> [!check]- Answer & Why  
> Compare with the complete module above. Check these points:
>
> - **Transpose** only the last two axes of `K`, so the batch axis stays put.
> - **Scale** by $\sqrt{d_k}$, the key size, not by `T` or `d_model`.
> - **Mask** with $-\infty$ before softmax.
> - **Softmax** over `dim=-1`.
> - **Test** both halves: the past stays the same and the edited part changes.
>
> With `tril(1)`, output `t-1` can see token `t`, so the first assert fails.

> [!question] Problem 2: transfer to a new mask  
> A new rule: split 6 tokens into chunks of 2. A token may see all tokens in **its own chunk and earlier chunks**.
>
> 1. Write the `allowed` mask.
> 2. If token 2 is edited, which outputs can change? What if token 1 is edited?

> [!check]- Answer & Why
>
> 
>
```python
i = torch.arange(6); c = 2
allowed = (i[None, :] // c) <= (i[:, None] // c)    # key chunk <= query chunk
```
>
> Broadcasting a row of positions against a column builds the `(6, 6)` grid.
>
> Editing token 2 can change outputs **2 to 5**. Editing token 1 can change outputs **0 to 5**, including output 0, because tokens 0 and 1 share a chunk. This mask is not causal in the strict token sense. The correct guarantee is that an edit at `t` leaves outputs before the **start of `t`'s chunk** unchanged.

> [!question] Problem 3: prove it with autograd  
> Without editing any input, how could gradients show that output `i` ignores the future?

> [!check]- Answer & Why
>
> 
>
```python
m = CausalSelfAttention(8, 4)
x = torch.randn(2, 6, 8, requires_grad=True)
for i in range(6):
    g, = torch.autograd.grad(m(x)[:, i].sum(), x)
    assert torch.count_nonzero(g[:, i+1:]) == 0      # future: no influence
    assert torch.count_nonzero(g[:, :i+1]) > 0       # past/present: influence
```
>
> The gradient has the same shape as `x`. Zero entries at later positions mean that nudging them does not change this output to first order, at this input. Like the edit test, it checks sampled inputs. The argument from the formula is what covers all of them.

### Retention Anchors

**Decision triggers**

- "May this position use later information?" If **no**, use a causal mask. If **yes**, do not.
- "I built or changed an attention layer." Run the future-edit test.

**Invariants**

- `scores` is `(B, T, T)`: rows are queries, columns are keys.
- Divide by $\sqrt{d_k}$, then mask, then softmax over `dim=-1`.
- Every row of weights sums to 1, and every weight above the diagonal is 0.
- Output `i` depends only on inputs `0` through `i`, provided no other step mixes positions.

**Error traps**

- Zeroing after softmax hides future weights but keeps future scores in the denominator.
- Scaling keeps the ranking of scores but changes both the weights and the gradients.
- A passing test in `eval()` mode says nothing about leaks that occur only in training mode.
