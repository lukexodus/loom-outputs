## Batched Decode: Sharing One Weight Read Across Requests

### Advance Organizer

**Where you are:** Chapter 2 has split generation into prefill (reading the prompt) and decode (writing the answer one token at a time). This unit stays entirely inside **decode**.

**Refresher:** to produce one token, the GPU must read all the model weights from memory once, so single-request TPOT cannot go below weight bytes ÷ memory bandwidth.

**The problem:** with one request, the GPU spends almost all its time moving weights and very little doing arithmetic. You pay for the whole GPU and use a small part of its compute. This unit shows how to get more tokens from the same memory traffic, what it costs each user, and where the gain stops.

> [!question] Entry Prediction  
> One request decodes at about 8 ms per token (about 124 tokens/sec). Same GPU and model, but now **32 requests** decode together. Which is closest?
>
> - **A.** Each request speeds up to about 0.25 ms per token.
> - **B.** The GPU takes turns: about 256 ms per token each, with the same total tokens/sec.
> - **C.** Each request gets slightly slower than 8 ms, while total tokens/sec reaches the thousands.
> - **D.** Each stays at exactly 8 ms, and total tokens/sec keeps multiplying at any group size.

> [!check]- Answer & Why  
> **C.** The 32 requests use the *same weights*, so one read can serve all of them. A is wrong because a request still gets only one token per pass. B assumes the weights must be re-read for each request. D ignores that each request adds some work of its own, and that arithmetic capacity eventually runs out.

### Concrete-to-Abstract Model

#### A grounded case

This illustrative log comes from one GPU serving a model with 16 GB of weights. All requests shown are already in decode.

```text
step    requests_in_step   step_ms   tokens_emitted
 8101          1              8.1           1
 9342          8              8.4           8
10577         32              9.6          32
```

A **batch** is a group of requests processed together. A **batched decode step** is one forward pass that produces the next token for *every* request in the batch. $B$ is the batch size, meaning the number of requests in it.

Going from 1 to 32 requests made the step only 1.5 ms longer, yet it emitted 32 times as many tokens.

#### Why one read can serve many requests

Take a tiny "model": one layer with a 2 × 2 weight matrix, and three requests, each with its own input vector.

$$
\text{weights}=\begin{bmatrix}2&1\\0&3\end{bmatrix}\qquad \text{inputs: } \begin{bmatrix}1\\1\end{bmatrix},\ \begin{bmatrix}2\\0\end{bmatrix},\ \begin{bmatrix}0\\4\end{bmatrix}
$$

The GPU loads the four weights once and applies them to all three vectors, giving $[3,3]$, $[4,0]$ and $[4,12]$. At 2 bytes per weight:

|  | Weight bytes read | FLOPs (2 per weight, per request) | FLOPs per byte |
| --- | --- | --- | --- |
| One request at a time | 3 × 8 = 24 | 24 | 1 |
| Batched | 8 | 24 | 3 |

The arithmetic is unchanged; only the repeated reading disappears. Spreading one shared cost across many users of it is called **amortizing** it, so this is **amortized weight reads**.

The requests can share a step because they do not depend on each other. One request cannot get two tokens from one step, because its second token needs its first.

#### What is shared and what is not

```mermaid
flowchart LR
    W["Model weights in VRAM<br/>16 GB, read once per step"] --> C["GPU compute units"]
    P["Private data per request<br/>B x 0.1 GB, not shared"] --> C
    C --> T1["Request 1: one new token"]
    C --> T2["Request 2: one new token"]
    C --> TB["Request B: one new token"]
```

Each request also has some **private data** of its own that must be read every step. Here it is a given value, 0.1 GB per request, and we assume it all fits in VRAM. A later unit explains what it is made of. It is why the logged step time creeps upward as the batch grows.

#### The invariant

For each step, work out two times. The slower one sets the pace.

$$
t_{\text{step}}=\max\left(\frac{W+B\,p}{\text{BW}},\ \ \frac{B\,f}{F}\right)
$$

| Symbol | Meaning | Teaching value |
| --- | --- | --- |
| $W$ | weight bytes | 16 GB (8 billion weights × 2 bytes) |
| $p$ | private bytes per request per step | 0.1 GB |
| BW | memory bandwidth | 2,000 GB/s |
| $f$ | FLOPs per token for one request | 16 GFLOP (billion floating-point operations) |
| $F$ | compute the GPU can actually sustain | 100 TFLOP/s (trillion per second) |

Two results follow:

- **TPOT** for each request $= t_{\text{step}}$, since each gets one token per step.
- **Total throughput** $= B / t_{\text{step}}$ output tokens per second.

The **throughput vs TPOT trade-off** is that a larger $B$ usually raises total throughput while also lengthening the step each user waits on.

This is an estimate. It assumes a fixed group of requests, all in decode, and real measured curves bend more smoothly.

### Worked → Faded Practice + Misconception Repair

#### Worked example: B = 32

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Bytes moved | $16 + 32\times0.1 = 19.2$ GB | Weights count once; private data counts 32 times. |
| 2. Memory time | $19.2 / 2000 = 9.6$ ms | Time = amount ÷ rate. |
| 3. Arithmetic | $32\times16 = 512$ GFLOP | Sharing a read does not share the math. |
| 4. Compute time | $512\text{ GFLOP} / 100\text{ TFLOP/s} = 5.12$ ms | Same rule, with the compute rate. |
| 5. Step time | $\max(9.6,\ 5.12) = 9.6$ ms | Memory is the binding limit. |
| 6. Throughput | $32 / 0.0096 \approx 3{,}333$ tokens/sec | 32 tokens come out of each step. |

Compare this with $B=1$: the step takes $16.1/2000 = 8.05$ ms, giving about 124 tokens/sec.

- **Total throughput:** about 27 times higher.
- **Each user's TPOT:** 19% worse (8.05 → 9.6 ms).
- **Bytes moved per output token:** $W/B + p$ falls from 16.1 GB to 0.6 GB.

**Cost view.** At a teaching price of $3.60 per GPU-hour ($0.001 per second):

$$
\text{cost per million output tokens}=\frac{\$0.001}{\text{tokens/sec}}\times 1{,}000{,}000
$$

That is **$8.05** at $B=1$ and **$0.30** at $B=32$. This counts only busy decode time, not prefill or idle time.

#### Your turn: B = 128

> [!question] Faded step  
> Same hardware and model. Fill in:
>
> 1. Bytes moved $= 16 + 128\times0.1 =$ ___ GB, so memory time = ___ ms
> 2. Arithmetic = ___ GFLOP, so compute time = ___ ms
> 3. Binding limit: ___
> 4. TPOT = ___, throughput = ___, cost per million output tokens = ___

> [!check]- Answer & Why
>
> 1. 28.8 GB, so **14.4 ms**.
> 2. 2,048 GFLOP, so **20.48 ms**.
> 3. **Compute**, because it is now the slower of the two.
> 4. TPOT **20.48 ms**, throughput $128/0.02048 =$ **6,250 tokens/sec**, cost **$0.16**.
>
> The weight read is still shared, but it no longer sets the pace. There is now more arithmetic than the GPU can finish in the time it takes to read the data.

> [!question] Faded step: find the crossover  
> At what $B$ are memory time and compute time equal? In milliseconds, solve $0.16B = 8 + 0.05B$. Then say where each of those three numbers comes from.

> [!check]- Answer & Why  
> $0.11B = 8$, so $B \approx$ **73**.
>
> - $0.16B$: each request adds $16\text{ GFLOP}/100\text{ TFLOP/s} = 0.16$ ms of arithmetic.
> - $8$: the shared weight read, $16/2000$ s.
> - $0.05B$: each request adds $0.1/2000$ s of private reading.
>
> This matches the compute-bound vs memory-bound test from Chapter 0. **Arithmetic intensity** (FLOPs per byte moved) is about 1 at $B=1$, 27 at $B=32$ and 71 at $B=128$. The GPU's **machine balance** (here, sustained FLOP/s ÷ bandwidth) is 50. Batching raises intensity, and the limit flips when intensity passes 50.

#### Misconception 1: "Batching makes each request finish faster"

A request's own decoding gets **slower**. For a 500-token answer, the 499 steps after the first token take $499\times8.05$ ms ≈ 4.0 s alone, and $499\times9.6$ ms ≈ 4.8 s in a batch of 32.

What batching can shorten is the **queue wait**. Suppose 32 such requests are waiting, and we look only at decode time:

|  | First request done | Last request done |
| --- | --- | --- |
| One at a time | 4.0 s | about 129 s |
| All 32 batched | 4.8 s | 4.8 s |

The request that would have gone first is slightly worse off. Those behind it gain a great deal because they stop waiting in line.

The 3,333 tokens/sec figure also describes no individual user. Each one sees about $1/0.0096 \approx 104$ tokens/sec once text is flowing. It says nothing about TTFT, which you must measure separately.

#### Misconception 2: "Throughput grows in proportion to batch size forever"

**Figure (svg_diagram): batch size sweep on the teaching GPU**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 300" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Batch size sweep (svg_diagram): throughput levels off near batch 73 while TPOT climbs steeply</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M60 45 V240 H305" />  
<path d="M380 45 V240 H625" />  
</g>  
<g stroke="`#888888`" stroke-dasharray="5 4" fill="none">  
<path d="M128 50 V240" />  
<path d="M448 50 V240" />  
</g>  
<polyline points="61,237 68,214 90,150 120,85 128,70 180,70 300,70" fill="none" stroke="`#2f81f7`" stroke-width="3" />  
<polyline points="381,206 388,205 410,200 440,193 448,191 500,154 620,67" fill="none" stroke="`#d9822b`" stroke-width="3" />  
<g fill="currentColor">  
<text x="60" y="22" font-weight="bold">Total output tokens/sec</text>  
<text x="380" y="22" font-weight="bold">TPOT per request</text>  
<text x="54" y="74" text-anchor="end">6,250</text>  
<text x="54" y="244" text-anchor="end">0</text>  
<text x="374" y="75" text-anchor="end">40 ms</text>  
<text x="374" y="202" text-anchor="end">10 ms</text>  
<text x="374" y="244" text-anchor="end">0</text>  
<text x="134" y="232">crossover ≈ 73</text>  
<text x="454" y="232">crossover ≈ 73</text>  
<text x="120" y="257" text-anchor="middle">64</text>  
<text x="180" y="257" text-anchor="middle">128</text>  
<text x="300" y="257" text-anchor="middle">256</text>  
<text x="440" y="257" text-anchor="middle">64</text>  
<text x="500" y="257" text-anchor="middle">128</text>  
<text x="620" y="257" text-anchor="middle">256</text>  
<text x="180" y="280" text-anchor="middle">batch size B</text>  
<text x="500" y="280" text-anchor="middle">batch size B</text>  
</g>  
</svg>

| $B$ | TPOT | Total tokens/sec | Cost per million output tokens | Limit |
| --- | --- | --- | --- | --- |
| 1 | 8.05 ms | 124 | $8.05 | memory |
| 8 | 8.4 ms | 952 | $1.05 | memory |
| 32 | 9.6 ms | 3,333 | $0.30 | memory |
| 64 | 11.2 ms | 5,714 | $0.175 | memory |
| 128 | 20.48 ms | 6,250 | $0.16 | compute |
| 256 | 40.96 ms | 6,250 | $0.16 | compute |

Growth is less than proportional even early on: doubling from 32 to 64 gives 1.7 times the throughput. Past the crossover, total throughput is stuck at $F/f = 6{,}250$. Doubling $B$ from 128 to 256 buys **nothing** and doubles every user's TPOT.

> [!question] Which upgrade helps?  
> You can double either sustained compute or bandwidth. Which one lowers TPOT at $B=1$? At $B=256$?

> [!check]- Answer & Why
>
> - **$B=1$: bandwidth.** TPOT drops from 8.05 to about 4.0 ms. Compute takes only 0.16 ms, so doubling it changes nothing. Peak FLOPs do not govern single-request decode latency here.
> - **$B=256$: compute.** Compute time halves to 20.48 ms, but memory time is 20.8 ms, so TPOT becomes 20.8 ms. Doubling bandwidth alone leaves it at 40.96 ms.
>
> You cannot choose hardware without knowing the batch size it will run at.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate writes: "Batching took us from 124 to 3,333 tokens/sec, so each user now gets answers 27 times faster." Correct this in two or three sentences, naming the mechanism.

> [!check]- Answer & Why  
> The gain comes from 32 requests **sharing one weight read** per step, so many more tokens come out in total. Each request still gets only one token per step, and that step grew from 8.05 to 9.6 ms, so its own decoding is slower. Users may still finish sooner under load because they queue for less time, but that is a different quantity from TPOT, and TTFT needs its own measurement.

> [!question] 2. New workload, no calculator tool
>
> - **Model and GPU:** $W=24$ GB, $f=24$ GFLOP, $p=0.15$ GB, BW = 3,000 GB/s, $F=150$ TFLOP/s.
> - **Traffic:** 16 requests/sec, averaging 250 output tokens each.
> - **SLO:** 95th-percentile TPOT ≤ 11 ms over each 5-minute window. Treat step time as steady, so this percentile equals the step time.
>
> Find:
>
> - **(a)** The smallest batch size that keeps up with the traffic.
> - **(b)** The largest batch size that meets the SLO.
> - **(c)** The number of GPUs needed if each decoded one request at a time.
> - **(d)** A batch size you would run, and why.

> [!check]- Answer & Why  
> Required throughput is $16\times250 = 4{,}000$ output tokens/sec.
>
> **(a)** Assume memory binds: $B = 4000\times\dfrac{24+0.15B}{3000}$. This gives $B = 32+0.2B$, so $B=$ **40**. The step is 10 ms. Compute time is $40\times0.16 = 6.4$ ms, so the assumption holds.
>
> Little's Law agrees: $L=\lambda W$, where here $W$ means time in system (not weight bytes). Using decode time only, $16\times(250\times0.010\text{ s}) = 40$ requests in flight.
>
> **(b)** Both limits must fit within 11 ms.
>
> - Memory: $(24+0.15B)/3000 \le 0.011$, so $B\le60$.
> - Compute: $0.16B \le 11$, so $B\le68$.
>
> The tighter one wins: **60**.
>
> **(c)** One request takes $24.15/3000 = 8.05$ ms per token, about 124 tokens/sec. $4000/124 \approx 32.2$, so **33 GPUs**.
>
> **(d)** About **50**. The step is 10.5 ms and throughput is about 4,760 tokens/sec, roughly 19% above demand, with 0.5 ms of SLO margin. At 40 there is no spare capacity, so any burst builds a queue. At 60 there is no latency margin. This covers decode only; a real capacity plan must also budget prefill and memory.

### Retention Anchors

**Core primitives**

- **Batched decode step:** one forward pass, one new token for each of $B$ requests.
- **Amortized weight reads:** bytes per output token $= W/B + p$. The weight cost is shared; the private cost is not.
- **Trade-off:** TPOT $= t_{\text{step}}$ and throughput $= B/t_{\text{step}}$.

**Causal edges**

- Larger $B$ → less weight traffic per token → higher throughput and lower cost per token.
- Larger $B$ → more private reads and arithmetic per step → higher TPOT.
- Larger $B$ → higher arithmetic intensity → the limit eventually flips from memory to compute.

**Boundary conditions**

- Below the crossover, TPOT rises modestly if $p$ is small compared with $W$.
- Above it, throughput is capped at $F/f$ and TPOT grows in proportion to $B$.
- Choose $B$ from the TPOT SLO and required throughput, not from the largest number on a throughput dashboard.
- This model says nothing about TTFT, or about how requests enter and leave a batch. The second question comes next.
