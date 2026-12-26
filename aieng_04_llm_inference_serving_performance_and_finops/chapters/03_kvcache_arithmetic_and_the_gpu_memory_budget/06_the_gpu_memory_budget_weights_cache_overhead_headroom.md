## The GPU Memory Budget: Weights, Cache, Overhead, Headroom

### Advance Organizer

**Goal.** Given one GPU and one model, work out how many tokens of KV cache fit, using subtraction and one division.

**You already have two tools.**

- VRAM capacity (the GPU's own memory) is a hard limit, separate from the speed limits set by compute and memory bandwidth.
- Your `kv_bytes()` function turns a token count into cache bytes. This unit runs that relationship backwards, from available bytes to tokens.

**When to use this procedure.** Use it before choosing a GPU, before setting a maximum prompt length, and whenever a model starts successfully but fails on large requests.

Here is an illustrative log, constructed for this lesson. The GPU has 24 GiB, and the model has the published shape of Llama 3.1 8B.

```text
gpu_memory_total      24.00 GiB
after_weight_load     14.96 GiB used
health_check          ready
req 81a1  prompt= 1,200  output=  300   status=200
req 81a2  prompt=96,000  output=2,000   status=503  (no GPU memory for KV cache)
```

> [!question] Entry Prediction  
> After the weights load, $24 - 14.96 = 9.04$ GiB appears free. Each token needs 128 KiB of cache (1 KiB = 1,024 bytes). A teammate concludes: "That is room for about 74,000 tokens, so a 70,000-token request is safe."
>
> What is wrong with this reasoning?

> [!check]- Answer & Why  
> The division is correct, but the starting number is wrong. Weights are not the only other user of GPU memory. The serving software and the temporary results of each computation also need space, and you should leave a safety margin. In the worked example below, only about 42,000 tokens fit, so the 70,000-token request does not.

### Conceptual Why + Worked Example

#### Four claims on one fixed space

VRAM does not stretch. Every byte given to one use is unavailable to the others.

| Part | Symbol | What it is | How you get it |
| --- | --- | --- | --- |
| Weights | $W$ | The model's learned numbers | Parameter count × bytes per element |
| Runtime and activation overhead | $O$ | Explained below | Measure it, or state an assumption |
| Headroom | $H$ | Space you deliberately leave unused | A policy you choose |
| KV cache | $C$ | Keys and values for tokens held | Whatever remains |

**Runtime and activation overhead** has two pieces:

- **Runtime memory** is what the serving software and GPU libraries occupy just to operate, such as loaded GPU programs and internal bookkeeping.
- **Activation memory** holds the temporary results passed between layers during a forward pass. It is needed while a step is being computed, and it can grow when more tokens are processed in one step.

**Headroom** protects you when an estimate is too low or a temporary spike is larger than usual. Without it, the result can be an out-of-memory error.

The **VRAM budget equation** says the four parts add up to the total $V$:

$$
V = W + O + H + C \qquad\Rightarrow\qquad C = V - W - O - H
$$

The cache is solved for last because it is the part that changes with your traffic.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![A container representing GPU memory, filled from the bottom with a large slab of model weights, a thin overhead layer, cache slices of which one long request's slice is much thicker than the others, and empty headroom at the top.](Attachments/ch03_it06_v1.jpg)
*One fixed container: cache gets only the space the other parts do not claim, and long requests take more of it.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

In the picture, **Model weights** and **Runtime and activations** are claimed before any request's cache. The **Long request cache** and each **Short request cache** share what is left below the **Headroom**. The picture shows only how capacity is shared. It is not to scale, and it does not show where bytes physically sit in memory.

#### From bytes to tokens

**Cache capacity in tokens** is the number of tokens whose keys and values fit inside $C$:

$$
T = \left\lfloor \frac{C}{b} \right\rfloor
$$

The brackets $\lfloor\ \rfloor$ mean "round down," since a partly stored token is useless. The per-token size $b$ is the formula you already know:

$$
b = 2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times \text{bytes per element}
$$

This is your earlier rule, footprint = element count × bytes per element, applied a second time. It gave you $W$ from the weight tensors, and it gives you $b$ from the key and value tensors.

$T$ is a **shared** total. It counts prompt plus output tokens across all sequences held at the same time.

#### Worked example: the server in the log

**Given:**

- 24 GiB GPU
- 8.03 billion parameters in BF16 (2 bytes each)
- 32 layers, 8 KV heads, head dimension 128, BF16 cache
- Context length (the most tokens, prompt plus output, that the model is designed to accept in one sequence): 131,072
- Assumed overhead: 1.5 GiB
- Chosen headroom: 10% of VRAM

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Total | $V = 24$ GiB | This is the fixed limit. |
| 2. Weights | $8.03\times10^9 \times 2 = 16.06$ GB $= 14.96$ GiB | Divide bytes by $1024^3$ so the units match $V$. |
| 3. Overhead | $O = 1.50$ GiB | An assumption, written down so it can be checked. |
| 4. Headroom | $H = 0.10 \times 24 = 2.40$ GiB | A safety policy. |
| 5. Cache space | $C = 24 - 14.96 - 1.50 - 2.40 = 5.14$ GiB | Cache receives the remainder. |
| 6. Per token | $b = 2\times32\times8\times128\times2 = 131{,}072$ bytes $= 128$ KiB | Comes from the model's shape. |
| 7. Capacity | $T = \lfloor 5.14 \times 8{,}192 \rfloor = 42{,}106$ tokens | 1 GiB ÷ 128 KiB = 8,192 tokens. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 190" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>24 GiB memory budget drawn to scale (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="190" fill="`#ffffff`" />  
<text x="20" y="24" fill="`#111111`" font-weight="bold">24 GiB budget, drawn to scale (svg_diagram)</text>  
<rect x="20" y="45" width="424" height="60" fill="`#1f4e79`" />  
<rect x="444" y="45" width="42" height="60" fill="`#f2b134`" />  
<rect x="486" y="45" width="146" height="60" fill="`#2e8b57`" />  
<rect x="632" y="45" width="68" height="60" fill="`#e6e6e6`" stroke="`#666666`" />  
<text x="232" y="80" fill="`#ffffff`" text-anchor="middle">Weights 14.96 GiB</text>  
<text x="559" y="80" fill="`#ffffff`" text-anchor="middle">KV cache 5.14 GiB</text>  
<text x="666" y="71" fill="`#111111`" text-anchor="middle">Headroom</text>  
<text x="666" y="91" fill="`#111111`" text-anchor="middle">2.40</text>  
<line x1="465" y1="105" x2="432" y2="128" stroke="`#333333`" />  
<text x="428" y="133" fill="`#111111`" text-anchor="end">Overhead 1.50 GiB</text>  
<path d="M444 143 L444 152 L700 152 L700 143" fill="none" stroke="`#b00020`" stroke-width="2" />  
<text x="700" y="174" fill="`#b00020`" text-anchor="end">"Free" after weights: 9.04 GiB. Cache gets only 5.14 GiB.</text>  
</svg>

#### Read the result against the log

- **Request 81a1** holds $1{,}200 + 300 = 1{,}500$ tokens, about 0.18 GiB. It fits easily.
- **Request 81a2** holds $96{,}000 + 2{,}000 = 98{,}000$ tokens, about 11.96 GiB. The cache space is 5.14 GiB, so it cannot fit.
- **Full context** would need $131{,}072 \times 128$ KiB $= 16$ GiB, for a single sequence. This GPU can hold only about 32% of it.

So "the model loaded" tells you that $W$ fit. It does not tell you that the advertised context length can be served.

### Faded Example

A different setup: a **48 GiB** GPU and a hypothetical **12-billion-parameter** BF16 model with 40 layers, 8 KV heads, head dimension 128, a BF16 cache, and a context length of 131,072. Assume 2.0 GiB of overhead and 10% headroom.

Steps already done:

- $W = 12\times10^9 \times 2 = 24$ GB $= 22.35$ GiB
- $O = 2.0$ GiB

> [!question] Fill in the missing steps
>
> 1. $H = $ ____
> 2. $C = $ ____
> 3. $b = $ ____ bytes
> 4. $T = $ ____ tokens
> 5. Can it serve a 100,000-token prompt with 8,000 output tokens, by itself? Can it serve the full context length?

> [!check]- Answer & Why
>
> 1. $H = 0.10 \times 48 = 4.8$ GiB. Headroom is a share of the total, not of what remains after weights.
> 2. $C = 48 - 22.35 - 2.0 - 4.8 = 18.85$ GiB.
> 3. $b = 2\times40\times8\times128\times2 = 163{,}840$ bytes (160 KiB). The leading 2 counts both keys and values.
> 4. One GiB holds $1{,}073{,}741{,}824 / 163{,}840 = 6{,}553.6$ tokens, so $T = \lfloor 18.85 \times 6{,}553.6 \rfloor = 123{,}535$.
> 5. The request holds 108,000 tokens, so it **fits**. Full context needs 131,072 tokens, which is 7,537 more than the capacity, so it **does not fit**. A very large GPU can still fall short of a model's context length.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Overhead treated as a constant | Larger batches or prompt chunks can raise activation memory. | Measure peak memory under your heaviest realistic step. |
| GB mixed with GiB | Using 16.06 as GiB removes 1.10 GiB, about 9,000 tokens in the worked example. | Convert every term to one unit first. |
| Marketed capacity used as $V$ | The memory the GPU actually reports may be lower. | Read the total from the GPU's monitoring tool. |
| Another process shares the GPU | Its memory is missing from your equation. | Subtract it from $V$ as well. |
| Engine has a "memory fraction" setting | The fraction may already include weights and overhead, so you may subtract something twice. | Check what the fraction covers in your engine's documentation. |
| $C$ is zero or negative | The setup does not fit under your assumptions. | Change the GPU or the model. Do not quietly delete the headroom. |
| Model design differs from the formula | Some designs store different amounts in different layers. | Check the model's configuration before using one $b$ for all layers. |

**When the failure appears** depends on the serving software. Some engines check at startup and refuse a context length that cannot fit. Others can report ready and then reject or fail large requests later.

**What $T$ does not tell you:** it is a storage ceiling only. It says nothing about whether TTFT or TPOT will meet an SLO.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An **80 GiB** GPU serves a hypothetical **30-billion-parameter** BF16 model with 48 layers, 8 KV heads, head dimension 128, and a BF16 cache. Overhead is 3 GiB and headroom is 10%.
>
> Three requests are in flight. Their final (prompt, output) token counts would be (30,000, 2,000), (20,000, 1,000), and (16,000, 4,000).
>
> Can the cache hold all three at their final lengths?

> [!check]- Answer & Why
>
> - $W = 60$ GB $= 55.88$ GiB
> - $H = 8$ GiB
> - $C = 80 - 55.88 - 3 - 8 = 13.12$ GiB
> - $b = 2\times48\times8\times128\times2 = 196{,}608$ bytes (192 KiB), about 5,461.3 tokens per GiB
> - $T = \lfloor 13.12 \times 5{,}461.3 \rfloor = 71{,}652$ tokens
> - Demand $= 32{,}000 + 21{,}000 + 20{,}000 = 73{,}000$ tokens
>
> **No.** The requests are 1,348 tokens over capacity. If you had subtracted only the weights, you would have found room for about 131,700 tokens and wrongly approved the load.

> [!question] Transfer: solve for the GPU  
> A contract-review feature must handle one request with a 100,000-token prompt and 4,000 output tokens on the 8-billion-parameter model from the worked example. Overhead stays 1.5 GiB and headroom stays 10%. A colleague proposes a 32 GiB GPU: "32 minus 15 leaves 17, and we need under 13."
>
> What is the minimum VRAM? If you must use 32 GiB and keep 4,000 output tokens, what prompt cap fits?

> [!check]- Answer & Why  
> The cache must hold 104,000 tokens, so $C = 104{,}000 / 8{,}192 = 12.70$ GiB.
>
> Headroom depends on the unknown $V$, so keep it in terms of $V$ and rearrange:
>
> $$
> V = W + O + 0.10V + C \;\Rightarrow\; V = \frac{W + O + C}{0.90} = \frac{14.96 + 1.5 + 12.70}{0.90} \approx 32.4 \text{ GiB}
> $$
>
> **A 32 GiB GPU is slightly too small.** The colleague ignored overhead and headroom.
>
> On 32 GiB, $C = 32 - 14.96 - 1.5 - 3.2 = 12.34$ GiB, which holds 101,089 tokens. Keeping 4,000 for output, the prompt cap is at most **97,089 tokens**. That cap applies only when this request is the only one holding cache. Any other sequence lowers what is available to it.

### Retention Anchors

**Decision triggers**

- "The model loaded" → ask how much cache space is left.
- A new maximum context length → convert it to GiB of cache before promising it.
- Short requests succeed while long ones fail → compare tokens held with $T$.

**Invariants**

- $V = W + O + H + C$, with every term in the same unit.
- $T = \lfloor C / b \rfloor$, and $T$ is shared by all sequences held at once.
- Each sequence uses prompt **plus** output tokens.

**Error traps**

- Treating $V - W$ as cache space.
- Assuming that a model that loads can serve its full context length.
- Presenting assumed overhead or headroom as measured fact.

**Next:** you will use this token capacity with realistic length distributions to estimate how many requests memory can support at once.
