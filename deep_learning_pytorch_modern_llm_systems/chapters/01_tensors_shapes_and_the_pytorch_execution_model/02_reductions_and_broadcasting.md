## Reductions and Broadcasting

### Advance Organizer

**Goal.** Before running a line of PyTorch, you will predict the shape of its result, or predict that it will fail.

**What you already have.**

- **Named shapes (previous unit):** a tensor of shape `(2, 3)` can mean `(students, quizzes)`. Dimension 0 has size 2, and dimension 1 has size 3.
- **Summation notation:** in $\sum_i x_{ij}$, the index $i$ moves while $j$ stays fixed.

**When to use this.** Use it whenever you total or average part of a tensor, or combine two tensors with `+`, `-`, `*`, `/` or `**`. These are **elementwise** operations, meaning they pair up entries one at a time.

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| Reduction along a dimension | Combine the entries along one direction into one number |
| `keepdim` | Keep the reduced direction in the shape, with size 1 |
| Broadcasting | The rule that lets tensors of different shapes be combined |

> [!question] Entry Prediction  
> A **mean squared error** is the average of the squared differences between predictions and targets. Here the predictions are perfect.
>
> 
>
```python
import torch

pred = torch.tensor([[1.], [2.], [3.]])   # shape (3, 1)
target = torch.tensor([1., 2., 3.])       # shape (3,)
loss = ((pred - target) ** 2).mean()
```
>
> Does this run? If so, what is `loss`? Write down your answer before opening the key.

> [!check]- Answer & Why  
> It runs with no error, and `loss` is about **1.333**, not 0.
>
> `pred - target` does not produce 3 differences. It produces a `(3, 3)` table of 9 differences, comparing **every** prediction with **every** target:
>
|  | target 1 | target 2 | target 3 |
| --- | --- | --- | --- |
| **pred 1** | 0 | -1 | -2 |
| **pred 2** | 1 | 0 | -1 |
| **pred 3** | 2 | 1 | 0 |
>
> The squares add to 12, and $12/9 \approx 1.333$. Only the diagonal holds the comparisons you wanted. The rest of this unit explains where the table came from.

### Conceptual Why + Worked Example

#### Part A: A reduction removes the dimension you name

A **reduction** combines many entries into fewer, for example by summing or averaging. Take 2 students and 3 quizzes:

|  | quiz 0 | quiz 1 | quiz 2 | `sum(dim=1)` → |
| --- | --- | --- | --- | --- |
| **student 0** | 6 | 8 | 10 | **24** |
| **student 1** | 2 | 4 | 9 | **15** |
| `sum(dim=0)` ↓ | **8** | **12** | **19** |  |

It is tempting to read `sum(dim=0)` as "sum within row 0" or "sum each row". **It does neither.** `dim` names the index that **moves** during the sum.

`sum(dim=0)` moves the student index $i$ and holds the quiz index $j$ fixed:

$$
c_j = \sum_{i=0}^{1} x_{ij}
$$

You get one total per quiz, so you add **down the columns**. The shape goes from `(2, 3)` to `(3,)`: the 2 disappears.

`sum(dim=1)` moves the quiz index $j$, giving one total per student:

$$
r_i = \sum_{j=0}^{2} x_{ij}
$$

The shape goes from `(2, 3)` to `(2,)`.

`mean` works the same way, dividing each total by the number of entries combined. Three related forms:

- `x.sum()` with no `dim` combines everything. The result has shape `()`, a **scalar** (one number with no dimensions).
- `x.sum(dim=(0, 1))` reduces several dimensions at once.
- `dim=-1` means the last dimension.

#### Part B: `keepdim` leaves a placeholder

By default, the reduced dimension vanishes. With `keepdim=True`, it stays with size 1.

| Call on shape `(2, 3)` | Result shape | Values |
| --- | --- | --- |
| `sum(dim=1)` | `(2,)` | `[24., 15.]` |
| `sum(dim=1, keepdim=True)` | `(2, 1)` | `[[24.], [15.]]` |
| `sum(dim=0)` | `(3,)` | `[8., 12., 19.]` |
| `sum(dim=0, keepdim=True)` | `(1, 3)` | `[[8., 12., 19.]]` |

The totals are the same. The shape differs, and that controls what happens in the next operation.

#### Part C: The broadcasting rules

**Broadcasting** is how PyTorch handles an elementwise operation on two different shapes.

1. **Right-align** the two shapes.
2. **Fill** any missing places on the left with 1.
3. **Compare** each column. The sizes must be equal, or one of them must be 1.
4. **Build** the result: take the shared size, or the size that is not 1.

A size-1 dimension behaves as if its single entry were repeated to match the other side. This works because there is only one entry to choose. With sizes 2 and 3, PyTorch would have to guess the pairing, so it raises an error.

```mermaid
flowchart TD
    A["Two shapes"] --> B["Right-align them"]
    B --> C["Fill missing left places with 1"]
    C --> D{"Every column: equal, or one side is 1?"}
    D -- "No" --> E["RuntimeError"]
    D -- "Yes" --> F["Build result shape column by column"]
    F --> G{"Is it the shape you meant?"}
    G -- "No" --> H["Silent bug"]
    G -- "Yes" --> I["Continue"]
```

The last question is yours to ask. PyTorch cannot ask it, because it does not know what you meant.

#### Part D: Worked example, centering scores

**Centering** means subtracting a mean so that the values average to zero. You can run all of the blocks in this part in order. `torch.equal(a, b)` is true only if the shapes and the values both match.

**Step 1: find each quiz's mean.** We want one number per quiz, so the student dimension must move: `dim=0`.

```python
import torch

scores = torch.tensor([[6., 8., 10.],    # student 0
                       [2., 4.,  9.]])   # student 1
assert scores.shape == (2, 3)            # (students, quizzes)

quiz_mean = scores.mean(dim=0)
assert quiz_mean.shape == (3,)
assert torch.equal(quiz_mean, torch.tensor([4., 6., 9.5]))
```

**Step 2: subtract it.** Check the shapes first:

```text
scores       2   3
quiz_mean    1   3     <- left place filled with 1
result       2   3
```

The single row `[4, 6, 9.5]` is used for both students, which is what we meant.

```python
by_quiz = scores - quiz_mean
assert by_quiz.shape == (2, 3)
assert torch.equal(by_quiz, torch.tensor([[ 2.,  2.,  0.5],
                                          [-2., -2., -0.5]]))
assert torch.equal(by_quiz.sum(dim=0), torch.zeros(3))  # three zeros
```

**Step 3: now center each student instead.** We want one mean per student (`dim=1`). Without `keepdim`, the shape would be `(2,)`:

```text
scores          2   3
student mean    1   2     <- 3 and 2 clash: error
```

PyTorch reports that size 3 must match size 2 "at non-singleton dimension 1". **Singleton** means size 1. With `keepdim=True`, the shapes line up:

```text
scores          2   3
student_mean    2   1     <- the 1 stretches across quizzes
result          2   3
```

```python
student_mean = scores.mean(dim=1, keepdim=True)
assert student_mean.shape == (2, 1)

by_student = scores - student_mean
assert torch.equal(by_student, torch.tensor([[-2.,  0., 2.],
                                             [-3., -1., 4.]]))
assert torch.equal(by_student.sum(dim=1), torch.zeros(2))
```

**Step 4: repair the loss from the Entry Prediction.** The shapes were `(3, 1)` and `(3,)`:

```text
pred      3   1
target    1   3
result    3   3     <- both sides stretched
```

We meant one difference per example, so both sides should have shape `(3,)`. `squeeze(1)` removes dimension 1 when its size is 1.

```python
pred = torch.tensor([[1.], [2.], [3.]])
target = torch.tensor([1., 2., 3.])

diff = pred.squeeze(1) - target
assert diff.shape == (3,)          # check the shape BEFORE averaging
loss = (diff ** 2).mean()
assert loss.item() == 0.0          # .item() gives a plain Python number
```

The shape check is essential. `.mean()` turns a `(3,)` tensor or a `(3, 3)` tensor into a single number, which hides the mistake.

### Faded Example

A table counts how 2 users' clicks fell into 4 categories. Turn **each user's row** into proportions that add to 1.

```python
import torch

counts = torch.tensor([[1., 1., 2., 4.],
                       [3., 3., 3., 1.]])          # (users=2, categories=4)

totals = counts.sum(dim=____, keepdim=____)        # blanks A and B
assert totals.shape == ____                        # blank C

probs = counts / totals
assert probs.shape == ____                         # blank D

row_sums = probs.sum(dim=1)
assert row_sums.shape == (2,)
assert torch.allclose(row_sums, torch.ones(2))     # equal up to tiny rounding
```

> [!question] Faded Step  
> Fill blanks A to D. Then predict what happens if you set blank B to `False`.

> [!check]- Answer & Why
>
> - **A = `1`.** We want one total per user, so the category index must move.
> - **B = `True`.** The totals need a size-1 category dimension that can stretch across the 4 columns.
> - **C = `(2, 1)`.** The category dimension remains, with size 1.
> - **D = `(2, 4)`.** Aligning `(2, 4)` with `(2, 1)` gives `(2, 4)`.
>
> The totals are 8 and 10, so `probs` is `[[0.125, 0.125, 0.25, 0.5], [0.3, 0.3, 0.3, 0.1]]`.
>
> With `keepdim=False`, `totals` has shape `(2,)`. Right-alignment compares 4 with 2, so the division raises an error.

### Boundary Conditions & Failure Modes

#### 1. Sizes do not cycle

Shapes `(4,)` and `(2,)` fail, even though 4 is a multiple of 2. Only a size of 1 stretches.

#### 2. Missing places are filled on the left only

`(2, 3) - (2,)` does not treat the `(2,)` as one value per row. It becomes `(1, 2)`, not `(2, 1)`.

#### 3. Running without an error proves little

PyTorch compares sizes, not the names you have in mind. When a table is square, the wrong pairing can fit:

```python
import torch

x = torch.tensor([[1., 3.],
                  [5., 9.]])

wrong = x - x.mean(dim=1)                 # (2, 2) - (2,)
right = x - x.mean(dim=1, keepdim=True)   # (2, 2) - (2, 1)

assert wrong.shape == right.shape         # same shape!
assert torch.equal(wrong, torch.tensor([[-1., -4.], [ 3., 2.]]))
assert torch.equal(right, torch.tensor([[-1.,  1.], [-2., 2.]]))
```

Here even a shape check passes. To catch it, test a property you expect: the rows of `right` sum to zero, but the rows of `wrong` do not.

#### 4. `keepdim=True` is not always the safe choice

If your targets have shape `(N,)`, then predictions built with `sum(dim=1, keepdim=True)` have shape `(N, 1)`. That recreates the `(N, N)` loss bug. Choose `keepdim` from the shape the **next step** needs.

#### 5. Where these rules do not apply

The matrix product `@` follows the inner-dimension rule you already know. Do not apply the column-by-column test above to it.

#### 6. Built-in loss functions

`torch.nn.functional.mse_loss` warns when its two input shapes differ, but still computes a result if they can be broadcast. A handwritten `(pred - target) ** 2` gives no warning.

### Exit Check (Unassisted Problem & Transfer)

Work on paper first, then run code to confirm.

> [!question] Unassisted Problem  
> Let `x = torch.tensor([[2., 0.], [4., 6.], [0., 3.]])`.
>
> 1. Give the shape and values of `x.sum(dim=0)`.
> 2. Give the shape and values of `x.sum(dim=1, keepdim=True)`.
> 3. Write one line that makes each **column** of `x` sum to 1, and compute the result.
> 4. For each pair of shapes, give the result shape or say "error": `(6, 1, 5)` with `(7, 1)`; `(4, 3)` with `(4,)`; `(8, 1)` with `(8,)`.

> [!check]- Answer & Why
>
> 1. Shape `(2,)`, values `[6., 9.]`. Dimension 0, of size 3, is removed.
> 2. Shape `(3, 1)`, values `[[2.], [10.], [3.]]`. Dimension 1 stays with size 1.
> 3. `p = x / x.sum(dim=0, keepdim=True)` gives approximately `[[0.333, 0.000], [0.667, 0.667], [0.000, 0.333]]`. Here `keepdim=False` also works, because a `(2,)` shape aligns with the column dimension on the right.
> 4. The results are:
>    - `(6, 7, 5)`: the second shape becomes `(1, 7, 1)`.
>    - Error: the right column compares 3 with 4.
>    - `(8, 8)`: the second shape becomes `(1, 8)`, so both sides stretch. It runs, but is rarely what you want.

> [!question] Transfer A: color images  
> A tensor `images` has shape `(8, 3, 32, 32)`, meaning `(batch, channels, height, width)`. A **batch** is a group of examples processed together, and **channels** here are red, green and blue.
>
> Subtract from every pixel the mean of its color channel, taken over all images and positions. Write the code and give the shape of the mean. What happens without `keepdim=True`?

> [!check]- Answer & Why
>
> 
>
```python
mean = images.mean(dim=(0, 2, 3), keepdim=True)   # (1, 3, 1, 1)
centered = images - mean                          # (8, 3, 32, 32)
```
>
> Batch, height and width move, while the channel stays fixed, so you get 3 means.
>
> Without `keepdim`, the mean has shape `(3,)`. It aligns with **width**, not channels, so 32 clashes with 3 and you get an error. If the width happened to be 3, it would run and subtract the wrong values.

> [!question] Transfer B: the model that learns the wrong thing  
> A teammate's loss is `((pred - target) ** 2).mean()`, with `pred` of shape `(3, 1)` and `target` equal to `[1., 2., 3.]`.
>
> Compute this loss when `pred` is `[[2.], [2.], [2.]]`. Compare it with the loss for perfect predictions. What would training that lowers this loss push the predictions toward?

> [!check]- Answer & Why  
> Each of the 3 rows holds the differences `2 - [1, 2, 3] = [1, 0, -1]`. The squares total $3 \times 2 = 6$, so the loss is $6/9 \approx 0.667$.
>
> Perfect predictions score about $1.333$. **The buggy loss prefers predicting 2 for everything.**
>
> The reason is that each prediction $p_i$ is compared with all the targets $t_j$. Setting the derivative of $\sum_j (p_i - t_j)^2$ to zero gives
>
> $$
> 2\sum_{j=1}^{3} (p_i - t_j) = 0 \quad\Rightarrow\quad p_i = \frac{1}{3}\sum_{j=1}^{3} t_j
> $$
>
> So every prediction is pushed toward the **mean of the targets**. A warning sign is a model whose outputs are nearly identical for very different inputs, although other faults can cause this too. The fix is `pred.squeeze(1) - target`, with a shape check.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| `dim=k` in a reduction | Remove position `k` from the shape, or make it 1 with `keepdim=True` |
| "One result per student" | Reduce over the **other** dimension |
| Two different shapes in an elementwise operation | Right-align them and check every column |
| A reduced result used on the original tensor | Decide whether you need `keepdim=True` |
| A loss calculation | Check that predictions and targets have identical shapes |

**Invariants (always true)**

- The dimension you name is the one whose index moves.
- Aligned sizes must be equal, or one of them must be 1.
- Missing dimensions are filled on the left.

**Error traps**

- "`dim=0` sums each row." It sums down the rows, giving one total per column.
- "It ran, so the shapes were right." `(N, 1) - (N,)` runs and produces `(N, N)`.
- "The final number looks reasonable." A later `.mean()` can hide a wrong shape.

**Self-test from memory:** say what shape `(5, 1) - (5,)` produces, and why. Then say how to get 5 differences instead.
