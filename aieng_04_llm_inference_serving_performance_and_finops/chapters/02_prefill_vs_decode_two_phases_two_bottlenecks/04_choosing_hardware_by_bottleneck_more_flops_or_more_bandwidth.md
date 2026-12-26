## Choosing Hardware by Bottleneck: More FLOPS or More Bandwidth?

### Advance Organizer

**Goal:** given two GPU spec sheets and a workload's prompt and output lengths, compute prefill and decode time on each, then pick the better card for that workload.

**Refreshers**

- **Workload profiles (ch01.it09):** a workload is described by its prompt lengths, output lengths, arrival spikes and concurrency.
- **Decode (ch02.it03):** each decode step reads all the weights to produce one token, so weight bytes ÷ memory bandwidth is the fastest possible time per output token.

**When this procedure applies:** one request has one GPU to itself, the model's weights fit in that GPU's memory (VRAM), and you want best-case times for comparing cards.

**Two terms before you start**

- **TFLOPS:** trillions of FLOP/s, a measure of compute throughput.
- **Gateway:** the single front-door service that model requests pass through. It can log each request's token counts.

> [!question] Entry Prediction  
> A chat request has 1,000 prompt tokens and 401 output tokens.
>
> - **GPU L40S:** 362 TFLOPS, 864 GB/s
> - **GPU A100:** 312 TFLOPS, 2,039 GB/s
>
> Which finishes first: the card with about 16% more TFLOPS, or the card with about 136% more bandwidth? By roughly what factor?

> [!check]- Answer & Why  
> The **A100**, by about **2.3×**. Almost all of this request's time is 400 decode steps, and each step waits on reading the weights from memory. Extra TFLOPS do nothing for that wait. The worked example below shows the arithmetic.

### Conceptual Why: Which Limit Binds?

Recall the rule from ch00: compute time and memory time are two limits, and **the slower one sets the runtime**.

Take a model with $P$ weights stored in BF16, a 16-bit number format using $b = 2$ bytes per weight. Each token needs $2P$ FLOPs (two per weight).

| Phase | FLOPs of work | Bytes of weights read | FLOPs per byte | Usual limit |
| --- | --- | --- | --- | --- |
| Prefill, $N$ prompt tokens in parallel | $N \times 2P$ | $P \times 2$ | $N$ | Compute, if the prompt is long enough |
| Decode, one output token | $2P$ | $P \times 2$ | $1$ | Memory bandwidth |

"FLOPs per byte" is the **arithmetic intensity**. A GPU's **machine balance** (peak FLOP/s ÷ bandwidth) is in the hundreds for these two cards. Decode's intensity of 1 is far below that, so decode is memory-bound. A long prompt has intensity far above it, so prefill is compute-bound.

This gives two new ideas.

- A request is **prefill-heavy** on a card if prefill takes longer than decode there. It is **decode-heavy** if decode takes longer. You judge this by **time**, not by token counts.
- A **bottleneck-driven hardware comparison** ranks cards by the time your requests spend against each card's limits, not by the biggest number on the spec sheet.

### The Procedure

```mermaid
flowchart TD
    A["Read prompt and output lengths from gateway logs"] --> B{"Do the weights fit in VRAM?"}
    B -- "No" --> X["Rule the card out"]
    B -- "Yes" --> C["Prefill time: slower of compute time and one weight read"]
    B -- "Yes" --> D["Decode time: (output tokens - 1) x one weight read"]
    C --> E["Label the request: which time is larger?"]
    D --> E
    E --> F["Compare total time and each phase's SLO across cards"]
```

The formulas, with $F$ = dense FLOP/s and $B$ = bandwidth:

$$
t_{in} = \frac{2P}{F} \qquad t_{out} = \frac{P \times b}{B}
$$

$$
T_{prefill} = \text{larger of } (N_{in} \times t_{in},\; t_{out}) \qquad T_{decode} = (N_{out} - 1) \times t_{out}
$$

Prefill must read the weights at least once, so it can never be shorter than $t_{out}$. It also produces the first output token, which leaves $N_{out} - 1$ tokens for decode.

### Worked Example: A Chat Assistant

**The trace.** Three records from the gateway log:

```json
{"workflow": "chat", "prompt_tokens": 850,  "output_tokens": 287}
{"workflow": "chat", "prompt_tokens": 1000, "output_tokens": 401}
{"workflow": "chat", "prompt_tokens": 1240, "output_tokens": 522}
```

The median (nearest-rank p50) is **1,000 prompt tokens** and **401 output tokens**. A real study would use thousands of records and also check p95.

**The spec sheets.** NVIDIA lists the L40S at 362.05 TFLOPS dense FP16 and BF16 (733 with sparsity), with 48 GB of memory at 864 GB/s. It lists the A100 80GB at 312 TFLOPS dense (624 with sparsity). The SXM version of the A100, which mounts directly on a server board, has 2,039 GB/s of bandwidth. [# NVIDIA L40S +3](https://www.nvidia.com/en-us/data-center/l40s.md)

Use the **dense** figure, meaning ordinary matrix math. The "with sparsity" figure assumes many weights are zero in a special pattern.

**Step 1: Size the model.** An 8-billion-weight model gives:

- Weight bytes: $8\times10^9 \times 2 = 16$ GB. This fits on both cards.
- FLOPs per token: $2 \times 8\times10^9 = 16\times10^9$.

*Why:* capacity is a pass/fail gate. Speed is irrelevant if the model cannot load.

**Step 2: Price one token of each kind, in time.**

|  | L40S | A100 |
| --- | --- | --- |
| $t_{in}$ = FLOPs per token ÷ $F$ | $16\times10^9 / 362\times10^{12}$ = **0.0442 ms** | $16\times10^9 / 312\times10^{12}$ = **0.0513 ms** |
| $t_{out}$ = weight bytes ÷ $B$ | $16 / 864$ s = **18.52 ms** | $16 / 2039$ s = **7.85 ms** |

*Why:* these four numbers depend only on model and card, so you can reuse them for every workload. On the L40S, one output token costs as much time as about 419 prompt tokens. On the A100 it costs about 153.

**Step 3: Prefill.**

- L40S: $1000 \times 0.0442 = 44.2$ ms (longer than one 18.5 ms read, so compute binds)
- A100: $1000 \times 0.0513 = 51.3$ ms (longer than one 7.85 ms read, so compute binds)

*Why:* the L40S wins this phase, because this is where TFLOPS count.

**Step 4: Decode.**

- L40S: $400 \times 18.52 = 7{,}407$ ms
- A100: $400 \times 7.85 = 3{,}139$ ms

*Why:* each token depends on the one before it, so the 400 reads happen one after another.

**Step 5: Label and pick.**

|  | Prefill | Decode | Total | Label |
| --- | --- | --- | --- | --- |
| L40S | 44 ms | 7,407 ms | **7.45 s** | decode-heavy |
| A100 | 51 ms | 3,139 ms | **3.19 s** | decode-heavy |

**Pick the A100.** It gives up 7 ms in prefill and gains about 4,268 ms in decode.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 150" role="img" aria-label="Time bars for one chat request: L40S takes 7.45 seconds and A100 takes 3.19 seconds, with prefill a tiny sliver of each">  
<title>Where one chat request spends its time (svg_diagram)</title>  
<text x="10" y="20" font-size="14" fill="currentColor">Where one chat request spends its time (svg_diagram)</text>  
<text x="10" y="58" font-size="13" fill="currentColor">L40S</text>  
<rect x="70" y="42" width="3" height="24" fill="`#e8871e`" />  
<rect x="73" y="42" width="497" height="24" fill="`#3b7dd8`" />  
<text x="578" y="59" font-size="13" fill="currentColor">7.45 s</text>  
<text x="10" y="98" font-size="13" fill="currentColor">A100</text>  
<rect x="70" y="82" width="3" height="24" fill="`#e8871e`" />  
<rect x="73" y="82" width="211" height="24" fill="`#3b7dd8`" />  
<text x="292" y="99" font-size="13" fill="currentColor">3.19 s</text>  
<rect x="70" y="124" width="12" height="12" fill="`#e8871e`" />  
<text x="88" y="135" font-size="12" fill="currentColor">prefill (thin sliver)</text>  
<rect x="230" y="124" width="12" height="12" fill="`#3b7dd8`" />  
<text x="248" y="135" font-size="12" fill="currentColor">decode</text>  
</svg>

### Faded Example: A Document Screener

Same model, same cards. A batch workflow reads a long document and answers with a very short verdict.

```json
{"workflow": "doc-screen", "prompt_tokens": 19400, "output_tokens": 3}
{"workflow": "doc-screen", "prompt_tokens": 21300, "output_tokens": 3}
{"workflow": "doc-screen", "prompt_tokens": 18700, "output_tokens": 3}
{"workflow": "doc-screen", "prompt_tokens": 20600, "output_tokens": 3}
{"workflow": "doc-screen", "prompt_tokens": 20000, "output_tokens": 3}
```

> [!question] Fill the Gaps
>
> 1. p50 prompt length = ______
> 2. Prefill: L40S ______ ms, A100 ______ ms
> 3. Number of decode steps = ______
> 4. Decode: L40S ______ ms, A100 ______ ms
> 5. Label: ______. Pick: ______, because ______.

> [!check]- Answer & Why
>
> 1. Sorted: 18,700, 19,400, **20,000**, 20,600, 21,300. The p50 is **20,000**.
> 2. L40S: $20{,}000 \times 0.0442 \approx$ **884 ms**. A100: $20{,}000 \times 0.0513 \approx$ **1,026 ms**.
> 3. $3 - 1 =$ **2**.
> 4. L40S: $2 \times 18.52 \approx$ **37 ms**. A100: $2 \times 7.85 \approx$ **16 ms**.
> 5. **Prefill-heavy**. Pick the **L40S**: about 921 ms against 1,042 ms.
>
> **Why:** the work is now mostly parallel compute, so higher TFLOPS pays off. The margin is only about 1.13×, because the compute gap between these cards is small. The "better" card flipped with no change to the hardware or model.

### Boundary Conditions & Failure Modes

**1. "Prefill-heavy" does not automatically mean "buy TFLOPS."** Take 20,000 prompt tokens and 21 output tokens.

|  | Prefill | Decode | Total |
| --- | --- | --- | --- |
| L40S | 884 ms | 370 ms | 1,254 ms |
| A100 | 1,026 ms | 157 ms | **1,183 ms** |

Both cards call this prefill-heavy, yet the A100 wins. Its decode saving is larger than its prefill loss. The label says where the time goes, so you still have to **compute both totals**.

**2. Short prompts make prefill bandwidth-bound too.** With 2-byte weights, compute time and one weight read are equal when $N_{in} = F/B$, the machine balance. That is about 419 tokens on the L40S and 153 on the A100. At 100 prompt tokens, prefill takes 18.5 ms on the L40S and 7.85 ms on the A100. The lower-TFLOPS card wins **both** phases.

**3. Average tokens/sec hides the phases.** The chat request on the L40S averages $401 / 7.45 \approx 54$ output tokens/sec. The screener averages $3 / 0.92 \approx 3$, despite processing 20,000 prompt tokens. Neither number tells you how long the user waited for the first token.

**4. Spec sheets mislead if misread.**

- Check dense against sparse.
- Check the exact variant: the A100 80GB PCIe (plug-in card) is listed at 1,935 GB/s, not 2,039.
- Check GB/s (bytes) against Gb/s (bits).

**5. These are floors.** Real hardware runs below peak. A card whose floor misses a target will certainly miss it. A card whose floor meets the target still has to be measured.

**6. Out of scope here:** weights fitting does not prove that a server has enough memory to run, and many requests sharing one card changes the decode arithmetic. The second point is the next unit.

### Exit Check: Unassisted Problem & Transfer

Cards M and N are fictional, and their prices are illustrative.

|  | Card M | Card N |
| --- | --- | --- |
| Dense compute | 500 TFLOPS | 300 TFLOPS |
| Bandwidth | 1,000 GB/s | 3,000 GB/s |
| VRAM | 48 GB | 64 GB |
| Price per hour | $2.00 | $5.00 |

A code-review agent uses a **20-billion-weight BF16 model**. Its gateway logs show:

| Length | p50 | p95 |
| --- | --- | --- |
| Prompt tokens | 8,000 | 30,000 |
| Output tokens | 201 | 801 |

> [!question] Problem (no notes)  
> For a typical request (p50 prompt, p50 output):
>
> - (a) Do the weights fit on each card?
> - (b) Compute prefill, decode and total time on each card.
> - (c) Label the request and pick the faster card.

> [!check]- Answer & Why  
> **(a)** $20\times10^9 \times 2 = 40$ GB. It fits on both, but M has only 8 GB to spare, against 24 GB on N.
>
> **(b)** Each token needs $40\times10^9$ FLOPs.
>
|  | $t_{in}$ | $t_{out}$ | Prefill | Decode | Total |
| --- | --- | --- | --- | --- | --- |
| M | 0.080 ms | 40 ms | 640 ms | 8,000 ms | **8.64 s** |
| N | 0.133 ms | 13.33 ms | 1,067 ms | 2,667 ms | **3.73 s** |
>
> **(c)** Decode-heavy on both. **Pick N**, about 2.3× faster.
>
> **Why:** M has more compute, but most of the time is 200 sequential weight reads, and N reads three times faster.

> [!question] Transfer: New Constraints  
> The service targets are p95 TTFT ≤ 3 s and p95 TPOT ≤ 20 ms.
>
> - (d) Which card can meet both?
> - (e) What minimum dense TFLOPS and bandwidth would a third card need?
> - (f) Which of M and N is cheaper per typical request, if the card does nothing else during that request?

> [!check]- Answer & Why  
> **(d) Neither.**
>
|  | p95 prefill floor (≤ 3 s) | Per-token floor (≤ 20 ms) |
| --- | --- | --- |
| M | 2.4 s, possible | 40 ms, **fails** |
| N | 4.0 s, **fails** | 13.33 ms, possible |
>
> Use the p95 **prompt** for the prefill check, because longer prompts always take longer to prefill. TTFT can never be shorter than prefill.
>
> **(e)** Rearrange each floor for the unknown:
>
> - $F = \dfrac{30{,}000 \times 40\times10^9}{3} = 400$ TFLOPS
> - $B = \dfrac{40 \text{ GB}}{0.020 \text{ s}} = 2{,}000$ GB/s
>
> These are bare minimums at peak speed with no waiting, so a real choice needs margin above them.
>
> **(f)** Cost = price per second × seconds.
>
> - M: $\$2.00 / 3600 \times 8.64 \approx \$0.0048$
> - N: $\$5.00 / 3600 \times 3.73 \approx \$0.0052$
>
> **M is cheaper**, though much slower. N is 2.3× faster but costs 2.5× as much. M still fails the TPOT target, so its lower price does not make it acceptable. This figure also ignores idle time and requests sharing a card.

### Retention Anchors

**Decision triggers**

- Long outputs: look at **bandwidth** first.
- Very long prompts with tiny outputs: look at **dense TFLOPS**, then confirm with totals.
- Short prompts: bandwidth can govern both phases.

**Invariants**

- One output token's floor = weight bytes ÷ bandwidth. TFLOPS do not appear in it.
- Long-prompt prefill time = prompt tokens × FLOPs per token ÷ FLOP/s.
- Check capacity first, then compute both phases, then compare each with its own target.

**Error traps**

- "More TFLOPS means faster for every LLM workload." It depends on which phase takes the time.
- Judging prefill-heavy or decode-heavy by token counts instead of time.
- Using the "with sparsity" number.
- Treating a best-case floor as a promised latency.
- Treating the faster card as automatically the cheaper one.
