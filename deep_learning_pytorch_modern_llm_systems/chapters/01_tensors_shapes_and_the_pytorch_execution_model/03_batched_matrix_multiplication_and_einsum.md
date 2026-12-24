## Batched Matrix Multiplication and einsum

### Advance Organizer

**Goal.** Write one batched linear map three ways (Python loops, `@`, and `torch.einsum`) and show that all three agree.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Linear map | A multiply-and-add rule: each output number is a weighted sum of input numbers |
| Weights `W` | The table of multipliers used by that rule |
| Feature | One number that describes an example |
| Batch | A group processed together; stacking groups adds an extra axis |

**Axis names**

| Letter | Axis | Size in the main example |
| --- | --- | --- |
| `b` | which batch | `B = 2` |
| `n` | which row (example) inside a batch | `N = 2` |
| `d` | which input feature | `D = 3` |
| `m` | which output feature | `M = 2` |

**Refresher.** A matrix product takes dot products of rows with columns and needs matching inner sizes. A reduction such as `sum(dim=1)` collapses one axis, and broadcasting reuses a size-1 or missing leading axis to match another shape.

**When this procedure applies.** You have many rows of inputs, arranged in batches, and the same kind of weighted sum must be computed for every row.

> [!question] Entry Prediction
>
> 
>
```python
A = torch.tensor([[1., 2.], [3., 4.]])
B = torch.tensor([[5., 6.], [7., 8.]])
print(A * B)
```
>
> Does this print the matrix product of `A` and `B`? Will Python raise an error? Write down the four numbers you expect.

> [!check]- Answer & Why  
> There is no error, and the result is **not** the matrix product.
>
| Expression | Operation | Result |
| --- | --- | --- |
| `A * B` | multiply entries in matching positions (elementwise) | `[[5, 12], [21, 32]]` |
| `A @ B` | matrix product (rows dotted with columns) | `[[19, 22], [43, 50]]` |
>
> **Why it matters:** `*` follows broadcasting rules, and `@` follows the inner-dimension rule. With square matrices both run and both return a 2×2 result, so the shape gives you no warning.

### Conceptual Why + Worked Example

The data for this example:

```python
import torch

x = torch.tensor([[[1., 2., 3.],      # batch 0, row 0
                   [4., 5., 6.]],     # batch 0, row 1
                  [[1., 0., 1.],      # batch 1, row 0
                   [0., 2., 0.]]])    # batch 1, row 1
W = torch.tensor([[1., 0.],
                  [0., 1.],
                  [1., 1.]])
# x.shape == (2, 2, 3)   -> (B, N, D)
# W.shape == (3, 2)      -> (D, M)
```

The decimal points make PyTorch treat these as decimal numbers.

#### Step 1: Compute one output number by hand

Take batch 0, row 0, output feature 0. Pair the row `[1, 2, 3]` with column 0 of `W`, which is `[1, 0, 1]`:

$$
1\cdot1 + 2\cdot0 + 3\cdot1 = 4
$$

**Why:** this is an ordinary dot product. The batched operation is this same calculation repeated for every choice of `b`, `n`, and `m`.

#### Step 2: Name the axes and write the rule

$$
Y_{bnm} = \sum_{d=0}^{D-1} x_{bnd}\,W_{dm}
$$

Read it as: to get one output entry, fix `b`, `n`, and `m`, then let `d` run over all input features.

```mermaid
flowchart LR
    X["x : (b, n, d)<br/>shape (2, 2, 3)"] -->|"d: paired"| S(("multiply,<br/>then sum over d"))
    W["W : (d, m)<br/>shape (3, 2)"] -->|"d: paired"| S
    X -->|"b, n: kept"| Y["Y : (b, n, m)<br/>shape (2, 2, 2)"]
    W -->|"m: kept"| Y
    S -->|"one number per (b, n, m)"| Y
```

**Why the shape is `(B, N, M)`:** the index `d` is used up by the sum. The indices `b`, `n`, and `m` survive, so each gets an output axis.

#### Step 3: Write it as loops

```python
def linear_loops(x, W):
    B, N, D = x.shape
    D_w, M = W.shape
    assert D == D_w, "inner sizes must match"
    Y = []
    for b in range(B):                  # every batch
        sheet = []
        for n in range(N):              # every row
            row = []
            for m in range(M):          # every output feature
                total = 0.0             # fresh accumulator per output
                for d in range(D):      # the sum in the formula
                    total += x[b, n, d].item() * W[d, m].item()
                row.append(total)
            sheet.append(row)
        Y.append(sheet)
    return torch.tensor(Y)              # nested lists -> tensor
```

`.item()` turns a one-number tensor into a plain Python number.

**Why this shape of code:** the three outer loops visit every output position. The inner loop is the $\sum_d$. Placing `total = 0.0` inside the `m` loop stops one output's sum from leaking into the next.

This performs $B \cdot N \cdot M \cdot D = 2\cdot2\cdot2\cdot3 = 24$ multiplications.

#### Step 4: Write it with `@`

```python
Y_at = x @ W        # (2, 2, 3) @ (3, 2) -> (2, 2, 2)
```

**The rule for batched matrix multiplication** (batched matmul):

1. The **last two** axes of each input are the matrix axes, and the inner-dimension rule applies to them.
2. All **earlier** axes are batch axes, and they follow broadcasting rules.

Here `x` is a stack of two `(2, 3)` matrices. `W` has no batch axis, so broadcasting reuses the same `W` for both batches.

#### Step 5: Write it with `einsum`

`einsum` is a function where you describe the operation with **index notation**: one letter for each axis.

```python
Y_ein = torch.einsum("bnd,dm->bnm", x, W)
```

| Part of the string | Meaning |
| --- | --- |
| `bnd` | labels for the three axes of `x`, in order |
| `dm` | labels for the two axes of `W`, in order |
| `->bnm` | the axes of the result, in order |

Two rules cover this unit:

- The **same letter** in two inputs means those axes are paired position by position, and their entries are multiplied.
- A letter **missing after `->`** is summed over.

**Letters label axes, not tensors.** `x` needs three letters because it has three axes. The particular letters are your choice:

```python
assert torch.equal(torch.einsum("abc,cd->abd", x, W), Y_ein)  # same operation
```

What matters is where a letter repeats and which letters appear after `->`.

#### Step 6: Show that all three agree

```python
Y_loop = linear_loops(x, W)

expected = torch.tensor([[[4., 5.], [10., 11.]],
                         [[2., 1.], [ 0.,  2.]]])
assert torch.equal(Y_loop, expected)
assert torch.equal(Y_at, expected)
assert torch.equal(Y_ein, expected)
```

`torch.equal` demands the same shape and exactly the same values. It works here because these small whole numbers are stored exactly.

Now test with random decimals, using four **different** sizes so that a mixed-up axis is likely to fail loudly:

```python
torch.manual_seed(0)              # makes the random numbers repeatable
xr = torch.randn(4, 5, 7)         # random decimals, shape (4, 5, 7)
Wr = torch.randn(7, 3)

a = linear_loops(xr, Wr)
b = xr @ Wr
c = torch.einsum("bnd,dm->bnm", xr, Wr)

print(torch.equal(a, b))                  # False in the test run
print((a - b).abs().max().item())         # about 4.8e-07
assert torch.allclose(a, b)               # passes
assert torch.allclose(b, c)               # passes
```

`torch.allclose` asks whether every pair of entries is *nearly* equal. These outputs come from a CPU run with PyTorch 2.16; the tiny gap can differ on your machine. The reason is covered under Boundary Conditions.

#### Step 7: What vectorization changes

**Vectorization** means replacing a Python loop over individual numbers with one operation on whole tensors. The loops still happen, but inside PyTorch's compiled code instead of one Python step at a time.

```python
import time

xr = torch.randn(4, 16, 32)
Wr = torch.randn(32, 32)

start = time.perf_counter()       # a stopwatch reading, in seconds
linear_loops(xr, Wr)
print(time.perf_counter() - start)

start = time.perf_counter()
xr @ Wr
print(time.perf_counter() - start)
```

In one CPU test, the loop version took about 0.4 seconds and `@` took a few microseconds. Your timings will differ, especially for a single short measurement.

**Why it is faster:** the mathematical rule is unchanged. What disappears is the Python overhead of running each loop step and calling `.item()` for each number. PyTorch can also use processor features that handle many numbers at once.

### Faded Example

Now each batch has its **own** weight matrix, so `W` gains a batch axis.

```python
Ws = torch.tensor([[[1., 0.], [0., 1.], [1., 1.]],    # weights for batch 0
                   [[2., 0.], [0., 2.], [0., 0.]]])   # weights for batch 1
# x.shape  == (2, 2, 3)   -> (B, N, D)
# Ws.shape == (2, 3, 2)   -> (B, D, M)
```

> [!question] Faded Step  
> Fill in the three blanks. Then predict the full output by hand before running anything.
>
> 
>
```python
def per_batch_loops(x, W):
    B, N, D = x.shape
    B_w, D_w, M = W.shape
    assert B == B_w and D == D_w
    Y = []
    for b in range(B):
        sheet = []
        for n in range(N):
            row = []
            for m in range(M):
                total = 0.0
                for d in range(D):
                    total += x[b, n, d].item() * W[____].item()   # blank 1
                row.append(total)
            sheet.append(row)
        Y.append(sheet)
    return torch.tensor(Y)

Y_ein = torch.einsum("____", x, Ws)    # blank 2
Y_at  = ____                           # blank 3
```

> [!check]- Answer & Why
>
| Blank | Answer | Why |
| --- | --- | --- |
| 1 | `b, d, m` | Each batch must read its own weights, so `b` indexes `W` too |
| 2 | `bnd,bdm->bnm` | `b` is paired and kept; `d` is paired and summed |
| 3 | `x @ Ws` | The leading axis is the batch axis; the last two are `(N, D) @ (D, M)` |
>
> Output:
>
> 
>
```python
[[[4., 5.], [10., 11.]],
 [[2., 0.], [ 0.,  4.]]]
```
>
> Batch 0 uses the same weights as before, so its numbers are unchanged. In batch 1, row `[1, 0, 1]` gives `[2, 0]` and row `[0, 2, 0]` gives `[0, 4]`.
>
> **Key distinction:** `b` appears in both inputs **and** after `->`, so it is matched but not summed. Repeating a letter does not by itself cause a sum; leaving it out of the output does.

### Boundary Conditions & Failure Modes

#### Floating-point order

Rounding happens after each addition, so the grouping of a sum can change its last digits:

```python
print((0.1 + 0.2) + 0.3)   # 0.6000000000000001
print(0.1 + (0.2 + 0.3))   # 0.6
```

A loop, `@`, and `einsum` may add terms in different orders. They can also carry different precision along the way: Python decimals keep about 16 significant digits, while the tensors here keep about 7. So compare computed decimals with `torch.allclose`, which by default checks, entry by entry:

$$
\lvert a - b\rvert \le 10^{-8} + 10^{-5}\cdot\lvert b\rvert
$$

A small rounding gap passes. A wrong formula usually produces a gap far larger than this. Passing on one input is evidence, not proof, that the code is right for all inputs.

#### Failures and their causes

| Situation | What happens | What to do |
| --- | --- | --- |
| `x * W` with shapes `(2, 2, 3)` and `(3, 2)` | Error: the shapes do not broadcast | Use `@` |
| `*` on shapes that do broadcast | Runs silently with elementwise results | Check which operation you meant |
| `@` with unequal inner sizes | Error | Check which axis holds the features |
| `"bnd,dm->bm"` (forgot `n`) | Runs, and also sums over all rows | Check every letter you want to keep is after `->` |
| Same letter on axes of sizes 3 and 5 | Error | A shared letter needs equal sizes (size 1 broadcasts) |
| One input to `@` has only one axis | A special vector rule applies and the output loses an axis | Check the output shape |

#### Limits of vectorization

One matmul fits work where every output can be computed independently. If step 2 of a loop needs the *result* of step 1, you cannot replace the whole loop with a single independent matmul.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before starting.

> [!question] Unassisted Problem  
> A linear map also adds a fixed offset `c`, one number per output feature:
>
> 
>
```python
x = torch.tensor([[[2., 1.], [0., 3.]]])      # (1, 2, 2)
W = torch.tensor([[1., 0., 2.], [3., 1., 0.]])  # (2, 3)
c = torch.tensor([10., 0., -1.])              # (3,)
```
>
> 1. Give the output shape and all its numbers by hand.
> 2. Write it with loops, with `@`, and with `einsum`.
> 3. Write assertions showing that the three agree.

> [!check]- Answer & Why  
> **Shape:** `(1, 2, 3)`.
>
| Row | Weighted sums | After adding `c` |
| --- | --- | --- |
| `[2, 1]` | `[5, 1, 4]` | `[15, 1, 3]` |
| `[0, 3]` | `[9, 3, 0]` | `[19, 3, -1]` |
>
> 
>
```python
def affine_loops(x, W, c):
    B, N, D = x.shape
    D_w, M = W.shape
    assert D == D_w and c.shape == (M,)
    Y = []
    for b in range(B):
        sheet = []
        for n in range(N):
            row = []
            for m in range(M):
                total = c[m].item()      # start from the offset, added once
                for d in range(D):
                    total += x[b, n, d].item() * W[d, m].item()
                row.append(total)
            sheet.append(row)
        Y.append(sheet)
    return torch.tensor(Y)

a = affine_loops(x, W, c)
b = x @ W + c
e = torch.einsum("bnd,dm->bnm", x, W) + c
assert torch.allclose(a, b)
assert torch.allclose(b, e)
```
>
> **Why `+ c` works:** `c` has shape `(3,)`, which lines up with the last axis `m` and broadcasts over `b` and `n`. Adding `c[m]` inside the `d` loop would be wrong, because it would be added `D` times.

> [!question] Transfer: A New Pairing  
> `Q` has shape `(B, T, D)` and `K` has shape `(B, S, D)`. Within each batch, you need a score for **every** row of `Q` against **every** row of `K`, where a score is the dot product over the `D` features.
>
> 1. What is the output shape?
> 2. Write the `einsum` string and the formula.
> 3. Why is `Q @ K` wrong? What happens when `S = 5, D = 4`, and when `S = 4, D = 4`?
> 4. Does `"xyz,xwz->xyw"` compute the same thing as your string?

> [!check]- Answer & Why
>
> 1. `(B, T, S)`: one score for each pair of rows, per batch.
> 2. `torch.einsum("btd,bsd->bts", Q, K)`, which means
>
>    $$
>    \text{score}_{bts} = \sum_{d} Q_{btd}\,K_{bsd}
>    $$
> 3. `@` pairs the **last** axis of `Q` (size `D`) with the **second-to-last** axis of `K` (size `S`). You need `D` paired with `D`.
>    - `S = 5, D = 4`: the inner sizes 4 and 5 differ, so you get an error.
>    - `S = 4, D = 4`: it runs and returns shape `(B, T, 4)`, which looks right, but the numbers are wrong. This silent case is the dangerous one.
> 4. Yes. The letters were renamed consistently (`b→x`, `t→y`, `d→z`, `s→w`). The pattern of repeated and surviving letters is identical.
>
> **Why this transfers:** you did not need a new rule. Name each axis, decide which to pair, and decide which survive.

### Retention Anchors

**Decision triggers**

| When you see | Reach for |
| --- | --- |
| Same weights applied to every row in every batch | `x @ W` with `W` of shape `(D, M)` |
| A separate weight matrix per batch | `x @ W` with `W` of shape `(B, D, M)` |
| The features to pair are not where `@` expects them | `einsum` with named axes |
| Matching positions should be multiplied, with no sum | `*` |

**Invariants**

- A letter names an **axis**.
- A letter left out after `->` is **summed**; a letter kept there becomes an output axis.
- For `@`, the last two axes do the matrix product and earlier axes broadcast.
- Vectorizing changes how the loops are run, not the mathematical rule.

**Error traps**

- `*` is not matrix multiplication.
- A correct output shape does not prove correct values.
- Use `allclose`, not exact equality, to compare computed decimals.
- Test with all-different sizes so that swapped axes are easier to catch.
