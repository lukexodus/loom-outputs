## PagedAttention: Fixed Blocks and a Block Table

### Advance Organizer

**Where you are:** Chapter 4, fitting more requests onto one GPU. The KV cache stores the key and value vectors of earlier tokens, so the model spends memory to avoid recomputing them.

**Refreshers:**

- A JSON Lines log holds one JSON record per line, which you read in a loop.
- Contiguous reservation gives each request one unbroken stretch of memory sized for the maximum length. That leaves unused space inside reservations (internal fragmentation) and can leave free gaps too small to use (external fragmentation).

**Problem solved here:** how to stop holding memory for tokens that don't exist yet. The fix is called **PagedAttention**, a way of storing the KV cache in small equal pieces.

> [!question] Entry Prediction  
> Three requests end up storing 35, 73 and 19 tokens. Memory is handed out in groups of 16 token slots, only when needed.
>
> 1. How many empty slots does each request hold when it finishes?
> 2. Does one cached token now take fewer bytes?

> [!check]- Answer & Why
>
> 1. **13, 7 and 13.** The requests need 3, 5 and 2 groups (48, 80 and 32 slots). Only the last group of each can be partly empty.
> 2. **No.** A token's bytes depend on the model's shape and number format. Grouping changes where tokens are put and when space is claimed.

### Concrete-to-Abstract Model

#### The case: a full GPU that is mostly empty

A **gateway** (the front service that receives requests and forwards them to model servers) logs three requests:

```json
{"request_id": "A", "prompt_tokens": 20, "output_tokens": 15}
{"request_id": "B", "prompt_tokens": 50, "output_tokens": 23}
{"request_id": "C", "prompt_tokens": 7, "output_tokens": 12}
```

The server reserves 2,048 token slots for each. The model is shaped like Llama 3 8B: 32 layers, 8 KV heads, head dimension 128, 2 bytes per element.

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 = 128\ \text{KiB}
$$

So each reservation is $2{,}048 \times 128$ KiB $= 256$ MiB. An illustrative memory snapshot, with all three at their final lengths, reads:

```text
kv_reserved_mib=768.0   kv_filled_mib=15.9    # about 2% filled
```

With a 16 GiB KV budget, only $16{,}384 / 256 = 64$ requests can hold reservations. A busy period might then show this illustrative queue-wait histogram:

| Queue wait | Requests |
| --- | --- |
| 0 to 0.1 s | 610 |
| 0.1 to 1 s | 90 |
| 1 to 2 s | 40 |
| 2 to 5 s | 210 |
| over 5 s | 50 |

The second hump is a hidden population. In this scenario, those requests waited for a reservation to free up, and that wait is part of their TTFT.

This waste is not only a toy effect. In the servers that Kwon and colleagues measured for the 2023 PagedAttention paper, roughly 62% to 80% of KV memory held no token data. [par.nsf.gov](https://par.nsf.gov/servlets/purl/10552442)

#### The picture

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Left panel shows three long memory strips that are mostly empty. Right panel shows a grid of equal tiles where each request owns a few scattered tiles, listed in order by a block table, with only the last tile of each partly filled and other tiles free.](Attachments/ch04_it02_v1.png)
*Same three requests: large reserved gaps (left) versus small blocks found through a table (right). Schematic, not to scale.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

In the **contiguous reservation** panel, the **empty reserved space** belongs to one request, so nobody else can use it. In the other panel, memory is cut into **fixed-size blocks**. Unclaimed **free blocks** are available to any request. Each request's only held-but-empty space is in its **partly filled last block**.

#### Three new ideas

1. **Fixed-size KV block:** a chunk of GPU memory holding the keys and values, for all layers, of exactly $B$ tokens. With $B = 16$, one block is $16 \times 128$ KiB $= 2$ MiB.
2. **Block table:** one list per request. Entry 0 says where the request's first 16 tokens live, entry 1 the next 16, and so on. The list position is the **logical** block number (order in the text). The stored value is the **physical** block number (place in memory).
3. **On-demand allocation:** a request claims a new block only when its next token has nowhere to go.

Sixteen tokens was the original vLLM choice, a balance between efficient GPU use and limited tail waste. vLLM is the serving engine that introduced PagedAttention. Treat block size as a setting and check what your engine uses. [arxiv](https://arxiv.org/pdf/2309.06180)

Here are the tables at decode step 14 of the run below:

```mermaid
flowchart LR
  subgraph TA["Block table for A"]
    a0["logical 0"]
    a1["logical 1"]
    a2["logical 2"]
  end
  subgraph TB["Block table for B"]
    b0["logical 0"]
    b1["logical 1"]
    b2["logical 2"]
    b3["logical 3"]
  end
  subgraph POOL["Physical blocks in GPU memory"]
    p0["0: A"]
    p1["1: A"]
    p2["2: B"]
    p3["3: B"]
    p4["4: B"]
    p5["5: B"]
    p6["6: A"]
    p7["7: free"]
  end
  a0 --> p0
  a1 --> p1
  a2 --> p6
  b0 --> p2
  b1 --> p3
  b2 --> p4
  b3 --> p5
```

A's blocks are 0, 1 and 6. They are not next to each other, and that is fine because the table preserves their order.

**Invariant for this allocator:** a live request storing $n$ tokens holds exactly

$$
\text{blocks} = \left\lceil \frac{n}{B} \right\rceil, \qquad \text{empty slots} = \text{blocks} \times B - n \le B - 1
$$

Here $\lceil \cdot \rceil$ means "round up". Every physical block is either free or listed in exactly one request's table.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a toy allocator

The toy tracks only *where* tokens go and stores no real vectors. Save the three log lines as `requests.jsonl` and this as `blocks.py`:

```python
import json

BLOCK_SIZE = 16                        # tokens per block
NUM_BLOCKS = 8                         # size of the toy pool
BYTES_PER_TOKEN = 2 * 32 * 8 * 128 * 2

free_blocks = list(range(NUM_BLOCKS))  # physical block numbers 0..7
block_table = {}                       # request_id -> list of physical blocks
length = {}                            # request_id -> tokens stored so far

def append_token(rid):
    if length[rid] % BLOCK_SIZE == 0:  # no block yet, or last one is full
        free_blocks.sort()
        block = free_blocks.pop(0)     # take the lowest-numbered free block
        block_table[rid].append(block)
        print(f"  {rid} token {length[rid] + 1}: takes block {block}")
    length[rid] += 1

def locate(rid, position):             # position counts from 0
    logical = position // BLOCK_SIZE   # which block in the request's order
    offset = position % BLOCK_SIZE     # which slot inside that block
    return block_table[rid][logical], offset

def finish(rid):
    held = len(block_table[rid]) * BLOCK_SIZE
    waste = held - length[rid]
    mib = waste * BYTES_PER_TOKEN / 1024**2
    print(f"  {rid} done: table={block_table[rid]} stored={length[rid]} "
          f"held={held} waste={waste} ({mib} MiB)")
    free_blocks.extend(block_table.pop(rid))  # return blocks to the pool

with open("requests.jsonl") as f:
    requests = [json.loads(line) for line in f]

remaining = {}
print("prefill")
for r in requests:
    rid = r["request_id"]
    block_table[rid], length[rid] = [], 0
    remaining[rid] = r["output_tokens"]
    for _ in range(r["prompt_tokens"]):
        append_token(rid)

step = 0
while remaining:                       # each step: one token per live request
    step += 1
    print(f"decode step {step}")
    for rid in list(remaining):
        append_token(rid)
        remaining[rid] -= 1
        if remaining[rid] == 0:
            finish(rid)
            del remaining[rid]
```

#### Why each part exists

1. **`free_blocks`** works because all blocks are the same size. Any free block can serve any request, so no gap is ever "too small".
2. **`% BLOCK_SIZE == 0`** is the on-demand rule. `%` gives the remainder, so it is zero at 0, 16, 32 and so on, exactly when the request has no empty slot.
3. **`locate`** is how attention finds an earlier token. `//` divides and drops the remainder. The table turns the logical block into a physical one.
4. **`finish`** returns blocks at once, so another request can take them.

The toy adds prompt tokens one by one. A real engine can claim all the prompt's blocks together.

#### The run

Decode steps where nothing is allocated or finished are omitted:

```text
prefill
  A token 1: takes block 0
  A token 17: takes block 1
  B token 1: takes block 2
  B token 17: takes block 3
  B token 33: takes block 4
  B token 49: takes block 5
  C token 1: takes block 6
decode step 10
  C token 17: takes block 7
decode step 12
  C done: table=[6, 7] stored=19 held=32 waste=13 (1.625 MiB)
decode step 13
  A token 33: takes block 6
decode step 15
  A done: table=[0, 1, 6] stored=35 held=48 waste=13 (1.625 MiB)
  B token 65: takes block 0
decode step 23
  B done: table=[2, 3, 4, 5, 0] stored=73 held=80 waste=7 (0.875 MiB)
```

Follow block 6: C used it, freed it, then A reused it. B's fifth block is physical block 0, which sits *before* its first block in memory.

#### What changed

This course counts prompt plus output tokens as stored.

| Request | Stored | Empty slots, contiguous | Empty slots, paged |
| --- | --- | --- | --- |
| A | 35 | 2,013 | 13 |
| B | 73 | 1,975 | 7 |
| C | 19 | 2,029 | 13 |
| **Total** | **127** | **6,017 (752.1 MiB)** | **33 (4.1 MiB)** |

The pool was only 8 blocks (16 MiB), compared with 768 MiB of reservations. All 8 were in use during steps 10 to 12. This run never needed a ninth; running out is the next unit.

#### Faded practice

> [!question] Fill the gaps  
> Request D has 130 prompt tokens and 47 output tokens. $B = 16$, 128 KiB per token.
>
> 1. Complete: `if length[rid] % BLOCK_SIZE == ___:`
> 2. How many blocks does D hold at the end, and how many MiB are empty?
> 3. D's table begins `[12, 4, 9, ...]`. Where is the token at position 37 (counting from 0)?

> [!check]- Answer & Why
>
> 1. **`0`.** A zero remainder means every held block is full (or there are none).
> 2. $n = 177$, so $\lceil 177/16 \rceil = 12$ blocks, or 192 slots. That leaves 15 empty slots $= 15 \times 128$ KiB $=$ **1.875 MiB**. This is the worst case, because token 177 opened a new block for itself alone.
> 3. $37 // 16 = 2$ and $37 \% 16 = 5$. Entry 2 of the table is 9, so it is in **physical block 9, slot 5**. Slots also count from 0.

#### Misconception repair: "PagedAttention compresses the cache"

**It does not.** The block size appears nowhere in the bytes-per-token formula. A token costs 128 KiB before and after.

Take a 1,000-token sequence on this model:

|  | Token data | Memory held |
| --- | --- | --- |
| Contiguous (2,048 slots) | 125 MiB | 256 MiB |
| Paged (63 blocks) | 125 MiB | 126 MiB |

The token data is identical. Only the **held-but-empty** space shrinks, from 131 MiB to 1 MiB. The block table is a small *extra* cost, and reading through it adds work on the GPU. The gain is room for more requests, not smaller tokens or a faster single request. [arxiv](https://arxiv.org/pdf/2309.06180)

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A different model has 40 layers, 8 KV heads, head dimension 128 and 2-byte elements. The KV budget is 10 GiB. The server currently reserves 4,096 slots per request. Telemetry shows each live request is storing about 600 tokens, and many requests wait in the queue.
>
> 1. How many such requests fit with contiguous reservation, and how many with 16-token blocks?
> 2. A teammate says, "Paging shrinks each token, so single-request TPOT will drop." Correct them.
> 3. Why might TTFT improve anyway, and when would it not?

> [!check]- Answer & Why
>
> 1. Per token: $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$ bytes $= 160$ KiB.
>    - **Contiguous:** $4{,}096 \times 160$ KiB $= 640$ MiB each, and $10{,}240 / 640 =$ **16 requests**.
>    - **Paged:** one block is 2.5 MiB, so the pool has 4,096 blocks. Each request needs $\lceil 600/16 \rceil = 38$ blocks, and $4{,}096 / 38$ rounds **down** to **107 requests**.
>    - Block count per request rounds up, but the number of requests rounds down. The 107 is a snapshot: these requests keep growing, so it is not a safe admission limit.
> 2. A token is still 160 KiB. Paging changes neither the weight bytes read per decode step nor memory bandwidth, so it does not lower the single-request decode floor. Table lookups add some work. Running many more requests together can even raise TPOT, since each step processes more of them.
> 3. TTFT includes queue wait. If requests were queuing because reservations filled KV memory, more of them can now start. If queue wait was already near zero, or something other than KV memory was the limit, paging would not remove the delay. A long TTFT caused by prefill on long prompts would also remain.

### Retention Anchors

**Core primitives**

- **Block:** a fixed number of token slots; all blocks are the same size.
- **Block table:** logical block number → physical block number, one list per request.
- **On-demand allocation:** claim a block only when the next token needs it, and free all blocks at finish.

**Causal edges**

- Equal-sized blocks → any free block fits any request → no external fragmentation in the block pool.
- Allocate on demand → empty held space is at most $B - 1$ slots per request.
- Less held-but-empty memory → more requests fit → less queue wait, **if** KV memory was the limit.

**Boundary conditions**

- Bytes per token do not change.
- A single decode step does not get faster from paging.
- Very short requests relative to $B$ waste a large *fraction* of their blocks.
- Blocks are still finite, and requests keep growing.
