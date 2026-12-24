## Dtypes, Devices, and Memory Footprint

### Advance Organizer

**Where this sits.** You can already read a tensor's shape and index into it. A shape tells you **how many** numbers a tensor holds. This unit adds two more facts about every tensor:

| Property | Question it answers | Example |
| --- | --- | --- |
| shape | How many numbers, arranged how? | `(2, 3)` |
| **dtype** (data type) | How is each number written in bits? | `torch.float32` |
| **device** | Which hardware's memory holds the numbers? | `cpu` or `cuda:0` |

**Prerequisite refreshers**

- **Tensors and named shapes:** a tensor is a grid of numbers, and a matrix of shape `(rows, columns)` holds rows × columns of them.
- **Bits, bytes, and floating point:** a byte is 8 bits, and a floating-point number splits its bits into a sign, an exponent, and a mantissa (the significant digits).

**Problem solved.** Before running code, you will be able to answer two questions: "Will this matrix fit in memory?" and "Will these two tensors work together, or raise an error?"

> [!question] Entry Prediction
>
> 
>
```python
import torch
a = torch.ones(1, 3)                        # no dtype given
b = torch.ones(3, 1, dtype=torch.float64)
c = a @ b                                   # matrix product
```
>
> The inner dimensions match (3 and 3). Commit to one outcome, with a reason:
>
> 1. `c` is a `float32` tensor.
> 2. `c` is a `float64` tensor.
> 3. The last line raises an error.

> [!check]- Answer & Why  
> **Outcome 3.** With no dtype given, `torch.ones` uses PyTorch's default, which is `float32` unless you change it. So `a` is `float32` and `b` is `float64`.
>
> The shape rule passes, but matrix multiplication also requires both inputs to have the **same dtype**. PyTorch raises a `RuntimeError` instead of choosing one for you. Matching shapes are necessary but not sufficient.

### Concrete-to-Abstract Model

#### Grounded case: one small matrix, three sizes

A matrix of shape `(2, 3)` holds 6 numbers. The dtype decides how many bytes each number takes.

| dtype | Bytes per number | Total for 6 numbers |
| --- | --- | --- |
| `float16` | 2 | 12 bytes |
| `float32` | 4 | 24 bytes |
| `float64` | 8 | 48 bytes |

```python
import torch
W = torch.zeros(2, 3, dtype=torch.float32)
print(W.numel())         # 6   (number of elements)
print(W.element_size())  # 4   (bytes per element)
print(W.nbytes)          # 24
```

So the rule for **memory footprint** (the bytes something occupies) is:

$$
\text{bytes} = \text{number of elements} \times \text{bytes per element}
$$

The number of elements is every axis length in the shape multiplied together.

#### Dtype decides range and precision

The same bits can be divided up in different ways. More **exponent** bits give a wider **range** (how large or small a value can be). More **mantissa** bits give finer **precision** (how close together neighboring values are).

**Figure: where the bits go (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 180" role="img" font-family="sans-serif" font-size="13">  
<title>Bit layouts of float32, bfloat16 and float16 (svg_diagram)</title>  
<g fill="currentColor"><text x="4" y="35">float32</text><text x="4" y="85">bfloat16</text><text x="4" y="135">float16</text></g>  
<g stroke="#333" stroke-width="1">  
<rect x="100" y="15" width="18" height="30" fill="`#cfcfcf`" /><rect x="118" y="15" width="144" height="30" fill="`#ffc56b`" /><rect x="262" y="15" width="414" height="30" fill="`#9fcbff`" />  
<rect x="100" y="65" width="18" height="30" fill="`#cfcfcf`" /><rect x="118" y="65" width="144" height="30" fill="`#ffc56b`" /><rect x="262" y="65" width="126" height="30" fill="`#9fcbff`" />  
<rect x="100" y="115" width="18" height="30" fill="`#cfcfcf`" /><rect x="118" y="115" width="90" height="30" fill="`#ffc56b`" /><rect x="208" y="115" width="180" height="30" fill="`#9fcbff`" />  
</g>  
<g fill="#111" text-anchor="middle"><text x="190" y="35">exponent 8</text><text x="469" y="35">mantissa 23</text><text x="190" y="85">exponent 8</text><text x="325" y="85">mantissa 7</text><text x="163" y="135">exponent 5</text><text x="298" y="135">mantissa 10</text></g>  
<text x="100" y="168" fill="currentColor">Gray = 1 sign bit. Box width is proportional to the number of bits.</text>  
</svg>

| dtype | Bytes | Largest finite value | Gap from 1 to the next value up |
| --- | --- | --- | --- |
| `float32` | 4 | about $3.4 \times 10^{38}$ | about $0.00000012$ |
| `bfloat16` | 2 | about $3.4 \times 10^{38}$ | about $0.0078$ |
| `float16` | 2 | $65{,}504$ | about $0.00098$ |
| `float64` | 8 | about $1.8 \times 10^{308}$ | about $2.2 \times 10^{-16}$ |
| `int64` | 8 | about $9.2 \times 10^{18}$ | whole numbers only |

`bfloat16` and `float16` cost the same memory. `bfloat16` keeps `float32`'s range and gives up precision. `float16` keeps more precision than `bfloat16` and gives up range.

#### Device decides where the numbers live

- The **CPU** is the computer's general-purpose processor, and it works with the main memory, called **RAM**.
- A **GPU** is a processor built to do many arithmetic operations at once. A typical add-in GPU has its own separate memory, called **VRAM**.
- **CUDA** is NVIDIA's system for running programs on its GPUs. In PyTorch, `"cuda:0"` means the first such GPU.

**Device placement** means choosing which memory holds a tensor. Calling `.to(...)` with a different device does not drag the original across. It makes a **new copy** and returns it.

```mermaid
flowchart LR
    subgraph RAM["CPU memory (RAM)"]
        x["x (still here after the call)"]
    end
    subgraph VRAM["GPU memory (VRAM)"]
        g["x_gpu (new copy)"]
    end
    x -- "x_gpu = x.to('cuda')" --> g
```

#### The invariant

When two tensors meet in one operation, check in this order:

```mermaid
flowchart TD
    A["Two tensors with dimensions meet in an operation"] --> B{"Same device?"}
    B -- "No" --> E["RuntimeError"]
    B -- "Yes" --> C{"Same dtype?"}
    C -- "Yes" --> S["Check shapes, then compute"]
    C -- "No" --> D{"Which operation?"}
    D -- "Matrix product" --> E
    D -- "Elementwise, such as + or *" --> P["PyTorch converts to a common dtype, then checks shapes"]
```

This automatic conversion is called **type promotion**. For example, `float32 + float64` gives `float64`, and an `int64` tensor plus `0.5` gives `float32`.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: size a weight matrix, then use it

A **weight matrix** is a matrix of a model's adjustable numbers (its parameters). This one has shape `(4096, 4096)`.

```python
import torch
device = "cuda" if torch.cuda.is_available() else "cpu"

W = torch.zeros(4096, 4096)                        # float32, CPU
x = torch.ones(8, 4096, dtype=torch.float64)       # float64, CPU

W_small = W.to(device=device, dtype=torch.bfloat16)
x_ready = x.to(device=W_small.device, dtype=W_small.dtype)
y = x_ready @ W_small
```

**Step 1: count elements.** $4096 \times 4096 = 16{,}777{,}216$.  
*Why:* bytes depend on the element count, so find it first.

**Step 2: multiply by bytes per element.** In `float32`: $16{,}777{,}216 \times 4 = 67{,}108{,}864$ bytes.  
*Why:* `W` was created with the default dtype.

**Step 3: convert units.** $1 \text{ MiB} = 1024^2 = 1{,}048{,}576$ bytes, so `W` is exactly $64$ MiB. In decimal units it is about $67.1$ MB, where $1 \text{ MB} = 10^6$ bytes.  
*Why:* tools differ in which unit they report, and the two are not equal.

**Step 4: size the converted copy.** `W_small` uses 2 bytes per element, so it takes $32$ MiB.  
*Why it matters:* `W` still exists. Raw storage for the two matrices is $64 + 32 = 96$ MiB, spread across two memories if a GPU is present.

**Step 5: match `x` to `W_small`.** `x` differs in dtype, and on a GPU machine it differs in device too. Reading both settings from `W_small` fixes both.  
*Why:* copying the target's settings is safer than typing them twice.

**Step 6: predict the output.** `y` has shape `(8, 4096)`, dtype `bfloat16`, and lives on `device`. It takes $8 \times 4096 \times 2 = 65{,}536$ bytes, or 64 KiB (1 KiB = 1024 bytes).

#### Faded practice

> [!question] Complete the missing steps  
> `W` has shape `(2048, 512)`, dtype `float32`, and is on `cuda:0`. `x` has shape `(16, 2048)`, dtype `int64`, and is on the CPU.
>
> 1. Elements in `W`: $2048 \times 512 = 1{,}048{,}576$ (done for you).
> 2. Bytes and MiB for `W`: ______
> 3. Bytes and KiB for `x`: ______
> 4. One line that computes `y = x @ W` correctly: ______
> 5. Shape, dtype, and device of `y`: ______

> [!check]- Answer & Why  
> 2. $1{,}048{,}576 \times 4 = 4{,}194{,}304$ bytes $= 4$ MiB, because `float32` uses 4 bytes.  
> 3. $16 \times 2048 = 32{,}768$ elements. At 8 bytes each, that is $262{,}144$ bytes $= 256$ KiB. Whole numbers in `int64` cost twice as much per element as `float32`.  
> 4. `y = x.to(device=W.device, dtype=W.dtype) @ W`. Matrix multiplication needs matching device **and** dtype.  
> 5. Shape `(16, 512)`, dtype `float32`, device `cuda:0`. The inner 2048 is consumed, and the result is created where the inputs are.

#### Misconception repair 1: "Moving one tensor moves whatever it touches"

```python
# Needs a GPU
a = torch.ones(3)
b = torch.ones(3)

a.to("cuda")          # result thrown away: a is STILL on the CPU
a = a.to("cuda")      # now the name a refers to the GPU copy
a + b                 # RuntimeError: b is still on the CPU
a + b.to("cuda")      # works
```

**Repair:** `.to` affects only the tensor you call it on, and it **returns** the result. Keep that result, and move every other participant yourself.

#### Misconception repair 2: "`float16` is `float32` with fewer digits"

```python
v = torch.tensor([70000.0, 1e-8])     # float32 holds both
print(v.to(torch.float16))            # inf and 0
print(v.to(torch.bfloat16))           # both survive, approximately
```

**Repair:** `float16` loses **range** as well as precision. 70,000 exceeds its largest finite value, so it **overflows** to infinity. $10^{-8}$ is too close to zero for it, so it **underflows** to 0.

Precision has its own trap. Near 2048, neighboring `float16` values are 2 apart, so storing $2049$ in `float16` gives $2048$.

#### Boundary conditions: when the estimate is incomplete

The formula gives the **raw size** of a tensor's numbers. A running program can need much more:

| Not counted | Plain meaning |
| --- | --- |
| Gradients | Derivative values stored while training |
| Activations | Intermediate results computed on the way to the output |
| Allocator overhead | Extra space from PyTorch's memory manager, which rounds up block sizes and keeps freed blocks for reuse |

So "the weights are 64 MiB" does **not** mean "64 MiB of VRAM is enough."

Two more limits:

- **Views share storage.** `torch.zeros(1).expand(1000)` looks like 1,000 numbers but stores only one. Its `nbytes` reports 4000, while the actual storage is 4 bytes.
- **One device exception.** A CPU tensor holding a single number with no axes (shape `()`) can be used in elementwise arithmetic with a GPU tensor.

### Exit Check (Production & Transfer)

Answer without scrolling up or running code.

> [!question] 1. Explain the cause  
> A classmate says: "`bfloat16` and `float16` are both 2 bytes, so they can hold the same numbers." Explain why this is false, using exponent and mantissa bits.

> [!check]- Answer & Why  
> Equal size means an equal **number of bit patterns to work with**, not the same way of assigning them. `bfloat16` spends 8 bits on the exponent and 7 on the mantissa. `float16` spends 5 and 10.
>
> So `bfloat16` reaches far larger and smaller values, while `float16` places values more finely within its narrower range. For example, 100,000 is finite (though rounded) in `bfloat16` but becomes infinity in `float16`.

> [!question] 2. Apply it to a new case
>
> 
>
```python
W = torch.zeros(8192, 1024)     # CPU
x = torch.ones(32, 8192)        # CPU
W = W.to(device="cuda", dtype=torch.bfloat16)
y = x @ W
```
>
> a. How many MiB did `W` take before the conversion, and how many after?  
> b. Why does the last line fail? Name every mismatch.  
> c. Write a corrected last line. Where is `x` afterward, and what is its dtype?  
> d. What is the raw size of `y`?  
> e. Would 17 MiB of free VRAM be guaranteed to be enough?

> [!check]- Answer & Why  
> **a.** $8192 \times 1024 = 8{,}388{,}608$ elements. That is $32$ MiB in `float32` (4 bytes each) and $16$ MiB in `bfloat16` (2 bytes each).
>
> **b.** There are two mismatches. `x` is on the CPU while `W` is on the GPU, and `x` is `float32` while `W` is `bfloat16`. Converting `W` changed nothing about `x`.
>
> **c.** `y = x.to(device=W.device, dtype=W.dtype) @ W`. The name `x` still refers to the original `float32` CPU tensor, because `.to` returned a separate copy that was used only for this product.
>
> **d.** Shape `(32, 1024)` gives $32{,}768$ elements. At 2 bytes each, that is $65{,}536$ bytes $= 64$ KiB.
>
> **e.** No. The raw numbers are `W` (16 MiB), the temporary copy of `x` (0.5 MiB), and `y` (64 KiB), about $16.6$ MiB in total. PyTorch's working memory and allocator overhead come on top, so 17 MiB leaves very little margin and guarantees nothing.

### Retention Anchors

**Core primitives**

- **Shape** sets the element count.
- **Dtype** sets the bytes per element, range, and precision.
- **Device** sets which memory holds the numbers.

**Causal edges**

- bytes = elements × bytes per element
- more exponent bits → wider range
- more mantissa bits → finer precision
- `.to(...)` with a new dtype or device → returns a new tensor, so keep the result
- matrix product with mismatched dtype or device → error
- elementwise operation with mismatched dtype, same device → type promotion

**Boundary conditions**

- Raw tensor size omits gradients, activations, and allocator overhead.
- A view can report more bytes than its storage really holds.
- A CPU-only run cannot reveal device mismatch bugs.
