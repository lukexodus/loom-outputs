## Chapter 3 Synthesis: KV-Cache Arithmetic and the GPU Memory Budget

The chapter is one chain: **attention looks back → keys and values are stored → the config sets bytes per token → the GPU sets how many tokens fit → traffic lengths set how many requests fit.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Attention: each token reads itself and earlier tokens"] --> B["Old keys and values do not change"]
    B --> C["KV cache: store them and reuse them"]
    C --> D["Decode runs only the newest token"]
    D --> E["Each step reads the stored history: memory bandwidth limits it"]
    C --> F["Each processed token adds one slice per layer"]

    G["Model config: layers, KV heads, head dim"] --> H["b = 2 x layers x KV heads x head dim x bytes"]
    I["Cache data format"] --> H
    F --> H

    J["GPU memory V"] --> K["Cache budget C = V - weights - overhead - headroom"]
    H --> L["Token capacity T = floor(C / b)"]
    K --> L

    M["Prompt + output lengths"] --> N["Planning length per sequence"]
    L --> O["Concurrency per replica N = floor(C_tokens / length)"]
    N --> O

    P["Arrival rate x time in system"] --> Q["Demand: requests in flight"]
    O --> R["Replicas = ceil(demand / N)"]
    Q --> R
```

In the diagram, `C_tokens` means the same thing as $T$.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Weights **B:** KV cache | You mean the fixed model parameters | You mean stored vectors for this request's tokens | Believing the conversation lives in the weights, or that a loaded model has room to serve |
| **A:** Query heads **B:** KV heads | Deriving head dim (only if `head_dim` is absent) | Counting what is stored | With GQA at 32 vs 8, the cache estimate is 4× too high |
| **A:** Weight format **B:** Cache format | Sizing the weights | Sizing bytes per token | Assuming smaller weights mean a smaller cache per token |
| **A:** $V - W$ **B:** $C = V - W - O - H$ | Asking what is left after loading weights | Asking what the cache may use | Overpromising capacity |
| **A:** Token capacity $T$ **B:** Concurrency $N$ | Counting all tokens held at once | Counting requests at a stated length | Quoting "N users" with no length assumption |
| **A:** Median or average **B:** p95 or maximum | Describing typical or total traffic | Planning with margin (p95) or for every request at full length (max) | A few long requests fill the cache and others wait |
| **A:** Arrival rate $\lambda$ **B:** In flight $L$ | Counting new requests per second | Counting requests present at once | Sizing replicas while ignoring how long requests stay |
| **A:** $W$ for weights **B:** $W$ for time in system | In $V = W + O + H + C$ (bytes) | In $L = \lambda W$ (seconds) | Same letter, unrelated quantities |

### Interleaved Practice Set

> [!question] Problem 1: The "24 users" promise  
> A 24 GiB GPU serves Llama-3.1-8B (about 15 GiB of weights, 128 KiB of cache per token). Assume 1 GiB of overhead and 2 GiB of headroom.
>
> Total request lengths (prompt plus output) are: median 2,000, average 3,000, p95 8,000, maximum 32,000 tokens. The traffic is interactive with a long tail.
>
> A teammate says, "This GPU handles 24 concurrent users." How did they get that number, and what would you plan with instead?

> [!check]- Answer & Why  
> **Budget:** $C = 24 - 15 - 1 - 2 = 6$ GiB.
>
> **Token capacity:** 8,192 tokens fill 1 GiB, so $T = 6 \times 8{,}192 = 49{,}152$ tokens.
>
| Planning length | $N = \lfloor T / \text{length} \rfloor$ |
| --- | --- |
| Median, 2,000 | 24 |
| Average, 3,000 | 16 |
| p95, 8,000 | 6 |
| Maximum, 32,000 | 1 |
>
> The teammate used the **median**, which says nothing about how large the long requests are. For an interactive long-tail workload, **start at 6 and stress-test**. This is a starting point, not a guarantee that any six requests will fit. If every request must be able to reach full length at once, plan for 1.

> [!question] Problem 2: The forgetful assistant  
> A chat app sends only the last two messages to the model. Users complain that it forgets names given at the start. A colleague proposes a GPU with more VRAM "so the KV cache can remember more."
>
> 1. Will that fix it?
> 2. If the app instead adds 6,000 tokens of earlier history to each request, what is the extra cache per conversation at 128 KiB per token?

> [!check]- Answer & Why
>
> 1. **No.** The early messages are not in the input, so there is nothing to look back at. The weights do not store this conversation, and extra VRAM does not add missing tokens.
> 2. $6{,}000 \times 128 \text{ KiB} = 768{,}000 \text{ KiB} = 750$ **MiB** per conversation.
>
> Sending the history fixes the missing information, but it has a price. Fewer conversations fit, and each decode step has more stored slices to read.

> [!question] Problem 3: A config you have not seen  
> A config lists: 24 layers, `hidden_size` 4096, 32 attention heads, 8 key/value heads, no `head_dim`, and weights in bfloat16. The serving engine stores the cache at 2 bytes per element.
>
> How much cache do 20 equal requests need, each with 3,000 prompt tokens and 1,000 output tokens?

> [!check]- Answer & Why  
> **Head dimension:** $4096 \div 32 = 128$. Divide by the **query** heads.
>
> **Bytes per token:** $2 \times 24 \times 8 \times 128 \times 2 = 98{,}304$ bytes $= 96$ KiB. The stored head count is the **KV** head count.
>
> **Per request:** $4{,}000 \times 96 \text{ KiB} = 375$ MiB. Include the output tokens.
>
> **Batch:** $20 \times 375 \text{ MiB} = 7{,}500$ MiB $\approx 7.32$ GiB.
>
> This is the cache only. Weights, overhead and headroom come on top.

> [!question] Problem 4: One replica or more?  
> Requests arrive at 4 per second, and each spends 5 seconds in the system. At your planning length, one replica's memory holds 6 requests. A manager says, "4 is less than 6, so one replica is enough." Correct the reasoning.

> [!check]- Answer & Why  
> The manager compared a **rate** (requests per second) with a **capacity** (requests held at once).
>
> **Demand:** $L = \lambda W = 4 \times 5 = 20$ requests in flight on average.
>
> **Replicas:** $\lceil 20 / 6 \rceil = 4$.
>
> Four replicas is a memory-based minimum for average demand. Bursts can exceed the average, and you have not checked whether latency targets are met.

### Novel Transfer Challenge

> [!question] Four drafts per click  
> A contract-drafting tool returns **4 alternative drafts** for every request. Assume the engine keeps a **separate full sequence** for each draft, with no sharing.
>
> - **Lengths (p95):** 6,000 prompt tokens and 2,000 output tokens per draft
> - **Model:** 40 layers, 64 query heads, 8 KV heads, `head_dim` 128, 2-byte cache
> - **GPU:** 80 GiB, with 50 GiB of weights, 2 GiB of overhead and 8 GiB of headroom
> - **Traffic:** 0.5 requests per second, each spending 30 seconds in the system
>
> 1. How many replicas does memory require?
> 2. A proposal halves the weight memory to 25 GiB and leaves the cache format unchanged. What changes? Assume overhead, headroom and time in system stay the same.

> [!check]- Answer & Why  
> **Bytes per token:** $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$ bytes $= 160$ KiB.
>
> **Tokens per user request:** $4 \times (6{,}000 + 2{,}000) = 32{,}000$. One click creates four sequences.
>
> **Demand:** $L = 0.5 \times 30 = 15$ user requests in flight.
>
|  | Current | Smaller weights |
| --- | --- | --- |
| Cache budget $C$ | $80 - 50 - 2 - 8 = 20$ GiB | $80 - 25 - 2 - 8 = 45$ GiB |
| Token capacity $T$ | 131,072 | 294,912 |
| Requests per replica $N$ | $\lfloor 4.096 \rfloor = 4$ | $\lfloor 9.216 \rfloor = 9$ |
| Replicas | $\lceil 15/4 \rceil = 4$ | $\lceil 15/9 \rceil = 2$ |
>
> **Why it works:** bytes per token stay at 160 KiB. The gain comes entirely from **more room** for the cache.
>
> **Before acting:** check the output quality with the smaller weights, and measure latency and time in system under load. The calculation shows only that the cache fits under these assumptions.
