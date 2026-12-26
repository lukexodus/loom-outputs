## Choosing a Precision: Memory, Speed, and Quality Together

### Advance Organizer

**Goal.** Given a serving workload, you will compute capacity and time per output token at three number formats, check quality for each task, and write down the choice with the condition that would make you undo it.

**What you already have.**

- *What quantization speeds up:* storing weights in fewer bytes mainly speeds up decode, which is limited by memory reads, and helps compute-limited prefill much less.
- *Quality loss is task-specific:* you measure it by running the same inputs through both versions, task by task, and reading the answers that flip.

**When to use this procedure.** Use it before first deploying a model, and again when the model, hardware, task mix, or traffic changes noticeably.

| Term | Plain meaning |
| --- | --- |
| BF16 | 16-bit floating-point format, 2 bytes per number (our **baseline**, the version others are compared against) |
| INT8 / INT4 | 8-bit or 4-bit integer format, nominally 1 byte or half a byte per number |
| TTFT / TPOT | Time to first token / time per output token after the first |
| SLO | Service level objective: a percentile, a threshold, and a time window |
| p95 | The value that 95% of requests are at or below |

> [!question] Entry Prediction  
> A team switches its weights from INT8 to INT4, cutting weight bytes roughly in half. Predict:
>
> 1. Will TPOT also be cut roughly in half?
> 2. If accuracy drops, will it drop by about the same amount on every task?

> [!check]- Answer & Why
>
> 1. **Usually not.** Each decode step also reads the KV cache (the stored keys and values of earlier tokens). Weight-only quantization leaves those bytes unchanged. In the example below, the speed-up is about 1.27 times, not 2 times.
> 2. **Not necessarily.** One task may barely move while another drops sharply. An average across tasks can hide the one that broke.

### Conceptual Why + Worked Example

#### Three questions, each pass or fail

A precision choice has to answer three separate questions:

1. **Memory:** do enough sequences fit at once, within the hardware budget?
2. **Speed:** do TTFT and TPOT meet their SLOs under load?
3. **Quality:** does *every* task remain good enough?

Do not blend these into one score. Extra speed cannot make up for wrong invoice amounts, and high accuracy cannot help a request stuck in a queue.

Two new tools make the answer checkable.

A **quality gate** is a pass/fail rule for one task, written *before* you see the results. It names the test set, the measure, and the largest allowed drop from the baseline. Writing it first stops you from moving the bar to fit the format you hoped to ship.

A **rollback condition** states which live signal, crossing which threshold, over which window, triggers which action. You need it because a test set is only a sample of real traffic.

A **precision decision record** is the short written note holding the workload, the results for each format, the choice, the reason, and the rollback condition.

```mermaid
flowchart TD
    A["Write workload, SLOs, budget, quality gates"] --> B{"Enough sequences fit within budget?"}
    B -- No --> X["Reject this option"]
    B -- Yes --> C{"Load test meets TTFT and TPOT?"}
    C -- No --> X
    C -- Yes --> D{"Every task passes its gate?"}
    D -- No --> X
    D -- Yes --> E["Among survivors: lowest cost, then highest precision"]
    E --> F["Write record and rollback condition"]
    F --> G{"Can the rollback target carry the load?"}
    G -- No --> H["Reserve hardware or choose another action"]
    H --> G
    G -- Yes --> I["Ship and monitor"]
```

#### Worked example: the workload

All numbers here are invented for teaching.

- **Model:** 8 billion parameters, 32 layers, 8 key/value heads, head dimension 128.
- **GPU:** 24 GB (counted as $24 \times 10^9$ bytes, the cautious reading), 1,000 GB/s memory bandwidth, 200 TFLOP/s compute, 2 GB runtime and activation overhead.
- **Traffic:** at peak, 5 requests/s arrive and each spends about 8 s in the system.
- **Planning length:** 2,000 tokens held per sequence (prompt plus output).
- **SLOs:** p95 TTFT ≤ 2 s and p95 TPOT ≤ 50 ms, over 7 days.
- **Tasks:** ticket labelling, document question answering, invoice amount extraction.
- **Budget:** one GPU preferred; a second needs justification.
- **KV cache:** stays in BF16. Its precision is a separate setting from the weights.

#### Step 1: Find the concurrency you must carry

$$
L = \lambda \times W = 5 \times 8 = 40 \text{ requests in flight}
$$

*Why first:* without a target, "fits more" has no meaning.

#### Step 2: Count the sequences that fit

KV bytes per token, with BF16 cache:

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes}
$$

One sequence at planning length holds $2{,}000 \times 131{,}072 \approx 0.262$ GB. Then, rounding **down**:

$$
\text{sequences that fit} = \left\lfloor \frac{\text{VRAM} - \text{weights} - \text{overhead}}{\text{KV bytes per sequence}} \right\rfloor
$$

| Weight format | Measured weight size | Room for KV | Sequences that fit | GPUs for 40 |
| --- | --- | --- | --- | --- |
| BF16 | 16 GB | 6.0 GB | 22 | 2 |
| INT8 | 8.5 GB | 13.5 GB | 51 | 1 |
| INT4 | 4.5 GB | 17.5 GB | 66 | 1 |

*Why measured sizes:* quantized files carry extra data, such as scale factors, so INT8 is 8.5 GB here rather than a nominal 8 GB.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 235" role="img" aria-label="Memory on one 24 GB GPU at three weight formats, showing whether 40 sequences fit" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>(svg_diagram) Memory on one GPU: does the cache for 40 sequences fit?</title>  
<text x="70" y="18" fill="currentColor">(svg_diagram) One 24 GB GPU: does the cache for 40 sequences fit?</text>  
<text x="10" y="61" fill="currentColor">BF16</text>  
<rect x="70" y="40" width="320" height="32" fill="`#3b5bdb`" /><rect x="390" y="40" width="40" height="32" fill="`#6c757d`" /><rect x="430" y="40" width="120" height="32" fill="`#2b8a3e`" />  
<text x="78" y="61" fill="#fff">weights 16</text><text x="405" y="61" fill="#fff">2</text><text x="438" y="61" fill="#fff">room 6.0</text><text x="556" y="61" fill="currentColor">22 fit</text>  
<line x1="550" y1="78" x2="640" y2="78" stroke="`#e8590c`" stroke-width="2" stroke-dasharray="5 4" /><line x1="640" y1="35" x2="640" y2="82" stroke="`#e8590c`" stroke-width="4" />  
<text x="10" y="116" fill="currentColor">INT8</text>  
<rect x="70" y="95" width="170" height="32" fill="`#3b5bdb`" /><rect x="240" y="95" width="40" height="32" fill="`#6c757d`" /><rect x="280" y="95" width="270" height="32" fill="`#2b8a3e`" />  
<text x="78" y="116" fill="#fff">weights 8.5</text><text x="255" y="116" fill="#fff">2</text><text x="288" y="116" fill="#fff">room 13.5</text><text x="556" y="116" fill="currentColor">51 fit</text>  
<line x1="490" y1="90" x2="490" y2="132" stroke="`#e8590c`" stroke-width="4" />  
<text x="10" y="171" fill="currentColor">INT4</text>  
<rect x="70" y="150" width="90" height="32" fill="`#3b5bdb`" /><rect x="160" y="150" width="40" height="32" fill="`#6c757d`" /><rect x="200" y="150" width="350" height="32" fill="`#2b8a3e`" />  
<text x="78" y="171" fill="#fff">4.5</text><text x="175" y="171" fill="#fff">2</text><text x="208" y="171" fill="#fff">room 17.5</text><text x="556" y="171" fill="currentColor">66 fit</text>  
<line x1="410" y1="145" x2="410" y2="187" stroke="`#e8590c`" stroke-width="4" />  
<line x1="550" y1="30" x2="550" y2="192" stroke="currentColor" stroke-width="1.5" stroke-dasharray="3 3" />  
<text x="525" y="208" fill="currentColor">24 GB limit</text>  
<text x="70" y="228" fill="currentColor">Blue: weights. Gray: overhead. Green: KV room. Orange mark: end of 40 sequences.</text>  
</svg>

On one GPU, BF16 would leave 18 of the 40 requests waiting. Its TPOT would look fine while TTFT suffered from queue wait. An average tokens-per-second figure would not reveal what those waiting users experience.

#### Step 3: Estimate the decode floor, then load-test

A decode step reads the weights once for the whole batch, plus each running sequence's KV cache. With $B$ sequences each holding $L_{seq}$ tokens of $b$ bytes each:

$$
t_{step} \ge \frac{\text{weight bytes} + B \times L_{seq} \times b}{\text{bandwidth}}
$$

For INT8 with 40 sequences:

$$
t_{step} \ge \frac{8.5 + 10.5 \text{ GB}}{1{,}000 \text{ GB/s}} = 19 \text{ ms}
$$

Check the other limit: compute needs $40 \times 16 \text{ GFLOP} \div 200 \text{ TFLOP/s} = 3.2$ ms. Memory is slower, so it sets the floor. More FLOP/s alone would not lower it.

| Option | Step floor | Measured p95 TPOT | Measured p95 TTFT |
| --- | --- | --- | --- |
| BF16, 2 GPUs (20 each) | 21 ms | 29 ms | 1.1 s |
| INT8, 1 GPU | 19 ms | 27 ms | 1.2 s |
| INT4, 1 GPU | 15 ms | 22 ms | 1.2 s |

All three meet both SLOs. *Why still load-test:* the floor leaves out long prefills stalling decode and other overheads. It can rule an option out, but it cannot prove that one passes.

#### Step 4: Apply the quality gates

Each task uses the same 500 inputs for all formats. The gate is the largest allowed drop, in percentage points.

| Task | Gate | BF16 | INT8 (drop) | INT4 (drop) |
| --- | --- | --- | --- | --- |
| Ticket labelling | ≤ 1.0 | 94.0% | 93.8% (0.2) ✅ | 93.4% (0.6) ✅ |
| Document Q&A | ≤ 2.0 | 88.0% | 87.6% (0.4) ✅ | 86.4% (1.6) ✅ |
| Invoice extraction | ≤ 1.0 | 97.0% | 96.6% (0.4) ✅ | 92.2% (4.8) ❌ |

For invoices, INT4 turned 31 right answers wrong and 7 wrong answers right, a net loss of 24 out of 500. Reading those flips shows *what* broke, for example swapped digits in amounts.

INT4 has the most room and the fastest decode, yet it is rejected. **The smallest format that fits is not automatically the right one.**

#### Step 5: Choose and write the record

| Field | Entry |
| --- | --- |
| Workload | Peak 40 concurrent; planning length 2,000 tokens |
| Choice | INT8 weights, BF16 KV cache, one GPU (51 fit, 11 spare) |
| Why not BF16 | Passes, but needs a second GPU |
| Why not INT4 | Fails the invoice gate |
| Quality rollback | Invoices whose line items do not sum to the total exceed 5% in a 1-hour window with at least 200 invoices (BF16 normal: 3%) → switch to BF16 on **two** GPUs |
| Capacity action | Preemptions occur in 3 consecutive 5-minute windows → add a second INT8 replica |
| Re-evaluate when | Model, quantization method, task mix, or length distribution changes |

*Why two GPUs in the rollback:* one BF16 GPU fits only 22 sequences. A rollback that cannot carry the traffic replaces a quality incident with a latency incident, so the second GPU must be available before you ship.

*Why two different actions:* preemption means memory is short. Returning to BF16 would leave even less.

The sum check is a **proxy**, a stand-in signal you can observe without knowing the correct answers. It misses some errors, so also re-score a hand-labelled sample of live invoices on a schedule.

### Faded Example

Same model and GPU, but a legal team sends longer documents.

- Peak concurrency: **13**. Planning length: **6,000 tokens**. KV cache in BF16.
- Budget: up to two GPUs. Load is spread evenly across replicas.
- p95 TPOT SLO: 50 ms. Assume load tests pass for any option with enough room.

| Task (400 inputs) | Gate | BF16 | INT8 | INT4 |
| --- | --- | --- | --- | --- |
| Contract clause extraction | ≤ 1.0 | 92.0% | 89.5% | 86.0% |
| Email drafting | ≤ 3.0 | 85.0% | 84.5% | 83.0% |

> [!question] Fill the missing steps
>
> 1. KV per sequence $= 6{,}000 \times 131{,}072 \approx 0.786$ GB.
> 2. Sequences that fit per GPU: BF16 $= \lfloor 6.0 / 0.786 \rfloor = 7$; INT8 = ____; INT4 = ____.
> 3. INT8 step floor with 13 sequences = ____ ms.
> 4. Gate results: INT8 ____; INT4 ____.
> 5. Choice and GPU count: ____.
> 6. What should happen if preemptions start appearing? ____

> [!check]- Answer & Why  
> 2. INT8: $\lfloor 13.5 / 0.786 \rfloor = 17$. INT4: $\lfloor 17.5 / 0.786 \rfloor = 22$.  
> 3. $(8.5 + 13 \times 0.786) / 1{,}000$ GB/s $= (8.5 + 10.2)/1{,}000 \approx 18.7$ ms.  
> 4. Both **fail** contract extraction, with drops of 2.5 and 6.0 points. Both pass email drafting.  
> 5. **BF16 on two GPUs.** It fits $2 \times 7 = 14$, which covers 13. A shared deployment must satisfy every task's gate, so the strictest failure decides. "Do not quantize" is a valid outcome.  
> 6. **Add a third replica.** With only one spare sequence and uneven lengths possible, this is a real risk. Switching to INT8 would add room but ship a known quality failure.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Prefill-heavy traffic | Prefill is often compute-limited, so fewer weight bytes may barely improve TTFT | Separate queue wait, prefill, and decode before expecting a gain |
| Very long contexts | KV bytes outweigh weight bytes, so weight quantization buys less | Consider lower KV precision, with its **own** quality gates and load test |
| Small test set or tight gate | On 500 inputs, 0.4 points is only 2 answers and may be chance | Use more inputs and read the flips |
| Runtime handles a format poorly | Measured speed is far worse than the floor suggests | Trust the measurement and check the runtime's support |
| Sequences that fit barely equal the peak | Longer-than-planned requests cause preemption | Keep spare capacity and monitor preemptions |
| Tasks disagree | One task blocks a cheaper format for all | Use the higher precision, or cost out separate deployments, each with its own weights and GPU |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **Model:** 13 billion parameters, 40 layers, 8 key/value heads, head dimension 128. KV cache in BF16.  
> **GPU:** 48 GB, 1,500 GB/s, 300 TFLOP/s, 3 GB overhead.  
> **Measured weight sizes:** BF16 26 GB, INT8 14 GB, INT4 7.5 GB.  
> **Traffic:** 6 requests/s, 10 s in the system, planning length 3,000 tokens.  
> **SLOs:** p95 TPOT ≤ 50 ms; all options with enough room meet TTFT. Measured p95 TPOT: BF16 (two GPUs) 39 ms, INT8 41 ms, INT4 35 ms.  
> **Budget:** one GPU preferred, two allowed.
>
| Task | Gate (max drop) | BF16 | INT8 | INT4 |
| --- | --- | --- | --- | --- |
| Intent labelling | 1.0 | 95.0% | 94.8% | 94.6% |
| Code review comments | 2.0 | 81.0% | 80.2% | 79.6% |
| SQL query writing | 1.0 | 90.0% | 89.4% | 84.0% |
>
> Compute the sequences that fit and the decode floor for each viable one-GPU option. Then write your choice and its rollback condition.

> [!check]- Answer & Why  
> **Concurrency:** $6 \times 10 = 60$.
>
> **KV:** $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$ bytes per token, so about 0.492 GB per sequence.
>
> **Fit:** BF16 $\lfloor 19/0.492 \rfloor = 38$ (needs two GPUs); INT8 $\lfloor 31/0.492 \rfloor = 63$; INT4 $\lfloor 37.5/0.492 \rfloor = 76$.
>
> **Floors at 60 sequences** (KV read $\approx 29.5$ GB): INT8 $(14+29.5)/1500 \approx 29$ ms; INT4 $(7.5+29.5)/1500 \approx 25$ ms. Compute takes $60 \times 26 \text{ GFLOP} / 300 \text{ TFLOP/s} = 5.2$ ms, so memory sets the floor.
>
> **Gates:** INT8 passes all three. INT4 fails SQL, with a 6-point drop.
>
> **Choice:** INT8 on one GPU. It has only 3 spare sequences, so watch preemptions closely. If the team wants more margin, a second replica is the way to buy it.
>
> **Sample rollback condition:** if the share of generated queries that fail to run exceeds its BF16 normal level by 2 percentage points over 1 hour, with a stated minimum query count, switch to BF16 on two GPUs (76 fit). Your threshold may differ; it must name a signal, threshold, window, and feasible action. A query that runs can still be wrong, so also re-score a labelled sample.

> [!question] Transfer: a new situation  
> A month later, the INT8 deployment above shows rising preemptions and p95 TTFT. Quality signals are normal. Arrivals now peak at 7 requests/s, with 10 s in the system. One colleague says "roll back to BF16 because it is safest." Another says "move to INT4, since 76 fit." What do you do?

> [!check]- Answer & Why  
> The new concurrency is $7 \times 10 = 70$, above INT8's 63. This is a **capacity** problem.
>
> - BF16 on the same GPU fits only 38, which makes the shortage much worse.
> - INT4 would fit 70, but its SQL failure has not gone away. More traffic does not loosen a quality gate.
> - **Add a second INT8 replica.** Two fit $2 \times 63 = 126$. It uses a format that already passed and stays within the two-GPU budget.
>
> Then update the record. The old BF16 rollback on two GPUs fits 76, enough for 70 but with little spare, so confirm it with a load test.

### Retention Anchors

**Decision triggers**

- New model, hardware, task, quantization method, or length shift → redo the record.
- Quality signal crosses its threshold → roll back precision, to a target that can carry the load.
- Preemptions or queue wait rise while quality holds → fix capacity.

**Invariants**

- Memory, speed, and quality must **each** pass.
- Gates are written before results and applied per task.
- Weight precision and KV-cache precision are separate choices.
- Among options that pass, take the lowest cost, then the highest precision.

**Error traps**

- "It fits, so ship it": fitting says nothing about quality.
- "Half the bytes, half the TPOT": KV reads and other costs remain.
- "Average accuracy is fine": one task may have failed.
- "We can always roll back to BF16": only if the hardware for it exists.
