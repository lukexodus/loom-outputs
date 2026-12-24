## Quantized Inference and Its Trade-offs

### Advance Organizer

**Where you are.** In *Quantization Arithmetic* you shrank one tensor. Here you shrink a whole model and measure what you gained and lost.

**Three refreshers:**

- **Quantization arithmetic:** symmetric signed quantization stores an integer $q=\text{clip}(\text{round}(w/s))$ and recovers $\hat w = s\,q$, where $s$ is the scale.
- **LoRA:** a frozen weight $W$ gets a small trainable correction $BA$ of rank $r$.
- **Inference cost accounting:** serving memory includes weights, the KV cache, and temporary activations, and latency must be measured separately for prefill and decode.

**The problem.** A model may be too big for your device. Storing numbers with fewer bits helps, but it can change memory, speed, and quality by very different amounts.

**Default model for this unit.** Vocabulary $V=4096$, width $d=256$, 6 layers, 8 heads of size 32, feed-forward hidden size 1024, context $T=512$. It uses rotary positions, linear layers without biases, and an output head tied to the token embedding.

> [!question] Entry Prediction  
> This model has about 22 MiB of `float32` weights (1 MiB = 1,048,576 bytes). Serving 8 sequences of 512 tokens also takes 48 MiB of KV cache.
>
> You store the block weights as `int8` and convert them back to `float32` just before each matrix multiply. Commit to two predictions:
>
> 1. Weights plus cache shrink by roughly what factor: 4×, 2.5×, or 1.25×?
> 2. Does the model get faster, stay about the same, or get slower?

> [!check]- Answer & Why  
> **About 1.25×**, and **about the same or slower**.
>
> The KV cache is the larger part and you did not touch it. The multiply is still a `float32` multiply, and you added a conversion step in front of it.

---

### Concrete-to-Abstract Model

#### A grounded case: two rows of weights

Take a linear layer with 4 inputs and 2 outputs. Each row of $W$ produces one output, also called an output **channel**.

$$
W=\begin{bmatrix}0.503 & -0.204 & 0.096 & -1.270\\ 0.030 & 0.012 & -0.018 & 0.024\end{bmatrix},\quad x=[1,\,2,\,-1,\,1]
$$

Give each row its own scale, $s_i = \max_j |W_{ij}| / 127$.

| Row | Scale $s_i$ | Stored integers | Exact output | Quantized output |
| --- | --- | --- | --- | --- |
| 0 | 0.01 | `[50, -20, 10, -127]` | −1.271 | −1.270 |
| 1 | 0.030/127 ≈ 0.000236 | `[127, 51, -76, 102]` | 0.0960 | 0.0961 |

If both rows shared one scale of 0.01, row 1 would be stored as `[3, 1, -2, 2]` and its output would be 0.090, an error of about 6%. **Why:** the large value in row 0 forces coarse steps onto the small values in row 1. This is why we scale per channel.

#### The structure

What you just did is **weight-only quantization**: the *stored weights* are integers, while inputs, outputs, and the KV cache stay floating-point.

```mermaid
flowchart LR
    Q["Stored q, int8<br/>[d_out, d_in]"] --> D["Dequantize<br/>W_hat = s * q"]
    S["Stored s, float32<br/>[d_out, 1]"] --> D
    D --> M["float32 matmul"]
    X["Input x, float32<br/>[B, T, d_in]"] --> M
    M --> Y["Output y, float32<br/>[B, T, d_out]"]
```

**Invariant.** With no clipping, every weight is off by at most half a step: $|\hat W_{ij}-W_{ij}|\le s_i/2$. Therefore each output is off by at most

$$
|\hat y_i - y_i| \le \frac{s_i}{2}\sum_j |x_j|
$$

This bounds one layer on one input. It does not tell you how errors build up through many layers, so you still have to measure the whole model.

#### Quantizing activations too: calibration

Weights are known in advance, so you can read their largest value directly. Activations (the values flowing between layers) do not exist until an input arrives.

**Activation calibration** means running sample inputs through the `float32` model, recording how large the activations get, and fixing their scales from those records. The trade-off shows up in three values, $x=[0.04,\,-1.00,\,5.00]$:

| Largest value seen in calibration | Scale | Recovered $\hat x$ | Damage |
| --- | --- | --- | --- |
| 2.54 | 0.02 | `[0.04, -1.00, 2.54]` | 5.00 is clipped |
| 12.7 (one rare spike) | 0.10 | `[0.00, -1.00, 5.00]` | 0.04 rounds to zero |

Calibration inputs should resemble real inputs. Take them from training or validation data, never from the test split.

A **hook** is a function that PyTorch calls automatically when a module runs. It lets you record ranges without editing the model:

```python
import torch
import torch.nn as nn

@torch.no_grad()
def calibrate_input_scales(float_model, batches, qmax=127):
    ranges, handles = {}, []
    for name, mod in float_model.named_modules():
        if isinstance(mod, nn.Linear):
            def record(m, inputs, name=name):   # name=name freezes this layer's name
                seen = inputs[0].abs().max().item()
                ranges[name] = max(ranges.get(name, 0.0), seen)
            handles.append(mod.register_forward_pre_hook(record))
    float_model.eval()
    for x in batches:
        float_model(x)
    for h in handles:
        h.remove()
    return {name: r / qmax for name, r in ranges.items()}
```

The rest of this unit is weight-only, so it needs no calibration.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example, step 1: swap the layers

A **buffer** is a tensor that is saved and moved with a module but is not trained.

```python
import copy, math, time, statistics
import torch.nn.functional as F

def quantize_per_row(W, bits):                  # W: [d_out, d_in]
    qmax = 2 ** (bits - 1) - 1                  # 127 for 8 bits, 7 for 4 bits
    s = W.abs().amax(dim=1, keepdim=True).clamp(min=1e-12) / qmax  # [d_out, 1]
    q = torch.round(W / s).clamp(-qmax, qmax).to(torch.int8)
    return q, s

class WeightOnlyLinear(nn.Module):
    def __init__(self, lin, bits):
        super().__init__()
        q, s = quantize_per_row(lin.weight.detach().float(), bits)
        self.register_buffer("q", q)
        self.register_buffer("s", s)
        self.bias = lin.bias

    def forward(self, x):
        W_hat = self.q.float() * self.s         # temporary float32 matrix
        return F.linear(x, W_hat, self.bias)

def quantize_linears(model, bits, skip=("lm_head",)):
    for name, child in model.named_children():
        if isinstance(child, nn.Linear) and name not in skip:
            setattr(model, name, WeightOnlyLinear(child, bits))
        else:
            quantize_linears(child, bits, skip)
    return model
```

**Why skip `lm_head`?** It shares its weight with the embedding. Quantizing only the head would *add* an integer copy while the `float32` original stays in memory for the embedding.

#### Step 2: test before you trust

```python
W = torch.randn(3, 5)
q, s = quantize_per_row(W, 8)
assert q.shape == W.shape and s.shape == (3, 1)
assert ((q.float() * s - W).abs() <= s / 2 + 1e-6).all()
```

**Why:** a wrong `dim` in `amax` can still produce a model that runs. The shape and half-step checks expose it.

#### Step 3: memory

```python
def stored_bytes(model):   # shared (tied) parameters are counted once
    return sum(t.numel() * t.element_size()
               for t in list(model.parameters()) + list(model.buffers()))

# float_model: your trained mini-GPT, loaded from its checkpoint
m8 = quantize_linears(copy.deepcopy(float_model), bits=8)
m4 = quantize_linears(copy.deepcopy(float_model), bits=4)

assert stored_bytes(float_model) == 23_095_296
assert stored_bytes(m8) == 8_994_816
assert stored_bytes(m4) == 8_994_816      # NOT smaller than m8
```

These exact counts assume the default model with no other buffers. Change them to match yours.

The last line matters. `m4` uses only the values −7 to 7, but each still occupies a whole byte. It is a **simulation** of 4-bit quality, not of 4-bit memory or speed. Real 4-bit storage packs two values into each byte.

| Part (bytes) | float32 | int8 | packed 4-bit |
| --- | --- | --- | --- |
| Block linear weights (4,718,592 values) | 18,874,368 | 4,718,592 | 2,359,296 |
| Row scales (13,824 values) | 0 | 55,296 | 55,296 |
| Embedding and layer norms | 4,220,928 | 4,220,928 | 4,220,928 |
| **Total** | **23,095,296** | **8,994,816** | **6,635,520** |
| **Shrink factor** | 1× | **2.57×**, not 4× | **3.48×**, not 8× |

#### Step 4: quality

```python
@torch.no_grad()
def perplexity(model, loader, device):
    model.eval()
    nll_sum, n = 0.0, 0
    for x, y in loader:                               # [B, T]; y is x shifted by one
        x, y = x.to(device), y.to(device)
        logits = model(x)                             # [B, T, V]
        nll_sum += F.cross_entropy(logits.flatten(0, 1), y.flatten(),
                                   ignore_index=-100, reduction="sum").item()
        n += (y != -100).sum().item()
    return math.exp(nll_sum / n)
```

**Why sum first, then divide once?** Averaging per-batch perplexities gives a different, wrong number. Use the same validation tokens for every variant, so that only the weights differ.

#### Step 5: speed

```python
@torch.no_grad()
def time_ms(fn, cuda=False, warmup=5, reps=30):
    times = []
    for i in range(warmup + reps):
        if cuda: torch.cuda.synchronize()
        t0 = time.perf_counter()
        fn()
        if cuda: torch.cuda.synchronize()
        if i >= warmup:
            times.append(1000 * (time.perf_counter() - t0))
    return statistics.median(times), statistics.stdev(times)
```

**Why these details?** The first calls include one-time setup, so they are discarded. GPU calls return before the work finishes, so `synchronize` waits for it. The spread tells you whether a small difference is just timing noise.

Time prefill with `lambda: model(x)`. Time decode separately with your cached one-token call, reusing the same unmodified cache on every repeat.

#### Step 6: the quality-memory-speed report

A **quality-memory-speed report** puts all three measurements for every variant side by side, under identical conditions.

The latency and perplexity values below are **made up to practise reading a report**. They are not measurements. The memory values are calculated.

| Variant | Weights held (MiB) | Weights + KV, 8×512 (MiB) | Latency (× float32) | Val. perplexity |
| --- | --- | --- | --- | --- |
| float32 | 22.02 | 70.02 | 1.00 | 42.0 |
| int8, weight-only | 8.58 | 56.58 | 1.15 | 42.1 |
| simulated 4-bit | 8.58 (6.33 if packed) | 56.58 (54.33 if packed) | not reported | 47.5 |
| bigram baseline | n/a | n/a | n/a | 95 |

**Reading it:** in this example, `int8` saves memory, costs some time, and barely moves perplexity. The 4-bit quality loss is large enough to investigate. The bigram row, from *Next-Token Prediction*, shows how much better than a very simple model you still are.

Below the table, keep your run configuration record: checkpoint, bit width, skipped layers, validation data, batch and context sizes, device, thread count, dtype, seed, and PyTorch version.

On a GPU, also record `torch.cuda.max_memory_allocated()`, resetting it before each run and loading one variant at a time. The table's arithmetic leaves out temporary activations, including each rebuilt `W_hat`.

> [!question] Faded Practice A: you finish the ledger  
> Serve **32** sequences of 512 tokens. The KV cache size in bytes is
>
> $$
> 2 \times \text{layers} \times B \times \text{heads} \times T \times d_\text{head} \times \text{bytes per value}
> $$
>
> With a `float32` cache, find (1) the cache size in MiB, (2) the total with `float32` weights, (3) the total with packed 4-bit weights, and (4) the shrink factor.

> [!check]- Answer & Why
>
> 1. $2\times6\times32\times8\times512\times32\times4 = 201{,}326{,}592$ bytes $= 192$ MiB.
> 2. $22.02+192 = 214.02$ MiB.
> 3. $6.33+192 = 198.33$ MiB.
> 4. $214.02/198.33 \approx 1.08$.
>
> **Why so small:** the weights are shared by all sequences, but each sequence needs its own cache. Storing the cache as `float16` would save 96 MiB, far more than weight quantization saves here.

#### Fine-tuning on a quantized base: QLoRA

**QLoRA** keeps the frozen base weights in 4 bits and trains only LoRA matrices $A$ and $B$ in higher precision.

$$
y = x\hat W^\top + \frac{\alpha}{r}\,xA^\top B^\top
$$

```mermaid
flowchart LR
    X["x"] --> W["Frozen 4-bit base<br/>not updated"]
    X --> A["A: trainable"]
    A --> B["B: trainable"]
    W --> P(("+"))
    B -->|"times alpha / r"| P
    P --> L["Loss"]
    L -.->|"gradient"| B
    L -.->|"gradient"| A
```

Gradients still pass *through* the base path back to $x$, so that earlier layers can learn. Only the base weights stay fixed. Because the adapters train against $\hat W$, they can partly compensate for its error. If you later attach them to a different base, measure again.

The original method (Dettmers et al., 2023) uses a more refined 4-bit format called NF4, with unevenly spaced levels. Our evenly spaced version is a teaching simplification.

> [!question] Faded Practice B: complete the forward pass
>
> 
>
```python
class QLoRALinear(nn.Module):
    def __init__(self, lin, r=8, alpha=8):
        super().__init__()
        self.base = WeightOnlyLinear(lin, bits=4)
        if self.base.bias is not None:
            self.base.bias.requires_grad_(False)
        d_out, d_in = lin.weight.shape
        dev = lin.weight.device
        self.A = nn.Parameter(torch.randn(r, d_in, device=dev) / d_in ** 0.5)
        self.B = nn.Parameter(torch.zeros(d_out, r, device=dev))
        self.lora_scale = alpha / r

    def forward(self, x):          # x: [B, T, d_in]
        ...                        # your line: return [B, T, d_out]
```
>
> Also predict: on the very first backward pass, is `A.grad` nonzero?

> [!check]- Answer & Why
>
> 
>
```python
return self.base(x) + self.lora_scale * F.linear(F.linear(x, self.A), self.B)
```
>
> The shapes go `[B,T,d_in]` → `[B,T,r]` → `[B,T,d_out]`.
>
> **`A.grad` is all zeros on the first step.** The gradient reaching $A$ is multiplied by $B$ on the way back, and $B$ starts at zero. `B.grad` can be nonzero, so after one update to $B$, $A$ starts learning.
>
> Self-test: before training, `QLoRALinear(lin)(x)` must equal `WeightOnlyLinear(lin, 4)(x)`.

#### Misconception 1: "Fewer bits always means faster"

A **kernel** is the low-level routine that actually performs an operation such as a matrix multiply. Speed depends on what the kernel and hardware can do.

Consider one decode step on an imagined device that reads 10 GB per second and does 100 billion arithmetic operations per second. Assume an ideal kernel that dequantizes while reading, and that all weights come from main memory. A rough lower bound on time is the slower of *moving the weights* and *doing the arithmetic*.

| Batch | Weight format | Time to read weights | Time to compute | Lower bound |
| --- | --- | --- | --- | --- |
| 1 | float32 | 2.31 ms | 0.12 ms | 2.31 ms |
| 1 | int8 | 0.89 ms | 0.12 ms | **0.89 ms** |
| 64 | float32 | 2.31 ms | 7.38 ms | 7.38 ms |
| 64 | int8 | 0.89 ms | 7.38 ms | **7.38 ms** |

At batch 1, reading is the bottleneck, so fewer bytes can help. At batch 64, each weight is reused 64 times, arithmetic dominates, and fewer stored bytes do not help. This model ignores the KV cache and processor caches.

Our `WeightOnlyLinear` is not that ideal kernel: it builds a full `float32` matrix on every call. A small model may also fit in the processor's fast cache, which weakens the reading bottleneck. Libraries such as torchao and bitsandbytes provide specialised kernels; check their current documentation for supported hardware.

#### Misconception 2: "4-bit weights cut inference memory by 8×"

Your own numbers refute it. Weights alone shrink 3.48×. With the cache, the factor is about 2.3× for 1 sequence, 1.29× for 8, and 1.08× for 32. Bit width applies **only to the tensors you actually convert**.

#### Boundary: perplexity can hide task damage

Suppose 990 tokens keep a loss (negative log-likelihood) of 3.0, while 10 answer digits worsen from 1.0 to 4.0.

- Mean loss goes from 2.98 to 3.01.
- Perplexity goes from 19.7 to 20.3, only about 3% worse.
- Probability of each correct digit goes from 0.37 to 0.02.

If your use depends on those digits, the model is badly damaged. Alongside perplexity, run a fixed set of prompts from your real task through both models and compare the answers.

---

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Explain the cause  
> A teammate reports: "We went from 32 bits to 8 bits, so memory should be 4× smaller and generation 4× faster. We got neither." Give the causal explanation in three or four sentences.

> [!check]- Answer & Why  
> Only some weights became 8-bit: the embedding, layer norms, and scales did not shrink to a quarter, and the KV cache and activations were not quantized at all. So total memory falls by much less than 4×. Speed improves only if moving weights was the bottleneck *and* the kernel can use the compact format efficiently. A layer that rebuilds `float32` weights and runs a `float32` multiply adds work.
>
> **Why this matters:** memory and speed follow from which bytes exist and which operations run, not from the number in the format's name.

> [!question] 2. Produce it from scratch  
> Make 4-bit storage real. Write `pack_int4(q)` and `unpack_int4(p, shape)` for an `int8` tensor with values in [−7, 7] and an even number of elements. Put two values in each `uint8`, and prove the round trip with an `assert`.
>
> Tools: `a << 4` moves bits up four places (multiplies by 16), `a >> 4` moves them back, `a | b` merges non-overlapping bits, and `a & 15` keeps the lowest four bits.

> [!check]- Answer & Why
>
> 
>
```python
def pack_int4(q):
    u = q.flatten().to(torch.int16) + 8          # now 1..15
    return (u[0::2] | (u[1::2] << 4)).to(torch.uint8)

def unpack_int4(p, shape):
    p = p.to(torch.int16)
    u = torch.stack((p & 15, p >> 4), dim=1).flatten()
    return (u - 8).to(torch.int8).reshape(shape)

q = torch.randint(-7, 8, (6, 10), dtype=torch.int8)
p = pack_int4(q)
assert p.numel() == q.numel() // 2
assert torch.equal(unpack_int4(p, q.shape), q)
```
>
> **Why add 8:** negative numbers have their upper bits set, which would spill into the neighbouring value. Shifting to 1..15 keeps each value inside its own four bits.
>
> Packing saves storage. It does not by itself make any multiply faster.

> [!question] 3. Transfer to training  
> You use `QLoRALinear` with real packed storage. The stored base is tiny, yet peak **training** memory is still high, roughly as if `float32` copies of the base existed. Why? How would you fix it? *Hint: what must autograd keep in order to compute the gradient for $x$?*

> [!check]- Answer & Why  
> The gradient for the layer input is $g\hat W$, where $g$ is the upstream gradient. So whenever $x$ requires a gradient, autograd **saves `W_hat`** until backward. Every such layer keeps a `float32` copy alive at once.
>
> Fix it with a custom autograd Function that saves the compact tensors and rebuilds `W_hat` only while needed:
>
> 
>
```python
class DequantLinear(torch.autograd.Function):
    @staticmethod
    def forward(ctx, x, q, s):
        ctx.save_for_backward(q, s)          # compact tensors only
        return x @ (q.float() * s).T

    @staticmethod
    def backward(ctx, g):
        q, s = ctx.saved_tensors
        return g @ (q.float() * s), None, None
```
>
> This version keeps `q` as `int8` and omits the bias. For packed storage, save the packed tensor and unpack it inside both methods. Verify that its `x.grad` matches the `F.linear` version.
>
> **The trade:** you recompute `W_hat` in backward, spending time to save memory. Activations, adapter gradients, and optimizer states still take memory.

---

### Retention Anchors

**Core primitives**

- **Weight-only quantization:** integer weights plus float scales, with float activations.
- **Activation calibration:** fix activation scales using ranges seen on representative inputs.
- **QLoRA:** a frozen 4-bit base with trainable higher-precision adapters.
- **Quality-memory-speed report:** all three, per variant, under the same recorded conditions.

**Causal edges**

- Larger scale → coarser steps → more rounding error.
- Smaller activation range → finer steps but more clipping.
- More concurrent sequences or longer context → larger KV cache → less total benefit from shrinking weights.
- Fewer bytes → faster only when byte movement limits speed and the kernel exploits the format.

**Boundary conditions**

- A simulated format can estimate quality, but not its real memory or speed.
- A per-weight error bound is not a whole-model quality guarantee.
- A small perplexity change can coexist with large damage on a specific task.
- Speed results apply to the hardware, kernel, batch size, and context size you measured.

**Next:** the evaluation harness, where you make quality comparisons like these systematic and repeatable.
