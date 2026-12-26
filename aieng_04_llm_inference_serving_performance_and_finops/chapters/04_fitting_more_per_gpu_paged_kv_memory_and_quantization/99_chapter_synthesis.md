## Chapter 4 Synthesis: Fitting More per GPU: Paged KV Memory and Quantization

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Contiguous max-length reservation"] --> B["Internal and external fragmentation"]
    B --> C["Fewer requests fit"]

    D["Paging: fixed blocks, block table, on-demand allocation"] -->|"cuts wasted space"| E["More requests fit"]
    F["Quantize weights"] --> G["Fewer weight bytes"]
    G -->|"frees VRAM for the block pool"| E
    H["Lower KV precision (separate setting)"] --> I["Fewer bytes per KV token"]
    I --> E

    C --> J["More queue wait, worse TTFT"]
    E -->|"if KV memory was the limit"| K["Less queue wait"]

    D --> L["Requests grow after admission"]
    L --> M["Block pool empties"]
    M --> N["Preemption"]
    N --> O["Long silent gap, worse p99"]
    P["Lower running limit"] -->|"reduces"| N
    P -->|"can increase"| J

    G -->|"bandwidth-bound decode"| Q["Faster decode"]
    I -->|"fewer KV bytes read"| Q

    F --> R["Rounding error"]
    H --> R
    R --> S["Task-specific quality change"]
    S --> T["Paired test, per task"]

    E --> U{"Precision choice: memory, speed, quality must each pass"}
    Q --> U
    T --> U
```

### Side-by-Side Discrimination Table

| Confusable pair | How they differ | Which applies when | Failure if confused |
| --- | --- | --- | --- |
| **Internal vs external fragmentation** | Empty space inside a reservation vs free space split into runs that are too small | Internal: reserved far more than used. External: total free is enough, but no run is | You shrink reservations but still can't place a request |
| **Paging vs quantization** | Paging wastes fewer slots. Quantization uses fewer bytes per stored number | Paging for reservation waste. Quantization when the bytes themselves are too many | You expect paging to shrink bytes per token |
| **Weight precision vs KV precision** | Model parameters vs per-request cache | Weights: one-time footprint. KV: grows with tokens held | You quantize weights and expect each sequence's cache to shrink |
| **Queue wait vs preemption stall** | Waiting to start vs pausing after starting | Queue wait shows in TTFT. Preemption shows as a gap mid-stream | You lower the running limit to fix a queue, and the queue grows |
| **Swap vs recompute** | Copy KV out and back vs rebuild it by running prefill again | Whichever restores faster on your server and request lengths | You assume a pause is free because no output is lost |
| **Weight-only vs weight-and-activation** | Rounds stored weights vs also rounds temporary numbers | Judge each by its own measured speed and quality | You reuse one method's test results for the other |
| **Bandwidth-bound vs compute-bound** | Limited by bytes read vs operations done | Decode is often bandwidth-bound. Long-prompt prefill is often compute-bound | You promise a 4× speedup for every phase |
| **Blended average vs per-task paired test** | One number vs each task's broken and fixed items | Gate on per-task results | One task fails while the average looks fine |
| **Precision rollback vs capacity fix** | Restores quality vs restores headroom | Quality signal crosses: roll back. Preemption or queue rises while quality holds: fix capacity | You change precision when the problem was load |

### Interleaved Practice Set

> [!question] Problem 1: The afternoon stalls  
> A paged server has **22 GiB** for weights plus KV cache.
>
> - BF16 weights: 15 GiB. INT4 total weight footprint: 4.5 GiB.
> - KV cache: 128 KiB per token. Block size: 16 tokens.
> - Enforced length cap: 4,096 tokens. Running limit: 30.
>
> On BF16, p50 inter-token latency is flat, but p99 spikes on afternoons when many requests reach about 2,500 tokens.
>
> 1. Explain the spikes with block counts.
> 2. Find $N_{\text{safe}}$ for BF16 and for INT4.
> 3. If you switch to INT4 and keep the limit at 30, what is settled and what isn't?

> [!check]- Answer & Why  
> **1.** One block is $16 \times 128$ KiB = 2 MiB. The BF16 pool is $22 - 15 = 7$ GiB, or 3,584 blocks. A 2,500-token request needs $\lceil 2500/16 \rceil = 157$ blocks, so 30 of them need 4,710. The pool empties and some requests are preempted. Those requests see long gaps (p99), while most requests don't (p50).
>
> **2.** The longest request needs $4096/16 = 256$ blocks.
>
> - BF16: $\lfloor 3584/256 \rfloor = 14$
> - INT4: the pool is 17.5 GiB, or 8,960 blocks, so $\lfloor 8960/256 \rfloor = 35$
>
> **3.** Memory is settled: $30 \le 35$, so running out of blocks can't happen while the length cap holds. Speed and per-task quality are still unmeasured. Fitting is only one of the three gates.
>
> Lowering the BF16 limit to 14 would also stop preemption, at the cost of more queue wait.

> [!question] Problem 2: "INT4 will make us 4× faster"  
> A server is bandwidth-bound in decode at 1,000 GB/s. Each decode step reads the weights (16 GB at BF16, 4.5 GB at INT4) and 8 GB of BF16 KV cache. Prefill takes 400 ms, is compute-bound, and doesn't change.
>
> Ignore queue wait and count one decode step per output token.
>
> 1. What is the decode speedup from INT4 weights?
> 2. What is the end-to-end speedup for a 20-token reply and a 600-token reply?
> 3. What changes if KV precision also drops so that the KV read is 4 GB?

> [!check]- Answer & Why  
> **1.** The step goes from $24$ ms to $12.5$ ms, about **1.9×**. The KV read didn't shrink.
>
> **2.**
>
| Reply | BF16 | INT4 weights | Speedup |
| --- | --- | --- | --- |
| 20 tokens | 880 ms | 650 ms | about 1.35× |
| 600 tokens | 14.8 s | 7.9 s | about 1.87× |
>
> Short replies spend much of their time in prefill, which didn't improve.
>
> **3.** The step becomes $8.5$ ms, about **2.8×** faster than the original. KV precision is a separate setting, so its quality effect must be tested too.

> [!question] Problem 3: The dashboard looks great  
> After moving to INT4, TPOT is much lower, all responses return status 200, and preemptions are zero. The paired test against BF16 gives:
>
| Task | Both pass | Broke | Fixed | Both fail |
| --- | --- | --- | --- | --- |
| Summaries (950) | 850 | 20 | 20 | 60 |
| Data extraction (50) | 40 | 6 | 0 | 4 |
>
> The gate, written in advance, is that no task may drop more than 2 percentage points. Do you ship?

> [!check]- Answer & Why  
> **No. Extraction fails the gate.**
>
| Slice | BF16 | INT4 | Change |
| --- | --- | --- | --- |
| Summaries | 91.6% | 91.6% | 0 |
| Extraction | 92% | 80% | −12 points |
| Blended | 91.6% | 91.0% | −0.6 points |
>
> The blended number would pass and hide the failure. Summaries also have 40 flips behind a net change of zero, so read them.
>
> Next, read the 6 broken extraction items and add more extraction cases, since the slice is small. Then test another option, such as INT8. Status 200, TPOT and preemption counts say nothing about whether answers are correct.

> [!question] Problem 4: Three servers, three complaints  
> Match each server to its cause and first fix.
>
> - **A:** Each request gets one unbroken maximum-length run. Only 30% of reserved slots hold tokens. TTFT is bad.
> - **B:** Paged. The preemption counter is climbing. p99 inter-token latency is bad, p50 is fine.
> - **C:** Paged. No preemptions. The pool is half empty. Running requests sit at the limit, and the queue is long.

> [!check]- Answer & Why
>
> - **A: internal fragmentation.** Use paged, on-demand allocation. Quantization could add room, but the reservation waste would remain.
> - **B: blocks run out after admission.** Lower the running limit, or enlarge the pool or shrink per-token KV bytes. Check the SLO percentile first, since rare preemption may be acceptable.
> - **C: the running limit is the bottleneck.** Raise it gradually while watching the preemption counter and latency SLOs. More memory savings alone won't admit anyone.
>
> B and C call for opposite changes to the same setting.

### Novel Transfer Challenge

> [!question] The research station  
> An Antarctic station has one GPU and no hardware deliveries for eight months. It has **14 GiB** for weights plus KV cache. KV costs 128 KiB per token, with 16-token blocks and BF16 KV throughout.
>
| Option | Weight footprint |
| --- | --- |
| BF16 | 15 GiB |
| INT8 | 8 GiB |
| INT4 | 4.5 GiB |
>
| Shift | Need | Length cap |
| --- | --- | --- |
| Day: crew chat | 30 requests running, guaranteed no preemption | 2,048 tokens |
| Night: incident-report coding | Accuracy matters, latency is relaxed | 16,384 tokens |
>
> Paired tests show that chat passes its quality gate at both INT8 and INT4. Report coding passes at INT8 and fails at INT4.
>
> 1. What should each shift run, and with what running limit?
> 2. What happens if the day limit is left in place at night?
> 3. Someone proposes one shared INT4 scale for a large group of weights containing values mostly below 0.7 and one outlier of 7.0. With $q_{\max} = 7$, what happens to a weight of 0.3?
> 4. Why is "we'll roll back to BF16 if quality drops" not a plan here?

> [!check]- Answer & Why  
> **1.** Start with the pool sizes and safe limits.
>
| Precision | Pool blocks | Day $N_{\text{safe}}$ | Night $N_{\text{safe}}$ |
| --- | --- | --- | --- |
| INT8 | 3,072 | 24 | 3 |
| INT4 | 4,864 | 38 | 4 |
>
> - **Day: INT4, limit 30.** INT8 can't guarantee 30, and INT4 passes the chat gate. Speed still needs to be measured against its gate.
> - **Night: INT8, limit 3.** INT4's extra slot doesn't make up for failing quality. Its speed gate still needs checking too.
>
> The workloads run at different times, so the model can be swapped between shifts. Allow for reload time.
>
> **2.** Thirty long reports could be admitted while small and then grow. Only 3 are guaranteed to fit at full length, so heavy preemption is likely. Precision and running limit must be switched **together**.
>
> **3.** The shared scale is $s = 7.0/7 = 1.0$, so $q = \text{round}(0.3) = 0$ and the rebuilt weight is **0**. Smaller groups would isolate the outlier. A group with a maximum of 0.7 has $s = 0.1$, which stores 0.3 as $q = 3$. The cost is more scales and therefore more bytes, so redo the footprint and the quality test.
>
> **4.** BF16 weights alone need 15 GiB, and only 14 GiB is available. A real rollback target must fit and carry the load. Here that could be the last INT8 setup that passed, with a lower day limit and longer queues accepted.
