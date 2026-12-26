## Prefill: Processing the Whole Prompt at Once

### Advance Organizer

**Where you are:** Chapter 1 showed **prefill** as a visible interval in a request's life, before the first token appears. This unit explains what happens inside that interval and how to estimate its length.

**What you bring:** One **forward pass** (one trip through all the model's layers) costs about 2 FLOPs per weight for each token, and the weights must be read from GPU memory to do it. A **FLOP** is one arithmetic operation, such as a multiply or an add.

**Problem solved:** A user sends a 2,000-token prompt. How long does the model need to work through it, and what limits that time: the speed of arithmetic or the speed of reading memory?

> [!question] Entry Prediction  
> A model has 8 billion weights at 2 bytes each (16 GB). The GPU does 300 TFLOP/s (1 TFLOP = 10¹² FLOPs) and reads its memory at 2 TB/s. The prompt has 2,000 tokens.
>
> Which estimate of prefill time do you believe?
>
> - **A.** About 16 s: 2,000 separate passes, each reading all 16 GB.
> - **B.** About 8 ms: the weights are read once, so prompt length hardly matters.
> - **C.** About 107 ms: the time to do the arithmetic for all 2,000 tokens.
>
> Also predict what happens with an 8,000-token prompt.

> [!check]- Answer & Why  
> **C.** All prompt tokens can share one pass over the weights, so the 16 GB is read once (8 ms). Each token still needs its own arithmetic, and that adds up to about 107 ms. Since arithmetic is the slower part, 4× the tokens gives about 4× the time, roughly 427 ms.
>
> **A** assumes prompt tokens wait for each other. **B** shares the reading but forgets that arithmetic is not shared.

---

### Concrete-to-Abstract Model

#### 1. Concrete: a serving trace

Here is an **illustrative** server log (made-up numbers) for the model and GPU above. Each request ran alone on an idle replica, and all timestamps come from one clock.

```json
{"req":"a1","prompt_tokens":500,"prefill_start_ms":1000,"prefill_end_ms":1040}
{"req":"b2","prompt_tokens":2000,"prefill_start_ms":3000,"prefill_end_ms":3150}
{"req":"c3","prompt_tokens":8000,"prefill_start_ms":6000,"prefill_end_ms":6590}
```

| Request | Prompt tokens | Prefill duration |
| --- | --- | --- |
| a1 | 500 | 40 ms |
| b2 | 2,000 | 150 ms |
| c3 | 8,000 | 590 ms |

Each time the prompt grows 4×, the duration grows by a little under 4×.

**Prefill phase:** the model runs all the prompt's tokens through every layer, ending with what it needs to choose the first output token.

#### 2. Representational: many tokens, one set of weights

**Prompt tokens are processed in parallel**, meaning their calculations are carried out together. This is possible because every prompt token is already known when the request arrives.

Inside the model, each token is a list of numbers (a vector). Stack the vectors and you get a table (a matrix) with one row per token.

Here is a tiny layer with a 2 × 2 weight grid:

$$
W = \begin{bmatrix} 2 & 0 \\ 1 & 1 \end{bmatrix}
$$

| Token | Input numbers | Calculation using the same $W$ | Output |
| --- | --- | --- | --- |
| A | (1, 3) | (2×1 + 0×3, 1×1 + 1×3) | (2, 4) |
| B | (4, 1) | (2×4 + 0×1, 1×4 + 1×1) | (8, 5) |
| C | (0, 2) | (2×0 + 0×2, 1×0 + 1×2) | (0, 2) |

The four weights can be fetched **once** and used for all three rows. The arithmetic is still done **three times**.

A real model does this layer by layer. All rows finish layer 1, then all rows go through layer 2, and so on.

```mermaid
flowchart TD
    P["Prompt: all tokens known on arrival"] --> T["Token table: one row per token"]
    T --> L1["Layer 1: same weights applied to every row"]
    L1 --> L2["Layer 2: same weights applied to every row"]
    L2 --> LR["Remaining layers, one after another"]
    LR --> O["First output token can be chosen"]
    M[("GPU memory holding the weights")] -->|"layer 1 weights read once"| L1
    M -->|"layer 2 weights read once"| L2
    M -->|"each later layer read once"| LR
```

Tokens move **side by side** within a layer. Layers still run **in order**.

#### 3. Abstract: the estimate

Use these symbols:

- $P$: number of prompt tokens
- $N$: number of weights
- $b$: bytes per weight
- $F$: peak arithmetic rate (FLOP/s)
- $W_{bw}$: memory bandwidth (bytes/s)

The **compute-bound time estimate** is total FLOPs divided by FLOP/s:

$$
t_{\text{math}} = \frac{P \times 2N}{F}
$$

It is valid as the prefill estimate only if reading the weights is faster:

$$
t_{\text{read}} = \frac{N \times b}{W_{bw}}
$$

The slower limit sets the runtime:

$$
t_{\text{prefill}} \approx \max(t_{\text{math}},\ t_{\text{read}})
$$

**Invariant:** within one pass, adding prompt tokens adds arithmetic but adds no new weight bytes to read.

This is why **arithmetic intensity** (FLOPs per byte moved) rises with prompt length:

$$
\text{intensity} = \frac{P \times 2N}{N \times b} = \frac{2P}{b}
$$

This is an **optimistic** estimate. It assumes the GPU reaches its peak rate, shares the weights perfectly, and does only the 2-FLOPs-per-weight work. It also ignores the memory traffic of the token table itself.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the 2,000-token prompt

Given: $N$ = 8 billion, $b$ = 2 bytes, $F$ = 300 TFLOP/s, bandwidth = 2 TB/s.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Weight bytes | 8×10⁹ × 2 = 16 GB | This is what one pass must read. |
| 2. FLOPs per token | 2 × 8×10⁹ = 16 GFLOP | Each weight takes part in one multiply and one add. |
| 3. FLOPs for the prompt | 2,000 × 16 GFLOP = 32 TFLOP | Every token row needs its own arithmetic. |
| 4. Arithmetic time | 32 ÷ 300 = 0.107 s | Time = amount ÷ rate. |
| 5. Reading time | 16 GB ÷ 2,000 GB/s = 0.008 s | The weights are read once, shared by all rows. |
| 6. Take the slower | max(107 ms, 8 ms) = **107 ms** | Arithmetic binds, so prefill is **compute-bound**. |

**Cross-check with "Which Limit Binds?":** the intensity is 32 TFLOP ÷ 16 GB = 2,000 FLOP/byte. The machine balance is 300 ÷ 2 = 150 FLOP/byte. Intensity is far above balance, so arithmetic is the limit.

**Compare with the trace:** request b2 took 150 ms against an estimate of 107 ms. A measurement above the optimistic estimate is expected. Real GPUs often fall short of peak, and real models do some extra work that this count leaves out. That extra work matters more for very long prompts.

#### Where "compute-bound" stops being true

Set intensity equal to machine balance $B$ and solve for the prompt length:

$$
\frac{2P^*}{b} = B \quad\Rightarrow\quad P^* = \frac{B \times b}{2}
$$

Here $P^* = 150 \times 2 / 2 = 150$ tokens. Above 150 tokens, the estimate grows with prompt length. Below it, the 8 ms weight read is the slower part.

#### Faded practice

> [!question] Complete steps 3 to 7  
> A model has 13 billion weights at 2 bytes each. The GPU does 200 TFLOP/s with 1 TB/s bandwidth. The prompt has 1,500 tokens.
>
> 1. Weight bytes = 26 GB (done)
> 2. FLOPs per token = 26 GFLOP (done)
> 3. FLOPs for the prompt = ?
> 4. Arithmetic time = ?
> 5. Reading time = ?
> 6. Prefill estimate and binding limit = ?
> 7. Crossover prompt length $P^*$ = ?

> [!check]- Answer & Why  
> 3. 1,500 × 26 GFLOP = **39 TFLOP**, because arithmetic repeats for every token.  
> 4. 39 ÷ 200 = **195 ms**.  
> 5. 26 GB ÷ 1,000 GB/s = **26 ms**, counted once and not multiplied by 1,500.  
> 6. **About 195 ms, compute-bound**, because arithmetic is the slower of the two.  
> 7. Balance = 200 FLOP/byte, so $P^*$ = 200 × 2 / 2 = **200 tokens**.

#### Misconception repair

> [!warning] "Prompt tokens are processed one at a time, like output tokens"  
> **Test the claim.** One token at a time means 2,000 passes. Each pass would have to wait for its own 16 GB read of 8 ms, for a total of about **16 s**. The shared-pass estimate is 107 ms and the trace shows 150 ms. The one-at-a-time model is wrong by about a factor of 100.
>
> **Why the two cases differ.** In the generation loop, the next output token cannot be processed until it has been chosen. Prompt tokens have no such wait, since you supplied all of them up front.

A second trap is to conclude that "parallel" means "free." Parallel processing shares the **weight reading**. It does not remove any token's **arithmetic**, which is why c3 takes far longer than a1.

---

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> A teammate asks: "If the weights are read only once, why does a 2,000-token prompt take about 4× as long as a 500-token one?" Answer in two or three sentences.

> [!check]- Answer & Why  
> The single read is shared, but each token needs its own multiply-adds with those weights. Both prompts are above the 150-token crossover, so arithmetic sets the time. Four times the tokens means four times the FLOPs: about 27 ms becomes 107 ms.

> [!question] 2. New workload  
> A model has 4 billion weights at **1 byte** each. The GPU does 400 TFLOP/s in this format with 1 TB/s bandwidth. Traffic has two kinds of prompt: 100 tokens (autocomplete) and 6,000 tokens (summarization).
>
> 1. Estimate prefill time for each and name the binding limit.
> 2. You can cut both prompt lengths in half. What happens to each estimate?
> 3. The server logs 170 ms for a 6,000-token prefill. Does that contradict your estimate?

> [!check]- Answer & Why  
> **Setup:** 4 GB of weights, 8 GFLOP per token, a 4 ms read, balance of 400 FLOP/byte, and $P^*$ = 400 × 1 / 2 = 200 tokens.
>
> 1. **100 tokens:** arithmetic takes 0.8 TFLOP ÷ 400 = 2 ms, but the read takes 4 ms. The estimate is **4 ms, memory-bound**.  
>    **6,000 tokens:** arithmetic takes 48 TFLOP ÷ 400 = 120 ms. The estimate is **120 ms, compute-bound**.
> 2. **6,000 → 3,000:** the estimate halves to **60 ms**, because the limiting work halved. **100 → 50:** it stays at **4 ms**, because the full set of weights must still be read.
> 3. **No.** The 120 ms figure is optimistic, so a higher measurement is plausible. A much *lower* one, such as 40 ms, would tell you to check the assumptions: logged prompt length, weight count, GPU rate or what the timestamps cover.

---

### Retention Anchors

**Core primitives**

- **Prefill:** the pass that processes the whole prompt before the first output token.
- **Parallel prompt processing:** many token rows share the same weights within each layer.
- **Compute-bound estimate:** $t \approx P \times 2N \div \text{FLOP/s}$.

**Causal edges**

- All prompt tokens known up front → they can share one pass.
- Shared pass → more FLOPs per byte read → arithmetic becomes the limit.
- Longer prompt (above $P^*$) → proportionally more arithmetic → longer prefill → later first token.

**Boundary conditions**

- Short prompts, below $P^* = B \times b / 2$, are limited by the weight read instead.
- The estimate is optimistic. Use it to check size and scaling, and use traces for actual durations.
- "Compute-bound" is a conclusion about **prefill of a long enough prompt**. Redo the comparison before applying it to any other part of a request.
