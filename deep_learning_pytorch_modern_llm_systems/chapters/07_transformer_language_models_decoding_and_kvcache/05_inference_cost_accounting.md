## Inference Cost Accounting

### Advance Organizer

You have built a Transformer and given it a KV-cache. This unit answers three questions you can settle on paper before running it: **will it fit in memory, how much arithmetic does it need, and how long will it take?** ("Inference" means running a trained model to get outputs, without updating its weights.)

Two refreshers:

- **KV-cache (ch07.it04):** during decoding, each layer stores the keys and values of earlier tokens so that they are not recomputed.
- **Memory footprint (ch01.it05):** bytes = number of elements × bytes per element, where `float16` uses 2 and `float32` uses 4.

The new ideas are **how attention compute grows with sequence length**, **the KV-cache memory formula**, and **latency versus throughput**.

| Symbol | Meaning |
| --- | --- |
| $L$ | number of layers |
| $H$, $d_h$ | number of heads, and the size of each head |
| $d = H d_h$ | model width |
| $T$, $B$ | tokens per sequence, and sequences handled together (batch) |
| $V$ | vocabulary size |
| $b$ | bytes per element |

Here 1 MB means $10^6$ bytes and 1 GB means $10^9$ bytes.

> [!question] Entry Prediction  
> A model the size of GPT-2 small ($L=12$, $H=12$, $d_h=64$) is stored in `float16`. Commit to an answer for each.
>
> 1. Which needs more memory, the weights or the KV-cache? Answer for 1 sequence and for 64 sequences, each 1024 tokens long.
> 2. You double the sequence length. By what factor does the attention score arithmetic grow?
> 3. Does turning on the cache raise or lower the memory held between decoding steps?

> [!check]- Answer & Why
>
> 1. For 1 sequence, the **weights** (about 247 MB against 38 MB). For 64 sequences, the **cache** (about 2.42 GB). All sequences share one copy of the weights, but each needs its own cache.
> 2. **Four times.** Every token is scored against every token, so the score table grows in both directions.
> 3. It **raises** it. A cache is stored data. It buys less arithmetic with more memory.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: count a tiny cache by hand

Take 1 sequence, 2 layers, 2 heads, head size 4, and 3 tokens.

- In one layer, the keys have shape `(B, H, T, d_h) = (1, 2, 3, 4)`, which is 24 numbers.
- The values have the same shape, so that is 24 more.
- Two layers hold $2 \times 48 = 96$ numbers. In `float16` that is **192 bytes**.

Add one token. Each key tensor and each value tensor gains $2 \times 4 = 8$ numbers, so the cache gains 32 numbers, or **64 bytes**. At 6 tokens it holds 384 bytes: twice the tokens, twice the cache.

Now count attention scores in one head. With 3 tokens, the full score table is $3 \times 3 = 9$ entries. With 6 tokens it is $6 \times 6 = 36$. Twice the tokens, **four times** the scores.

#### Representational: what drives what

```mermaid
flowchart LR
    M["Model size: L, d, V"] --> W["Weight bytes (one shared copy)"]
    M --> C["Cache bytes (one per sequence)"]
    U["Workload: B and T"] --> C
    M --> A["Multiply-adds"]
    U --> A
    W --> R["Bytes read per decode step"]
    C --> R
    R --> S["Step time"]
    A --> S
```

Notice that $B$ and $T$ have no arrow into the weights.

#### Abstract: the accounting rules

We count arithmetic in **multiply-adds**: one multiplication followed by one addition. A dot product of length $n$ costs $n$ of them. A matrix product $(m \times n)(n \times p)$ costs $mnp$.

**Weights.** For our block design (feed-forward hidden size $4d$, tied output head, ignoring the small bias and normalization terms), each block has $4d^2$ attention weights (query, key, value, output) and $8d^2$ feed-forward weights. The token table adds $Vd$:

$$
P \approx 12Ld^2 + Vd, \qquad \text{weight bytes} = P \cdot b
$$

**KV-cache.** The leading 2 counts keys and values:

$$
\text{cache bytes} = 2 \cdot L \cdot B \cdot H \cdot T \cdot d_h \cdot b = 2LBTdb
$$

**Full-sequence compute**, per layer and per sequence. Each head computes $QK^\top$ (cost $T^2 d_h$) and then mixes the values (cost $T^2 d_h$):

$$
\underbrace{2T^2d}_{\text{attention: quadratic in } T} + \underbrace{12Td^2}_{\text{projections and feed-forward: linear in } T}
$$

**Cached decode step**, per layer and per sequence, with $t$ positions in the cache (including the new one). There is only one query, so:

$$
2td + 12d^2
$$

The output head adds $Vd$ for each position whose logits you compute.

#### Worked Example 1: which dominates memory?

GPT-2 small size: $L=12$, $d=768$, $V=50257$, `float16`.

| Step | Arithmetic | Why |
| --- | --- | --- |
| Block weights | $12 \times 12 \times 768^2 = 84{,}934{,}656$ | Every layer has its own matrices |
| Token table | $50257 \times 768 = 38{,}597{,}376$ | Counted once because of weight tying |
| Weight bytes | $123{,}532{,}032 \times 2 \approx 247$ MB | Independent of $B$ and $T$ |
| Cache, $B=1$, $T=1024$ | $2 \times 12 \times 1 \times 1024 \times 768 \times 2 \approx 37.7$ MB | Grows with every stored token |
| Cache, $B=64$ | $64 \times 37.7$ MB $\approx 2.42$ GB | Sequences do not share keys or values |

The two are equal near $B = 247 / 37.7 \approx 6.5$. So weights dominate up to 6 full-length sequences, and the cache dominates from 7.

A shortcut: when both use the same dtype, the break-even number of cached token positions is

$$
B \cdot T = \frac{P}{2Ld} \approx 6d + \frac{V}{2L}
$$

Here that is about 6,700 positions.

The same calculation as code, with a check against real tensors:

```python
import torch

def weight_count(L, d, V):
    return 12 * L * d**2 + V * d

def cache_bytes(L, H, d_h, T, B, b):
    return 2 * L * B * H * T * d_h * b

assert weight_count(12, 768, 50257) == 123_532_032
assert cache_bytes(12, 12, 64, 1024, 1, 2) == 37_748_736

# Allocate a cache of the same shape and measure it
cache = [torch.zeros(1, 12, 1024, 64, dtype=torch.float16) for _ in range(2 * 12)]
measured = sum(x.numel() * x.element_size() for x in cache)
assert measured == cache_bytes(12, 12, 64, 1024, 1, 2)
```

#### Worked Example 2: how compute grows with length

Same widths, one layer, one sequence, on a variant that accepts longer inputs. G means $10^9$ multiply-adds.

| $T$ | Attention $2T^2d$ | Linear part $12Td^2$ | Total | Growth from half the length |
| --- | --- | --- | --- | --- |
| 1024 | 1.61 G | 7.25 G | 8.86 G | (starting row) |
| 2048 | 6.44 G | 14.50 G | 20.94 G | 2.36× |
| 8192 | 103.08 G | 57.98 G | 161.06 G | (starting row) |
| 16384 | 412.32 G | 115.96 G | 528.28 G | 3.28× |

The attention column quadruples on each doubling. The **total** grows by a factor between 2 and 4, depending on which part is larger. The two parts are equal at $T = 6d = 4608$. Below that length the linear work dominates, and above it attention does.

#### Worked Example 3: from counts to time

**Latency** is how long one request waits, here the time to produce its next token. **Throughput** is how many tokens per second the machine produces across all requests.

Time depends on two speeds: how fast a chip does arithmetic, and its **bandwidth**, meaning how many bytes per second it can fetch from memory. Consider a made-up device with round numbers:

- $10^{13}$ multiply-adds per second
- $10^{11}$ bytes per second (100 GB/s)

The model is far larger than the small fast memory on the chip itself, so assume every decode step fetches all the weights and all the cached keys and values again. A first estimate is:

$$
\text{step time} \approx \max(\text{arithmetic time}, \text{fetch time})
$$

With 1000 cached positions, each sequence needs about 142 million multiply-adds and 36.9 MB of cache reads. All sequences share one 247 MB read of the weights.

| $B$ | Arithmetic time | Bytes fetched | Fetch time | Latency per token | Throughput |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.014 ms | 284 MB | 2.84 ms | 2.84 ms | 352 tokens/s |
| 8 | 0.11 ms | 542 MB | 5.42 ms | 5.42 ms | 1,476 tokens/s |
| 32 | 0.45 ms | 1,427 MB | 14.27 ms | 14.27 ms | 2,243 tokens/s |

**Why this happens:** batching spreads the cost of reading the weights over more tokens, so throughput rises. Each request also waits for everyone else's cache to be read, so latency rises too. Throughput levels off near 2,700 tokens/s, where each sequence's own cache read is all that matters.

At $B=1$, counting arithmetic alone predicts 0.014 ms. The estimate with memory traffic is 2.84 ms, about **200 times longer**.

#### Faded Example

> [!question] Fill in the blanks  
> A model has $L=6$, $H=8$, $d_h=64$, $V=32000$ and uses `float16`. It handles $B=16$ sequences of $T=2048$ tokens.
>
> 1. $d = 8 \times 64 = 512$, so $P \approx 12 \times 6 \times 512^2 + 32000 \times 512 = 35{,}258{,}368$. Weight bytes = ______
> 2. Cache bytes = $2 \times 6 \times$ ______ = ______. Which dominates?
> 3. Per layer and per sequence, attention costs ______ and the linear part costs $12 \times 2048 \times 512^2 \approx 6.44$ G. If $T$ doubles, the total grows by ______.

> [!check]- Answer & Why
>
> 1. $35{,}258{,}368 \times 2 \approx$ **70.5 MB**.
> 2. $2 \times 6 \times 16 \times 8 \times 2048 \times 64 \times 2 =$ **402,653,184 bytes, about 403 MB**. The **cache** dominates, by about 5.7×, because 16 long sequences each keep their own copy.
> 3. $2 \times 2048^2 \times 512 \approx$ **4.29 G**. After doubling: $4 \times 4.29 + 2 \times 6.44 \approx 30.06$ G, against 10.73 G before, so **2.8×**. Only the attention part quadruples.

---

### First-Principles Mechanism & Misconceptions

**Why the formulas have these factors:**

- **Weights** are reused at every position and in every sequence, so neither $T$ nor $B$ appears.
- **Keys and values** depend on the actual tokens, so each token, in each sequence, at each layer, needs its own.
- **Attention** compares pairs of positions, and $T$ positions make $T^2$ pairs. A causal mask hides about half of them. Code that computes the whole table and then masks it still pays for all of it. Skipping the hidden half would halve the cost, which would still be quadratic.

#### Misconception 1: "A KV-cache saves memory"

> [!question] Predict  
> After generating token 1024, how many bytes of keys and values must survive until the next step, without a cache and with one? Use the GPT-2 small size, $B=1$, `float16`.

> [!check]- Answer & Why  
> **Without:** 0 bytes, because the next step recomputes them from the token IDs. **With:** about 37.7 MB. The cache is exactly the data you chose not to throw away.

**Refute:** the cache adds retained memory, and that memory grows with every token.

**Repair:** a KV-cache **spends memory to save arithmetic**. At step $t$, attention costs $2t^2d$ per layer when recomputed and $2td$ when cached, a factor of $t$.

One subtlety: *temporary* memory inside a step is a separate item. A full recomputation builds a $T \times T$ score table, which a cached step does not. For long sequences, the uncached method can therefore have the higher momentary peak, even though it retains nothing.

#### Misconception 2: "Twice the length means twice the attention compute"

> [!question] Predict  
> One head processes a full sequence of 100 tokens, then one of 200. How many scores does each need?

> [!check]- Answer & Why  
> $100^2 = 10{,}000$ and $200^2 = 40{,}000$. Doubling the length doubles both the number of queries **and** the number of keys each query is compared with.

**Refute:** full-sequence attention grows 4×, not 2×.

**Repair:** say which quantity you mean. Attention arithmetic grows 4×. Cache bytes grow 2×. One cached decode step's attention grows 2×. The whole forward pass grows between 2× and 4×.

#### Boundary conditions

**Operation counts mispredict time when memory movement is the bottleneck.** They are more useful when arithmetic is the slower side. On the same device, **prefill** of a 1000-token prompt (logits for the last position only) needs about 103 G multiply-adds, or 10.3 ms. Fetching the weights and writing the cache takes about 2.8 ms. So prefill is limited by arithmetic, while decoding is limited by memory.

These estimates are deliberately rough:

- They leave out temporary tensors and software overhead, so real memory use is higher and real speed is usually lower.
- The cache formula assumes every head stores its own keys and values. If a design stores fewer, replace $H$ with the number actually stored.
- If you allocate the cache up front for a maximum length, use that maximum as $T$, even while the sequences are still short.

---

### Contrasting Cases

| Change | Weight bytes | Cache bytes | Full-sequence attention compute |
| --- | --- | --- | --- |
| Double $B$ | same | 2× | 2× |
| Double $T$ | same* | 2× | 4× |
| Double $L$ | block part 2× | 2× | 2× |
| Double $H$, keep $d_h$ (so $d$ doubles) | block part 4× | 2× | 2× |
| Double $H$, keep $d$ (so $d_h$ halves) | same | same | same |
| `float32` to `float16` | half | half | same count |

*With learned positional embeddings, a larger maximum length adds a few rows to that table.

The fourth and fifth rows show why "more heads" is ambiguous until you say what stays fixed.

**Two workloads on one model:** a single 512-token chat has 247 MB of weights and 19 MB of cache, so shrinking the weights helps most. Sixty-four 1024-token chats have 2.42 GB of cache, so limiting length or batch helps most.

**Non-example:** do not use "weights + KV-cache" to size a **training** step. Training runs full sequences without a decoding cache, and it also has to hold gradients, optimizer state, and the values saved for the backward pass.

---

### Exit Check (Unassisted Production)

Close the material above and write your answers before opening any key.

> [!question] 1. Mechanism recall  
> Write the cache-byte formula. Explain each factor, and explain why $B$ and $T$ are absent from the weight formula.

> [!check]- Answer & Why  
> $2 \cdot L \cdot B \cdot H \cdot T \cdot d_h \cdot b$. The 2 is for keys and values, $L$ because each layer has its own, $B$ for separate sequences, $H$ for heads, $T$ for stored tokens, $d_h$ for numbers per vector, and $b$ for bytes per number. Weights are learned once and reused for every token of every sequence.

> [!question] 2. Discrimination  
> Model width is $d=100$. A full sequence grows from 300 to 900 tokens. By what factor does the attention part grow? By what factor does the cache grow? Then, for one layer, find the growth of $2T^2d + 12Td^2$ when $T$ goes from 600 to 1200.

> [!check]- Answer & Why  
> Attention grows **9×** ($3^2$) and the cache **3×**. At $T=600$, both parts equal 72 million, for a total of 144 million. At $T=1200$: $288 + 144 = 432$ million, so **3×**. It lies between 2× and 4× because the two halves started out equal ($T = 6d$).

> [!question] 3. Novel transfer  
> A device has 16 GB of memory. A model has $L=32$, $H=32$, $d_h=128$, $V=32000$ in `float16`. Ignoring temporaries and overhead, how many 2048-token sequences fit at once?

> [!check]- Answer & Why  
> $d=4096$. $P \approx 12 \times 32 \times 4096^2 + 32000 \times 4096 \approx 6.57$ billion, so the weights take about 13.15 GB and leave 2.85 GB. One sequence's cache is $2 \times 32 \times 2048 \times 4096 \times 2 \approx 1.07$ GB. **Two** sequences fit (2.15 GB) and three do not (3.22 GB). Subtract the weights first, because they are paid once. A real system fits no more than this, and possibly fewer.

> [!question] 4. Latency versus throughput  
> Raising the batch from 1 to 16 changes the decode step from 4 ms to 10 ms. Give latency per token and throughput, before and after. Who benefits?

> [!check]- Answer & Why  
> Latency goes from **4 ms to 10 ms**, which is worse for each user. Throughput goes from $1/0.004 = 250$ to $16/0.010 = 1600$ tokens/s, which is **6.4× better** for the machine as a whole. Throughput is not simply 1/latency once $B > 1$.

> [!question] 5. Spiral link (ch01.it05 and ch07.it04)  
> With $B=4$, $H=8$, $d_h=32$, and 100 cached tokens in `float32`, give the shape and byte size of one layer's **key** tensor. At step 100, how many times more attention arithmetic does full recomputation need than cached decoding?

> [!check]- Answer & Why  
> Shape `(4, 8, 100, 32)`, which is 102,400 elements × 4 bytes = **409,600 bytes**. The values need the same again. The ratio is $2t^2d / 2td = t =$ **100×**, for the attention part only, because recomputation rebuilds all 100 queries and the cached step needs one.

---

### Retention Anchors

**Primitives**

- Weights: $(12Ld^2 + Vd) \cdot b$, for our block design.
- Cache: $2LBHTd_h b$.
- Full-sequence attention: $2T^2d$ multiply-adds per layer.
- Cached step attention: $2td$ per layer.

**Causal edges**

- More tokens in more sequences → more cache → the cache eventually outweighs the weights.
- Every position scores every position → attention compute grows with $T^2$.
- Larger batch → weight reads are shared → throughput up, latency up.
- Many bytes fetched per multiply-add → memory sets the pace → arithmetic counts underestimate time.

**Refuted**

- ~~A KV-cache saves memory.~~ It spends retained memory to save arithmetic.
- ~~Twice the length, twice the attention compute.~~ Four times for a full sequence.

**Next:** you rebuild the GPT and its cache unaided. Before you run it, predict its cache bytes, then measure them.
