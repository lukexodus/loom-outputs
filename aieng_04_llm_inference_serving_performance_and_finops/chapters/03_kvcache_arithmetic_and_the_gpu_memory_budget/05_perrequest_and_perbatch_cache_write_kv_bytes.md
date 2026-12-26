## Per-Request and Per-Batch Cache: Write kv_bytes()

### Advance Organizer

**Goal:** write `kv_bytes(config, tokens, sequences)` from scratch, and check its results by hand.

**What you already have** (one-sentence refreshers):

- **Sizing function (ch00.it03):** a Python function takes inputs as parameters, does the sizing arithmetic, and returns a number.
- **Per-token KV footprint (ch03.it04):** one token costs $2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times \text{bytes per element}$ bytes of KV cache.

**Words used here:**

- **Sequence:** one request's own stream of tokens, meaning its prompt plus the output generated for it.
- **Config:** the settings that describe a model's shape.
- **Context length:** the most tokens one sequence is allowed to hold.
- **Units:** 1 KiB = 1,024 bytes, 1 MiB = 1,024 KiB, and 1 GiB = 1,024 MiB.

**When to use this procedure:** you know a model's shape and want the KV-cache bytes held by some number of sequences.

**The path:** we need the cost of *one token* first, because a sequence is many tokens. We need the cost of *one sequence* next, because a server holds many sequences.

**The course config**, a teaching example used throughout:

| Setting | Value |
| --- | --- |
| Layers | 32 |
| Query heads | 32 |
| KV heads | 8 |
| Head dimension | 128 |
| Bytes per element | 2 |
| Context length | 131,072 tokens |

Its per-token cost is $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes, which is **128 KiB**.

> [!question] Entry Prediction  
> A teammate says: "The model supports 131,072 tokens, so all 32 of our concurrent users can use the full length at no extra cost."
>
> Predict how much KV cache those 32 sequences would hold if each one really reached 131,072 tokens. Write a number before opening the answer.

> [!check]- Answer & Why  
> **512 GiB.**
>
> One sequence holds $131{,}072 \times 128\text{ KiB} = 16\text{ GiB}$. There are 32 separate sequences, so $32 \times 16 = 512\text{ GiB}$.
>
> Context length is a **limit on tokens**. It does not supply any memory. Each token a sequence actually holds takes up bytes in VRAM.

---

### Conceptual Why + Worked Example

**Picture it first.** Each sequence has its own notebook. Every token adds one page to that notebook, and every page is the same size (128 KiB here). The total paper is page size × pages per notebook × number of notebooks.

The analogy maps a page to one token's keys and values, and a notebook to one sequence's cache. It stops working if notebooks could share pages. This unit assumes they do not.

```mermaid
flowchart LR
    C["Model config"] --> P["Bytes per token"]
    P --> S["Bytes per sequence"]
    T["Tokens held: prompt + output"] --> S
    S --> K["Total KV bytes"]
    N["Concurrent sequences"] --> K
```

#### Idea 1: Tokens held per sequence

A sequence holds cache for its **prompt tokens and its output tokens**:

$$
\text{tokens held} = \text{prompt tokens} + \text{output tokens so far}
$$

Take a request with a 6,000-token prompt that has generated 2,192 tokens.

| Step | Arithmetic | Why |
| --- | --- | --- |
| 1. Tokens held | $6{,}000 + 2{,}192 = 8{,}192$ | Both kinds of token are cached |
| 2. Bytes | $8{,}192 \times 131{,}072 = 1{,}073{,}741{,}824$ | Every token costs the same |
| 3. In GiB | $1{,}073{,}741{,}824 \div 1{,}073{,}741{,}824 = 1$ | 1 GiB is $1{,}024^3$ bytes |

So **8,192 tokens cost exactly 1 GiB** on the course config.

A fine point: the very last output token is never fed back into the model, so counting `prompt + output` is one token higher than strictly needed. We keep the simple sum.

> [!question] Checkpoint 1  
> A request has a 1,500-token prompt and has generated 548 tokens. How many tokens does it hold, and how many MiB is that?

> [!check]- Answer & Why  
> It holds $1{,}500 + 548 = 2{,}048$ tokens.
>
> $2{,}048 \times 128\text{ KiB} = 262{,}144\text{ KiB} = 256\text{ MiB}$.
>
> The prompt is included because later tokens attend to it, so its keys and values must be kept.

#### Idea 2: Concurrent sequences

**Concurrent sequences** means the number of sequences holding cache **at the same instant**. It is not requests per second, and it is not requests per day.

This connects to workload profiles (ch01.it09). Length distributions tell you how `tokens` varies between requests. Concurrency over time and spikes tell you how `sequences` varies. `kv_bytes()` prices **one instant** of that changing picture.

Here is an invented **telemetry** snapshot (measurements a server records) at one instant:

| Request | State | Prompt | Output so far | Tokens held in cache |
| --- | --- | --- | --- | --- |
| A | running | 6,000 | 2,192 | 8,192 |
| B | running | 500 | 300 | 800 |
| C | running | 30,000 | 2,768 | 32,768 |
| D | waiting | 4,000 | 0 | 0 |

D is waiting and has not started prefill, so we count no cache for it. Requests "in flight" can include waiting ones, so check the state before counting.

> [!question] Checkpoint 2  
> Requests arrive at 5 per second and spend 4 seconds in the system, so Little's Law gives 20 in flight on average. At one instant the dashboard shows exactly 20 in flight, 6 of them waiting. Each running sequence holds 2,048 tokens. What value goes into `sequences`, and what is the total?

> [!check]- Answer & Why  
> `sequences` is $20 - 6 = 14$.
>
> The total is $14 \times 256\text{ MiB} = 3{,}584\text{ MiB} = 3.5\text{ GiB}$.
>
> The arrival rate (5) is a flow of requests over time. Cache is held by sequences that exist right now.

#### Idea 3: Total KV footprint

When every sequence holds the same number of tokens:

$$
\text{total bytes} = \text{bytes per token} \times \text{tokens} \times \text{sequences}
$$

Now turn that into code. Here `tokens` means tokens held by **each** sequence.

```python
config = {
    "layers": 32,
    "query_heads": 32,
    "kv_heads": 8,
    "head_dim": 128,
    "bytes_per_element": 2,
}

def kv_bytes(config, tokens, sequences):
    # 2 = one key and one value
    # use kv_heads, because keys and values are stored per KV head
    per_token = (2 * config["layers"] * config["kv_heads"]
                 * config["head_dim"] * config["bytes_per_element"])
    # one sequence holds this many equal-sized token entries
    per_sequence = per_token * tokens
    # each sequence has its own cache
    return per_sequence * sequences

print(kv_bytes(config, 8192, 1))    # 1073741824   = 1 GiB
print(kv_bytes(config, 131072, 1))  # 17179869184  = 16 GiB
```

**Confirm by hand:** 131,072 is $16 \times 8{,}192$. Since 8,192 tokens cost 1 GiB, a full context costs **16 GiB**.

**Unequal lengths.** In the snapshot, A, B and C differ, so call the function once per running sequence and add the results:

```python
running = [
    {"prompt": 6000, "output": 2192},
    {"prompt": 500, "output": 300},
    {"prompt": 30000, "output": 2768},
]

total = 0
for r in running:
    tokens = r["prompt"] + r["output"]
    total = total + kv_bytes(config, tokens, 1)

print(total)  # 5473566720, about 5.10 GiB
```

By hand: $8{,}192 + 800 + 32{,}768 = 41{,}760$ tokens, and $41{,}760 \div 8{,}192 \approx 5.10\text{ GiB}$.

#### Why "full context for free" is wrong

| Sequences | 8,192 tokens each | 131,072 tokens each |
| --- | --- | --- |
| 1 | 1 GiB | 16 GiB |
| 8 | 8 GiB | 128 GiB |
| 32 | 32 GiB | 512 GiB |

The cost grows with **both** length and concurrency, and the two multiply.

---

### Faded Example

A different teaching config has 40 layers, 8 KV heads, head dimension 128, and 2 bytes per element. There are 16 sequences, each with a 3,000-token prompt and 1,096 output tokens so far.

> [!question] Fill in the blanks
>
> 1. Bytes per token $= 2 \times \_\_ \times \_\_ \times \_\_ \times \_\_ = \_\_$ bytes $= \_\_$ KiB
> 2. Tokens held per sequence $= \_\_ + \_\_ = \_\_$
> 3. Per sequence $= \_\_$ MiB
> 4. All sequences $= \_\_$ GiB
> 5. The call is `kv_bytes(config, ______, ______)`

> [!check]- Answer & Why
>
> 1. $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$ bytes $= 160$ KiB. The layer count changed, so the per-token cost changed.
> 2. $3{,}000 + 1{,}096 = 4{,}096$. Prompt and output are both held.
> 3. $4{,}096 \times 160\text{ KiB} = 655{,}360\text{ KiB} = 640$ MiB.
> 4. $16 \times 640 = 10{,}240$ MiB $= 10$ GiB.
> 5. `kv_bytes(config, 4096, 16)`. The second argument is tokens **per sequence**, so do not multiply it by 16 before passing it in.

---

### Boundary Conditions & Failure Modes

**Input mistakes** (examples use the course config):

| Mistake | What happens | Fix |
| --- | --- | --- |
| Passing prompt tokens only | Request A is counted as 6,000 instead of 8,192 | Add the output tokens |
| Using query heads (32) | The result is 4 times too large | Use KV heads (8) |
| Dropping the factor of 2 | The result is half the correct size | Count keys **and** values |
| Passing total tokens *and* a sequence count | Sequences are counted twice | `tokens` is per sequence |
| Mixing GB and GiB | 16 GiB gets reported as 16 GB, but it is about 17.18 GB | State the unit |

**Using a "typical" length.** Suppose three sequences hold 800, 800 and 32,768 tokens. The median (800) times 3 gives 2,400 tokens, but the real total is 34,368. For a snapshot, add the actual lengths.

**Where the function itself stops applying:**

- It assumes every layer keeps every token, with the same shape in each layer. For a model designed otherwise, a single multiplication gives the wrong answer.
- It assumes each sequence stores its own copy. If storage were shared between sequences, it would overcount.
- It returns **KV cache only**. Model weights are a separate footprint. Whether everything fits in VRAM is the next unit's question.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Exit 1: Build it from scratch
>
> 1. In a new text file, write `kv_bytes(config, tokens, sequences)` and save it.
> 2. By hand, show what 8,192 tokens and 131,072 tokens cost per sequence on the course config.
> 3. A new config has 24 layers, 16 query heads, 4 KV heads, head dimension 64, and 2 bytes per element. Twenty sequences each have a 7,000-token prompt and 1,192 output tokens. Find the total in GiB.

> [!check]- Answer & Why  
> **1. Function**
>
> 
>
```python
def kv_bytes(config, tokens, sequences):
    per_token = (2 * config["layers"] * config["kv_heads"]
                 * config["head_dim"] * config["bytes_per_element"])
    return per_token * tokens * sequences
```
>
> **2. Course config:** each token is 128 KiB.
>
> - $8{,}192 \times 128\text{ KiB} = 1{,}048{,}576\text{ KiB} = 1$ GiB.
> - 131,072 is 16 times as many tokens, so it costs 16 GiB.
>
> **3. New config**
>
> - Per token: $2 \times 24 \times 4 \times 64 \times 2 = 24{,}576$ bytes $= 24$ KiB. The 16 query heads are not used.
> - Tokens per sequence: $7{,}000 + 1{,}192 = 8{,}192$.
> - Per sequence: $8{,}192 \times 24\text{ KiB} = 192$ MiB.
> - Total: $20 \times 192 = 3{,}840$ MiB $= 3.75$ GiB.

> [!question] Exit 2: Transfer to two traffic spikes  
> Use the course config.
>
> - **Spike X:** 64 running chat sequences, each with a 768-token prompt and 256 output tokens.
> - **Spike Y:** 6 running document sequences, each with a 30,000-token prompt and 2,768 output tokens.
>
> Which spike holds more KV cache, and by what factor? What would a dashboard showing only the number of running requests lead you to believe?

> [!check]- Answer & Why
>
> - **X:** each sequence holds 1,024 tokens, or 128 MiB. $64 \times 128 = 8{,}192$ MiB $= 8$ GiB.
> - **Y:** each sequence holds 32,768 tokens, or 4 GiB. $6 \times 4 = 24$ GiB.
>
> **Y holds 3 times as much cache**, with fewer than a tenth as many requests.
>
> A request count alone suggests X is the heavier spike. Cache depends on **tokens × sequences**, so you need the lengths as well as the concurrency.

**Ready to move on?** You should be able to write the function without looking, and explain why each of its three factors is there.

---

### Retention Anchors

**Decision triggers**

- "How much cache does this request use?" → Add prompt and output, then call with `sequences = 1`.
- "How much does this batch use?" → Equal lengths: one call. Unequal lengths: loop and add.
- "Everyone gets the full context" → Multiply it out before agreeing.

**Invariants**

- Total = bytes per token × tokens per sequence × sequences.
- Doubling tokens doubles the bytes. Doubling equal-length sequences also doubles the bytes.
- Course config only: **128 KiB per token, 8,192 tokens = 1 GiB, 131,072 tokens = 16 GiB**.

**Common traps**

- Forgetting output tokens.
- Using query heads instead of KV heads.
- Treating arrival rate as concurrency.
- Treating context length as free memory.
