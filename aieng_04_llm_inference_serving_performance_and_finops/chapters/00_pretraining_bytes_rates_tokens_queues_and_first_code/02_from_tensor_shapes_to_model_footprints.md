## From Tensor Shapes to Model Footprints

### Advance Organizer

**Goal.** By the end of this unit, you can estimate how many bytes a model's stored numbers occupy before you load it, meaning before you copy them from disk into the computer's working memory.

**Prerequisite refresher.** Each number takes 4 bytes in FP32, 2 bytes in FP16 or BF16, 1 byte in INT8, and half a byte (4 bits) in INT4.

**When to use this.** Use it before downloading a model, when comparing storage formats, or when checking whether a reported file size makes sense.

> [!question] Entry Prediction  
> A model is advertised as "8B" and stored in BF16. About how much memory do its stored numbers need: 8 GB, 16 GB, or 32 GB? Write down your choice and your reason.

> [!check]- Answer & Why  
> **About 16 GB.** Here "8B" means 8 billion *numbers*, not 8 billion *bytes*. Each BF16 number takes 2 bytes, so 8 billion of them take 16 billion bytes.

### Conceptual Why + Worked Example

#### Start with a block of numbers

A **tensor** is a block of numbers arranged in a regular pattern. It can be a single strip, a grid, or a stack of grids. Each number in it is called an **element**.

Each direction you can count along is called an **axis**. The **shape** lists the length of every axis. A grid with 3 rows and 4 columns has shape `[3, 4]`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 664 220" width="100%" role="img" aria-label="A strip of 4 cells, a grid of 3 rows by 4 columns, and two such grids forming shape 2 by 3 by 4">  
 <title>Tensor shapes and element counts (svg_diagram)</title>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <path d="M20 96h128v32H20z M52 96v32 M84 96v32 M116 96v32" />  
 <path d="M190 64h128v96H190z M222 64v96 M254 64v96 M286 64v96 M190 96h128 M190 128h128" />  
 <path d="M370 64h128v96H370z M402 64v96 M434 64v96 M466 64v96 M370 96h128 M370 128h128" />  
 <path d="M516 64h128v96H516z M548 64v96 M580 64v96 M612 64v96 M516 96h128 M516 128h128" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
 <text x="84" y="30">1 axis</text>  
 <text x="254" y="30">2 axes</text>  
 <text x="507" y="30">3 axes</text>  
 <text x="434" y="54">sheet 1</text>  
 <text x="580" y="54">sheet 2</text>  
 <text x="84" y="190">[4]: 4 elements</text>  
 <text x="254" y="190">[3, 4]: 12 elements</text>  
 <text x="507" y="190">[2, 3, 4]: 24 elements</text>  
 </g>  
</svg>

*Tensor shapes (svg_diagram): each small box is one element.*

**Why do we multiply the shape?** A `[3, 4]` grid has 3 rows of 4 elements: $4 + 4 + 4 = 3 \times 4 = 12$. A `[2, 3, 4]` tensor is 2 such sheets, so it has $2 \times 12 = 24$.

$$
\text{element count} = \text{all the sizes in the shape, multiplied together}
$$

#### A model's weights are tensors

A model produces its output by doing arithmetic with a very large collection of numbers learned during training. These numbers are called **weights** (in size labels such as "8B", they are also called **parameters**).

The weights are not stored as one giant list. They are split into many named tensors, and each has its own shape and number format. A model file is mostly these tensors.

#### From element count to bytes

The **footprint** is the number of bytes the elements occupy.

$$
\text{footprint in bytes} = \text{element count} \times \text{bytes per element}
$$

**Why this works:** every element in one format takes the same space. The units also check out: elements × (bytes per element) leaves bytes.

#### Worked Example 1: one tensor

Suppose a model's file listing contains this line (an illustrative example):

```text
name: input_grid    shape: [32000, 4096]    format: BF16
```

| Step | Work | Why |
| --- | --- | --- |
| 1. Read the shape | 32,000 rows, 4,096 columns | The shape tells you how many elements exist |
| 2. Count elements | $32{,}000 \times 4{,}096 = 131{,}072{,}000$ | Every row holds 4,096 elements |
| 3. Read the format | BF16 = 2 bytes per element | The format sets the space per element |
| 4. Find the bytes | $131{,}072{,}000 \times 2 = 262{,}144{,}000$ | Count times size |
| 5. Convert to GB | $262{,}144{,}000 \div 1{,}000{,}000{,}000 \approx 0.262$ GB | GB is the decimal unit |
| 6. Convert to GiB | $262{,}144{,}000 \div 1{,}073{,}741{,}824 \approx 0.244$ GiB | GiB is the binary unit |

GB and GiB describe the **same bytes** with different unit sizes. Always say which one you mean.

```mermaid
flowchart LR
    S["Shape [32000, 4096]"] -->|multiply the sizes| N["131,072,000 elements"]
    F["Format BF16"] --> B["2 bytes per element"]
    N --> M["Multiply"]
    B --> M
    M --> T["262,144,000 bytes"]
    T -->|"divide by 1,000,000,000"| G["about 0.262 GB"]
    T -->|"divide by 1,073,741,824"| I["about 0.244 GiB"]
```

#### Worked Example 2: a whole model

For a whole model, **count each tensor, then add**. The table below uses the shapes from the published configuration of Llama 3 8B, with simplified labels. You do not need to know what each tensor does.

The model repeats one group of tensors 32 times. Each repeat is called a **layer**. The "Copies" column counts every appearance across all layers.

| Label | Shape | Elements in one | Copies | Elements in all |
| --- | --- | --- | --- | --- |
| Input grid | [128256, 4096] | 525,336,576 | 1 | 525,336,576 |
| Square grid | [4096, 4096] | 16,777,216 | 64 | 1,073,741,824 |
| Narrow grid | [1024, 4096] | 4,194,304 | 64 | 268,435,456 |
| Wide grid* | [14336, 4096] | 58,720,256 | 96 | 5,637,144,576 |
| Strip | [4096] | 4,096 | 65 | 266,240 |
| Output grid | [128256, 4096] | 525,336,576 | 1 | 525,336,576 |
| **Total** |  |  |  | **8,030,261,248** |

*Some wide grids are turned the other way, `[4096, 14336]`. The element count is the same.

The total is where the "8B" label comes from. In BF16:

$$
8{,}030{,}261{,}248 \times 2 = 16{,}060{,}522{,}496 \text{ bytes} \approx 16.06 \text{ GB} \approx 14.96 \text{ GiB}
$$

#### The shortcut, and why "8B" is not "8 GB"

Usually you only know the rounded label. Because 1 GB is 1 billion bytes:

$$
\text{footprint in GB} \approx \text{parameters in billions} \times \text{bytes per element}
$$

| Format | Bytes per element | Footprint of 8 billion elements |
| --- | --- | --- |
| FP32 | 4 | 32 GB |
| FP16 or BF16 | 2 | 16 GB |
| INT8 | 1 | 8 GB |
| INT4 | 0.5 | 4 GB |

"An 8B model needs 8 GB" is true for the weights only at 1 byte per element, as in INT8. The label alone does not give you a byte size. **You also need the format.**

### Faded Example

> [!question] Part A: fill in steps 2 to 4  
> A tensor has shape `[4096, 4096]` and format FP32.
>
> 1. Read the shape: 4,096 rows and 4,096 columns.
> 2. Element count: ______
> 3. Bytes per element: ______
> 4. Footprint in bytes, then in GiB: ______

> [!check]- Answer & Why  
> 2. $4{,}096 \times 4{,}096 = 16{,}777{,}216$ elements, because each of the 4,096 rows holds 4,096 elements.  
> 3. FP32 uses **4 bytes** per element.  
> 4. $16{,}777{,}216 \times 4 = 67{,}108{,}864$ bytes. Dividing by $1{,}073{,}741{,}824$ gives **0.0625 GiB**.

> [!question] Part B: choose the steps yourself  
> Estimate the weight footprint of a 70-billion-parameter model in BF16, in both GB and GiB.

> [!check]- Answer & Why  
> $70 \times 2 = 140$ **GB**, which is 140 billion bytes. Dividing by $1{,}073{,}741{,}824$ gives about **130.4 GiB**. No shapes are needed because the label already gives the total element count, rounded.

### Boundary Conditions & Failure Modes

The rule gives the size of the numbers you counted. These cases can make the real figure differ:

- **Running needs more than the weights.** A running model also needs working memory. Treat the weight footprint as a minimum, not the total.
- **Formats can be mixed.** Some tensors may stay in BF16 while others use INT4. Calculate each format group separately, then add.
- **Compact formats carry helper numbers.** INT8 and INT4 files often store extra values needed to interpret the small numbers. The actual file can be larger than the simple estimate.
- **Loading can change the format.** A file stored in BF16 but converted to FP32 during loading takes twice the space for its weights in memory.
- **Tensors can be shared.** Some models use one grid for both input and output. Count a shared tensor once.
- **Labels are rounded.** "8B" may mean 8.03 billion, as above. Use exact shapes when a small margin matters.
- **Size is not quality or speed.** This calculation alone tells you neither how good the answers are nor how fast they arrive.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a small model  
> All tensors are BF16. Find the total element count and the footprint in bytes.
>
> - Tensor A: `[1000, 512]`, 1 copy
> - Tensor B: `[512, 512]`, 4 copies
> - Tensor C: `[512]`, 4 copies

> [!check]- Answer & Why
>
> - A: $1{,}000 \times 512 = 512{,}000$
> - B: $512 \times 512 \times 4 = 1{,}048{,}576$
> - C: $512 \times 4 = 2{,}048$
>
> Total: **1,562,624 elements**. At 2 bytes each, that is **3,125,248 bytes**, about 3.13 MB (millions of bytes).
>
> You add across tensors because each occupies its own space. You multiply within a shape because the axes form a grid.

> [!question] Transfer: the suspicious file  
> A model has 8 billion parameters, but its weights total 5.5 GB. A colleague says, "It is smaller than 8 GB, so every weight must be INT4."
>
> 1. Is the colleague right?
> 2. If the only formats are INT4 and BF16, how many parameters are in BF16? Ignore helper numbers.

> [!check]- Answer & Why
>
> 1. **No.** If every weight were INT4, the footprint would be $8 \times 0.5 = 4$ GB, not 5.5 GB. The average is $5.5 \div 8 \approx 0.69$ bytes per element, which points to a mix under the stated assumptions.
> 2. Let $x$ be the BF16 parameters in billions. The rest, $8 - x$, are INT4:
>
>    $$
>    2x + 0.5(8 - x) = 5.5
>    $$
>
>
>
>    $$
>    1.5x + 4 = 5.5
>    $$
>
>
>
>    $$
>    x = 1
>    $$
>
>    So **1 billion are BF16** (2 GB) and **7 billion are INT4** (3.5 GB). In a real file, helper numbers could also explain some extra size, so check the tensor listing.

### Retention Anchors

**Decision triggers**

- You see a **shape**: multiply all its sizes to get the element count.
- You see a **parameter label** such as "8B": ask which format.
- You see **mixed formats**: calculate each group, then add.

**Invariants**

- Footprint in bytes = element count × bytes per element.
- Footprint in GB ≈ billions of parameters × bytes per element.
- Changing between GB and GiB changes the written number, not the bytes.

**Error traps**

- Reading "8B" as "8 GB".
- Adding the sizes in a shape instead of multiplying them.
- Forgetting that repeated layers repeat their tensors.
- Treating the weight footprint as all the memory needed to run the model.
