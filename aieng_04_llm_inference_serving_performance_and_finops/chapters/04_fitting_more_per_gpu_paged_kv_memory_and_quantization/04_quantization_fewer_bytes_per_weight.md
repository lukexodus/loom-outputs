## Quantization: Fewer Bytes per Weight

### Advance Organizer

**Where you are.** This chapter is about fitting more work on one GPU. Paged KV memory cut the space *wasted* inside the KV cache. This unit shrinks the other large item, the **weights**.

**What you already have.**

- **Weight footprint** = element count × bytes per element.
- **GPU memory budget**: VRAM = weights + KV cache + runtime and activation overhead + headroom.
- **Bytes per number**: FP32 = 4, FP16 and BF16 = 2, INT8 = 1, INT4 = 0.5.

**The problem.** Weights occupy VRAM before the first request arrives. Every byte they use is a byte the KV cache cannot use.

**The fix.** **Quantization** means storing numbers with fewer bits, by rounding them onto a small set of allowed values.

> [!question] Entry Prediction  
> A model's weights take 16 GB in BF16 (16 bits each). You switch to a "4-bit" version of the same model. Will the weights take (a) exactly 4 GB, (b) more than 4 GB, or (c) less than 4 GB? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(b), in typical 4-bit formats.** The "4" describes the code stored for each *quantized* weight. The file also needs extra numbers to turn those codes back into weight values, and some parts of the model are often left at 16 bits. You will compute the size below.

### Concrete-to-Abstract Model

#### Start with the telemetry

A 24 GB GPU serves a model with 8 billion weights in BF16:

```text
time    running  waiting  kv_blocks_used  preemptions_total
12:00        14        0             71%                  0
12:01        19        6             98%                  2
12:02        19       15             99%                 11
```

Running requests stall at 19, the KV blocks are nearly full, the queue grows, and the preemption counter climbs. The weights hold 16 of the 24 GB. Making them smaller would leave room for more KV blocks.

#### Scale and round, one weight

INT4 can hold the whole numbers from −8 to 7. A weight such as 0.623 is not one of them, so we need a conversion:

1. Pick a **scale** $s$: one multiplier shared by a group of weights. It is the size of one step on the grid.
2. Divide the weight by $s$ and round to a whole number, the **code** $q$. Store $q$.
3. When the weight is needed, compute $\hat w = s \times q$. The hat means "rebuilt, approximately".

This unit uses **symmetric** quantization: code 0 means exactly 0, and the codes run equally far both ways (−7 to 7 for INT4, −127 to 127 for INT8). The scale comes from the largest absolute value in the group:

$$
s = \frac{\max |w|}{q_{\max}}, \qquad q_{\max} = 7 \text{ (INT4) or } 127 \text{ (INT8)}
$$

```mermaid
flowchart LR
    A["Original weight w = 0.623"] -->|"divide by s"| B["3.43"]
    B -->|"round, keep within -7 to 7"| C["Stored code q = 3"]
    C -->|"multiply by s"| D["Rebuilt weight = 0.544"]
    S["Scale s = 0.1814<br/>stored once per group"] -.-> B
    S -.-> D
    D --> E["Rounding error = 0.544 - 0.623 = -0.079"]
```

**Invariant:** rounding moves a value by at most half a step, so $|\hat w - w| \le s/2$. Fewer bits mean fewer codes, larger steps and a larger possible error.

#### Which numbers get rounded?

A layer multiplies its weights by an incoming list of numbers. Those temporary numbers, which differ for every request, are called **activations**.

| Scheme | Weights | Activations | Where the scales come from |
| --- | --- | --- | --- |
| **Weight-only** (for example W4A16: 4-bit weights, 16-bit activations) | Stored as low-bit codes, rebuilt when used | Stay in BF16 | Computed from the weights, which are fixed |
| **Weight-and-activation** (for example W8A8: both 8-bit) | Stored as low-bit codes | Also rounded to low-bit codes | Activations also need scales, estimated from sample inputs or computed while running |

Both schemes shrink the stored weights. Activations are temporary, so in your budget they sit in the "runtime and activation overhead" line, separate from the weight line.

### Worked → Faded Practice + Misconception Repair

#### Worked example A: round four weights by hand

Group: $[0.623,\ -1.270,\ 0.048,\ 0.334]$. The largest absolute value is 1.270.

**INT8:** $s = 1.270 / 127 = 0.01$.  
**INT4:** $s = 1.270 / 7 = 0.1814$.

| $w$ | INT8 code | INT8 $\hat w$ | INT8 error | INT4 code | INT4 $\hat w$ | INT4 error |
| --- | --- | --- | --- | --- | --- | --- |
| 0.623 | 62 | 0.620 | −0.003 | 3 | 0.544 | −0.079 |
| −1.270 | −127 | −1.270 | 0 | −7 | −1.270 | 0 |
| 0.048 | 5 | 0.050 | +0.002 | 0 | 0.000 | −0.048 |
| 0.334 | 33 | 0.330 | −0.004 | 2 | 0.363 | +0.029 |

Error is $\hat w - w$. To summarize it, drop the signs and average, so that positive and negative errors cannot cancel:

- INT8 mean absolute error: $(0.003 + 0 + 0.002 + 0.004)/4 = 0.0023$
- INT4 mean absolute error: $(0.079 + 0 + 0.048 + 0.029)/4 = 0.039$

INT4's error here is about 17 times larger, because its step is about 18 times wider. Notice that 0.048 became exactly 0: it was less than half a step from zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 180" width="100%" role="img" aria-label="Four weights snapping to the nearest of fifteen INT4 grid points (svg_diagram)">  
 <title>INT4 grid for this group (svg_diagram)</title>  
 <g font-family="sans-serif" font-size="13" text-anchor="middle" fill="currentColor">  
 <text x="340" y="18">Open dots: original weights. Filled dots: rebuilt weights (svg_diagram)</text>  
 <text x="40" y="45">-1.270</text>  
 <text x="345" y="45">0.048</text>  
 <text x="419" y="45">0.334</text>  
 <text x="490" y="45">0.623</text>  
 <line x1="40" y1="112" x2="640" y2="112" stroke="currentColor" stroke-width="1.5" />  
 <path d="M40 105V119M82.9 105V119M125.7 105V119M168.6 105V119M211.4 105V119M254.3 105V119M297.1 105V119M340 105V119M382.9 105V119M425.7 105V119M468.6 105V119M511.4 105V119M554.3 105V119M597.1 105V119M640 105V119" stroke="currentColor" />  
 <path d="M40 66V106M351.3 66L340 106M418.9 66L425.7 106M487.2 66L468.6 106" stroke="`#d9730d`" stroke-width="2" fill="none" />  
 <g fill="none" stroke="currentColor" stroke-width="2">  
 <circle cx="40" cy="60" r="5" />  
 <circle cx="351.3" cy="60" r="5" />  
 <circle cx="418.9" cy="60" r="5" />  
 <circle cx="487.2" cy="60" r="5" />  
 </g>  
 <circle cx="40" cy="112" r="5" fill="`#d9730d`" />  
 <circle cx="340" cy="112" r="5" fill="`#d9730d`" />  
 <circle cx="425.7" cy="112" r="5" fill="`#d9730d`" />  
 <circle cx="468.6" cy="112" r="5" fill="`#d9730d`" />  
 <text x="40" y="138">-7</text><text x="82.9" y="138">-6</text><text x="125.7" y="138">-5</text><text x="168.6" y="138">-4</text><text x="211.4" y="138">-3</text><text x="254.3" y="138">-2</text><text x="297.1" y="138">-1</text><text x="340" y="138">0</text><text x="382.9" y="138">1</text><text x="425.7" y="138">2</text><text x="468.6" y="138">3</text><text x="511.4" y="138">4</text><text x="554.3" y="138">5</text><text x="597.1" y="138">6</text><text x="640" y="138">7</text>  
 <text x="340" y="166">INT4 codes; each step is 0.1814</text>  
 </g>  
</svg>

**Why one large value hurts.** Add an unusually large weight, 8.000, to the group. Now $s = 8/7 = 1.143$. The original four become 1.143, −1.143, 0 and 0, and their mean absolute error rises from 0.039 to 0.257. One **outlier** stretched the grid for everyone. This is why many formats give each small group of weights its own scale.

#### Faded step A

> [!question] Your turn  
> Quantize $[2.10,\ -0.95,\ 0.40,\ -1.55]$ to INT4 with one scale. Find $s$, the codes, the rebuilt values and the mean absolute error.

> [!check]- Answer & Why  
> $s = 2.10/7 = 0.30$, set by the largest absolute value, so nothing falls outside −7 to 7.
>
| $w$ | $w/s$ | code | $\hat w$ | error |
| --- | --- | --- | --- | --- |
| 2.10 | 7.00 | 7 | 2.10 | 0 |
| −0.95 | −3.17 | −3 | −0.90 | +0.05 |
| 0.40 | 1.33 | 1 | 0.30 | −0.10 |
| −1.55 | −5.17 | −5 | −1.50 | +0.05 |
>
> Mean absolute error = $0.20/4 = 0.05$. Every error is within $s/2 = 0.15$, as the invariant requires.

#### Worked example B: footprint and memory budget

**Model.** 8.0 billion weights, 32 layers, 8 key/value heads, head dimension 128, KV cache in BF16.

**Budget.** 24 GB GPU (decimal GB), 1.5 GB runtime and activation overhead, 1.5 GB headroom. Each request is planned at 2,000 tokens (prompt + output).

**The 4-bit recipe (an example W4A16 format):**

- 7.0 billion weights become INT4, with one 2-byte scale for every group of 128.
- 1.0 billion stay in BF16. These are the table that turns token IDs into vectors and the final layer that turns vectors into token scores.

**Step 1: add up everything that is stored.** Two 4-bit codes pack into one byte.

| Part | Arithmetic | Size |
| --- | --- | --- |
| INT4 codes | $7.0\times10^9 \times 0.5$ B | 3.500 GB |
| Scales | $(7.0\times10^9 / 128) \times 2$ B | 0.109 GB |
| BF16 parts | $1.0\times10^9 \times 2$ B | 2.000 GB |
| **Total** |  | **5.609 GB** |

**Overhead beyond nominal bits** is everything above the advertised 4 bits per weight. Here the average is $5.609 \times 8 / 8.0 = 5.61$ bits per weight.

**Step 2: KV bytes per token.** This uses your formula. We are quantizing weights only, so the number is the same before and after.

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ B}
$$

**Step 3: rebuild the budget.** Overhead is held at 1.5 GB as an assumption; on a real server you would measure it.

|  | BF16 weights | 4-bit recipe |
| --- | --- | --- |
| Weights | 16.000 GB | 5.609 GB |
| Room for KV = 24 − weights − 3.0 | 5.000 GB | 15.391 GB |
| Capacity = room ÷ 131,072 B | 38,146 tokens | 117,421 tokens |
| Sequences = capacity ÷ 2,000, rounded down | **19** | **58** |

The 19 matches the ceiling in the trace. With the 4-bit recipe, memory alone would allow 58. Whether the server meets its latency SLOs at that load is a separate measurement.

#### Faded step B

> [!question] Your turn  
> Keep the same model, GPU and recipe, but store the 7.0 billion quantized weights as **INT8**. Find the weight footprint, token capacity and sequence count.

> [!check]- Answer & Why
>
> - Codes: $7.0\times10^9 \times 1$ B = 7.000 GB
> - Scales: unchanged at 0.109 GB, because the number of groups did not change
> - BF16 parts: 2.000 GB
> - **Weights: 9.109 GB**, compared with a naive "half of 16" = 8 GB
> - KV room: $24 - 9.109 - 3.0 = 11.891$ GB
> - Capacity: $11.891\times10^9 / 131{,}072 = 90{,}718$ tokens
> - **45 sequences**
>
> Only the codes changed size. Scales and BF16 parts are costs that do not halve when the code width halves.

#### Misconception repair: "4-bit takes exactly one quarter of BF16"

The reasoning sounds right, since $4/16 = 1/4$. It applies that ratio to the **whole model**, when it holds only for the **codes of the quantized weights**.

| Estimate | Weights | Sequences |
| --- | --- | --- |
| Naive quarter | 4.000 GB | 64 |
| Counting what is stored | 5.609 GB (35% of BF16) | 58 |

A plan built on 64 would promise six sequences that do not fit. The exact percentage depends on the group size and on which parts stay in BF16, so read the actual format's recipe or measure the loaded size.

Also note what this arithmetic does *not* tell you: how much the rounding error changes the model's answers. That has to be tested on the model itself.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Using the same group of weights, why does INT4 usually give more rounding error than INT8? Why can one unusually large weight make it worse?

> [!check]- Answer & Why  
> Both formats must cover the same range, set by the largest absolute value. INT4 covers it with 7 steps on each side and INT8 with 127, so each INT4 step is about 18 times wider. Rounding can move a value by up to half a step, so wider steps allow larger errors. An outlier widens the range, which widens *every* step in its group, so ordinary small weights may collapse to the same code or to zero.

> [!question] New workload  
> A model has 12 billion weights, 40 layers, 8 key/value heads and head dimension 128, with a BF16 KV cache. The GPU has 24 GB, with 1.5 GB overhead and 1.5 GB headroom. The 4-bit recipe keeps 1.0 billion weights in BF16 and uses one 2-byte scale per **64** quantized weights.
>
> A concurrency spike needs 35 sequences at 2,500 tokens each. A teammate says: "BF16 is 24 GB, so 4-bit is 6 GB, and 35 fits."
>
> 1. Is the teammate right?
> 2. Would raising the group size to 1,024 fix it?

> [!check]- Answer & Why  
> **1. No.**
>
> - Codes: $11\times10^9 \times 0.5$ B = 5.500 GB
> - Scales: $(11\times10^9/64)\times 2$ B = 0.344 GB
> - BF16 parts: 2.000 GB
> - Weights: **7.844 GB**
> - KV per token: $2\times40\times8\times128\times2 = 163{,}840$ B
> - KV room: $24 - 7.844 - 3.0 = 13.156$ GB, or 80,299 tokens
> - Capacity: **32 sequences**
>
> The spike needs $35 \times 2{,}500 \times 163{,}840$ B = 14.336 GB, so you are about 1.18 GB short. The teammate's 6 GB figure would allow 36 sequences, which is why the shortcut looked safe.
>
> **2. No.** Scales fall to 0.021 GB and weights to 7.521 GB. Capacity becomes 82,266 tokens, still only 32 full sequences. Larger groups also share each scale across more weights, which tends to increase rounding error, since an outlier now affects more neighbors.
>
> Options from earlier units include limiting running sequences to 32 and letting the rest wait, capping prompt or output length where the SLO and product allow it, or using a GPU with more VRAM.

### Retention Anchors

**Core primitives**

- Scale: $s = \max|w| / q_{\max}$
- Store: $q = \text{round}(w/s)$
- Rebuild: $\hat w = s \times q$
- Footprint = codes + scales + parts kept at higher precision
- Weight-only rounds the weights; weight-and-activation rounds the temporary numbers too

**Causal edges**

- Fewer bits → wider steps → larger possible rounding error
- Outlier in a group → larger $s$ → more error for its neighbors
- Smaller groups → more scales → more bytes, usually less error
- Smaller weights → more VRAM for KV cache → more sequences fit

**Boundary conditions**

- $|\hat w - w| \le s/2$ holds when no value falls outside the code range.
- "4-bit" names the code width, **not** the average bits per weight or the total memory.
- More sequences fitting in memory does not by itself show that latency SLOs are met or that answers are unchanged.
