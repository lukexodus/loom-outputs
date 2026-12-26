## Input vs Output Tokens: Splitting GPU Cost by Phase

### Advance Organizer

In *Cost per Token from GPU Price and Real Throughput*, you divided a GPU's hourly price by the tokens it delivers per hour at a load that still meets the SLO (the service level objective, your latency promise). That gives **one blended price** for every token. In *Latency Budgets*, you predicted a request's latency by treating prefill and decode as separate intervals.

This unit applies the same separation to money. A blended price misleads you when one workload sends long prompts and gets short answers while another does the reverse.

You will learn two ideas:

- **GPU-seconds per token.** One GPU-second is one GPU occupied for one second. You measure this separately for input (prompt) tokens and output tokens.
- **Phase-based cost attribution.** *Attribution* means deciding which activity each dollar belongs to. Here the activities are the two phases, prefill and decode.

> [!question] Entry Prediction  
> An input token and an output token pass through the same model weights and need roughly the same arithmetic. A replica decodes 32 requests together in each step.
>
> Is the GPU time per output token about **(a)** equal to, **(b)** 2× or less than, or **(c)** around 10× the GPU time per input token? Name the hardware cause before you open the answer.

> [!check]- Answer & Why  
> For the setup in this unit, the answer is **(c)**, around 10×. The exact ratio depends on batch size, context length and hardware.
>
> Equal arithmetic does not mean equal time. Prefill processes many tokens in parallel and is usually limited by compute speed. Decode must re-read the weights at every step to advance each request by only one token, so it is usually limited by memory bandwidth.

---

### Concrete-to-Abstract Model

#### 1. The concrete case: a step log

An **engine step** is one forward pass over whatever the serving engine has put in the batch. This illustrative log comes from a replica with one GPU. The field names are made up, and in this log each step does only one phase.

```json
{"step": 1041, "phase": "prefill", "prompt_tokens": 2048, "ms": 256.0}
{"step": 1042, "phase": "decode",  "batch": 32,           "ms": 38.4}
{"step": 1043, "phase": "decode",  "batch": 32,           "ms": 38.4}
```

Divide each step's time by the tokens it handled:

| Step type | Time | Tokens handled | Time per token |
| --- | --- | --- | --- |
| Prefill | 256 ms | 2,048 input | **0.125 ms** |
| Decode | 38.4 ms | 32 output (one per request) | **1.2 ms** |

The ratio is $1.2 \div 0.125 = 9.6$.

#### 2. Why: who shares the weight read?

Take an 8-billion-parameter model with 16-bit weights (16 GB), 32 layers, 8 key/value heads and head dimension 128. Run it on an illustrative GPU with 200 TFLOP/s of compute and 1,000 GB/s of memory bandwidth. These are peak rates, so the results are best-case floors.

**Prefill, per input token.** At two FLOPs per weight, one token needs 16 GFLOP (ignoring the extra arithmetic of attention):

$$
\frac{16 \times 10^9}{200 \times 10^{12}} = 0.08 \text{ ms}
$$

Reading the weights takes 16 ms, but a 2,048-token chunk needs about 164 ms of arithmetic. Compute is the slower limit.

**Decode, per output token.** Each step has two memory reads:

1. **Weights:** 16 GB, read once and shared by the whole batch. With 32 requests, each token's share is $16 \div 32 = 0.5$ GB.
2. **KV cache:** each request reads *its own*. Per token held, that is $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes. At an average of 2,000 tokens held, it is about 0.262 GB per request. **Batching does not share this.**

So each output token costs $0.5 + 0.262 = 0.762$ GB of reading, which is **0.762 ms** at 1,000 GB/s. The arithmetic takes only 0.08 ms, so memory sets the time.

| Decode batch size | Floor per output token | Ratio to prefill (0.08 ms) |
| --- | --- | --- |
| 1 | 16.26 ms | about 203× |
| 32 | 0.762 ms | about 9.5× |
| 200 | 0.342 ms | about 4.3× |

Bigger batches narrow the gap because more requests share the weight read. They also need more VRAM for KV cache and make each step longer, which raises TPOT (time per output token as one user sees it).

The measured log values (0.125 and 1.2 ms) are both about 1.6× these floors.

#### 3. The structure

```mermaid
flowchart TD
    A["Replica time you pay for"] --> B["Prefill seconds"]
    A --> C["Decode seconds"]
    A --> D["Idle seconds"]
    B --> E["Divide by prompt tokens computed"]
    C --> F["Divide by output tokens decoded"]
    D -->|"spread in proportion to busy time"| E
    D -->|"spread in proportion to busy time"| F
    E --> G["Cost per input token"]
    F --> H["Cost per output token"]
```

#### 4. The invariant

For each phase:

$$
\text{GPU-seconds per token} = \frac{\text{GPUs in replica} \times \text{phase seconds}}{\text{tokens handled in that phase}}
$$

You pay for idle time too. A simple convention spreads it over both phases in proportion to their busy time. The **busy fraction** is busy seconds divided by all paid seconds.

$$
\text{cost per token} = \frac{\text{GPU-seconds per token}}{\text{busy fraction}} \times \text{price per GPU-second}
$$

The check that must always pass: **input cost + output cost = what you paid for the window.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

A replica has 1 GPU at $3.60 per hour. You observe a 100-second window at SLO-compliant load:

| Phase | Seconds | Tokens |
| --- | --- | --- |
| Prefill | 20 | 160,000 input |
| Decode | 60 | 50,000 output |
| Idle | 20 | none |

**Step 1: Price the window.** You pay for time, so start with time. $3.60 ÷ 3,600 = $0.001 per GPU-second, so 100 s costs **$0.10**.

**Step 2: Find GPU-seconds per token.** Keep the phases apart because different hardware limits govern them.

- Input: $20 \div 160{,}000 = 0.125$ ms
- Output: $60 \div 50{,}000 = 1.2$ ms

**Step 3: Include idle time.** Otherwise part of the bill belongs to no token. The busy fraction is $80 \div 100 = 0.8$.

- Input: $0.125 \div 0.8 = 0.15625$ ms
- Output: $1.2 \div 0.8 = 1.5$ ms

**Step 4: Convert to money.** Multiply by $0.001 per GPU-second, then by one million tokens.

- Input: **$0.156 per million**
- Output: **$1.50 per million**

**Step 5: Reconcile.** $0.16 \times 0.15625 = 0.025$ and $0.05 \times 1.50 = 0.075$. Together they make $0.10. ✓

#### Faded example

> [!question] Your turn  
> A replica uses **2 GPUs** at $3.60 per GPU-hour. In a 200-second window it spends 30 s on prefill (200,000 input tokens), 120 s on decode (60,000 output tokens) and 50 s idle.
>
> Given:
>
> - Window cost: $2 \times 200 \times 0.001 = \$0.40$
> - Input GPU-seconds per token: $2 \times 30 \div 200{,}000 = 0.3$ ms
>
> Find the output GPU-seconds per token, the busy fraction, both costs per million tokens, and reconcile.

> [!check]- Answer & Why
>
> - Output: $2 \times 120 \div 60{,}000 = 4$ ms. Both GPUs are occupied for every replica-second, hence the factor of 2.
> - Busy fraction: $150 \div 200 = 0.75$.
> - Input: $0.3 \div 0.75 = 0.4$ ms, so **$0.40 per million**.
> - Output: $4 \div 0.75 = 5.33$ ms, so **$5.33 per million**.
> - Reconcile: $0.2 \times 0.40 + 0.06 \times 5.333 = 0.08 + 0.32 = \$0.40$ ✓
>
> If you left out the factor of 2, your total would be $0.20, only half of what you paid. The reconciliation catches that error.

#### Misconception repair: "Input and output tokens cost the same"

Return to the worked window. A blended price is $\$0.10 \div 210{,}000$ tokens, or $0.476 per million.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Share of tokens compared with share of busy time (svg_diagram)</title>  
<text x="20" y="20" font-size="14" fill="currentColor">Share of tokens</text>  
<rect x="20" y="30" width="457" height="38" fill="`#1d4ed8`" />  
<rect x="477" y="30" width="143" height="38" fill="`#b45309`" />  
<text x="248" y="54" font-size="14" fill="`#ffffff`" text-anchor="middle">Input 76%</text>  
<text x="548" y="54" font-size="14" fill="`#ffffff`" text-anchor="middle">Output 24%</text>  
<text x="20" y="102" font-size="14" fill="currentColor">Share of busy GPU time</text>  
<rect x="20" y="112" width="150" height="38" fill="`#1d4ed8`" />  
<rect x="170" y="112" width="450" height="38" fill="`#b45309`" />  
<text x="95" y="136" font-size="14" fill="`#ffffff`" text-anchor="middle">Prefill 25%</text>  
<text x="395" y="136" font-size="14" fill="`#ffffff`" text-anchor="middle">Decode 75%</text>  
</svg>

*Input makes up most of the tokens, while decode takes most of the busy time.*

| Attributed cost | Blended price | Phase-based | Blended error |
| --- | --- | --- | --- |
| Input | $0.076 | $0.025 | about 3× too high |
| Output | $0.024 | $0.075 | about 3× too low |

Both methods total $0.10, so the blended error is easy to miss. It would make long-prompt work look expensive and long-answer work look cheap.

A related trap is assuming that a GPU with more FLOP/s makes all tokens proportionally cheaper. In the floor model at batch 32, doubling FLOP/s halves the prefill time but leaves decode at 0.762 ms, because decode is waiting on memory.

#### Two cases that can fool your attribution

**Mixed steps.** With chunked prefill, one step can decode 32 requests *and* process 1,024 prompt tokens, taking 166.4 ms. Splitting that time by token count gives decode only $32 \div 1056$ of it, about 5 ms. That repeats the equal-cost mistake.

One reasonable convention is to charge decode what a pure decode step takes at that batch size (38.4 ms). Charge the remaining 128 ms to prefill.

**Cached prompt tokens.** Tokens served from the prefix cache skip prefill. Divide prefill seconds by the prompt tokens actually **computed**, and count cached tokens separately at roughly zero prefill time. They are not free overall, because decode still reads their KV entries at every step.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says, "Same weights and same arithmetic, so a token is a token." In a few sentences, say what is right, what is wrong, and when the gap could nearly close.

> [!check]- Answer & Why  
> **Right:** the arithmetic per token through the weights is about the same.
>
> **Wrong:** time, and therefore cost, depends on the slower hardware limit. Prefill shares one weight read across many prompt tokens and is usually compute-bound. Decode shares it only across the requests in the batch, and each request also reads its own KV cache.
>
> **Gap nearly closes:** with very large decode batches *and* short contexts, so that weight reads are widely shared, KV reads are small and decode approaches the compute limit. VRAM and the TPOT target often prevent this.

> [!question] 2. Choose an optimization  
> Use the worked window (20 s prefill, 60 s decode). Arrival rate stays the same.
>
> - **Proposal A:** prefix caching means 50% of prompt tokens no longer need computing.
> - **Proposal B:** shorter answers cut output tokens by 25%.
>
> (i) Using today's per-token times, how many busy seconds does each save? (ii) Does the window's bill fall? (iii) Which assumption in B is risky?

> [!check]- Answer & Why  
> **(i)** A saves $80{,}000 \times 0.125$ ms $= 10$ s. B saves $12{,}500 \times 1.2$ ms $= 15$ s. B looks better despite removing far fewer tokens, because each removed output token was expensive. A leaves decode time unchanged, since cached tokens are still read during decode.
>
> **(ii)** Not by itself. You still pay for 100 s on the same GPU, so saved busy time becomes idle time. The bill falls only if you can run fewer replicas. Alternatively, cost per token falls if you serve more traffic on the same replicas while meeting the SLO.
>
> **(iii)** B assumes decode stays at 1.2 ms per token. Shorter answers spend less time in the system, so by Little's Law fewer requests are in flight and batches can shrink.
>
> Suppose the batch fell from 32 to 24. The floor would rise from 0.762 to 0.929 ms. If measured time scaled the same way, it would become about 1.46 ms, and B would save only about **5 s** instead of 15 s. The ranking would flip, so measure again after the change.

---

### Retention Anchors

**Core primitives**

- **GPU-seconds per token** = GPUs × phase seconds ÷ tokens handled in that phase.
- **Phase-based cost attribution:** split paid time into prefill and decode, spread idle time by a stated rule, price each phase, then reconcile to the bill.

**Causal edges**

- Many prompt tokens per pass → weight read widely shared → compute usually limits → input tokens are cheaper.
- One new token per request per step → weight read shared only by the batch, plus a separate KV read for each request → memory usually limits → output tokens are dearer.
- Smaller batch or longer context → more GPU-seconds per output token.

**Boundary conditions**

- "Output costs more" is a **usual result, not a law**. Measure your own ratio; 9.6× belongs to this example only.
- Per-token costs describe one operating point: hardware, model, precision, batch size, lengths and load.
- Idle spreading and mixed-step splitting are conventions. State them, and use the same ones when comparing results.
- Long prompts also make decode dearer through KV reads, although this method books that time to output tokens.
- A request's first output token comes out of prefill. This matters when answers are only a few tokens long.
- An API provider's input/output price ratio is not a measurement of your GPU cost ratio.
