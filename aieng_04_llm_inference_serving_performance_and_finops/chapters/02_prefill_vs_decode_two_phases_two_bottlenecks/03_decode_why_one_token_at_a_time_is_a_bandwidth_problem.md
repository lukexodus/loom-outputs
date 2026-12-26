## Decode: Why One Token at a Time Is a Bandwidth Problem

### Advance Organizer

A language model answers a request in two phases:

| Phase | What happens | Where you are |
| --- | --- | --- |
| **Prefill** | The whole prompt is processed at once, in parallel, so for a long prompt the chip's arithmetic speed sets the time. | Previous unit |
| **Decode** | The answer is produced **one token at a time**, each token waiting for the one before it. | **This unit** |

This unit answers a practical question: **given a model and a GPU, what is the fastest that one answer can stream out?** You need only the size of the weights and the memory bandwidth.

It builds on *Speed Limits and Capacity* (compute, bandwidth, VRAM) and *Which Limit Binds?* (compute-bound vs memory-bound).

A **single stream** means one request generating on the GPU by itself. That is the only case studied here.

> [!question] Entry Prediction  
> A model has 8 billion weights at 2 bytes each (16 GB). It runs on one GPU with 2,000 GB/s of memory bandwidth and 400 TFLOP/s of compute (400 trillion arithmetic operations per second). One request is generating.
>
> If the compute rating doubled to 800 TFLOP/s and nothing else changed, the time per generated token would:  
> **A.** roughly halve **B.** drop by about a quarter **C.** barely change
>
> Commit to a letter and a one-line reason before reading on.
>
> > [!check]- Answer & Why  
> > **C.** For each new token the GPU must pull about 16 GB of weights out of memory, which takes about 8 ms. The arithmetic on those weights takes about 0.04 ms. Doubling compute speeds up only the part that was never holding things up.

---

### Intuition to Formalism

#### Concrete: a trace from one server

Your gateway (the front door that receives requests and forwards them to model servers) logs this, with the GPU's readings alongside:

```json
{"request_id":"r-204", "prompt_tokens":1000, "output_tokens":201,
 "ttft_ms":48, "e2e_ms":2048,
 "running_requests":1, "waiting_requests":0, "gpu_util_pct":97}
```

The server runs the 16 GB model on the 2,000 GB/s GPU. Using the relationship you already know between E2E, TTFT and TPOT:

$$
\text{TPOT} = \frac{2048 - 48}{201 - 1} = 10 \text{ ms per token} = 100 \text{ tokens/s}
$$

The GPU reads 97% "utilized". It is tempting to conclude that the chip is working flat out and that a faster chip would stream faster. Picture what is actually happening first.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![A worker waits at an almost empty bench while people carry an entire library through a narrow doorway in order to write one word.](Attachments/ch02_it03_v1.png)
*For every single word, the whole library passes through one narrow door while the fast worker waits.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

How the picture maps: the **library** is the model weights, the **doorway** is memory bandwidth, the **idle worker** is the arithmetic units, and **one word** is one token.

Where the picture breaks: the GPU *copies* weights, so the originals stay in VRAM. Also, the worker does not wait for the whole library before starting. Arithmetic happens as data arrives, but it can never finish before the last of the data has arrived.

#### Representational: one decode step

**Decode** is the phase that repeats the generation loop: run the model once, get one new token, feed that token back in, run again.

```mermaid
flowchart LR
    V["VRAM<br/>holds 16 GB of weights"] -->|"2,000 GB/s path<br/>16 GB takes 8 ms"| C["Arithmetic units<br/>16 GFLOP takes 0.04 ms"]
    P["Newest token"] --> C
    C --> N["One new token"]
    N -->|"next step: read the weights again"| P
```

(A GFLOP is one billion arithmetic operations.) Drawn to scale, the two jobs inside one step look like this:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" width="100%" role="img" aria-label="Reading weights takes 8 milliseconds; arithmetic takes 0.04 milliseconds">  
<title>One decode step, to scale (svg_diagram)</title>  
<text x="0" y="20" font-size="15" font-weight="bold" fill="currentColor">One decode step, to scale (svg_diagram)</text>  
<text x="0" y="62" font-size="14" fill="currentColor">Read 16 GB of weights</text>  
<rect x="175" y="46" width="400" height="24" fill="`#d9822b`" />  
<text x="583" y="63" font-size="14" fill="currentColor">8 ms</text>  
<text x="0" y="112" font-size="14" fill="currentColor">Do 16 GFLOP</text>  
<rect x="175" y="96" width="2" height="24" fill="`#3b82f6`" />  
<text x="186" y="113" font-size="14" fill="currentColor">0.04 ms (the thin sliver)</text>  
<text x="175" y="142" font-size="12" fill="currentColor">The two overlap in time, so the step lasts as long as the longer bar.</text>  
</svg>

#### Worked Example 1: find the floor

A **floor** is the lowest a value can possibly go.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Weight bytes | 8 billion × 2 bytes = 16 GB | Each step needs the weights, so this is the data to move. |
| 2. Read time | 16 GB ÷ 2,000 GB/s = 0.008 s = **8 ms** | Time = amount ÷ rate. |
| 3. Arithmetic | 2 × 8 billion = 16 GFLOP | Two operations (multiply, add) per weight. |
| 4. Compute time | 16 GFLOP ÷ 400 TFLOP/s = **0.04 ms** | Same rule, applied to the other limit. |
| 5. Which binds? | max(8 ms, 0.04 ms) = 8 ms | The slower limit sets the runtime. |
| 6. Rate | 1 token ÷ 0.008 s = **125 tokens/s** | Flip time per token into tokens per time. |

#### Abstract: the invariant rule

For plain, single-stream decoding on one GPU:

$$
\boxed{\text{time per token} \ge \frac{\text{weight bytes}}{\text{memory bandwidth}}}
$$

$$
\boxed{\text{single-stream tokens/s} \le \frac{\text{memory bandwidth}}{\text{weight bytes}}}
$$

The first line is the **per-token floor**. The second is the **single-stream tokens/s ceiling** (the highest the rate can go). Compute speed appears in neither.

#### Worked Example 2: compare the trace with the floor

1. **Floor:** 8 ms. **Measured TPOT:** 10 ms.
2. **Is the measurement plausible?** Yes, because 10 ms is above the floor.
3. **How close is it?** The rate is 100 tokens/s against a ceiling of 125, so the server reaches 80% of the ceiling.
4. **What explains the gap?** Real memory systems deliver less than their advertised peak, and a real step also has some extra data movement and overhead. The trace alone does not say how much each contributes.
5. **What can more tuning gain?** At most 2 ms per token on this setup. Going below 8 ms requires fewer weight bytes or more bandwidth.

#### Faded Example: your turn

> [!question] Fill in the blanks  
> A model has 7 billion weights at 2 bytes each. The GPU has 1,000 GB/s of bandwidth and 100 TFLOP/s of compute.
>
> 1. Weight bytes = ____
> 2. Per-token floor = ____
> 3. Tokens/s ceiling = ____
> 4. Compute time per token = ____
> 5. The binding limit is ____
>
> > [!check]- Answer & Why
> >
> > 1. 7 billion × 2 = **14 GB**.
> > 2. 14 ÷ 1,000 s = **14 ms**, because every step must move those bytes.
> > 3. 1,000 ÷ 14 ≈ **71 tokens/s**.
> > 4. 14 GFLOP ÷ 100 TFLOP/s = **0.14 ms**.
> > 5. **Memory bandwidth**, since 14 ms is 100 times longer than 0.14 ms.

---

### First-Principles Mechanism & Misconceptions

#### Why every token costs a full read

1. **Tokens are made in order.** Token 5 is an input to the step that makes token 6, so one stream cannot work on both together.
2. **Each step passes through every layer.** Every layer needs its weights.
3. **The weights do not stay on the chip.** The fast storage next to the arithmetic units is far too small to hold 16 GB, so the weights stream in from VRAM again on each step.
4. **Each weight is barely used once it arrives.** A decode step does arithmetic for just the newest token (take this as given for now; a later chapter explains how). Each weight gets one multiply and one add.

Point 4 is the heart of it. The **arithmetic intensity** (FLOPs per byte moved) is

$$
\frac{2 \text{ FLOPs per weight}}{2 \text{ bytes per weight}} = 1 \text{ FLOP/byte}
$$

The chip's **machine balance** is 400 TFLOP/s ÷ 2,000 GB/s = **200 FLOPs/byte**. To keep its arithmetic units busy, it needs 200 operations for every byte that arrives. Decode offers 1. The units therefore run at about 1/200 of their peak, even at the floor.

#### Misconception: "GPU FLOPS set single-stream decode latency"

> [!question] Predict  
> A teammate says: "TPOT is 10 ms and GPU utilization is 97%. We're compute-limited, so we need more TFLOPS." Using the trace, what fraction of the 400 TFLOP/s peak is the server actually achieving?
>
> > [!check]- Answer & Why  
> > Each token takes 16 GFLOP and 10 ms, so the achieved rate is 16 GFLOP ÷ 0.01 s = **1.6 TFLOP/s**, which is **0.4% of peak**.

**Refute.** A utilization reading of 97% says the GPU was *busy running something* for 97% of the time. Waiting on memory in the middle of that work still counts as busy. It does not say that 97% of the arithmetic capacity was used.

**Repair.** For single-stream TPOT, ask first: *how many bytes must move per token, and how fast can they move?*

#### Boundary conditions

- **When would compute matter?** Only if arithmetic took longer than the read. Here that means a chip below 1 FLOP/byte × 2,000 GB/s = **2 TFLOP/s**, which is 200 times slower than this one.
- **The floor is necessary, not sufficient.** It tells you what is impossible. It does not promise that you will reach 8 ms.
- **"Weight bytes" means bytes read per step.** For a standard model this is nearly all the weights. A few parts are only partly read, so treat the result as "about 8 ms". Some model designs use only a portion of their weights for each token, and then you would count only that portion.
- **A reading well below the floor is a warning.** Check the model size, the number format, the number of GPUs, the generation method and the timestamps. One of your assumptions is wrong.
- **The ceiling is not about TTFT.** "125 tokens/s" describes the pace *after* the first token. It says nothing about how long the user waited to see that first token.
- **The ceiling is not the server's total output.** It applies to one request running alone.

---

### Contrasting Cases

Change one thing at a time from the baseline:

| Case | Weight bytes | Bandwidth | Compute | Per-token floor | Ceiling |
| --- | --- | --- | --- | --- | --- |
| Baseline | 16 GB | 2,000 GB/s | 400 TFLOP/s | 8 ms | 125 tokens/s |
| Double the compute | 16 GB | 2,000 GB/s | **800 TFLOP/s** | 8 ms | 125 tokens/s |
| Halve the bandwidth | 16 GB | **1,000 GB/s** | 400 TFLOP/s | 16 ms | 62.5 tokens/s |
| Store weights at 1 byte each | **8 GB** | 2,000 GB/s | 400 TFLOP/s | 4 ms | 250 tokens/s |

The last row is a statement about **speed only**. Whether the answers stay good enough with smaller weights is a separate question that this arithmetic cannot answer.

#### Non-example: prefill of a 1,000-token prompt

This uses the same model and GPU, but it is **not** decode.

- Arithmetic: 1,000 tokens × 16 GFLOP = 16 TFLOP
- Compute time: 16 TFLOP ÷ 400 TFLOP/s = **40 ms**
- Weight read time: still **8 ms**
- Binding limit: **compute**

|  | Decode step | This prefill |
| --- | --- | --- |
| Tokens worked on per pass through the weights | 1 | 1,000 |
| FLOPs per weight byte | 1 | 1,000 |
| Compared with balance of 200 | Far below: memory-bound | Above: compute-bound |
| Effect of doubling TFLOP/s | Floor stays at 8 ms | 40 ms becomes 20 ms |

The model and hardware are identical. What differs is how much arithmetic each byte pays for.

---

### Exit Check (Unassisted Production)

Answer on paper, without a calculator or the tables above.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why one decode step cannot be faster than weight bytes ÷ bandwidth.
>
> > [!check]- Answer & Why  
> > Each new token needs a pass through the model, and that pass needs the weights. They are too large to stay on the chip, so they must be read from VRAM on every step. The next step cannot start early because it needs the token this step produces, so the full read time is paid once per token.

> [!question] 2. Discrimination  
> On the baseline setup, which change lowers the **decode** floor most: (a) triple the TFLOP/s, (b) 1.6 times the bandwidth, or (c) weights at 1 byte instead of 2? Which change would most help a **4,000-token prefill**, assuming the compute rating is the same for both number formats?
>
> > [!check]- Answer & Why  
> > **Decode: (c).** It takes the floor from 8 ms to 4 ms. Option (b) gives 16 ÷ 3,200 = 5 ms. Option (a) leaves it at 8 ms.
> >
> > **Prefill: (a).** It needs 64 TFLOP, which takes 160 ms at 400 TFLOP/s and is compute-bound. Tripling compute gives about 53 ms. The other two changes speed up the weight read, which was not the limit.

> [!question] 3. Novel transfer  
> A 13-billion-weight model at 2 bytes per weight runs on one GPU with 3,000 GB/s. A TPOT histogram for single-stream requests shows:
>
| TPOT bucket | Requests |
| --- | --- |
| under 8 ms | 0 |
| 8 to 10 ms | 40 |
| 10 to 12 ms | 900 |
| 12 to 16 ms | 60 |
>
> Product wants p95 TPOT of 6 ms or less (95% of requests at or under 6 ms). (i) Can a chip with more TFLOPS and the same bandwidth deliver this? (ii) What bandwidth, or what weight size, is the minimum required?
>
> > [!check]- Answer & Why  
> > **(i) No.** The floor is 26 GB ÷ 3,000 GB/s ≈ **8.7 ms**, already above 6 ms. The empty "under 8 ms" bucket agrees with this.
> >
> > **(ii)** Rearrange the floor equation:
> >
> > - Keeping 26 GB, bandwidth must be at least 26 GB ÷ 0.006 s ≈ **4,333 GB/s**.
> > - Keeping 3,000 GB/s, weights must be at most 3,000 × 0.006 = **18 GB**.
> >
> > Storing weights at 1 byte (13 GB) gives a floor of about 4.3 ms. That makes 6 ms *possible*, not guaranteed. You would still have to measure p95 TPOT and check answer quality.

> [!question] 4. Spiral link: capacity and binding limit  
> The baseline model is stored at 4 bits (0.5 bytes) per weight. Find the new weight size, the decode arithmetic intensity and the floor. Is it still memory-bound? Which of your numbers speaks to *capacity*, and which to *speed*?
>
> > [!check]- Answer & Why
> >
> > - Weight size: 8 billion × 0.5 = **4 GB**.
> > - Intensity: 2 FLOPs ÷ 0.5 bytes = **4 FLOPs/byte**, still far below the balance of 200, so it is **still memory-bound**.
> > - Floor: 4 GB ÷ 2,000 GB/s = **2 ms**.
> >
> > The 4 GB tells you about **capacity**: how much VRAM the weights occupy. The 4 GB *divided by bandwidth* tells you about **speed**. A model can fit comfortably in VRAM and still be too slow for your target.

---

### Retention Anchors

**Primitives**

- **Decode:** producing output one token at a time, each step using the previous token.
- **Per-token floor:** weight bytes ÷ memory bandwidth.
- **Single-stream ceiling:** memory bandwidth ÷ weight bytes, in tokens/s.
- **Anchor numbers:** 16 GB on 2,000 GB/s gives about 8 ms per token, or about 125 tokens/s.

**Causal edges**

- Tokens depend on each other → one full weight read per token.
- One token per read → about 1 FLOP/byte at 2 bytes per weight → memory-bound.
- Fewer weight bytes or more bandwidth → lower floor.
- More TFLOPS alone → same floor.

**Refuted**

- ✗ "More FLOPS means faster single-stream decoding." ✓ The weight read sets the floor.
- ✗ "97% utilization means the arithmetic units are nearly maxed out." ✓ It means the GPU was busy, and here it achieved 0.4% of peak FLOP/s.
- ✗ "A high tokens/s figure means the user saw a fast first response." ✓ The decode ceiling says nothing about TTFT.
