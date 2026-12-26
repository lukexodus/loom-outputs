## Reading a Real Model Config: Layers, Heads, and Grouped-Query Attention

### Advance Organizer

You already know two things that meet here:

- **The KV cache** keeps the key and value vectors of earlier tokens so the model doesn't recompute them. It grows with every prompt and output token.
- **Bytes per number** depends on the numeric format (FP32, BF16, INT8 and so on).

So how big is what gets cached? The answer starts in the model's **config file** (`config.json`), a small JSON file shipped with the weights that describes the model's shape.

| Question about the cache | What you need from the config |
| --- | --- |
| How many places keep a cache? | A count inside the model |
| How much does each place keep? | A count and a vector length |
| How many bytes is each number? | A numeric format |

This unit is about picking the right fields. The full byte calculation comes next.

> [!question] Entry Prediction  
> Here are five lines from a Llama-3.1-8B config. The word **head** is explained below, but guess first.
>
> 
>
```json
"hidden_size": 4096,
"num_hidden_layers": 32,
"num_attention_heads": 32,
"num_key_value_heads": 8,
"torch_dtype": "bfloat16"
```
>
> There are two head counts, 32 and 8. Which one do you think sizes the KV cache, and why?

> [!check]- Answer & Why  
> **8, from `num_key_value_heads`.** The cache holds only keys and values, and this field counts how many separate sets of them the model makes. The name `num_attention_heads` sounds like it covers all of attention, but in this comparison it counts the **query** side, which is not what gets cached.

### Chunked Structure & Dual Coding

Public copies of the Llama-3.1-8B-Instruct config list a hidden size of 4096, 32 hidden layers, 32 attention heads, 8 key/value heads, and bfloat16. Take these one idea at a time. [huggingface](https://huggingface.co/michaelfeil/Meta-Llama-3.1-8B-Instruct-262k-mid-lr/blob/main/config.json)

#### Chunk 1: Layer count

A transformer is a stack of layers. `num_hidden_layers` says how tall the stack is: **32**.

Each layer does its own attention over earlier tokens, so each layer has its own keys and values to keep. A model with twice as many layers, all else equal, has a cache twice as big.

#### Chunk 2: Heads and head dimension

Inside one layer, attention is split into several parallel, independent lookups over the earlier tokens. Each lookup is an **attention head**, and each can learn to pay attention to different things.

The **head dimension** (`head_dim`) is how many numbers are in one head's key vector. The value vector has the same length in these models. For Llama-3.1-8B it is **128**.

You may not see `head_dim` in the file. Some copies write it out as 128, while others leave it to be worked out: [huggingface](https://huggingface.co/Sumail/Llama-3.1-8B-Instruct-125m-4bit/blob/main/config.json)

$$
\text{head\_dim} = \frac{\text{hidden\_size}}{\text{num\_attention\_heads}} = \frac{4096}{32} = 128
$$

Here **hidden size** is the length of the vector that represents one token as it passes between layers.

**Rule: if `head_dim` is written, use it. Divide only when it is missing.** The division is a convention, and some models break it.

#### Chunk 3: Query heads vs key/value heads

|  | Query | Key and value |
| --- | --- | --- |
| Job | What the current token is looking for | What earlier tokens offer |
| Needed later? | No, used and discarded | Yes, by every later token |
| Cached? | **No** | **Yes** |
| Config field | `num_attention_heads` = 32 | `num_key_value_heads` = 8 |

#### Chunk 4: Grouped-query attention

How can there be 32 query heads but only 8 key/value heads? Several query heads **share** one key/value head. This design is **grouped-query attention (GQA)**.

$$
\frac{32 \text{ query heads}}{8 \text{ KV heads}} = 4 \text{ query heads per KV head}
$$

```mermaid
flowchart LR
    subgraph L["Inside ONE layer (the same pattern repeats in all 32)"]
        direction TB
        Q1["Query heads 1–4<br/>not cached"] -->|all read| K1["KV head 1<br/>CACHED"]
        Q2["Query heads 5–8<br/>not cached"] -->|all read| K2["KV head 2<br/>CACHED"]
        M["Groups 3 to 7<br/>same pattern"]
        Q8["Query heads 29–32<br/>not cached"] -->|all read| K8["KV head 8<br/>CACHED"]
    end
```

The four query heads in a group still ask four different questions. They just search the same stored keys and values.

| Design | KV heads, with 32 query heads | Relative cache size |
| --- | --- | --- |
| **Multi-head attention** (no sharing) | 32 | 1 |
| **Grouped-query attention** | 8 | 1/4 |
| **Multi-query attention** (one shared) | 1 | 1/32 |

A smaller cache takes less VRAM and means fewer bytes to read at each decode step. GQA is a middle ground that aims to keep quality close to multi-head attention while getting most of the savings of multi-query attention.

#### Chunk 5: Bytes per element

`bfloat16` means **2 bytes** per number (newer config files may call the field `dtype`). So one key vector is:

$$
128 \text{ elements} \times 2 \text{ bytes} = 256 \text{ bytes}
$$

One value vector is another 256 bytes.

This field describes how the **weights** are stored. The **cache** format is a setting in the serving engine (the software that runs the model). It often follows the model's format by default, but it can be set differently, so check the engine's settings or startup log.

### Worked Example: Reading Llama-3.1-8B

| Step | Read | Result | Why |
| --- | --- | --- | --- |
| 1 | `num_hidden_layers` | 32 | Every layer keeps its own cache |
| 2 | `num_key_value_heads` | 8 | Only keys and values are stored |
| 3 | `head_dim`, or 4096 ÷ 32 | 128 | Sets the length of each stored vector |
| 4 | Cache format (here the default, bfloat16) | 2 bytes | Turns numbers into bytes |

Notice step 3. The 32 from `num_attention_heads` is used **to find the vector length**, and never as the number of cached heads.

### Faded Example: A config that breaks the shortcut

A public copy of the Mistral-Nemo-Instruct config contains these values: [huggingface](https://huggingface.co/unsloth/Mistral-Nemo-Instruct-2407/raw/9d993306b3c4f155a44837431e4323efd63f579c/config.json)

```json
"head_dim": 128,
"hidden_size": 5120,
"num_attention_heads": 32,
"num_hidden_layers": 40,
"num_key_value_heads": 8,
"torch_dtype": "bfloat16"
```

> [!question] Fill in the four values  
> Layers = ? Cached heads = ? Head dimension = ? Bytes per element (default cache format) = ?

> [!check]- Answer & Why
>
> - **Layers: 40**, one cache per layer.
> - **Cached heads: 8**, from the key/value field.
> - **Head dimension: 128**, because it is written in the file.
> - **Bytes per element: 2**, from bfloat16.
>
> The trap is that $5120 \div 32 = 160$. That is wrong here, because an explicit `head_dim` overrides the division. Using 160 would overstate the cache by 25%.

### Discriminative Contrast

| Confusable pair | First twin | Second twin | How to tell them apart |
| --- | --- | --- | --- |
| Head counts | `num_attention_heads`: query heads | `num_key_value_heads`: cached heads | "key_value" matches "KV cache" |
| Lengths | `hidden_size`: one token's vector between layers (4096) | `head_dim`: one head's key vector (128) | The cache uses the per-head length |
| Formats | Weight format | Cache format | One stores the model, the other stores the request's history |

**Misconception to drop: "KV-cache size comes from the number of attention heads."** For Llama-3.1-8B, using 32 instead of 8 makes your estimate **4 times too large**, and every hardware decision built on it inherits the error.

The mistake can hide on older designs. Llama-2-7B has 32 of each, so either field gives the right answer there. Also, if a Llama-style config has **no** `num_key_value_heads` field, the standard loading library treats it as equal to `num_attention_heads`: no sharing.

Other fields, such as `vocab_size` or `max_position_embeddings` (the longest text the model supports), do not set the size of any token's cache entry.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Read an unseen config  
> This is an invented model. Give the four cache-sizing values and the number of query heads per KV head.
>
> 
>
```json
"hidden_size": 3584,
"num_hidden_layers": 28,
"num_attention_heads": 28,
"num_key_value_heads": 4,
"torch_dtype": "bfloat16"
```

> [!check]- Answer & Why  
> **28 layers, 4 KV heads, head dimension 128, 2 bytes** (assuming the cache follows the model format).
>
> `head_dim` is missing, so $3584 \div 28 = 128$. The sharing ratio is $28 \div 4 = 7$ query heads per KV head. The 28 query heads help you find the head dimension, but they are not stored.

> [!question] 2. Which cache is bigger?  
> Model A has 32 query heads and 16 KV heads. Model B has 64 query heads and 8 KV heads. Layers, head dimension and cache format are identical.

> [!check]- Answer & Why  
> **Model A's cache is twice as big.** Only the KV heads are stored: 16 against 8. Model B's extra query heads add computation, not stored keys and values.

> [!question] 3. The tempting edit  
> To save VRAM, a teammate wants to change `num_key_value_heads` from 8 to 4 in the config of an already trained model. What is wrong with this?

> [!check]- Answer & Why  
> **The config describes the weights; it is not a tuning knob.** The weights were trained with 8 KV heads, and their shapes match that number. Changing the field creates a mismatch, so the model fails to load or does not work properly. GQA is chosen when the model is designed and trained.

> [!question] 4. Weights vs cache  
> A team switches to a version of the model with 4-bit weights. Can you assume the KV cache is now 4-bit too?

> [!check]- Answer & Why  
> **No.** Weight format and cache format are separate. Compressing the weights does not by itself compress the cache. Check the engine's cache setting; if the cache is still bfloat16, each element still takes 2 bytes.

### Retention Anchors

- **Cache-sizing fields:** layers, **KV** heads, head dimension, cache bytes per element.
- **Llama-3.1-8B:** 32 layers, 32 query heads, **8 KV heads**, head dimension 128, bfloat16.
- **Query heads ask; key/value heads are remembered.**
- **GQA:** several query heads share one KV head (32 ÷ 8 = 4).
- **Written `head_dim` beats `hidden_size ÷ num_attention_heads`.**
- **Weight format ≠ cache format.**
