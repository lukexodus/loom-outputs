## Chapter 2 Synthesis: Prefill vs Decode: Two Phases, Two Bottlenecks

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Model: N parameters, b bytes each"] --> B["One forward pass: about N x b bytes read, 2N FLOPs per token"]
    B --> C["Prefill: all prompt tokens share the pass"]
    B --> D["Decode: one new token per pass"]
    C -->|"long prompt"| E["Compute-bound: FLOP/s matters"]
    C -->|"short prompt"| F["Read-bound: bandwidth matters"]
    D --> G["Single stream is memory-bound: bandwidth matters"]
    E --> H["Hardware choice: add up time for both phases"]
    F --> H
    G --> H
    G --> I["Batched decode: share one weight read"]
    I -->|"larger batch"| J["Higher throughput, higher TPOT"]
    I --> K["Continuous batching: membership changes every step"]
    E --> L["Long prefill inside a step stalls running streams"]
    K --> L
    L -->|"cap prompt tokens per step"| M["Chunked prefill: shorter stalls, later first token for the long request"]
    M --> N["Telemetry: queue, prefill, first token step, decode"]
    J --> N
    N --> O["Latency budget: prompt cap and output cap"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when you ask... | Use the second when you ask... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Prefill** vs **decode** | How long to process the prompt? | How fast does the answer stream? | You buy FLOP/s to fix a bandwidth limit. |
| **FLOP/s** vs **bandwidth** | Is a long prefill slow? | Is single-stream decode slow? | The upgrade changes little. |
| **Capacity (GB)** vs **bandwidth (GB/s)** | Does it fit? | How fast can it be read? | A model that fits is assumed to be fast. |
| **TPOT** vs **throughput** | What does one user feel between tokens? | How many tokens does the server produce? | A large batch looks great while each user slows down. |
| **TTFT** vs **E2E** | When does the answer start? | When does it finish? | A fast start hides a long decode. |
| **Continuous batching** vs **chunked prefill** | Who is in the next step? | How much prompt work can one step hold? | You expect continuous batching alone to prevent stalls. |
| **Queue** vs **prefill** time | Was the request waiting? | Was its prompt being processed? | You tune compute for a capacity problem. |
| **Busy %** vs **achieved FLOP/s** | Was the GPU doing anything? | How much of its arithmetic was used? | 97% busy is read as nearly maxed out. |
| **Best-case floor** vs **trace value** | Can this possibly meet the target? | What should I promise? | A floor becomes a service promise. |

**Watch the symbols.** The same letter can mean different things across units.

- $N$ is the **parameter count** in the forward-pass unit. In request budgets it often means **output tokens**. This sheet writes "output tokens" in words.
- $B$ is the **batch size** in batched decode. In $P^* = B \times b/2$, it is the **machine balance** (FLOP/s ÷ bandwidth, in FLOP per byte).

### Interleaved Practice Set

**Reference server for all problems** (teaching numbers):

- 8B-parameter dense model in BF16: 16 GB of weights and 16 GFLOP per token
- GPU: 500 TFLOP/s dense and 2,000 GB/s
- So prefill arithmetic takes 32 µs per prompt token, and the single-stream decode floor is 8 ms per token

> [!question] Problem 1: Two workloads, three cards  
> All three cards have enough capacity.
>
| Card | Dense TFLOP/s | Bandwidth |
| --- | --- | --- |
| X | 500 | 2,000 GB/s |
| Y | 1,000 | 2,000 GB/s |
| Z | 500 | 4,000 GB/s |
>
> - Workload A: 20,000 prompt tokens, 20 output tokens
> - Workload B: 4,000 prompt tokens, 400 output tokens
>
> Which upgrade, Y or Z, helps each workload more? Count the first output token as produced by prefill, so decode has (output tokens − 1) steps.

> [!check]- Answer & Why
>
|  | Prefill A | Decode A (19 steps) | **Total A** | Prefill B | Decode B (399 steps) | **Total B** |
| --- | --- | --- | --- | --- | --- | --- |
| X | 640 ms | 152 ms | **792 ms** | 128 ms | 3,192 ms | **3,320 ms** |
| Y | 320 ms | 152 ms | **472 ms** | 64 ms | 3,192 ms | **3,256 ms** |
| Z | 640 ms | 76 ms | **716 ms** | 128 ms | 1,596 ms | **1,724 ms** |
>
> **A picks Y. B picks Z.**
>
> B has 10 times more prompt tokens than output tokens, yet on card X decode takes about 96% of the time. Judge by **time**, not token counts.
>
> Every prompt here is above $P^*$ (250 tokens on X), so these prefills are compute-bound. These are floors, so confirm with traces.

> [!question] Problem 2: The periodic freeze  
> The server runs 16 chat streams with a normal step time of 12 ms. Users report occasional freezes of about a quarter second. The p99 gap between tokens looks healthy. One customer sometimes sends 8,000-token documents.
>
> 1. Explain the freeze with arithmetic.
> 2. Compare chunk sizes of 1,000 and 50 prompt tokens. Model each step as the larger of its memory time (12 ms) and its arithmetic time.
> 3. Would doubling FLOP/s remove the need for chunking?

> [!check]- Answer & Why  
> **1.** $8{,}000 \times 32\,\mu s = 256$ ms of prefill arithmetic lands in one step, and every running stream waits for it. A rare freeze can sit beyond the 99th percentile, so check the maximum gap or p99.9.
>
> **2.** The 16 decoding streams add about 0.5 ms of arithmetic per step.
>
| Chunk | Step time | Steps | Long request's prefill | Gap for others |
| --- | --- | --- | --- | --- |
| 1,000 | about 32.5 ms | 8 | about 260 ms | about 32.5 ms |
| 50 | 12 ms (memory time dominates) | 160 | about 1,920 ms | 12 ms |
>
> A chunk of 1,000 cuts the freeze sharply at little cost to the sender. A chunk of 50 protects the gap but makes the sender's first token far later, because the weights are re-read 160 times. Choose using both the gap target and the TTFT target.
>
> **3.** No. The unchunked stall falls to about 128 ms, which is still much longer than a normal step. The 12 ms memory-limited gap does not change.

> [!question] Problem 3: Pick a batch size, then set the caps  
> Each request adds 0.25 GB of private reads per step to the shared 16 GB.
>
> 1. TPOT must be at most 20 ms and total throughput at least 2,000 tokens/s. Which of $B$ = 8, 32, 64, 128 qualify?
> 2. You run $B = 64$. Traces show queue $Q$ = 200 ms, prefill rate $R$ = 16,000 tokens/s, first token step $s$ = 20 ms, and TPOT = 20 ms. TTFT must be at most 500 ms and E2E at most 10 s. Find the prompt cap and the output cap.
> 3. The p95 answer is 600 tokens. What does that tell you?

> [!check]- Answer & Why  
> **1.** $t_{step} = (16 + 0.25B) / 2000$ seconds.
>
| $B$ | TPOT floor | Throughput | Verdict |
| --- | --- | --- | --- |
| 8 | 9 ms | about 889/s | Too little throughput |
| 32 | 12 ms | about 2,667/s | Qualifies |
| 64 | 16 ms | 4,000/s | Qualifies |
| 128 | 24 ms | about 5,333/s | Misses TPOT |
>
> Arithmetic time ($B \times 32\,\mu s$) stays below memory time at every $B$ here. With 0.25 GB of private reads, arithmetic intensity can never exceed $16/0.25 = 64$ FLOP/byte, far below the balance of 250. The flip to compute-bound happens only when private bytes are small enough.
>
> **2.** Prompt cap: $(500 - 200 - 20)$ ms $\times$ 16 tokens/ms = **4,480 tokens**.
>
> Output cap, using the TTFT of the longest allowed prompt: $(10{,}000 - 500)/20 = 475$ decode steps, plus the first token = **476 tokens**.
>
> **3.** More than 5% of answers would be cut off. You need a lower TPOT, shorter answers, or a looser E2E target. Raising `max_tokens` alone would break the E2E budget.

> [!question] Problem 4: Three slow requests, one proposed fix  
> TTFT must be at most 1,000 ms. Normal prefill speed is about 16,000 tokens/s.
>
| Request | Prompt tokens | Queue | Prefill | First token step |
| --- | --- | --- | --- | --- |
| X | 4,000 | 1,800 ms | 250 ms | 20 ms |
| Y | 30,000 | 30 ms | 1,920 ms | 20 ms |
| Z | 4,000 | 40 ms | 1,600 ms | 20 ms |
>
> A teammate says: "X got 4,000 tokens in 2.07 s, about 1,900 tokens/s. Prefill is slow, so buy FLOP/s." Diagnose all three.

> [!check]- Answer & Why
>
> - **X is a queue problem.** Its prefill ran at normal speed (16,000/s). The teammate divided by TTFT, which includes waiting. Check capacity, routing and retries.
> - **Y is a long prompt.** It ran at about 15,600/s, which is normal. Shorten or cap the prompt, or speed up prefill.
> - **Z is abnormally slow prefill.** It ran at 2,500/s. Check interference and the chunk setting before buying hardware.
>
> All three miss the target for different reasons. Split each request before choosing a fix. Also remember that the p99 values of queue, prefill and first token step do not add up to p99 TTFT.

### Novel Transfer Challenge

> [!question] The research agent that feels slow  
> An agent makes **five model calls in sequence** to answer one user question. There is no prompt caching.
>
> - Prompt sizes: 4,000, 5,000, 6,000, 7,000 and 8,000 tokens
> - Calls 1–4 each output 60 tokens (a tool request). Call 5 outputs the 300-token answer.
> - Each of the four tool runs takes 200 ms
> - Every call: queue 150 ms, prefill 16,000 tokens/s, first token step 20 ms, TPOT 20 ms
>
> The user sees only call 5's output. The full task must finish within **10 s**.
>
> Which single change meets the target?
>
> - (a) Twice the FLOP/s
> - (b) Twice the bandwidth
> - (c) Cut queue time from 150 ms to 50 ms
>
> Also find how long the user waits before seeing the first word.

> [!check]- Answer & Why  
> **Baseline**
>
| Piece | Calculation | Time |
| --- | --- | --- |
| Queue + first token steps | 5 × 170 ms | 850 ms |
| Prefill | 30,000 tokens ÷ 16,000/s | 1,875 ms |
| Decode | (4 × 59 + 299) = 535 steps × 20 ms | 10,700 ms |
| Tools | 4 × 200 ms | 800 ms |
| **Total** |  | **14,225 ms** |
>
> **Options**, assuming each measured speed scales perfectly with its resource:
>
> - (a) Saves about 938 ms of prefill, giving about **13.3 s**. Misses.
> - (b) Halves decode time, saving 5,350 ms and giving about **8.9 s**. Meets.
> - (c) Saves 500 ms, giving about **13.7 s**. Misses.
>
> **(b) is the only one that passes.** It is an optimistic estimate, so verify TPOT with traces at realistic load.
>
> **First visible word.** Calls 1–4 take 680 ms of queue and first steps, 1,375 ms of prefill, 4,720 ms of decode and 800 ms of tools, for 7,575 ms. Call 5's TTFT adds 670 ms. The user waits about **8.2 s** before seeing anything.
>
> **Why this is new:** decode sits outside each call's TTFT, but the decode of calls 1–4 sits **inside the user's wait**. A dashboard could show a 670 ms TTFT for the final call while the user stares at a blank screen for over 8 s. Budget the whole chain, not one call. Shorter tool requests or fewer calls would also reduce the wait without new hardware.
