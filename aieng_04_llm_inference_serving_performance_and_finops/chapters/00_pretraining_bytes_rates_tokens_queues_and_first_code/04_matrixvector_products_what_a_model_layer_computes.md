## Matrix–Vector Products: What a Model Layer Computes

### Advance Organizer

**Where you are:** Chapter 0, Unit 4. You can already work out how many bytes a model's weights occupy. This unit works out how much **arithmetic** those weights cause.

**Refresher (ch00.it02):** A tensor's shape gives its element count, and element count × bytes per element gives its footprint.

**Problem solved:** Serving a model means running its layers over and over. Before you can budget for that work, you need to count what one layer does with one input.

> [!question] Entry Prediction  
> A tiny model layer stores 6 weights, arranged in 2 rows and 3 columns. You give it three input numbers.
>
> - Input A is `5, 2, 3`
> - Input B is `5, 0, 0`
>
> How many of the 6 weights does the layer use for input B: **2**, **4**, or **6**? Commit to an answer and a reason before opening the check.

> [!check]- Answer & Why  
> **All 6, the same as for input A.** Each output is built from *every* input, and each input-output pair has its own weight. A zero input makes a product equal to zero, but the standard layer computation still performs that multiplication. The sections below show this step by step.

### Concrete-to-Abstract Model

#### Two new shapes: vector and matrix

- A **vector** is a one-dimensional tensor: a single ordered line of numbers. `5, 2, 3` is a vector of length 3.
- A **matrix** is a two-dimensional tensor: a grid of numbers with rows and columns. A matrix of shape (2, 3) has 2 rows, 3 columns, and $2 \times 3 = 6$ elements.

A **layer** is one processing step in a model: numbers go in, new numbers come out. In a **dense layer** (also called a linear layer), every input number feeds every output number. The weights that control this are stored as a matrix.

Here is our toy layer's weight matrix $W$ and input vector $x$. Real weights usually have fractional parts; whole numbers keep the arithmetic readable.

$$
W = \begin{bmatrix} 2 & 0 & -1 \\ 1 & 3 & 4 \end{bmatrix}, \qquad x = \begin{bmatrix} 5 \\ 2 \\ 3 \end{bmatrix}
$$

#### A trace of the work

To get one output, take one **row** of $W$, pair its entries with the input entries, multiply each pair, and add the products into a running total that starts at 0.

This is a hand-written teaching trace, not output from a real GPU tool. $W_{2,3}$ means "row 2, column 3".

| Step | Weight read | Multiply | Add to running total |
| --- | --- | --- | --- |
| 1 | $W_{1,1} = 2$ | $2 \times 5 = 10$ | $0 + 10 = 10$ |
| 2 | $W_{1,2} = 0$ | $0 \times 2 = 0$ | $10 + 0 = 10$ |
| 3 | $W_{1,3} = -1$ | $-1 \times 3 = -3$ | $10 - 3 = 7$ (**first output**) |
| 4 | $W_{2,1} = 1$ | $1 \times 5 = 5$ | $0 + 5 = 5$ |
| 5 | $W_{2,2} = 3$ | $3 \times 2 = 6$ | $5 + 6 = 11$ |
| 6 | $W_{2,3} = 4$ | $4 \times 3 = 12$ | $11 + 12 = 23$ (**second output**) |

The result is a new vector, $y = (7, 23)$. A real GPU performs many of these steps at once and may use a different order, but the set of multiplications is the same.

#### The structure behind the trace

Each line in this diagram is one weight. Every input connects to every output.

```mermaid
flowchart LR
    subgraph IN["Input vector x, length 3"]
        x1["x1 = 5"]
        x2["x2 = 2"]
        x3["x3 = 3"]
    end
    subgraph OUT["Output vector y, length 2"]
        y1["y1 = 7"]
        y2["y2 = 23"]
    end
    x1 -->|"2"| y1
    x2 -->|"0"| y1
    x3 -->|"-1"| y1
    x1 -->|"1"| y2
    x2 -->|"3"| y2
    x3 -->|"4"| y2
```

This whole operation is a **matrix–vector product**, written $y = Wx$.

#### The general rule

For a layer with $n$ inputs and $m$ outputs, $W$ has shape $(m, n)$: **one row per output, one column per input**. (This unit uses that order throughout; if a tool stores it the other way round, swap rows and columns.) Output number $i$ is:

$$
y_i = W_{i,1}x_1 + W_{i,2}x_2 + \dots + W_{i,n}x_n
$$

Now count the work. A **FLOP** (floating-point operation) is one arithmetic operation, such as one multiply or one add, on numbers stored with fractional parts.

- The matrix holds $m \times n$ weights.
- Each weight is used in exactly **one multiply**.
- Each product is added into a running total with exactly **one add**.

$$
\text{FLOPs per input vector} = 2 \times m \times n
$$

Our toy layer does $2 \times 2 \times 3 = 12$ FLOPs.

**Counting convention:** on paper you might skip "$0 +$" at the start of each row and count one add fewer per output. The standard estimate keeps 2 per weight, and the difference is tiny for large layers.

**Invariant:** for a dense layer, the FLOP count depends on the **shape** of the weight matrix, not on the values in the input.

### Worked → Faded Practice + Misconception Repair

#### Worked example

Compute $y = Wx$ and count the work.

$$
W = \begin{bmatrix} 1 & -2 & 3 \\ 0 & 4 & 1 \end{bmatrix}, \qquad x = \begin{bmatrix} 2 \\ 1 \\ 0 \end{bmatrix}
$$

**Step 1: Check the shapes.** $W$ has 3 columns and $x$ has length 3. *Why:* every column needs one input to multiply. If these differ, the product is not defined.

**Step 2: Find the output length.** $W$ has 2 rows, so $y$ has 2 numbers. *Why:* each row produces one output.

**Step 3: Compute row 1.**

$$
y_1 = (1)(2) + (-2)(1) + (3)(0) = 2 - 2 + 0 = 0
$$

*Why keep the zero term:* the weight $3$ is still used, even though its product is 0.

**Step 4: Compute row 2.**

$$
y_2 = (0)(2) + (4)(1) + (1)(0) = 0 + 4 + 0 = 4
$$

So $y = (0, 4)$.

**Step 5: Count the work.** $2 \times 2 \times 3 = 12$ FLOPs. *Why:* 6 weights, each with one multiply and one add.

#### The same method at a larger size

A layer has 4,096 inputs and 1,024 outputs, with weights stored in FP32 (4 bytes each).

| Quantity | Calculation | Result |
| --- | --- | --- |
| Weights | $1{,}024 \times 4{,}096$ | 4,194,304 |
| FLOPs per input vector | $2 \times 4{,}194{,}304$ | 8,388,608 |
| Weight footprint | $4{,}194{,}304 \times 4$ bytes | 16,777,216 bytes = 16 MiB |

One number, the element count, drives both the storage and the arithmetic. As a function:

```python
def dense_layer_flops(n_outputs, n_inputs):
    weights = n_outputs * n_inputs
    return 2 * weights
```

#### Faded example

> [!question] Finish the calculation
>
> $$
> W = \begin{bmatrix} 3 & 1 & 0 \\ -1 & 2 & 5 \end{bmatrix}, \qquad x = \begin{bmatrix} 1 \\ 4 \\ 2 \end{bmatrix}
> $$
>
> Row 1 is done for you: $y_1 = (3)(1) + (1)(4) + (0)(2) = 7$.
>
> 1. Compute $y_2$.
> 2. How many multiplies, adds, and total FLOPs does the whole product take?

> [!check]- Answer & Why
>
> 1. $y_2 = (-1)(1) + (2)(4) + (5)(2) = -1 + 8 + 10 = 17$, so $y = (7, 17)$. You use row 2 of $W$ because it belongs to output 2, and you pair it with the whole input vector.
> 2. **6 multiplies, 6 adds, 12 FLOPs.** The weight equal to 0 in row 1 still counts, because the standard routine does not inspect a value and then skip it.

#### Misconception repair: "A layer reads only the weights relevant to the current input"

This idea is tempting because a **dictionary** works that way: asking for one key retrieves that entry. A dense layer is **not a lookup**. It has no step that chooses which weights belong to this input.

Compare two inputs on the first toy layer:

|  | Input `5, 2, 3` | Input `5, 0, 0` |
| --- | --- | --- |
| Output | `7, 23` | `10, 5` |
| Weights used | 6 | 6 |
| Multiplies | 6 | 6 |
| Adds | 6 | 6 |
| FLOPs | 12 | 12 |

The **answers** change, but the **work** does not. On paper you may skip a multiplication by zero. A standard dense routine on a GPU does not: it runs the same operations for every input of that shape.

**Where the rule stops:** some models contain several alternative sub-layers plus a small selector that picks which ones run for a given input. This design is called **mixture-of-experts**. It can leave whole groups of weights unused. Each dense layer that *is* selected still uses all of its own weights.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Our input vector is mostly zeros, so this dense layer only needs to read a few of its weights." Explain what is wrong, starting from how one output is computed.

> [!check]- Answer & Why  
> Each output is a sum over **all** inputs, with a separate weight for every input-output pair. The standard dense computation reads each of those weights, multiplies it, and adds the product, without first checking whether the input is zero. The zeros change the output values, not the number of operations. That number is fixed by the shape: $2 \times m \times n$.

> [!question] 2. Apply it to a new case  
> A small model has two dense layers in a row:
>
> - Layer 1 takes 300 inputs and produces 1,000 outputs.
> - Layer 2 takes those 1,000 numbers and produces 50 outputs.
>
> A teammate changes the weight storage from FP32 (4 bytes) to INT8 (1 byte). Ignoring any other steps between the layers, find:
>
> 1. The FLOPs for one input vector.
> 2. The weight footprint before and after the change.
> 3. Whether the FLOP count changes.

> [!check]- Answer & Why
>
> 1. Layer 1 has $1{,}000 \times 300 = 300{,}000$ weights. Layer 2 has $50 \times 1{,}000 = 50{,}000$. The total is 350,000 weights, so the work is $2 \times 350{,}000 = 700{,}000$ FLOPs. You add the layers because each one does its own matrix–vector product.
> 2. Before: $350{,}000 \times 4 = 1{,}400{,}000$ bytes (1.4 MB). After: $350{,}000 \times 1 = 350{,}000$ bytes (0.35 MB).
> 3. **The count of multiply and add operations stays the same.** The format changes the size of each stored weight, not the number of weights. With INT8, some of those operations may be integer rather than floating-point, so "FLOPs" here describes the amount of arithmetic implied by the shape.

### Retention Anchors

**Core primitives**

- A **vector** is a line of numbers; a **matrix** is a grid with rows and columns.
- A dense layer computes $y = Wx$, where $W$ has shape (outputs, inputs).
- One output = one row of $W$ paired with the whole input, multiplied and summed.

**Causal edges**

- Every input feeds every output → every weight is used.
- One multiply and one add per weight → $2 \times m \times n$ FLOPs per input vector.
- Element count → both the footprint (× bytes per element) and the FLOPs (× 2).

**Boundary conditions**

- The count is **per input vector, per pass** through the layer. A second input vector pays it again.
- Zeros in the input do not reduce the work in a standard dense computation.
- Designs that select sub-layers, such as mixture-of-experts, can skip entire layers' weights.
- The count covers the matrix product only, not other steps a model performs around it.
- A FLOP count measures the **amount** of work. It does not by itself say how long the work takes.

**Next:** Speed Limits and Capacity, where you compare this work and storage with what a machine can handle.
