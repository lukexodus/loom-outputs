## Derive the Per-Token KV Footprint

### Advance Organizer

**Goal.** Given a model's config file (the small settings file that describes the model's shape), work out how many bytes of GPU memory **one cached token** costs.

**What you already have**

- **Footprint** (memory used) = element count × bytes per element.
- A config tells you the number of layers, the number of query heads and the number of key/value (KV) heads. With grouped-query attention, there are fewer KV heads than query heads.

**When to use this procedure.** Use it whenever a model stores keys and values so it can reuse them, and you need to know what each token costs in memory.

**Unit used here.** 1 KiB (kibibyte) = 1,024 bytes.

> [!question] Entry Prediction  
> Llama 3.1 8B represents each token inside the model as a vector of 4,096 numbers. A teammate says: "Each number takes 2 bytes, so caching one token costs 4,096 × 2 bytes = 8 KiB."
>
> Is the real figure about the same, smaller, or larger? Name anything the teammate left out.

> [!check]- Answer & Why  
> **It is 16 times larger: 128 KiB.** The teammate counted one vector, once. Three things change the count:
>
> - The cache holds **two** kinds of vector, a key and a value (× 2).
> - **Every layer** keeps its own keys and values (× 32).
> - Grouped-query attention stores only 8 KV heads for 32 query heads, which shrinks each key or value to a quarter of 4,096 numbers (× ¼).
>
> Together, 2 × 32 × ¼ = 16.

### Conceptual Why + Worked Example

#### Start with what you can observe

Below is an illustrative, constructed **telemetry** trace (measurements recorded by a running system) for one request on Llama 3.1 8B.

```text
time          event            cached_tokens    kv_cache_bytes
18:59:00.400  prefill done              1000       131,072,000
18:59:01.400  decode step 50            1050       137,625,600
18:59:02.400  decode step 100           1100       144,179,200
```

Every 50 new tokens add 6,553,600 bytes, so **each token adds 131,072 bytes**. You will now derive that number from the config alone.

#### Why there are two tensors in every layer

In each layer, attention makes three vectors for a token:

- The **query** is used by the token currently being processed, and is not needed afterwards.
- The **key** is needed by every later token, to decide how much attention to pay to this one.
- The **value** is also needed by every later token, as the information it reads from this one.

So each layer keeps a **key tensor** and a **value tensor**. Each layer has its own weights and produces its own keys and values, so layers cannot share them.

For one request, each of the two tensors has this shape:

$$
[\text{KV heads},\ \text{cached tokens},\ \text{head dim}]
$$

A new token adds one "column" to each tensor.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="One layer of cache: a key tensor and a value tensor, each with 8 KV-head rows and one column per cached token. The new token adds one column to each." style="max-width:100%;height:auto;font-family:sans-serif" fill="currentColor">  
<title>One layer's cache (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="15" font-weight="bold">One layer's cache (svg_diagram)</text>  
<text x="166" y="48" text-anchor="middle" font-size="13">Key tensor [8, T, 128]</text>  
<text x="466" y="48" text-anchor="middle" font-size="13">Value tensor [8, T, 128]</text>  
<rect x="230" y="60" width="32" height="160" fill="currentColor" fill-opacity="0.3" />  
<rect x="530" y="60" width="32" height="160" fill="currentColor" fill-opacity="0.3" />  
<g stroke="currentColor" stroke-width="1" fill="none">  
<rect x="70" y="60" width="192" height="160" />  
<rect x="370" y="60" width="192" height="160" />  
<path d="M102 60V220M134 60V220M166 60V220M198 60V220M230 60V220M402 60V220M434 60V220M466 60V220M498 60V220M530 60V220" />  
<path d="M70 80H262M70 100H262M70 120H262M70 140H262M70 160H262M70 180H262M70 200H262M370 80H562M370 100H562M370 120H562M370 140H562M370 160H562M370 180H562M370 200H562" />  
</g>  
<text x="40" y="140" text-anchor="middle" font-size="12" transform="rotate(-90 40 140)">8 KV heads</text>  
<g font-size="11" text-anchor="middle">  
<text x="86" y="236">1</text><text x="118" y="236">2</text><text x="150" y="236">3</text><text x="182" y="236">4</text><text x="214" y="236">…</text><text x="246" y="236">new</text>  
<text x="386" y="236">1</text><text x="418" y="236">2</text><text x="450" y="236">3</text><text x="482" y="236">4</text><text x="514" y="236">…</text><text x="546" y="236">new</text>  
</g>  
<text x="320" y="258" text-anchor="middle" font-size="12">Columns are cached tokens (T). Each cell holds 128 numbers.</text>  
<text x="320" y="284" text-anchor="middle" font-size="12">New token: 2 shaded columns × 8 heads × 128 = 2,048 numbers</text>  
</svg>

#### Worked example: Llama 3.1 8B

```json
{
  "num_hidden_layers": 32,
  "hidden_size": 4096,
  "num_attention_heads": 32,
  "num_key_value_heads": 8,
  "torch_dtype": "bfloat16"
}
```

We assume the cache is also stored in BF16. That is a separate setting to check on a real system.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Head dimension | 4,096 ÷ 32 = **128** | The model's vector width is split across the **query** heads, so divide by 32, not 8. |
| 2. One key, one layer | 8 × 128 = **1,024 numbers** | Only the KV heads are stored. |
| 3. Add the value | 2 × 1,024 = **2,048 numbers** | A value has the same size as a key here. |
| 4. All layers | 32 × 2,048 = **65,536 numbers** | Every layer keeps its own pair. |
| 5. Convert to bytes | 65,536 × 2 = **131,072 bytes** | BF16 uses 2 bytes per number. |
| 6. Convert to KiB | 131,072 ÷ 1,024 = **128 KiB** | This matches the trace. |

```mermaid
flowchart TB
    T["1 new token"] --> L1
    subgraph S["32 layers, each with a separate cache"]
        L1["Layer 1: key + value = 2,048 numbers"]
        L2["Layer 2: key + value = 2,048 numbers"]
        LD["Layers 3 to 31: 2,048 numbers each"]
        L32["Layer 32: key + value = 2,048 numbers"]
        L1 --> L2 --> LD --> L32
    end
    L32 --> N["Sum of all layers: 65,536 numbers"]
    N --> B["× 2 bytes each = 131,072 bytes = 128 KiB"]
```

#### The general rule

$$
\text{bytes per token} = 2 \times L \times H_{kv} \times d_{head} \times b
$$

| Symbol | Meaning | Llama 3.1 8B |
| --- | --- | --- |
| 2 | one key plus one value | 2 |
| $L$ | layers | 32 |
| $H_{kv}$ | KV heads | 8 |
| $d_{head}$ | numbers per head (head dimension) | 128 |
| $b$ | bytes per element **in the cache** | 2 |

The formula is just "element count × bytes per element" applied to one token.

The last factor connects back to numeric formats:

| Cache format | $b$ | Per token, this model |
| --- | --- | --- |
| FP32 | 4 | 256 KiB |
| FP16 or BF16 | 2 | 128 KiB |
| INT8 | 1 | 64 KiB |
| INT4 | 0.5 | 32 KiB |

These rows are arithmetic. Which formats you can actually use depends on the serving engine (the software that runs the model and answers requests).

#### "Surely the cache is tiny next to the weights?"

One token costs 128 KiB, while this model's weights take about 8 billion × 2 bytes ≈ **16 GB**. The comparison looks hopelessly one-sided. But the cache grows with every prompt and output token.

Ask how many cached tokens it takes to **equal** the weights:

$$
\text{cached tokens} = \frac{\text{weight bytes}}{\text{bytes per token}} = \frac{16{,}000{,}000{,}000}{131{,}072} \approx 122{,}000
$$

| Cached tokens | Cache size | Compared with 16 GB of weights |
| --- | --- | --- |
| 1,000 | 0.13 GB | under 1% |
| 10,000 | 1.3 GB | about 8% |
| 122,000 | 16 GB | equal |
| 131,072 | 17.2 GB | larger than the weights |

The last row is one request filling this model's 128K context window (the most tokens it can handle in one request). **The cache is small only while the number of cached tokens is small.**

### Faded Example

This config has the shape of Llama 3.1 70B. Assume a BF16 cache.

```json
{
  "num_hidden_layers": 80,
  "hidden_size": 8192,
  "num_attention_heads": 64,
  "num_key_value_heads": 8
}
```

> [!question] Fill in the blanks
>
> 1. Head dimension = 8,192 ÷ ____ = ____
> 2. Numbers per token in one layer = 2 × ____ × ____ = ____
> 3. Numbers per token in all layers = ____ × ____ = ____
> 4. Bytes per token = ____ × ____ = ____ bytes = ____ KiB
>
> Then explain this: the 70B model has almost 9 times as many weights as the 8B model. Is its per-token cache also about 9 times larger?

> [!check]- Answer & Why
>
> 1. 8,192 ÷ **64** = **128**. Divide by the query heads.
> 2. 2 × **8** × **128** = **2,048**. This uses the KV heads.
> 3. **80** × **2,048** = **163,840**.
> 4. **163,840** × **2** = **327,680 bytes** = **320 KiB**.
>
> **No. It is only 2.5 times larger** (320 ÷ 128). The layer count rose from 32 to 80, while the KV heads and head dimension stayed the same. Parameter count does not appear in the formula, so you cannot scale cache cost from a model's "8B" or "70B" label.

### Boundary Conditions & Failure Modes

The formula is reliable only when its inputs describe what is really stored.

**1. The config states `head_dim` explicitly.** Use that value instead of dividing. Gemma 2 9B has `hidden_size` 3,584 and 16 query heads, which suggests 224, but its `head_dim` is **256**. With 42 layers, 8 KV heads and a 2-byte cache, the correct figure is 336 KiB. Dividing gives 294 KiB, which is too low.

**2. Some layers look only at recent tokens.** This is called **sliding-window attention**. Such a layer can discard keys and values older than its window, so its cache stops growing. Gemma 2 alternates these layers with full-attention layers. The 336 KiB figure applies while all layers are still growing. Past the window, an engine that discards old entries grows by only about half as much per new token. Check what your engine actually does.

**3. `num_key_value_heads` is absent.** In standard attention configs, this normally means there is no grouping, so KV heads = query heads. Confirm it in the model's documentation.

**4. The cache format differs from the weight format.** `torch_dtype` describes the format the model's weights are saved in. It does not guarantee the format of the cache. Storing weights in 4 bits does not by itself shrink the cache.

**5. The model caches something else.** Some designs store a compressed form in place of full keys and values. DeepSeek-V3's multi-head latent attention is one example. This formula does not apply to it.

The result also counts only the bytes of the stored numbers. It does not tell you how much memory an engine sets aside.

### Exit Check (Unassisted Problem & Transfer)

Work both problems on paper before opening the answers.

> [!question] Problem 1: a config you have not seen  
> This is a made-up model with a cache stored in FP16.
>
> 
>
```json
{
  "num_hidden_layers": 40,
  "hidden_size": 5120,
  "num_attention_heads": 40,
  "num_key_value_heads": 10
}
```
>
> How many KiB does one cached token cost?

> [!check]- Answer & Why
>
> - Head dimension: 5,120 ÷ 40 = 128.
> - Bytes per token: 2 × 40 × 10 × 128 × 2 = **204,800 bytes = 200 KiB**.
>
> **Common wrong answers**
>
> - **800 KiB:** you used the 40 query heads instead of the 10 KV heads.
> - **100 KiB:** you left out either the key or the value.
> - **5 KiB:** you counted only one layer.

> [!question] Problem 2: work backwards from telemetry  
> A different model has this config. Its weights occupy 10 GB and are stored in BF16.
>
> 
>
```json
{
  "num_hidden_layers": 24,
  "hidden_size": 3072,
  "num_attention_heads": 24
}
```
>
> It uses standard attention with no sliding window. During one request, 500 newly cached tokens raise the cache size by 73,728,000 bytes.
>
> 1. How many bytes per element is the cache using?
> 2. A teammate says, "The weights are BF16, so the cache is 2 bytes per element." Are they right?
> 3. About how many cached tokens would equal the size of the weights?

> [!check]- Answer & Why  
> **1. One byte per element.**
>
> - Head dimension: 3,072 ÷ 24 = 128.
> - KV heads: the field is absent, so use 24.
> - Numbers per token: 2 × 24 × 24 × 128 = 147,456.
> - Observed bytes per token: 73,728,000 ÷ 500 = 147,456.
> - Rearranged for $b$: 147,456 bytes ÷ 147,456 numbers = **1 byte**.
>
> This fits an 8-bit cache format, such as INT8. The byte count alone cannot tell you which 8-bit format it is.
>
> **2. No.** The measurement shows 1 byte per element. Weight format and cache format are separate settings.
>
> **3. About 68,000 tokens.** 10,000,000,000 ÷ 147,456 ≈ 67,800. Even with a 1-byte cache, the cache can rival the weights.

### Retention Anchors

**Decision trigger.** When you see a model config and a question about memory per token, write down:

$$
2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times \text{bytes per element}
$$

**Invariants**

- Every cached token has a key **and** a value in **every** layer that stores them.
- Head dimension comes from `head_dim` if given. Otherwise it is `hidden_size` ÷ **query** heads.
- The number of stored heads is the number of **KV** heads.
- Bytes per element refers to the **cache** format.

**Error traps**

| Trap | Correction |
| --- | --- |
| "One token is just one vector." | Count key and value, across all layers. |
| Using query heads in the product | Use KV heads. |
| Copying the weight format | Check the cache format. |
| "The cache is negligible." | Multiply by the number of cached tokens before judging. |

**Anchor number.** Llama 3.1 8B with a 2-byte cache costs **128 KiB per token**, so about 122,000 cached tokens match its 16 GB of weights. In the next unit, you turn this arithmetic into a `kv_bytes()` function.
