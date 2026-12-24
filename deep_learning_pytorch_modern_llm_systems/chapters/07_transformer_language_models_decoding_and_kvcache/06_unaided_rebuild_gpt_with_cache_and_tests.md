## Unaided Rebuild: GPT with Cache and Tests

### Advance Organizer

**Goal.** Starting from an empty file and a short interface description, you will rebuild a small GPT and its cached generator, then use tests to find where a deliberately inserted ("planted") bug is.

**What you already have**

- **KV-cache (ch07.it04):** each attention layer keeps the keys and values of earlier tokens, so only new tokens are computed.
- **Inference cost (ch07.it05):** the cache spends memory to avoid repeating work.

**When to use this procedure.** Use it whenever there are two ways to compute the same answer, such as a full pass and a cached pass, and you need evidence that they agree.

**Three new tools, in plain words**

| Tool | Meaning |
| --- | --- |
| **Shape contract** | A written promise, made before coding, about each input and output: its shape, its type and what its axes mean |
| **Causality test** | Change later tokens and check that earlier outputs stay the same |
| **Cache-equivalence test** | Feed the sequence in pieces using the cache and check that the outputs match one full pass |

**Defaults chosen for this unit:** learned positional embeddings, no dropout, the same length for every sequence in a batch, and CPU. Measured numbers below come from PyTorch 2.16.0 on CPU. Your last digits may differ.

> [!question] Entry Prediction  
> A cached attention layer has `P` tokens already stored and receives `T` new ones. Someone builds its causal mask like this, where `True` means "blocked":
>
> 
>
```python
blocked = torch.ones(T, P + T, dtype=torch.bool).triu(1)  # True above the diagonal
```
>
> The first call has `P=0, T=4`. The next has `P=4, T=1`.
>
> 1. Which stored keys can the new token see on the second call?
> 2. Which notices the problem: a shape check, a causality test without the cache, or a cache-equivalence test?

> [!check]- Answer & Why
>
> 1. **Only key 0.** The mask has shape `(1, 5)`. "Above the diagonal" in row 0 means columns 1 to 4, so all of them are blocked.
> 2. **Only the cache-equivalence test.** The shapes are correct. Without a cache, `P=0` and the mask is the ordinary causal mask, so the causality test passes.
>
> The line silently assumes that new row 0 sits at position 0. With a cache, it sits at position `P`.

---

### Conceptual Why + Worked Example

#### Step 1: Write the contract before the code

Symbols: `B` = sequences in the batch, `T` = new tokens in this call, `P` = tokens already cached, `C` = model width, `H` = number of heads, `D = C/H` = width per head, `vocab` = number of token IDs.

Start with concrete numbers: `B=2, H=4, C=16, D=4, vocab=11`.

| Object | General shape | Prefill 4 tokens | Then decode 1 token |
| --- | --- | --- | --- |
| input `idx` (int64) | `(B, T)` | `(2, 4)` | `(2, 1)` |
| output `logits` | `(B, T, vocab)` | `(2, 4, 11)` | `(2, 1, 11)` |
| each layer's cached `k` and `v` | `(B, H, P+T, D)` | `(2, 4, 4, 4)` | `(2, 4, 5, 4)` |

The **interface sketch** is all you get during the rebuild:

```text
GPT(vocab, T_max, C, H, L)          # L = number of blocks
forward(idx, cache=None) -> (logits, new_cache)
    cache: list of L pairs (k, v)
generate(model, idx, n_new, use_cache=True) -> (B, T_prompt + n_new)
```

A shape cannot express behavior, so add two **invariants** (statements that must always hold):

1. **Causality:** logits at position `i` depend only on tokens `0..i`.
2. **Cache equivalence:** any split of a sequence into chunks gives the same logits as one full pass, apart from tiny rounding differences.

#### Step 2: Derive the mask from positions

New row `i` is really token number `P+i`. Key column `j` is token number `j`. So the row may see the column only if `j ≤ P+i`.

Worked instance with `P=3, T=2` (✓ = allowed, ✗ = blocked):

| new token | key 0 | key 1 | key 2 | key 3 | key 4 |
| --- | --- | --- | --- | --- | --- |
| row 0 (position 3) | ✓ | ✓ | ✓ | ✓ | ✗ |
| row 1 (position 4) | ✓ | ✓ | ✓ | ✓ | ✓ |

#### Step 3: The model (`gpt.py`)

Attention comes first. It is the scaled causal self-attention of ch06.it05, with a cache added.

```python
import torch
import torch.nn as nn

class CausalSelfAttention(nn.Module):
    def __init__(self, C, H):
        super().__init__()
        assert C % H == 0                        # heads must split C evenly
        self.H, self.D = H, C // H
        self.qkv = nn.Linear(C, 3 * C)           # q, k, v in one layer
        self.proj = nn.Linear(C, C)              # mixes the head outputs

    def forward(self, x, past=None):             # x: (B,T,C)
        B, T, C = x.shape
        q, k, v = self.qkv(x).chunk(3, dim=-1)   # cut into 3 equal parts
        q, k, v = [z.view(B, T, self.H, self.D).transpose(1, 2)
                   for z in (q, k, v)]           # each (B,H,T,D)
        P = 0
        if past is not None:
            P = past[0].shape[2]
            k = torch.cat([past[0], k], dim=2)   # old first, then new
            v = torch.cat([past[1], v], dim=2)
        scores = q @ k.transpose(-2, -1) / self.D ** 0.5      # (B,H,T,P+T)
        i = torch.arange(T, device=x.device).unsqueeze(1)     # (T,1)
        j = torch.arange(P + T, device=x.device)              # (P+T,)
        scores = scores.masked_fill(j > P + i, float("-inf")) # Step 2's rule
        y = scores.softmax(dim=-1) @ v                        # (B,H,T,D)
        y = y.transpose(1, 2).reshape(B, T, C)   # put time before heads, merge
        return self.proj(y), (k, v)
```

`j > P + i` compares shapes `(P+T,)` and `(T,1)`. Broadcasting produces the `(T, P+T)` table from Step 2.

The block and the full model come next, in the same file. `GELU` is a smooth activation function.

```python
class Block(nn.Module):
    def __init__(self, C, H):
        super().__init__()
        self.ln1, self.ln2 = nn.LayerNorm(C), nn.LayerNorm(C)
        self.attn = CausalSelfAttention(C, H)
        self.ffn = nn.Sequential(nn.Linear(C, 4 * C), nn.GELU(),
                                 nn.Linear(4 * C, C))

    def forward(self, x, past=None):
        y, present = self.attn(self.ln1(x), past)  # pre-norm: normalize first
        x = x + y                                  # residual: tokens mix
        x = x + self.ffn(self.ln2(x))              # residual: features mix
        return x, present

class GPT(nn.Module):
    def __init__(self, vocab, T_max, C, H, L):
        super().__init__()
        self.T_max = T_max
        self.tok = nn.Embedding(vocab, C)
        self.pos = nn.Embedding(T_max, C)
        self.blocks = nn.ModuleList([Block(C, H) for _ in range(L)])
        self.ln_f = nn.LayerNorm(C)
        self.head = nn.Linear(C, vocab, bias=False)
        nn.init.normal_(self.tok.weight, std=0.02)  # small start values
        nn.init.normal_(self.pos.weight, std=0.02)
        self.head.weight = self.tok.weight          # weight tying

    def forward(self, idx, cache=None):             # idx: (B,T)
        B, T = idx.shape
        P = 0 if cache is None else cache[0][0].shape[2]
        assert P + T <= self.T_max, "context too long"
        pos = torch.arange(P, P + T, device=idx.device)  # offset by P
        x = self.tok(idx) + self.pos(pos)
        new_cache = []
        for n, block in enumerate(self.blocks):
            x, present = block(x, None if cache is None else cache[n])
            new_cache.append(present)
        return self.head(self.ln_f(x)), new_cache
```

The small start values keep the first logits near zero. In the ch07.it02 initial-loss check, this model gave `2.3976`, close to `ln(11) = 2.3979`.

#### Step 4: The tests

```mermaid
flowchart TD
    A["token IDs (B,T)"] --> F["one full pass, no cache"]
    A --> S["split into chunks"]
    S --> I["pass chunks in order, carrying the cache"]
    A --> M["copy, then change tokens from t onward"]
    M --> G["full pass on changed copy"]
    F --> E{"cache equivalence: all positions match?"}
    I --> E
    F --> C{"causality: positions before t match?"}
    G --> C
```

Save this as `test_gpt.py`:

```python
import torch
from gpt import GPT

def make_model():
    torch.manual_seed(0)
    return GPT(vocab=11, T_max=16, C=16, H=4, L=2).double().eval()

@torch.no_grad()
def test_shapes(m):
    idx = torch.randint(0, 11, (2, 5))
    logits, cache = m(idx)
    assert logits.shape == (2, 5, 11) and len(cache) == 2
    for k, v in cache:
        assert k.shape == v.shape == (2, 4, 5, 4)
    more, cache = m(idx[:, :2], cache)          # append two tokens
    assert more.shape == (2, 2, 11)
    assert cache[0][0].shape == (2, 4, 7, 4)

@torch.no_grad()
def test_causality(m, t=4):
    torch.manual_seed(1)
    idx = torch.randint(0, 11, (2, 8))
    other = idx.clone()
    other[:, t:] = (other[:, t:] + 1) % 11      # every later token differs
    err = (m(idx)[0] - m(other)[0]).abs().amax(dim=(0, 2))  # one per position
    assert err[:t].max() < 1e-10, f"future leaked: {err}"
    assert err[t] > 1e-6, "the change had no effect, so the test proves nothing"

@torch.no_grad()
def cache_errors(m, chunks):
    torch.manual_seed(1)
    idx = torch.randint(0, 11, (2, sum(chunks)))
    full, _ = m(idx)
    cache, outs, start = None, [], 0
    for n in chunks:
        logits, cache = m(idx[:, start:start + n], cache)
        outs.append(logits)
        start += n
    return (full - torch.cat(outs, dim=1)).abs().amax(dim=(0, 2))  # (T,)

def test_cache(m):
    for chunks in ([4, 1, 1, 1, 1], [4, 3, 1]):
        err = cache_errors(m, chunks)
        assert err.max() < 1e-10, f"{chunks}: {err}"

if __name__ == "__main__":
    m = make_model()
    test_shapes(m); test_causality(m); test_cache(m)
    print("all passed")
```

**Why the tests look like this**

- `.double()` uses 64-bit numbers. As in gradient checking (ch02.it06), you compare two computations within a tolerance. Here the measured differences were about `1e-16`, far below `1e-10`.
- `amax(dim=(0, 2))` removes the batch and vocabulary axes and **keeps time** (ch01.it02). The result shows *where* the mismatch starts.
- The second assert in `test_causality` is a **positive control**: it shows that the change really reached the model.
- `[4, 3, 1]` appends several tokens to a non-empty cache. One-token decoding never does that.

#### Step 5: Localize a planted bug

Run shapes, then causality, then cache equivalence. Read the pattern:

| Shapes | Causality | Cache `[4,1,1,1,1]` | Cache `[4,3,1]` | Look first at |
| --- | --- | --- | --- | --- |
| fail | not yet useful | not yet useful | not yet useful | reshapes and concatenation axes |
| pass | fail | fail | fail | how time positions mix in the ordinary pass |
| pass | pass | fail | fail | logic that changes when `P > 0` |
| pass | pass | pass | fail | appending several tokens to a cache |
| pass | pass | pass | pass | these tests found nothing |

This table gives starting points, not proof.

**Worked localization: the Entry Prediction bug**

| Observation or action | Reasoning |
| --- | --- |
| Shapes and causality pass | The uncached path obeys both checks |
| Errors at positions 0–3 are `0` | Prefill is fine |
| Errors at positions 4–7 are `0.13, 0.17, 0.16, 0.17` | Something goes wrong once `P > 0` |
| Suspects: position offset, cache append, mask | These are the places that use `P` or `past` |
| Print `blocked` at `P=4, T=1`: `[F, T, T, T, T]` | The contract requires all `False`, so the mask is wrong |
| Restore `j > P + i` and rerun | A fix counts only after the tests pass again |

**A sharper probe.** The full pass also returns a cache. Compare it with the incrementally built one, layer by layer:

```python
idx = torch.randint(0, 11, (2, 5))
with torch.no_grad():
    _, full_c = m(idx)
    _, c = m(idx[:, :4])
    _, c = m(idx[:, 4:], c)
for n in range(2):
    print(n, (full_c[n][0] - c[n][0]).abs().amax(dim=(0, 1, 3)))  # per position
```

- **Layer 0 keys differ at position 4:** check what enters layer 0 (the position embedding) and the append order.
- **Layer 0 keys match but layer 1 keys differ:** the error arose inside block 0, after its keys were made. The mask is one suspect.

---

### Faded Example

Now complete the generator. This version uses **greedy decoding**, meaning it always picks the token with the largest logit.

> [!question] Fill the five blanks, then answer the extra question
>
> 
>
```python
@torch.no_grad()
def generate(m, idx, n_new, use_cache=True):
    assert ______(1)______ <= m.T_max        # longest input ever fed in
    m.eval()
    cache, inp = None, idx
    for _ in range(n_new):
        if use_cache:
            logits, cache = m(__(2)__, cache)
        else:
            logits, _ = m(__(3)__)
        nxt = logits[:, __(4)__].argmax(dim=-1, keepdim=True)   # (B,1)
        idx = torch.cat([idx, nxt], dim=1)
        inp = __(5)__
    return idx
```
>
> **Extra:** if cached and uncached generation return identical token IDs, is the cache proven equivalent?

> [!check]- Answer & Why
>
> 1. `idx.shape[1] + n_new - 1`. The last token produced is never fed back in, hence the `- 1`.
> 2. `inp`. The first call feeds the whole prompt (prefill). Later calls feed only the newest token (decode).
> 3. `idx`. Without a cache, the model needs the whole history every time.
> 4. `-1`. The last position predicts the next token. `keepdim=True` preserves the `(B,1)` shape.
> 5. `nxt`. Feeding all of `idx` with a cache would store earlier tokens twice.
>
> **Extra: No.** `argmax` keeps only the winner. Logits can change a lot while the winner stays the same. Compare logits to test the cache.

---

### Boundary Conditions & Failure Modes

#### Misconception: "The text is fluent, so the code is right"

This experiment trains the **correct** model on `abcdefgh` repeated, then changes only the generation code. Add your completed `generate` to this script:

```python
import torch, torch.nn.functional as F
from gpt import GPT
# paste your completed generate() here

torch.manual_seed(0)
data = torch.arange(8).repeat(40)                  # letters a..h as IDs 0..7
m = GPT(vocab=8, T_max=32, C=32, H=4, L=2)
opt = torch.optim.AdamW(m.parameters(), lr=3e-3)
for step in range(300):
    s = torch.randint(0, len(data) - 17, (16,))
    x = torch.stack([data[a:a+16] for a in s])
    y = torch.stack([data[a+1:a+17] for a in s])   # shifted targets
    loss = F.cross_entropy(m(x)[0].reshape(-1, 8), y.reshape(-1))
    opt.zero_grad(); loss.backward(); opt.step()
out = generate(m.double(), torch.tensor([[0, 1, 2, 3]]), 20)
print("".join("abcdefgh"[t] for t in out[0].tolist()))
```

After training, edit `gpt.py` in memory or add a temporary switch so the bug affects generation only. These were the measured results with a prompt of `abcd`:

| Generation code | Printed text | Largest logit error | Same tokens as uncached? |
| --- | --- | --- | --- |
| correct | `abcdefghabcdefghabcdefgh` | `1.8e-15` | yes |
| **position offset removed** | `abcdefghabcdefghabcdefgh` | `0.25` | **yes** |
| `triu(1)` mask | `abcdebbbbbbbbbbbbbbbbbbb` | `8.5` | no |

The logit error compares a 12-token full pass with prefill 4 followed by eight single tokens.

The middle row is the warning. The output is perfect, but the code is wrong. In this task the current letter alone determines the next one, so the model can survive a wrong position. Another prompt, task or model may not.

#### Passing tests does not prove there are no bugs

Two planted bugs passed **all** the shape, causality and cache tests above:

- removing the division by `√D`
- a mask that lets each token see only itself (`blocked = j != P + i`)

Both behave consistently with themselves in the full and cached paths. Cache equivalence compares your code with your code. To check the scaling formula, you need an independent reference, such as a few attention scores calculated separately.

> [!question] Design a test that catches the "see only itself" mask.

> [!check]- Answer & Why  
> Change **token 0** and require the logits at the **last** position to change. A working causal model lets later positions use earlier tokens.
>
> 
>
```python
other = idx.clone()
other[:, 0] = (other[:, 0] + 1) % 11
assert (m(idx)[0][:, -1] - m(other)[0][:, -1]).abs().max() > 1e-6
```
>
> Measured: about `0.032` for the correct model and exactly `0` for the faulty mask. The causality test checks that forbidden influence is absent. This one checks that permitted influence is present.

#### When the procedure itself misleads

| Situation | What happens | Response |
| --- | --- | --- |
| 32-bit model with tolerance `1e-10` | False alarm: a correct model showed about `6e-8` | Test in 64-bit, or loosen the tolerance for 32-bit |
| Dropout added and model left in train mode | Random differences look like bugs | Call `.eval()` |
| Testing with `B=1` only | Mistakes that mix batch items stay hidden | Use `B ≥ 2` |
| Random sampling in the comparison | Different random draws change tokens | Compare logits |
| Input longer than `T_max` | No learned position exists | Stop with a clear assert |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Rebuild from the sketch alone  
> Close this page and open an empty folder. Using only this card, write the model, `generate` and the tests, then run them.
>
> 
>
```text
GPT(vocab, T_max, C, H, L); pre-norm blocks; weight tying; learned positions
forward(idx, cache=None) -> (logits (B,T,vocab), list of L (k, v))
k, v: (B,H,P+T,D)
generate(model, idx, n_new, use_cache=True)
Invariants: causal; any chunking equals one full pass
```

> [!check]- Answer & Why  
> Compare with `gpt.py` only after your own run. You pass when all of these hold:
>
| Requirement | Why it matters |
| --- | --- |
| Positions run from `P` to `P+T-1` | A token keeps the same position in both paths |
| Mask blocks `j > P+i` | It works for any `P` and `T` |
| Old `k, v` come before new ones | Column number must equal token position |
| Heads are transposed back before merging | Each output position stays separate |
| Both chunk schedules pass | They exercise different append cases |
| Causality test has a positive control | An unaffected output can "pass" for no good reason |
| Cached and uncached `generate` agree | This checks the generation loop, in addition to the logit tests |

> [!question] B. Localize this planted bug  
> Setup: `H=4`. You printed the mask and it is correct.
>
> 
>
```text
shapes: PASS
causality (t=4): FAIL, errors at positions 0..3 = .0054 .029 .0046 .055
cache [4,1,1,1,1]: FAIL from position 0
```
>
> Name a suspect operation, explain why the shape test misses it, and give a quick experiment to check your guess.

> [!check]- Answer & Why  
> **Suspect:** merging heads without first transposing, `y.reshape(B, T, C)` while `y` is `(B,H,T,D)`.
>
> **Why shapes pass:** `reshape` returns the requested `(B,T,C)`. It only regroups the stored order of numbers, which here is by head and then by time. So output position 0 receives pieces from later positions.
>
> **Experiment:** rebuild with `H=1`. With one head, this mistake has no effect, so the failure should disappear. A missing mask would still fail.
>
> **Fix:** `y.transpose(1, 2).reshape(B, T, C)`.

> [!question] C. New case: the test that passed too easily  
> A teammate appends the cache as `torch.cat([k, past[0]], dim=2)`, and does the same for `v`: **new before old**.
>
> 
>
```text
causality: PASS
cache [4,1,1,1,1]: PASS
cache [4,3,1]:     FAIL, errors from position 4 = .10 .047 .013 .012
```
>
> Why can a wrong order pass one-token decoding but fail here?

> [!check]- Answer & Why  
> Attention adds up weighted values. If keys and values are reordered **together** and every column is allowed, the sum is unchanged. This is the permutation symmetry of attention. With `T=1`, the single new row may see everything, so the mask blocks nothing and the order is harmless.
>
> With `T=3`, the mask blocks some columns **by column number**. It assumes column `j` holds token `j`. After prepending, the blocked columns hold the wrong tokens.
>
> Position 7 is also wrong, although it was fed alone: in layer 2, it reads keys and values computed from the faulty outputs at positions 4–6.
>
> **Lesson:** a test can exercise a faulty line and still not expose it. Vary the chunk sizes.

---

### Retention Anchors

**Decision triggers**

- **Before coding:** write shapes, axis meanings and invariants.
- **A second path to the same answer appears:** write an equivalence test.
- **A mismatch appears:** find the first bad time position, then the first bad layer.

**Invariants**

- Position of new row `i` = `P + i`.
- Row `i` may see key `j` only when `j ≤ P + i`.
- Cache column `j` belongs to token `j`.
- Cache length grows by exactly `T` per call.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "The shapes are right" | Shapes say nothing about which numbers went where |
| "The text reads well" | Compare logits, position by position |
| "One-token decoding passes" | Also append several tokens |
| "All tests pass, so it is correct" | The tests cover only the behaviors and inputs they check |
