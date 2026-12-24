## Tensors, Named Shapes, and Indexing

### Advance Organizer

**Where this sits.** This is the first unit of Chapter 1. The models later in this series take in and produce blocks of numbers, so you need to say what each block holds and pull out the right part of it.

**What you already have.**

- **Matrices (ch00.it07):** a matrix is a grid of numbers addressed by row and column, and its shape is written (rows, columns).
- **Python functions (ch00.it01):** you can call a function, pass it arguments, and check its result with `assert`.

**Three words to learn first.**

- A **tensor** is a rectangular block of numbers. A list of numbers, a grid, and a stack of grids are all tensors.
- An **element** is one number inside a tensor.
- An **axis** is one direction you can move in the block. A matrix has two axes: down the rows and across the columns. PyTorch often calls an axis a **dimension**, or `dim`.

**The problem this solves.** A tensor does not know what its numbers mean. If you pick the wrong axis, Python may run without any error and hand you the wrong data.

The code assumes PyTorch is installed and that each snippet runs after `import torch` and the definition of `x` below.

---

> [!question] Entry Prediction  
> Two shops each record sales for 3 days and 4 products. The tensor `x` stores them in the order shop, then day, then product. Counting starts at 0, and `:` means "every position".
>
> Commit to answers before reading on:
>
> 1. How many numbers does `x` hold?
> 2. Do `x[0]` and `x[:, 0]` select the same data?

> [!check]- Answer & Why
>
> 1. **24.** Each of 2 shops has 3 days, and each day has 4 products: $2 \times 3 \times 4 = 24$.
> 2. **No.** `x[0]` fixes the *first* axis, giving shop 0 on all days. `x[:, 0]` keeps the first axis and fixes the *second*, giving day 0 in both shops. The position of the `0` decides which question you are asking.

---

### Concrete-to-Abstract Model

#### Step 1: The concrete data

The sales figures are invented so that each number reveals its own address: `100*shop + 10*day + product`. For example, 112 means shop 1, day 1, product 2.

| Shop 0 | product 0 | product 1 | product 2 | product 3 |
| --- | --- | --- | --- | --- |
| day 0 | 0 | 1 | 2 | 3 |
| day 1 | 10 | 11 | 12 | 13 |
| day 2 | 20 | 21 | 22 | 23 |

| Shop 1 | product 0 | product 1 | product 2 | product 3 |
| --- | --- | --- | --- | --- |
| day 0 | 100 | 101 | 102 | 103 |
| day 1 | 110 | 111 | 112 | 113 |
| day 2 | 120 | 121 | 122 | 123 |

```python
import torch

# x: (shop, day, product) = (2, 3, 4)
x = torch.tensor([
    [[  0,   1,   2,   3],
     [ 10,  11,  12,  13],
     [ 20,  21,  22,  23]],
    [[100, 101, 102, 103],
     [110, 111, 112, 113],
     [120, 121, 122, 123]],
])
```

Read the brackets from the outside in: the outer list holds 2 shops, each shop holds 3 days, and each day holds 4 products.

#### Step 2: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" width="100%" font-family="sans-serif" font-size="14">  
<title>Tensor x with x[0] and x[:, 0] marked (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="250" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" fill="`#111111`" font-weight="bold">x: (shop, day, product) = (2, 3, 4) (svg_diagram)</text>  
<text x="182" y="48" text-anchor="middle" fill="`#111111`">shop 0</text>  
<text x="482" y="48" text-anchor="middle" fill="`#111111`">shop 1</text>  
<rect x="70" y="80" width="224" height="36" fill="`#ffd27f`" />  
<rect x="370" y="80" width="224" height="36" fill="`#ffd27f`" />  
<g stroke="`#555555`" stroke-width="1" fill="none">  
<path d="M70 80H294M70 116H294M70 152H294M70 188H294M70 80V188M126 80V188M182 80V188M238 80V188M294 80V188" />  
<path d="M370 80H594M370 116H594M370 152H594M370 188H594M370 80V188M426 80V188M482 80V188M538 80V188M594 80V188" />  
</g>  
<rect x="66" y="76" width="232" height="116" fill="none" stroke="`#1f5fbf`" stroke-width="4" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="98" y="70">p0</text><text x="154" y="70">p1</text><text x="210" y="70">p2</text><text x="266" y="70">p3</text>  
<text x="398" y="70">p0</text><text x="454" y="70">p1</text><text x="510" y="70">p2</text><text x="566" y="70">p3</text>  
<text x="45" y="103">d0</text><text x="45" y="139">d1</text><text x="45" y="175">d2</text>  
<text x="345" y="103">d0</text><text x="345" y="139">d1</text><text x="345" y="175">d2</text>  
<text x="98" y="103">0</text><text x="154" y="103">1</text><text x="210" y="103">2</text><text x="266" y="103">3</text>  
<text x="98" y="139">10</text><text x="154" y="139">11</text><text x="210" y="139">12</text><text x="266" y="139">13</text>  
<text x="98" y="175">20</text><text x="154" y="175">21</text><text x="210" y="175">22</text><text x="266" y="175">23</text>  
<text x="398" y="103">100</text><text x="454" y="103">101</text><text x="510" y="103">102</text><text x="566" y="103">103</text>  
<text x="398" y="139">110</text><text x="454" y="139">111</text><text x="510" y="139">112</text><text x="566" y="139">113</text>  
<text x="398" y="175">120</text><text x="454" y="175">121</text><text x="510" y="175">122</text><text x="566" y="175">123</text>  
</g>  
<rect x="120" y="212" width="22" height="16" fill="none" stroke="`#1f5fbf`" stroke-width="4" />  
<text x="152" y="225" fill="`#111111`">x[0]: all of shop 0</text>  
<rect x="370" y="212" width="22" height="16" fill="`#ffd27f`" />  
<text x="402" y="225" fill="`#111111`">x[:, 0]: day 0 in both shops</text>  
</svg>

#### Step 3: Rank and shape

- **Rank** is the number of axes. (Linear algebra also uses "rank of a matrix" for a different idea. Here it only means the axis count.)
- **Shape** is the list of axis lengths, in order.

| Object | Example | Rank | Shape | Elements |
| --- | --- | --- | --- | --- |
| single number (scalar) | `7` | 0 | `()` | 1 |
| list (vector) | 4 products | 1 | `(4,)` | 4 |
| grid (matrix) | days × products | 2 | `(3, 4)` | 12 |
| stack of grids | `x` | 3 | `(2, 3, 4)` | 24 |

```python
print(x.ndim)     # 3   (the rank)
print(x.shape)    # torch.Size([2, 3, 4])
print(x.numel())  # 24  (number of elements)
```

`torch.Size` is how PyTorch prints a shape. Rank is the *length* of the shape, and the element count is the *product* of its entries.

#### Step 4: Name each axis

The shape `(2, 3, 4)` gives lengths only. You supply the meanings:

| Axis number | Name | Length | Valid positions |
| --- | --- | --- | --- |
| 0 | shop | 2 | 0, 1 |
| 1 | day | 3 | 0, 1, 2 |
| 2 | product | 4 | 0, 1, 2, 3 |

In this series, we record names in a comment such as `# x: (shop, day, product)`. PyTorch ignores comments, so the names are a promise that you keep. (PyTorch also has a "named tensors" feature, labeled experimental in its documentation. We do not use it.)

This also sharpens the matrix product from ch00.it07. In $(m, n) \times (n, p)$, the two inner lengths must match for the operation to run. For the answer to *mean* something, the two inner axes must also describe the same things in the same order.

#### Step 5: Indexing and slicing

- **Indexing** uses an integer to pick **one** position on an axis, as in `x[1]`. A negative integer counts from the end, so `-1` is the last position.
- **Slicing** uses `start:stop` to pick a **range** of positions. It includes `start` and excludes `stop`, so `1:3` picks positions 1 and 2.

Commas separate the axes: `x[shop, day, product]`.

```mermaid
flowchart TD
    A["Read one axis position in the brackets"] --> B{"What is written there?"}
    B -->|"an integer such as 1 or -1"| C["One position picked: axis is REMOVED"]
    B -->|"a slice such as 1:3 or :"| D["Range picked: axis STAYS, length = count picked"]
    B -->|"nothing, at the end"| E["Treated as : so axis STAYS whole"]
    C --> F["Remaining axes, in order, form the result shape"]
    D --> F
    E --> F
```

**Invariant (always true for integers and slices):**

$$
\text{result rank} = \text{original rank} - \text{number of integer indices}
$$

A second invariant: indexing never invents numbers. Every element of the result comes from one address in the original.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: `x[1, :, 1:3]`

**Goal:** predict the meaning, shape, and values before running anything.

| Step | Axis | Written | Effect | Why |
| --- | --- | --- | --- | --- |
| 1 | shop | `1` | axis removed | One shop is chosen, so there is no longer a choice of shop to record. |
| 2 | day | `:` | stays, length 3 | Every day is kept. |
| 3 | product | `1:3` | stays, length 2 | Positions 1 and 2 are kept, and 3 is excluded. |

**Step 4, assemble the shape.** The survivors are (day, product) = `(3, 2)`. The rank is $3 - 1 = 2$.

**Step 5, fill in the values.** Look at the shop 1 table and keep the columns for products 1 and 2.

**Step 6, check one address.** Row 2, column 0 of the result is day 2 and product *1*, because the slice started at 1. So it should equal `x[1, 2, 1]`, which is 121. Positions in a result are renumbered from 0.

```python
result = x[1, :, 1:3]          # (day, product)
expected = torch.tensor([[101, 102],
                         [111, 112],
                         [121, 122]])
# torch.equal is True only if shapes AND values match
assert torch.equal(result, expected)
assert result[2, 0] == x[1, 2, 1]
```

#### Faded example 1: `x[:, 2, -1]`

> [!question] Complete the trace
>
| Axis | Written | Effect |
| --- | --- | --- |
| shop | `:` | stays, length 2 |
| day | `2` | ? |
| product | `-1` | ? |
>
> Then give the result's shape, axis names, and values.

> [!check]- Answer & Why
>
> - `2` picks the last day and **removes** the day axis.
> - `-1` picks the last product (position 3) and **removes** the product axis.
> - Shape `(2,)`, axis (shop), values `[23, 123]`.
>
> Two integers remove two axes, so the rank is $3 - 2 = 1$. The result answers "for each shop, what were day 2's sales of the last product?"

#### Faded example 2: `x[:, 1]` versus `x[:, 1:2]`

> [!question] Predict both shapes  
> Both expressions select day 1. Give the shape of each and explain any difference.

> [!check]- Answer & Why
>
> - `x[:, 1]` has shape `(2, 4)`: (shop, product).
> - `x[:, 1:2]` has shape `(2, 1, 4)`: (shop, day, product).
>
> They hold the same 8 numbers. The integer removes the day axis. The slice keeps it, even though only one day is left. A slice asks for a *range*, and a range of length 1 is still a range.

#### Misconception repair 1: "The number of dimensions is the number of elements"

`x` has **3** dimensions and **24** elements. Two more cases pull these ideas apart:

```python
a = torch.tensor([5, 6, 7, 8, 9])
b = torch.tensor([[[5]]])
print(a.ndim, a.numel())  # 1 5   one axis, five numbers
print(b.ndim, b.numel())  # 3 1   three axes, one number
```

To find the rank, count the entries in the shape. To find the element count, multiply them.

#### Misconception repair 2: "`x[0]` and `x[:, 0]` are the same"

```python
print(x[0].shape)     # torch.Size([3, 4])  (day, product)
print(x[:, 0].shape)  # torch.Size([2, 4])  (shop, product)
print(x[:][0].shape)  # torch.Size([3, 4])  same as x[0]!
```

The third line is a common trap. `x[:]` selects everything, so the following `[0]` acts on axis 0 again. To reach axis 1, write both positions inside **one** pair of brackets, separated by a comma.

#### Boundary: matching shapes do not prove matching meanings

Here the same sales are stored two ways, with 3 days and 3 products:

```python
a = torch.tensor([[ 0,  1,  2],
                  [10, 11, 12],
                  [20, 21, 22]])   # (day, product)

b = torch.tensor([[ 0, 10, 20],
                  [ 1, 11, 21],
                  [ 2, 12, 22]])   # (product, day)

print(a.shape == b.shape)  # True
print(a[0])                # tensor([0, 1, 2])     day 0, all products
print(b[0])                # tensor([ 0, 10, 20])  product 0, all days
```

No error appears, because both shapes are `(3, 3)`. Only knowledge of the data can catch the swap. Test a **landmark**, meaning one value whose address you know for certain. Day 0, product 1 sold 1 item:

```python
assert a[0, 1] == 1   # passes
assert b[0, 1] == 1   # fails: b[0, 1] is 10
```

Choose a landmark off the diagonal. Positions such as `[0, 0]` or `[1, 1]` hold the same value in both layouts and would detect nothing.

#### Where these rules stop applying

- **Integers and slices only.** Indexing with a list of positions or with True/False values follows other rules, which this unit does not cover.
- **Out-of-range values behave differently.** `x[2]` raises an `IndexError`, but the slice `x[:, :, 2:10]` is silently cut short to shape `(2, 3, 2)`. Check slice results with `assert`.
- **No negative steps.** A slice may include a step, as in `0:4:2` (positions 0 and 2). Python lists accept `[::-1]` to reverse, but PyTorch tensors raise an error.

---

### Exit Check (Production & Transfer)

Answer on paper first. Run code only to check yourself. The numbers no longer reveal their addresses.

```python
# m: (student, week, quiz) = (2, 3, 4)
m = torch.tensor([
    [[5, 8, 2, 9], [4, 4, 7, 1], [6, 0, 3, 5]],
    [[1, 9, 9, 2], [8, 3, 6, 4], [7, 5, 0, 2]],
])
```

> [!question] 1. Predict shape, axis names, and values
>
> - (a) `m[1, 0]`
> - (b) `m[:, -1, 1:3]`
> - (c) `m[:, :, 0]`

> [!check]- Answer & Why
>
> - (a) Shape `(4,)`, (quiz), values `[1, 9, 9, 2]`. Two integers remove student and week.
> - (b) Shape `(2, 2)`, (student, quiz), values `[[0, 3], [5, 0]]`. `-1` removes week after picking the last one, and `1:3` keeps quizzes 1 and 2.
> - (c) Shape `(2, 3)`, (student, week), values `[[5, 4, 6], [1, 8, 7]]`. The quiz axis is removed, leaving each student's first quiz score in each week.

> [!question] 2. Explain the cause  
> `m[0]` and `m[0:1]` contain the same numbers. Why do their ranks differ?

> [!check]- Answer & Why  
> `0` is an integer index, so it removes the student axis and gives shape `(3, 4)`. `0:1` is a slice, so it keeps the student axis with length 1 and gives shape `(1, 3, 4)`. The *kind* of selector decides whether the axis survives, not the number of positions selected.

> [!question] 3. Transfer to text  
> A tensor `t` has axes (sentence, word, feature) and shape `(2, 5, 8)`. Here each word is described by 8 numbers, called **features**.
>
> Write the expression and resulting shape for:
>
> - (a) the features of the last word in every sentence
> - (b) the first three words of sentence 1

> [!check]- Answer & Why
>
> - (a) `t[:, -1]`, shape `(2, 8)`: (sentence, feature). `:` keeps both sentences, `-1` removes the word axis, and the unwritten feature axis stays whole.
> - (b) `t[1, :3]`, shape `(3, 8)`: (word, feature). `1` removes the sentence axis. `:3` starts at 0 and stops before 3.

> [!question] 4. Find the flaw  
> A tensor is documented as (student, week) with shape `(3, 3)`. A teammate says, "The shape assert passed, so the axes are in the right order." What is wrong, and what would you check?

> [!check]- Answer & Why  
> Swapping two axes of equal length leaves the shape unchanged, so the assert passes either way. Take a score you know from the original records, such as student 0 in week 2, and assert that `scores[0, 2]` equals it. The check is only informative if the swapped position, `scores[2, 0]`, would hold a different value.

**Ready to move on** when you can answer all four without running code and can justify each removed or kept axis.

---

### Retention Anchors

**Core primitives**

- **Rank** is the number of axes. **Shape** is the length of each axis. The **element count** is the product of those lengths.
- **Axis names** are meanings that you assign and record.
- **Integer index** picks one position. **Slice** picks a range.

**Causal edges**

- Integer at an axis → that axis is removed → rank drops by 1.
- Slice at an axis → that axis stays → its length is the number of positions picked.
- Unwritten trailing axis → kept whole.

**Boundary conditions**

- Equal-length axes can be swapped without changing the shape, so test a known value.
- Too-large slice bounds are cut short silently, while too-large integers raise an error.
- These rules cover integers and slices.

**Link back.** A matrix is the rank-2 case: `A[i]` is row `i`, and `A[:, j]` is column `j`.

**One habit to keep:** before printing any selection, say its axis names and shape out loud.
