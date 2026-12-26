## Exact Token Matching and Block Boundaries

### Advance Organizer

**Goal:** write a function that predicts exactly how many tokens of a new request will be **cache hits**, meaning tokens whose KV cache entries are reused instead of computed again.

**Refreshers**

- **JSON Lines logs (ch00.it09):** each line of the file is one JSON record, so you can loop over the lines and parse each into a dictionary.
- **Shared prefixes (ch05.it01):** when requests begin with the same tokens, the server can reuse the KV blocks for that opening and skip its prefill.

**Link back to the token loop (ch00.it07):** the model works on **token IDs** (the integers the tokenizer produces), and it generates output one token at a time. Caching operates on those integers, not on sentences or meanings.

**When to use this procedure:** prefix caching is enabled, and you want to predict the `cached_tokens` value in a server log, or explain why it is lower than you expected. Throughout, assume one server process whose memory still holds every block it has stored.

> [!question] Entry Prediction  
> The server groups tokens into blocks of **4**. For this lesson, each word or punctuation mark is one token (real tokenizers split text differently).
>
> - **A (sent first):** `You are a billing helper . Answer in one short paragraph . Why was I charged twice ?`
> - **B:** the same as A, but `twice` becomes `late`.
> - **C:** the same as A, but `helper` becomes `assistant`.
>
> Each prompt has 18 tokens. How many tokens of B, and of C, are cache hits?
>
> > [!check]- Answer & Why  
> > **B: 16 hits. C: 4 hits.**
> >
> > B's change comes late, so all four full blocks before it are reused. C means the same as A, but its 5th token has a different ID. That breaks the match in the second block and every block after it. Meaning plays no part, and a change does not erase the work *before* it.

### Conceptual Why + Worked Example

**Rule 1: the match must be exact, from the first token**

A token's KV entries are computed using that token and every token before it (attention over earlier tokens). So stored entries are valid for a new request only if **the token and its whole history are identical**.

A similar history is not enough. The stored numbers were computed from specific token IDs.

**Rule 2: blocks are identified by a chain of hashes**

A **hash function** turns any input into a short, fixed-length fingerprint. The same input always gives the same fingerprint, and a different input gives a different one for all practical purposes.

The server keeps a dictionary from fingerprint to stored KV block. Each block's fingerprint is made from two things:

1. The **parent** fingerprint (that of the block before it).
2. The token IDs inside this block.

Because the parent was built from *its* parent, one fingerprint stands for the entire history. This is the hash-based design used by vLLM, a widely used open-source serving engine, which hashes each block from its own tokens plus the preceding prefix. [docs.vllm.ai](https://docs.vllm.ai/en/stable/design/prefix_caching/)

**Rule 3: only full blocks are reusable**

A block with empty slots gets no entry in the dictionary, so it cannot be found. vLLM caches full blocks only. [docs.vllm.ai](https://docs.vllm.ai/en/v0.8.0/design/v1/prefix_caching.html)

**Worked example: the three requests as numbers**

Token IDs below are invented for teaching.

| Request | Block 0 | Block 1 | Block 2 | Block 3 | Leftover |
| --- | --- | --- | --- | --- | --- |
| A | 11 12 13 14 | 15 16 17 18 | 19 20 21 16 | 22 23 24 25 | 26 27 |
| B | 11 12 13 14 | 15 16 17 18 | 19 20 21 16 | 22 23 24 25 | **28** 27 |
| C | 11 12 13 14 | **29** 16 17 18 | 19 20 21 16 | 22 23 24 25 | 26 27 |

```mermaid
flowchart TD
    R["Start of prompt"] --> H0["H0: tokens 11 12 13 14<br/>stored by A, reused by B and C"]
    H0 --> H1["H1: tokens 15 16 17 18<br/>stored by A, reused by B"]
    H1 --> H2["H2: tokens 19 20 21 16<br/>reused by B"]
    H2 --> H3["H3: tokens 22 23 24 25<br/>reused by B"]
    H0 --> C1["C1: tokens 29 16 17 18<br/>MISS"]
    C1 --> C2["C2: tokens 19 20 21 16<br/>MISS, parent differs"]
    C2 --> C3["C3: tokens 22 23 24 25<br/>MISS, parent differs"]
```

Look at C2. It holds the **same four tokens** as A's block 2, yet it misses, because its parent is C1 rather than H1.

**The function**

In Python, `tokens[a:b]` takes the items from position `a` up to, but not including, `b`. The operator `//` divides and rounds down.

```python
import hashlib

def block_hash(parent, block):
    # Why: the parent goes into the input, so history is part of the identity.
    text = parent + "|" + ",".join(str(t) for t in block)
    return hashlib.sha256(text.encode()).hexdigest()  # the fingerprint

def chain(tokens, size):
    hashes = []
    parent = "start"                       # the first block has no real parent
    for i in range(len(tokens) // size):   # Why //: full blocks only
        block = tokens[i * size : (i + 1) * size]
        parent = block_hash(parent, block)
        hashes.append(parent)
    return hashes

def remember(cache, computed_tokens, size):
    for h in chain(computed_tokens, size):
        cache[h] = True                    # a server stores the block's location

def cached_tokens(cache, prompt, size):
    usable = prompt[: len(prompt) - 1]     # Why: at least 1 token must be computed
    hits = 0
    for h in chain(usable, size):          # Why in order: the reuse is a prefix
        if h not in cache:
            break                          # first miss ends the reuse
        hits += size
    return hits
```

Why hold back one token? To produce the first output token, the model must run at least one prompt token through its layers. vLLM therefore limits a hit to the prompt length minus one. [docs.vllm.ai](https://docs.vllm.ai/en/v0.12.0/api/vllm/v1/core/kv_cache_manager/)

**Run it**

```python
A = [11,12,13,14, 15,16,17,18, 19,20,21,16, 22,23,24,25, 26,27]
B = A[:16] + [28, 27]
C = A[:4] + [29] + A[5:]

cache = {}
print(cached_tokens(cache, A, 4))  # 0   (nothing stored yet)
remember(cache, A, 4)
print(cached_tokens(cache, B, 4))  # 16  (compute 2)
print(cached_tokens(cache, C, 4))  # 4   (compute 14)
```

For simplicity, this demonstration stores only A's prompt and ignores output tokens. A matching server log would read:

```json
{"request": "A", "prompt_tokens": 18, "cached_tokens": 0}
{"request": "B", "prompt_tokens": 18, "cached_tokens": 16}
{"request": "C", "prompt_tokens": 18, "cached_tokens": 4}
```

**The same rule as one equation**

Let $B$ be the block size, $N$ the new prompt length, and $L$ the number of leading tokens it shares with the best-matching stored sequence.

$$
\text{hits} = B \times \left\lfloor \frac{\min(L,\ N-1)}{B} \right\rfloor
$$

The symbol $\lfloor \cdot \rfloor$ means "round down", and $\min$ picks the smaller value. For C: $L = 4$, so hits $= 4 \times \lfloor 4/4 \rfloor = 4$.

**What a block weighs**

Take a model with 32 layers, 8 key/value heads, head dimension 128 and 2 bytes per element (the shape of Llama 3.1 8B at 16-bit precision).

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes per token} = 128 \text{ KiB}
$$

With 16-token blocks, one block is $16 \times 128 \text{ KiB} = 2 \text{ MiB}$. On a hit, the new request's block table points to that existing 2 MiB block. No second copy is made, and prefill is skipped for those 16 tokens.

### Faded Example

The block size is now **16**, using the model above. One earlier request left **100 computed tokens** in the cache. A new prompt has **120 tokens**. Its first 70 match the earlier ones, and token 71 differs.

> [!question] Fill in the missing steps  
> **Step 1 (done for you):** the usable limit is $N - 1 = 119$ tokens.
>
> **Step 2:** the matching length that counts is $\min(\_\_\_, \_\_\_) = \_\_\_$.
>
> **Step 3:** the number of reusable blocks is $\lfloor \_\_\_ / 16 \rfloor = \_\_\_$.
>
> **Step 4:** cached tokens $= \_\_\_$, and tokens to prefill $= \_\_\_$.
>
> **Step 5:** KV memory reused rather than duplicated $= \_\_\_$ MiB.
>
> **Step 6:** in `block_hash`, what goes wrong if you remove `parent` from `text`?
>
> > [!check]- Answer & Why  
> > **Step 2:** $\min(70, 119) = 70$. The difference comes well before the end, so it sets the limit.
> >
> > **Step 3:** $\lfloor 70/16 \rfloor = 4$. Tokens 65 to 70 match, but they sit in a block that also contains differing tokens.
> >
> > **Step 4:** $4 \times 16 = 64$ cached, and $120 - 64 = 56$ to prefill. You lose 6 matching tokens to the block boundary.
> >
> > **Step 5:** $4 \times 2 = 8$ MiB.
> >
> > **Step 6:** two blocks with the same tokens but different histories would get the same fingerprint. The server could then reuse KV entries computed from the wrong context. In the diagram, C2 would falsely match A's block 2.

### Boundary Conditions & Failure Modes

**An identical repeat is not a 100% hit.** With $B = 16$, resending a 160-token prompt gives $16 \times \lfloor 159/16 \rfloor = 144$ hits. The entire last block is computed again, because only whole blocks can be reused and at least one token must run.

**Identical-looking text can give different tokens.** An extra space, a changed capital letter or a different line break can change the IDs. The server also applies a **chat template** (wrapper text and markers added around your messages) before tokenizing. Compare the final token IDs, not the strings you typed.

**Identical tokens can still miss.** Engines may add other values to the hash. In vLLM these include adapter IDs and fingerprints of image or audio inputs. (An adapter is a small add-on set of weights that changes the model's behaviour.) Different weights or images mean the stored KV entries do not apply. [docs.vllm.ai](https://docs.vllm.ai/en/v0.8.0/design/v1/prefix_caching.html)

**Output tokens can be cached too.** Generated tokens that were fed back into the model have KV entries. The **final** output token is never fed back, so it has none. A follow-up request can reuse the history only if it tokenizes to the same IDs.

**Block size and matching rules vary.** Read your engine's configured block size. A hosted API may have its own minimum length or step size, so check its documentation before applying this equation.

**The prediction assumes the blocks are still there.** If caching is off, or a block is no longer stored, actual hits will be lower.

**Debugging a low `cached_tokens` value**

Save the token IDs of two requests, then find where they first differ. `zip` walks two lists side by side.

```python
def shared_length(a, b):
    n = 0
    for x, y in zip(a, b):
        if x != y:
            break
        n += 1
    return n   # tokens[n] is the first difference, if both lists reach it
```

Put this value into the equation as $L$. If the result matches the log, inspect the text around position `n`. If it does not, check the block size, the extra hash values and whether the blocks were still stored.

### Exit Check (Unassisted Problem & Transfer)

Use $B = 16$ and 2 MiB per block. Do these by hand.

> [!question] Problem 1: the second turn of a chat  
> Turn 1 had a 200-token prompt and generated 40 output tokens. Turn 2 sends a 270-token prompt: the same 200 tokens, then the same 40 output tokens, then 30 new ones. Nothing else was cached before turn 1. How many tokens of turn 2 are cache hits?
>
> > [!check]- Answer & Why  
> > **224 hits, so 46 tokens are prefilled.**
> >
> > Turn 1 computed KV entries for $200 + 39 = 239$ tokens, because the 40th output token was never fed back. So $L = 239$ and $N - 1 = 269$.
> >
> > $16 \times \lfloor 239/16 \rfloor = 16 \times 14 = 224$.
> >
> > The trap is using $L = 240$, which gives 240. The 15th block holds only 15 computed tokens after turn 1, so it is not full.

> [!question] Problem 2 (transfer): a typo fix is deployed  
> Every request begins with a 2,000-token system prompt, followed by a 50-token question. Someone fixes a typo that changes only token number 40, and the total length stays the same. The old version is fully cached.
>
> 1. How many hits does the first request after the fix get?
> 2. A second request then arrives with the fixed system prompt and a question that differs from its first token. How many hits does it get?
> 3. Ignoring output tokens, how much new KV memory did the first request's prompt blocks add?
>
> > [!check]- Answer & Why  
> > **1. 32 hits.** $L = 39$, so $16 \times \lfloor 39/16 \rfloor = 32$. Only the two blocks before the changed block survive.
> >
> > **2. 2,000 hits.** The first request stored a new chain. Now $L = 2{,}000$ and $N - 1 = 2{,}049$, so $16 \times \lfloor 2000/16 \rfloor = 2{,}000$. The edit cost one round of prefill. It did not disable caching.
> >
> > **3. 252 MiB.** The 2,050-token prompt has $\lfloor 2050/16 \rfloor = 128$ full blocks. Two are shared with the old version, so $126 \times 2 = 252$ MiB is new. The old chain also still occupies memory under the assumption used here.

### Retention Anchors

**Invariants**

- Reuse means an exact token-ID match, unbroken from the first token.
- A block's fingerprint covers its parent and its own tokens, so it stands for the whole history.
- Hits come in whole blocks and are at most $N - 1$.

**Decision triggers**

- "How many tokens will hit?" Find $L$, cap it at $N - 1$, then round down to a block boundary.
- "Why is `cached_tokens` low?" Compare token IDs and locate the first difference.

**Error traps**

- "These prompts mean the same thing." Meaning is never compared.
- "One change throws away everything." Full blocks before the change remain reusable.
- "These later tokens are identical, so they hit." Not after an earlier mismatch.
- "An exact repeat hits 100%." At least one token, and possibly a whole block, is recomputed.

**Next Steps:** ch05.it03, *Restructuring Prompts for Cache Hits*, applies this prediction rule to the design of real prompts.
