## Which Limit Binds? Compute-Bound vs Memory-Bound

### Advance Organizer

**Where you are:** Chapter 0, Pre-Training. You can already count a model's bytes and FLOPs (floating-point operations, meaning single multiplies or adds).

**Refresher (ch00.it05):** A chip has a compute throughput (FLOP/s), a memory bandwidth (bytes/s moved from its memory, called VRAM, to its arithmetic units), and a VRAM capacity (bytes it can hold).

**Problem this unit solves:** A faster chip costs more money. Before paying for it, you need to know whether the thing it does faster is the thing your job is waiting for.

---

> [!question] Entry Prediction  
> A team runs one input vector through every layer of an 8-billion-weight model stored in 16-bit.
>
> - **Chip A:** 300 TFLOP/s peak, 2 TB/s bandwidth. The run takes about 8.4 ms.
> - **Chip B:** 600 TFLOP/s peak, 2 TB/s bandwidth.
>
> (1 TFLOP/s is $10^{12}$ FLOP/s, and 1 TB/s is $10^{12}$ bytes/s.)
>
> On Chip B, will the run take about **(a)** 4.2 ms, **(b)** 6 ms, or **(c)** 8.4 ms? Commit to one, with a reason.

> [!check]- Answer & Why  
> **(c), about 8.4 ms.** The chip spends nearly all of that time fetching weights from VRAM. Chip B calculates faster but fetches at the same speed, so it just waits sooner. The model below shows how to predict this before buying anything.

---

### Concrete-to-Abstract Model

#### Step 1: The grounded case

This is a simplified, made-up readout for teaching. A **profiler** is a tool that records what hardware did while a job ran.

| Run | Time | Compute rate reached | Bandwidth used |
| --- | --- | --- | --- |
| Chip A | 8.4 ms | 1.9 TFLOP/s (0.6% of peak) | 1.9 TB/s (95% of peak) |
| Chip B | 8.4 ms | 1.9 TFLOP/s (0.3% of peak) | 1.9 TB/s (95% of peak) |

The memory path is almost full, while the arithmetic units are almost idle.

One caution for real dashboards: a figure labelled "GPU utilization" often reports the share of time the GPU was busy with *something*. It can read high while the chip reaches under 1% of its peak FLOP/s.

#### Step 2: Count the work and the traffic

Recall from ch00.it04 that in a matrix–vector product, each weight is used in one multiply and one add.

- **Work:** $8 \times 10^9 \text{ weights} \times 2 = 16 \times 10^9$ FLOPs
- **Traffic:** $8 \times 10^9 \text{ weights} \times 2 \text{ bytes} = 16 \times 10^9$ bytes

Now time each one separately on Chip A, using time = amount ÷ rate:

$$
\text{compute time} = \frac{16 \times 10^9}{300 \times 10^{12}} \approx 0.053 \text{ ms}
$$

$$
\text{memory time} = \frac{16 \times 10^9}{2 \times 10^{12}} = 8 \text{ ms}
$$

Picture two workers operating at the same time: one fetches numbers and one calculates with them. The job cannot finish before the **slower** worker does. Here that is the fetcher, at 8 ms. (The measured 8.4 ms is a little higher because real hardware has overheads.)

#### Step 3: Turn the case into two ratios

**Arithmetic intensity** describes the *job*: how many FLOPs it performs for each byte it moves.

$$
I = \frac{\text{FLOPs}}{\text{bytes moved}} = \frac{16 \times 10^9}{16 \times 10^9} = 1 \text{ FLOP/byte}
$$

**Machine balance** describes the *chip*: how many FLOPs it could perform in the time it takes to move one byte.

$$
\text{balance} = \frac{\text{peak FLOP/s}}{\text{bandwidth}} = \frac{300 \times 10^{12}}{2 \times 10^{12}} = 150 \text{ FLOPs/byte}
$$

Chip A could do 150 operations per byte fetched, but this job only gives it 1.

```mermaid
flowchart TD
    J["Job: count FLOPs and bytes moved"] --> I["Intensity = FLOPs / bytes"]
    C["Chip: peak FLOP/s and bandwidth"] --> B["Balance = peak FLOP/s / bandwidth"]
    I --> Q{"Compare intensity with balance"}
    B --> Q
    Q -->|"Intensity below balance"| M["Memory-bound"]
    Q -->|"Intensity above balance"| P["Compute-bound"]
    M --> T["Confirm: compute both times, take the larger"]
    P --> T
```

#### Step 4: The invariant

$$
\text{runtime} \approx \max\left(\frac{\text{FLOPs}}{\text{peak FLOP/s}},\ \frac{\text{bytes moved}}{\text{bandwidth}}\right)
$$

Here $\max$ means "take the larger one."

| Condition | Name | What speeds it up |
| --- | --- | --- |
| $I <$ balance | **Memory-bound** | More bandwidth, or fewer bytes |
| $I >$ balance | **Compute-bound** | More FLOP/s, or fewer FLOPs |
| $I =$ balance | Balanced | Improving only one side gains nothing |

"Memory-bound" here means limited by **bandwidth**. It does not mean the model is too big to fit; that is the separate VRAM capacity check.

#### The same rule as a picture

Engineers call this the **roofline**. Both axes are stretched so that each equal step means "10 times more." The sloped roof is the bandwidth limit, and the flat roof is the compute limit. Job X is the run above. Job Y is a second job you will meet below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 390" role="img" font-family="sans-serif" font-size="13" width="100%">  
<title>Roofline for Chip A and Chip B (svg_diagram)</title>  
<text x="80" y="24" fill="currentColor" font-weight="bold">Reachable TFLOP/s (svg_diagram)</text>  
<path d="M80 50 V330 H640" fill="none" stroke="currentColor" stroke-width="1" />  
<g fill="currentColor" font-size="12">  
<text x="72" y="334" text-anchor="end">1</text>  
<text x="72" y="241" text-anchor="end">10</text>  
<text x="72" y="147" text-anchor="end">100</text>  
<text x="72" y="54" text-anchor="end">1000</text>  
<text x="127" y="348" text-anchor="middle">1</text>  
<text x="282" y="348" text-anchor="middle">10</text>  
<text x="438" y="348" text-anchor="middle">100</text>  
<text x="593" y="348" text-anchor="middle">1000</text>  
</g>  
<text x="360" y="376" text-anchor="middle" fill="currentColor">Arithmetic intensity (FLOPs per byte)</text>  
<path d="M80 330 L465 99 H640" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<path d="M465 99 L512 71 H640" fill="none" stroke="`#d9822b`" stroke-width="3" stroke-dasharray="7 5" />  
<path d="M465 99 V330" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" fill="none" />  
<text x="471" y="190" fill="currentColor">A's balance: 150</text>  
<text x="640" y="117" text-anchor="end" fill="`#2f7ed8`">Chip A: 300</text>  
<text x="640" y="61" text-anchor="end" fill="`#d9822b`">Chip B: 600</text>  
<circle cx="127" cy="302" r="6" fill="`#c0392b`" />  
<text x="139" y="316" fill="currentColor">Job X: memory-bound</text>  
<circle cx="593" cy="99" r="6" fill="`#2e8b57`" />  
<text x="593" y="140" text-anchor="middle" fill="currentColor">Job Y</text>  
<text x="300" y="270" text-anchor="middle" fill="currentColor">bandwidth sets the roof</text>  
<text x="560" y="270" text-anchor="middle" fill="currentColor">compute does</text>  
</svg>

Job X sits on the slope that both chips share. Raising the flat roof does not move it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: more FLOPs, less time

**Job Y** reads a set of 16-bit weight matrices totalling 500 million weights, and applies them to **1,000 input vectors** in one pass. Assume each weight is fetched once and then reused for all 1,000 vectors. We ignore the bytes of the vectors themselves, which are small here.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. FLOPs | $500\text{M} \times 2 \times 1000 = 1000 \times 10^9$ | Every vector needs its own multiply and add |
| 2. Bytes | $500\text{M} \times 2 = 1 \times 10^9$ | Weights are fetched once and shared |
| 3. Intensity | $1000 \text{ FLOPs/byte}$ | Reuse gets more work from each byte |
| 4. Predict | $1000 > 150$, compute-bound | The fetcher can easily keep up |
| 5. Compute time | $10^{12} / (3 \times 10^{14}) \approx 3.33$ ms | Confirm the prediction |
| 6. Memory time | $10^9 / (2 \times 10^{12}) = 0.5$ ms | The other limit |
| 7. Runtime | $\max(3.33,\ 0.5) = 3.33$ ms | The slower side sets it |

Compare the two jobs on Chip A:

| Job | FLOPs | Time | Limit |
| --- | --- | --- | --- |
| X | 16 billion | 8 ms | memory |
| Y | 1,000 billion | 3.33 ms | compute |

> **Misconception repair: "The job with more FLOPs always takes longer."**  
> Job Y does 62.5 times more arithmetic and finishes 2.4 times sooner. It moves 16 times fewer bytes. A FLOP count alone cannot rank two jobs.

#### Faded practice

> [!question] Your turn: Job Z on Chip A  
> Job Z uses **2 billion weights** stored in **8-bit** and applies them to **50 vectors**, fetching each weight once.
>
> - Step 1, FLOPs (done for you): $2 \times 10^9 \times 2 \times 50 = 200 \times 10^9$
> - Step 2, bytes (done for you): $2 \times 10^9 \times 1 = 2 \times 10^9$
> - Step 3, intensity: ?
> - Step 4, predicted limit: ?
> - Step 5, both times and the runtime: ?
>
> Then repeat with **100 vectors**. What would moving to Chip B gain in that case?

> [!check]- Answer & Why  
> **50 vectors:**
>
> - Intensity is $200 / 2 = 100$ FLOPs/byte.
> - $100 < 150$, so it is memory-bound.
> - Compute time is 0.67 ms and memory time is 1 ms, so the runtime is **1 ms**.
>
> **100 vectors:**
>
> - FLOPs double to 400 billion, while bytes stay at 2 billion. Intensity is 200.
> - $200 > 150$, so it is now compute-bound: $\max(1.33, 1) = $ **1.33 ms**.
>
> **On Chip B:** $\max(0.67, 1) = $ **1 ms**. Doubling FLOP/s saves only 25% of the time, not 50%, because bandwidth takes over as the limit.
>
> **Why it matters:** The limit belongs to the job and chip *together*. Changing either can switch it.

#### Misconception repair: "Raising FLOP/s speeds up every job"

It speeds up a job only while compute is the slower side, and only until memory becomes the slower side.

This matters greatly when **one input vector** goes through a model. The intensity is $2 \div \text{bytes per weight}$, however large the model is:

| Weight format | Intensity (FLOPs/byte) | Job X memory time on Chip A |
| --- | --- | --- |
| 32-bit | 0.5 | 16 ms |
| 16-bit | 1 | 8 ms |
| 8-bit | 2 | 4 ms |
| 4-bit | 4 | 2 ms |

All four are far below 150. For this kind of pass, **bandwidth and bytes per weight govern the time, not peak FLOP/s**. Smaller formats help because there is less to fetch.

These figures describe speed only. They say nothing about answer quality, which smaller formats can affect by different amounts on different tasks, so it has to be tested on your own tasks.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Our model is four times bigger, so it has four times more math. That means we should now buy for FLOP/s." The model still processes one vector at a time in the same format. What is wrong with this?

> [!check]- Answer & Why  
> The math grows four times, but **so do the bytes fetched**. Intensity stays at $2 \div \text{bytes per weight}$, so the job is exactly as memory-bound as before. It takes about four times longer, and bandwidth is still the reason. Also check separately that the bigger model fits in VRAM.

> [!question] 2. Apply it to a new case  
> You have 4 billion weights in 16-bit on **Chip C** (200 TFLOP/s, 1 TB/s). There are three options:
>
> - **P:** a chip with 800 TFLOP/s and 1 TB/s
> - **Q:** a chip with 200 TFLOP/s and 3 TB/s
> - **R:** keep Chip C and store the weights in 8-bit
>
> Which is fastest for (i) **one vector**, and (ii) **1,600 vectors** sharing one fetch of the weights? Assume peak FLOP/s is the same for both formats, and ignore the vectors' bytes.

> [!check]- Answer & Why
>
| Setup | (i) one vector: 8 GFLOP | (ii) 1,600 vectors: 12,800 GFLOP |
| --- | --- | --- |
| Chip C now | $\max(0.04, 8) = 8$ ms | $\max(64, 8) = 64$ ms |
| P: more FLOP/s | $\max(0.01, 8) = 8$ ms | $\max(16, 8) = 16$ ms |
| Q: more bandwidth | $\max(0.04, 2.67) = 2.67$ ms | $\max(64, 2.67) = 64$ ms |
| R: 8-bit | $\max(0.04, 4) = 4$ ms | $\max(64, 4) = 64$ ms |
>
> **(i) Q wins.** Intensity is 1 and Chip C's balance is 200, so the job is memory-bound. P gains nothing.
>
> **(ii) P wins.** Intensity is 1,600, so the job is compute-bound. Q and R speed up the side that was already waiting.
>
> **Cost lesson:** The best purchase reverses between the two jobs even though the model is identical. Price per option also matters: here R needs no new hardware, so it may be worth taking for (i) if quality tests pass.

---

### Retention Anchors

**Core primitives**

- **Arithmetic intensity** = FLOPs ÷ bytes moved. It describes the job.
- **Machine balance** = peak FLOP/s ÷ bandwidth. It describes the chip.
- **Runtime** ≈ the larger of compute time and memory time.

**Causal edges**

- Intensity below balance → bandwidth binds → get more bandwidth or move fewer bytes.
- Intensity above balance → compute binds → get more FLOP/s or do fewer FLOPs.
- One vector at a time → very low intensity → memory-bound on chips like these.
- Sharing one weight fetch across many vectors → higher intensity → can become compute-bound.

**Boundary conditions**

- The formula gives a best-case time. Real runs are usually slower.
- It assumes fetching and calculating fully overlap, and that you have counted the bytes actually moved.
- Weight reuse depends on the software and chip really fetching each weight once.
- Speeding up one side helps only until the other side becomes the limit.
- Fitting in VRAM and keeping answer quality are separate checks.

**Next:** You will see where a language model actually runs the one-vector-at-a-time pattern, over and over.
