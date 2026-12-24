## KV-Cache: Incremental Attention

### Advance Organizer

**Goal.** You will make text generation reuse its earlier work, trace the tensor shapes token by token, and check that the faster path gives the same logits (the raw next-token scores) as the slow one.

**What you need from earlier units:**

- **Decoding:** a generation loop takes the logits at the last position, picks a token, appends it, and repeats.
- **Multi-head attention:** each head compares a **query** (what this position is looking for) with **keys** (what each position offers for matching), then takes a weighted average of **values** (the content passed along).
- **Order:** the model learns where a token sits from position information, such as a learned positional embedding or a rotary position embedding (RoPE).

**When this procedure applies:** you are generating one token after another with a causal Transformer (each position sees only itself and earlier positions), and the earlier tokens and the weights stay fixed.

**Symbols used throughout:**

| Symbol | Meaning |
| --- | --- |
| $B$ | batch size: how many sequences run together |
| $H$ | number of attention heads |
| $d_k$ | length of each head's query, key and value vectors |
| $T_\text{past}$ | number of tokens already processed and stored |
| $T_\text{new}$ | number of tokens fed in this call |

> [!question] Entry Prediction  
> Your sequence is 6 tokens long, and you call `model(ids)` on all of it to pick token 7.
>
> 1. For how many of those 6 tokens has the model computed the keys before?
> 2. A shortcut: call `model(ids[:, -1:])`, feeding only the newest token. Does it crash? Is the result right?

> [!check]- Answer & Why
>
> 1. **Five.** Tokens 1 to 5 went through the model in an earlier call. Only token 6 is new.
> 2. **It runs, but the result is wrong.** Attention can only look at the keys it is given. With one token, the only key is its own, so it gets weight 1 and all history is lost. The token is also labeled as position 0.
>
> So we cannot simply drop the old tokens. We must keep *what attention needs from them*.

---

### Conceptual Why + Worked Example

#### Step 1: Find the repeated work

With 4 tokens, the causal mask allows these comparisons (✓ means allowed):

| query ↓ / key → | $k_1$ | $k_2$ | $k_3$ | $k_4$ | Is this row new? |
| --- | --- | --- | --- | --- | --- |
| $q_1$ | ✓ | ✗ | ✗ | ✗ | no, computed earlier |
| $q_2$ | ✓ | ✓ | ✗ | ✗ | no, computed earlier |
| $q_3$ | ✓ | ✓ | ✓ | ✗ | no, computed earlier |
| $q_4$ | ✓ | ✓ | ✓ | ✓ | **yes, the only row we need** |

Rows 1 to 3 cannot have changed, because none of them can see token 4. Computing them again is **redundant recomputation**: doing work whose result you already had.

Count the keys computed in one layer, starting from a 3-token prompt and making 3 new tokens:

| Call | Without reuse | With reuse |
| --- | --- | --- |
| 1 | 3 | 3 |
| 2 | 4 | 1 |
| 3 | 5 | 1 |
| **Total** | **12** | **5** |

#### Step 2: Decide what to keep (by hand)

Take one head with $d_k = 4$. Three tokens are already processed, and we saved their keys and values. Token 4 arrives.

| Token | Key | Value | Source |
| --- | --- | --- | --- |
| 1 | $[0,1,0,0]$ | $[6,0,0,0]$ | saved |
| 2 | $[1,0,0,0]$ | $[0,3,0,0]$ | saved |
| 3 | $[0,0,1,0]$ | $[0,0,6,0]$ | saved |
| 4 | $[0,0,0,1]$ | $[0,0,0,3]$ | **computed now** |

Token 4's query is $q_4 = [1.386,\,0,\,0,\,1.386]$.

**Append.** Add $k_4$ and $v_4$ as new rows. $K$ and $V$ go from shape $(3,4)$ to $(4,4)$. We append first so that token 4 can attend to itself.

**Score.** Compare the one query with all four keys, and divide by $\sqrt{d_k}=2$:

$$
\frac{q_4 K^\top}{2} = [0,\; 0.693,\; 0,\; 0.693] \qquad \text{shape } (1,4)
$$

**Weight.** Since $0.693 \approx \ln 2$, exponentiating gives $[1,2,1,2]$. Divide by the sum, 6:

$$
\text{weights} = [\tfrac16,\; \tfrac13,\; \tfrac16,\; \tfrac13]
$$

**Mix.** Take the weighted sum of the four value rows:

$$
\tfrac16[6,0,0,0]+\tfrac13[0,3,0,0]+\tfrac16[0,0,6,0]+\tfrac13[0,0,0,3] = [1,1,1,1]
$$

We never needed $q_1, q_2, q_3$. The stored keys and values are the **KV-cache**.

#### A tempting wrong idea: "the cache stores old weights or logits"

| Item | Cached? | Why |
| --- | --- | --- |
| Keys | **Yes** | every future query is compared with them |
| Values | **Yes** | every future output averages over them |
| Old queries | No | they only produce old output rows |
| Old attention weights | No | they belong to old queries; the new row depends on the new query |
| Old logits | No | they were for earlier token choices, already made |

#### Step 3: Each layer keeps its own cache

A model stacks several attention layers. Each has its own weights and receives different input vectors, so each produces **different keys and values**. We therefore store one $(K, V)$ pair **per layer**, each of shape $(B, H, T_\text{past}, d_k)$.

Why do old entries stay correct in deeper layers too? In layer 1, token 3's output is built only from tokens 1 to 3. That output is the input to layer 2, so token 3's layer-2 key also ignores token 4. The same argument repeats up the stack. The feed-forward network and layer normalization work on one position at a time, so they do not break it.

```mermaid
flowchart TD
    T["New token ID: (B, 1)"] --> E["Embed it at position T_past: (B, 1, d_model)"]
    E --> A1["Layer 1: make q, k, v for the new token only"]
    C1["Layer 1 cache K, V: (B, H, T_past, d_k)"] --> M1["Append k, v, then attend: scores (B, H, 1, T_past+1)"]
    A1 --> M1
    M1 --> N1["Save layer 1 cache, now length T_past+1"]
    M1 --> A2["Rest of block 1, then layer 2 makes its own q, k, v"]
    C2["Layer 2 cache"] --> M2["Append, then attend"]
    A2 --> M2
    M2 --> N2["Save layer 2 cache"]
    M2 --> L["Rest of block 2, final norm, output head: logits (B, 1, vocab)"]
```

#### Step 4: Two phases, prefill and decode

- **Prefill** is the first call. It processes the whole prompt at once and fills the empty cache.
- **Decode** is every later call. It processes one new token using the cache. (Here "decode" names this phase, not the rule for picking a token.)

With $B=1$, $H=4$, $d_k=8$, a vocabulary of 50 and a 3-token prompt:

| Call | Phase | $T_\text{past}$ | $T_\text{new}$ | $q$ | $K$ and $V$ after appending | Scores | Logits |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | prefill | 0 | 3 | (1,4,3,8) | (1,4,3,8) | (1,4,3,3) | (1,3,50) |
| 2 | decode | 3 | 1 | (1,4,1,8) | (1,4,4,8) | (1,4,1,4) | (1,4 → see note) |
| 3 | decode | 4 | 1 | (1,4,1,8) | (1,4,5,8) | (1,4,1,5) | (1,1,50) |

*Note on call 2:* its logits have shape $(1,1,50)$, like call 3. The second axis counts the tokens fed in ($T_\text{new}=1$), not the total sequence length.

#### Step 5: Position offset

In a decode call, the new token is the only one in the input, but it is **not** at position 0. Its position must start where the cache ends. This shift is the **position offset**:

$$
\text{positions} = T_\text{past},\; T_\text{past}+1,\; \dots,\; T_\text{past}+T_\text{new}-1
$$

- **Learned positional embeddings:** look up these indices.
- **RoPE:** rotate the new queries and keys by the angles for these positions. Cache the keys after rotation, and do not rotate them again.

#### Step 6: The complete implementation

The mask needs the same care. Query row $i$ of this call sits at position $T_\text{past}+i$, so it may see key column $j$ only if $j \le T_\text{past}+i$. In PyTorch that is `tril(diagonal=T_past)`. For $T_\text{past}=3$ and $T_\text{new}=2$:

```text
key column:     0 1 2 3 4
new query 0:    1 1 1 1 0
new query 1:    1 1 1 1 1
```

```python
import math
import torch
import torch.nn as nn

class CachedSelfAttention(nn.Module):
    def __init__(self, d_model, n_heads):
        super().__init__()
        assert d_model % n_heads == 0
        self.n_heads, self.d_k = n_heads, d_model // n_heads
        self.qkv = nn.Linear(d_model, 3 * d_model)
        self.out = nn.Linear(d_model, d_model)

    def forward(self, x, cache=None):
        B, T_new, C = x.shape                      # x holds NEW tokens only
        q, k, v = self.qkv(x).chunk(3, dim=-1)     # split into three equal parts
        # split heads: (B, H, T_new, d_k)
        q = q.view(B, T_new, self.n_heads, self.d_k).transpose(1, 2)
        k = k.view(B, T_new, self.n_heads, self.d_k).transpose(1, 2)
        v = v.view(B, T_new, self.n_heads, self.d_k).transpose(1, 2)

        T_past = 0
        if cache is not None:
            past_k, past_v = cache
            T_past = past_k.shape[2]               # axis 2 is time
            k = torch.cat([past_k, k], dim=2)      # old rows first, then new
            v = torch.cat([past_v, v], dim=2)
        T_total = T_past + T_new

        scores = q @ k.transpose(-2, -1) / math.sqrt(self.d_k)  # (B,H,T_new,T_total)
        allowed = torch.ones(T_new, T_total, dtype=torch.bool,
                             device=x.device).tril(diagonal=T_past)
        scores = scores.masked_fill(~allowed, float("-inf"))    # weight becomes 0
        y = scores.softmax(dim=-1) @ v             # (B, H, T_new, d_k)
        y = y.transpose(1, 2).reshape(B, T_new, C) # merge heads
        return self.out(y), (k, v)                 # hand back the longer cache

class Block(nn.Module):
    def __init__(self, d_model, n_heads):
        super().__init__()
        self.ln1 = nn.LayerNorm(d_model)
        self.attn = CachedSelfAttention(d_model, n_heads)
        self.ln2 = nn.LayerNorm(d_model)
        self.mlp = nn.Sequential(nn.Linear(d_model, 4 * d_model), nn.ReLU(),
                                 nn.Linear(4 * d_model, d_model))

    def forward(self, x, cache=None):
        a, new_cache = self.attn(self.ln1(x), cache)   # pre-norm, then residual add
        x = x + a
        x = x + self.mlp(self.ln2(x))                  # one position at a time
        return x, new_cache

class TinyLM(nn.Module):
    def __init__(self, vocab=50, block_size=32, d_model=32, n_heads=4, n_layers=2):
        super().__init__()
        self.block_size = block_size                   # longest allowed sequence
        self.tok = nn.Embedding(vocab, d_model)
        self.pos = nn.Embedding(block_size, d_model)
        self.blocks = nn.ModuleList(
            [Block(d_model, n_heads) for _ in range(n_layers)])
        self.ln_f = nn.LayerNorm(d_model)
        self.head = nn.Linear(d_model, vocab, bias=False)

    def forward(self, ids, caches=None):
        B, T_new = ids.shape
        if caches is None:
            caches = [None] * len(self.blocks)         # one slot per layer
        T_past = 0 if caches[0] is None else caches[0][0].shape[2]
        assert T_past + T_new <= self.block_size, "context window exceeded"
        positions = torch.arange(T_past, T_past + T_new, device=ids.device)  # offset
        x = self.tok(ids) + self.pos(positions)
        new_caches = []
        for block, cache in zip(self.blocks, caches):
            x, new_cache = block(x, cache)
            new_caches.append(new_cache)
        return self.head(self.ln_f(x)), new_caches
```

#### Step 7: Check it against the slow path

Keep the uncached path as your reference. We use **greedy** decoding (always take the highest logit) so that randomness cannot make the two runs differ. Run this after the code above.

```python
@torch.no_grad()                      # no gradients needed, so build no graph
def generate(model, prompt, n_new, use_cache):
    model.eval()
    ids, feed, caches, seen = prompt, prompt, None, []
    for _ in range(n_new):
        if use_cache:
            logits, caches = model(feed, caches)     # prefill, then decode
        else:
            logits, _ = model(ids)                   # recompute everything
        last = logits[:, -1, :]                      # (B, vocab)
        seen.append(last)
        feed = last.argmax(dim=-1, keepdim=True)     # (B, 1)
        ids = torch.cat([ids, feed], dim=1)
    return ids, torch.stack(seen, dim=1)             # logits: (B, n_new, vocab)

torch.manual_seed(0)
model = TinyLM().double()             # 64-bit floats make rounding gaps tiny
prompt = torch.tensor([[3, 14, 15]])

ids_slow, logits_slow = generate(model, prompt, 5, use_cache=False)
ids_fast, logits_fast = generate(model, prompt, 5, use_cache=True)

assert torch.equal(ids_slow, ids_fast)
assert (logits_slow - logits_fast).abs().max() < 1e-10
```

We allow a tiny gap instead of demanding exact equality because the two paths multiply differently shaped tensors, so floating-point rounding may differ. The model is untrained, so its tokens are meaningless. The check is about **agreement**, not text quality.

#### Another wrong idea: "with a cache, every new token costs the same"

The new token's own projections, feed-forward network and output head are a fixed amount of work. Attention is not: the new query must still be compared with **every** cached key.

| Tokens already cached | Score row for the next token | Value rows averaged |
| --- | --- | --- |
| 3 | (1, 4) | 4 |
| 999 | (1, 1000) | 1000 |

These are counts per head, per layer. In this code, `torch.cat` also copies all the old rows into a new, longer tensor at every step. The cache removes *repeated* work, not work that depends on the history.

---

### Faded Example

#### Part A: One more decode step

Continue the hand example. The cache now holds tokens 1 to 4. Token 5 arrives with:

$$
q_5 = [0,\,0,\,2.197,\,0], \quad k_5=[0,1,0,0], \quad v_5=[1,4,3,4] \qquad (2.197 \approx 2\ln 3)
$$

> [!question] Fill the missing steps
>
> 1. Shape of $K$ before and after appending: ______
> 2. Score row after dividing by $\sqrt{d_k}$: ______
> 3. Attention weights: ______
> 4. Output vector: ______
> 5. Which of $q_5, k_5, v_5$ stay in the cache? ______

> [!check]- Answer & Why
>
> 1. $(4,4) \to (5,4)$. One token adds one row. The vector length stays 4.
> 2. $[0,0,1.099,0,0]$, shape $(1,5)$. Only $k_3$ has a nonzero dot product with $q_5$.
> 3. Exponentiate to get $[1,1,3,1,1]$, then divide by 7: $[\tfrac17,\tfrac17,\tfrac37,\tfrac17,\tfrac17]$.
> 4. $\tfrac17\big([6,0,0,0]+[0,3,0,0]+3[0,0,6,0]+[0,0,0,3]+[1,4,3,4]\big) = \tfrac17[7,7,21,7] = [1,1,3,1]$.
> 5. $k_5$ and $v_5$. Later queries need them. Nothing later uses $q_5$.

#### Part B: Feeding two tokens onto an existing cache

A layer's cache holds 5 tokens. You feed 2 new tokens in one call, with $B=1$, $H=4$, $d_k=8$.

> [!question] Complete the lines and the shapes
>
> 
>
```python
past_k, past_v = cache
T_past = ________
k = torch.cat([past_k, k], dim=____)
v = torch.cat([past_v, v], dim=____)
positions = torch.arange(________, ________)
allowed = torch.ones(T_new, T_total, dtype=torch.bool).tril(diagonal=____)
```
>
> What is the score shape? How many keys may each new query see?

> [!check]- Answer & Why
>
> 
>
```python
T_past = past_k.shape[2]
k = torch.cat([past_k, k], dim=2)
v = torch.cat([past_v, v], dim=2)
positions = torch.arange(T_past, T_past + T_new)
allowed = torch.ones(T_new, T_total, dtype=torch.bool).tril(diagonal=T_past)
```
>
> The score shape is $(1,4,2,7)$. The first new query (position 5) sees 6 keys. The second (position 6) sees all 7.
>
> Axis 2 is time, so that is the axis that grows. The mask cannot be skipped here, because the first new token must not see the second.

---

### Boundary Conditions & Failure Modes

**The core rule:** a cached entry is valid only while the tokens it was computed from, their positions, and the weights are all unchanged.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| An earlier token is edited | entries from that position onward are stale | cut every layer's cache back to before the edit |
| Weights change (for example, an optimizer step) | every entry came from the old weights | discard the whole cache |
| A new, unrelated prompt | the old history leaks into the new one | start with `caches = None` |
| Attention is not causal | a new token changes old positions' outputs | this method does not apply |
| Model left in train mode with dropout | random zeroing makes the two paths disagree | call `model.eval()` |
| Sequence exceeds the learned position table | there is no embedding for the next position | stop, or shorten the history and prefill again |
| `no_grad` omitted | cached tensors keep every earlier computation graph alive, so memory keeps climbing | generate under `torch.no_grad()` |

**Why shortening the history needs a new prefill.** If you drop the oldest token, the remaining tokens move to new positions. In deeper layers, their keys and values were also influenced by the dropped token. Slicing its row out of the cache does not undo either effect.

**A silent mask trap.** Plain `tril()` with no offset lines up from the top-left corner. With 1 query and many keys, it lets the query see **only the first token**, with no error. PyTorch's built-in `F.scaled_dot_product_attention(..., is_causal=True)` uses this same top-left alignment, so do not rely on that flag when a cache makes the key count larger than the query count.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: Trace a whole generation  
> A model has 3 layers, 2 heads and $d_k=16$. You run `generate` with the cache, $B=2$, a 7-token prompt and `n_new=4`.
>
> 1. For each forward call, give the phase, $T_\text{past}$, the positions, the shape of $K$ after appending, and the score shape.
> 2. When the function returns, how long is `ids`, and how long is each cache?
> 3. How many cache tensors are stored?

> [!check]- Answer & Why
>
| Call | Phase | $T_\text{past}$ | Positions | $K$ after appending | Scores |
| --- | --- | --- | --- | --- | --- |
| 1 | prefill | 0 | 0 to 6 | (2,2,7,16) | (2,2,7,7) |
| 2 | decode | 7 | 7 | (2,2,8,16) | (2,2,1,8) |
| 3 | decode | 8 | 8 | (2,2,9,16) | (2,2,1,9) |
| 4 | decode | 9 | 9 | (2,2,10,16) | (2,2,1,10) |
>
> `ids` has length **11**, but each cache has length **10**. The last token was chosen and appended to `ids`, but never fed through the model, so it has no keys or values yet.
>
> There are **6** tensors: a $K$ and a $V$ for each of 3 layers. The heads share a tensor along axis 1.

> [!question] Problem 2: Write it from a blank file  
> Write `attend_incremental(q, k_new, v_new, cache=None)` for **one head and no batch**, so every input has shape `(T_new, d_k)`. Return the output and the new cache. Then use `assert` to show that feeding 6 tokens in pieces of 3, 1 and 2 matches feeding all 6 at once.

> [!check]- Answer & Why
>
> 
>
```python
import math
import torch

def attend_incremental(q, k_new, v_new, cache=None):
    T_past, k, v = 0, k_new, v_new
    if cache is not None:
        T_past = cache[0].shape[0]                 # time is axis 0 here
        k = torch.cat([cache[0], k_new], dim=0)
        v = torch.cat([cache[1], v_new], dim=0)
    scores = q @ k.T / math.sqrt(q.shape[1])       # (T_new, T_past + T_new)
    allowed = torch.ones(q.shape[0], k.shape[0], dtype=torch.bool).tril(diagonal=T_past)
    scores = scores.masked_fill(~allowed, float("-inf"))
    return scores.softmax(dim=-1) @ v, (k, v)

torch.manual_seed(1)
q, k, v = (torch.randn(6, 4, dtype=torch.float64) for _ in range(3))
full, _ = attend_incremental(q, k, v)

cache, pieces = None, []
for start, end in [(0, 3), (3, 4), (4, 6)]:
    out, cache = attend_incremental(q[start:end], k[start:end], v[start:end], cache)
    pieces.append(out)

assert (torch.cat(pieces, dim=0) - full).abs().max() < 1e-12
```
>
> Check three things in your version. The time axis is **0** because there are no batch or head axes. The new rows are appended **before** scoring. The mask offset is $T_\text{past}$, which the last piece (2 tokens onto 4 cached) really tests.

> [!question] Problem 3 (transfer): Diagnose a bug  
> A colleague's cached and uncached logits agree for the first generated token, then differ widely from the second onward. Name two likely causes. How would you tell them apart?

> [!check]- Answer & Why  
> The first token comes from prefill, where $T_\text{past}=0$. So look for errors that only appear once $T_\text{past}>0$.
>
> - **Missing position offset:** positions restart at 0. Print `positions` in each call. Decode calls should show increasing numbers.
> - **Missing mask offset:** the new query sees only key 0. Print the decode-step attention weights. All the weight will be on the first column.
>
> A third valid cause is **not saving the returned cache**, so it stays at prompt length. Printing the cache length after each call exposes it.

> [!question] Problem 4 (transfer): Edit the middle of a prompt  
> You have caches for a 10-token prompt, at positions 0 to 9. The user changes only the token at position 6. What can you reuse, and what must you run?

> [!check]- Answer & Why  
> Reuse positions **0 to 5** in every layer: `k[:, :, :6, :]` and `v[:, :, :6, :]`. They never saw position 6.
>
> Feed the 4 tokens at positions 6 to 9 (the edited one and the three after it). Here $T_\text{past}=6$, the positions are 6 to 9, and the scores have shape $(B,H,4,10)$. Keep the logits from the last row.
>
> Tokens 7 to 9 did not change, but they attended to token 6. Their layer-1 keys happen to be the same, because layer 1 computes each key from that token's own input. Their keys and values in deeper layers can differ, so recompute them.

---

### Retention Anchors

**Decision triggers**

- Generating token by token with fixed history and weights: use a KV-cache.
- History, positions or weights changed: cut the cache back to the unchanged prefix, or discard it.
- Changed the cache code: compare its logits with the uncached path.

**Invariants**

| Quantity | Value |
| --- | --- |
| Stored per layer | $K, V$: $(B,H,T_\text{past},d_k)$ |
| Scores in one call | $(B,H,T_\text{new},T_\text{past}+T_\text{new})$ |
| Positions | $T_\text{past}$ through $T_\text{past}+T_\text{new}-1$ |
| Mask | `tril(diagonal=T_past)` |
| Cache length | tokens **processed**, which in the loop above ends one short of `ids` |

**Error traps**

- The cache holds keys and values, **not** queries, attention weights or logits.
- A decode token is one token long but **not** at position 0.
- A wrong offset gives no crash, only wrong numbers.
- Reuse does not make every step cost the same: the score row still grows with the history.
