## Strides, Views, and Copies

### Advance Organizer

In **ch01.it01** you named a tensor's axes, read its shape and picked elements by index. In **ch00.it02** you saw that two names can refer to one object, so a change made through one name shows up through the other.

This unit answers one question: **if I write into tensor A, does tensor B change?**

Later layers in this course, including Transformers, constantly cut, swap and regroup axes. If you guess wrong about sharing, your code can silently overwrite its own inputs and raise no error. The next unit looks at what kind of number sits in each slot and where those slots live.

All code assumes PyTorch 2.x and `import torch`. `torch.arange(10, 16)` makes the numbers 10 through 15.

> [!question] Entry Prediction
>
> 
>
```python
x = torch.arange(10, 16).reshape(2, 3)   # [[10, 11, 12], [13, 14, 15]]
a = x.T              # transpose: swap rows and columns -> shape (3, 2)
b = x.reshape(3, 2)  # regroup into shape (3, 2)
a[0, 1] = 99
```
>
> Write down `x[1, 0]`, `b[0, 1]` and `b[1, 1]` before reading on. Do `a` and `b` hold the same values?

> [!check]- Answer & Why  
> `x[1, 0]` is **99**, `b[0, 1]` is **11**, and `b[1, 1]` is **99**.
>
> All three tensors read the same six stored numbers, so one write is visible in all of them. `a` and `b` have the same shape but visit those numbers in a different order, so they do not hold the same values.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: six lockers and a reading card

Picture six lockers in one straight line, numbered 0 to 5:

| locker (position) | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| contents | 10 | 11 | 12 | 13 | 14 | 15 |

There is no grid in there. The 2×3 grid comes from a **reading card** that says:

- "Start at locker 0."
- "To go down one row, jump 3 lockers."
- "To go right one column, jump 1 locker."

A different card can read the same lockers as a different grid, without moving anything.

The real names are:

- **Buffer** (PyTorch calls it *storage*): the flat line of slots in memory.
- **Shape**: how many steps each axis has.
- **Stride**: for each axis, how many slots you jump when that index goes up by 1.
- **Offset**: the slot where the tensor's first element sits.

A tensor is an object holding a reference to a buffer, plus a shape, a stride and an offset.

#### Representational: one buffer, several readers

```mermaid
flowchart LR
    X["x: shape (2,3), stride (3,1), offset 0"] --> S["Buffer A: 10, 11, 12, 13, 14, 15"]
    T["x.T: shape (3,2), stride (1,3), offset 0"] --> S
    R["x[1]: shape (3), stride (1), offset 3"] --> S
    C["x.clone(): shape (2,3), stride (3,1), offset 0"] --> S2["Buffer B: separate duplicate"]
```

A **view** is a new tensor object that reads an existing buffer. A **copy** is a new tensor object with its own new buffer. `x.clone()` always makes a copy.

#### Abstract: the position rule

For indices $i_0, i_1, \dots$ and strides $s_0, s_1, \dots$:

$$
\text{position} = \text{offset} + \sum_k i_k \, s_k
$$

#### Worked Example 1: why transpose moves no data

Start with `x`: shape (2, 3), stride (3, 1), offset 0.

| Step | What you do | Why |
| --- | --- | --- |
| 1 | Swap the shape to (3, 2) | Rows become columns |
| 2 | Swap the stride to (1, 3) | Each jump size travels with its axis |
| 3 | Keep offset 0 | The top-left element is still the same one |
| 4 | Check `x.T[2, 1]`: $0 + 2\cdot1 + 1\cdot3 = 5$ | Slot 5 holds 15, which is `x[1, 2]` ✓ |

Only the reading card changed, so `x.T` is a view.

Run this to confirm it:

```python
import torch

def shares_buffer(a, b):
    """True if a and b read from the same flat buffer."""
    # data_ptr() is the memory location where the buffer starts
    return a.untyped_storage().data_ptr() == b.untyped_storage().data_ptr()

x = torch.arange(10, 16).reshape(2, 3)
t = x.T

assert x.stride() == (3, 1)
assert t.stride() == (1, 3)
assert shares_buffer(x, t)
assert not shares_buffer(x, x.clone())

t[2, 0] = -1            # position 0 + 2*1 + 0*3 = 2
assert x[0, 2] == -1    # position 2 is x[0, 2]
```

#### Faded Example

> [!question] Fill in the blanks
>
> 
>
```python
y = torch.arange(10, 22).reshape(3, 4)   # stride (4, 1), offset 0
c = y[1:, 2]                             # rows 1 onward, column 2
```
>
> 1. `c` has shape ( __ ), offset __ and stride ( __ ).
> 2. `c` reads buffer positions __ and __ , which hold __ and __ .
> 3. After `c *= 2`, `y[1, 2]` is __ and `y[2, 2]` is __ .

> [!check]- Answer & Why
>
> 1. Shape **(2,)**, offset **6**, stride **(4,)**. The first element is `y[1, 2]`, at $1\cdot4 + 2 = 6$. Moving along `c` means moving down a row of `y`, which is a jump of 4.
> 2. Positions **6 and 10**, holding **16 and 20**.
> 3. **32** and **40**. `c` is a view, and `*=` writes into the existing slots.

---

### First-Principles Mechanism & Misconceptions

#### Why views exist

Changing a shape, stride or offset is a tiny amount of work, however many numbers the buffer holds. Copying has to visit every element. So PyTorch returns a view when the operation can be expressed with a new reading card. The price is that sharing is something *you* must track.

#### Contiguous storage

A tensor is **contiguous** when reading it in normal order (last index changing fastest) visits neighbouring slots one after another. For shape $(n_0, n_1, \dots)$, that means:

$$
s_{\text{last}} = 1, \qquad s_k = s_{k+1} \cdot n_{k+1}
$$

(An axis of size 1 is never stepped along, so its stride does not matter.)

`x` is contiguous. `x.T` reads slots 0, 3, 1, 4, 2, 5, so it is not.

#### Worked Example 2: when `reshape` must copy

To flatten `x.T` into shape (6,):

1. **List the values in the required order:** 10, 13, 11, 14, 12, 15. Reshape preserves the tensor's reading order.
2. **List their positions:** 0, 3, 1, 4, 2, 5.
3. **Look for one stride:** the jumps are +3, −2, +3, −2, +3. No single number describes them.
4. **Conclude:** no view is possible, so `reshape` builds a new buffer in that order.

`view` and `reshape` differ exactly here:

- `view` returns a view or raises `RuntimeError`. It never copies.
- `reshape` returns a view if possible and otherwise copies.
- `contiguous()` returns the tensor itself if it is already contiguous, and otherwise makes a contiguous copy.

```python
x = torch.arange(10, 16).reshape(2, 3)
flat = x.T.reshape(6)
assert flat.tolist() == [10, 13, 11, 14, 12, 15]
assert not shares_buffer(x, flat)
# x.T.view(6)  -> RuntimeError
```

**Boundary:** non-contiguous does *not* automatically mean `reshape` copies.

```python
m = torch.arange(12).reshape(3, 4)
s = m[:, ::2]                    # every other column, stride (4, 2)
assert not s.is_contiguous()     # reads positions 0, 2, 4, 6, 8, 10
f = s.reshape(6)
assert shares_buffer(m, f)       # constant jump of 2: a view works
assert f.stride() == (2,)
```

The real test is whether *some* strides for the new shape reach the right slots in the right order.

#### In-place mutation

An **in-place** operation writes into an existing buffer. An **out-of-place** operation puts its result in a new one.

| Writes in place | Makes a new result |
| --- | --- |
| `a.add_(1)` (trailing underscore) | `a.add(1)` |
| `a += 1` | `a = a + 1` |
| `a[0] = 5` | `b = a.clone()` |

```python
x = torch.arange(10, 16).reshape(2, 3)

row = x[0]
row = row + 100   # new tensor; the name row now points to it
assert x[0, 0] == 10

row = x[0]
row += 100        # writes through the view
assert x[0, 0] == 110
```

#### Misconception 1: "Same output shape means transpose and reshape are interchangeable"

> [!question] Predict  
> For `x = [[10, 11, 12], [13, 14, 15]]`, write out `x.T` and `x.reshape(3, 2)`.

> [!check]- Answer & Why  
> **Refute:**
>
> - `x.T` is `[[10, 13], [11, 14], [12, 15]]`.
> - `x.reshape(3, 2)` is `[[10, 11], [12, 13], [14, 15]]`.
>
> **Repair:** transpose *swaps axes*, so `t[j, i]` equals `x[i, j]`. Reshape *keeps the reading order* and regroups it. If rows mean "examples" and columns mean "features", reshape can mix different examples into one row. The shape check passes while the meaning is wrong.

#### Misconception 2: "Slicing always copies"

Slicing a Python list does copy, which is why this belief feels natural.

> [!question] Predict
>
> 
>
```python
nums = [1, 2, 3];          p = nums[0:2];  p[0] = 99
ten = torch.tensor(nums);  q = ten[0:2];   q[0] = 99
```
>
> What are `nums[0]` and `ten[0]`?

> [!check]- Answer & Why  
> **Refute:** `nums[0]` is still **1**, but `ten[0]` is **99**. (`torch.tensor(nums)` made its own buffer, and `q` is a view of that buffer.)
>
> **Repair:** in PyTorch, indexing with integers and `start:stop:step` slices gives a **view**. Reading with a list of indices or a True/False mask (`ten[[0, 1]]`, `ten[ten > 1]`) gives a **copy**.

**Boundary:** this copy rule is about *reading out* a selection. Assigning directly, as in `ten[ten > 1] = 0`, does change `ten`.

---

### Contrasting Cases

All rows start from a fresh `x = torch.arange(10, 16).reshape(2, 3)`.

| Expression | Shape | Stride | Offset | Shares `x`'s buffer? | Contiguous? |
| --- | --- | --- | --- | --- | --- |
| `x.T` | (3, 2) | (1, 3) | 0 | Yes | No |
| `x.reshape(3, 2)` | (3, 2) | (2, 1) | 0 | Yes | Yes |
| `x[1]` | (3,) | (1,) | 3 | Yes | Yes |
| `x[:, 1]` | (2,) | (3,) | 1 | Yes | No |
| **Non-example:** `x[[1, 0]]` | (2, 3) | (3, 1) | 0 | **No** | Yes |
| **Non-example:** `x.T.reshape(6)` | (6,) | (1,) | 0 | **No** | Yes |

Contiguity and sharing are **separate properties**. A view can be non-contiguous, and a contiguous tensor can be a view or a copy.

**Choosing on purpose:**

- To require sharing, use `view`, which fails loudly if it can't share.
- To require independence, use `clone()`.
- If the values are all you need, `reshape` is fine. Do not write code that depends on whether it shared.

---

### Exit Check (Unassisted Production)

Close the sections above. Answer on paper or in a blank file before opening any key.

> [!question] 1. Mechanism recall  
> `t = torch.arange(20).reshape(4, 5)`. State the strides of `t` and `t.T`. Compute the buffer position of `t.T[3, 2]`, and explain why no numbers moved.

> [!check]- Answer & Why  
> `t` has stride **(5, 1)** and `t.T` has stride **(1, 5)**. The position of `t.T[3, 2]` is $3\cdot1 + 2\cdot5 = 13$, the same slot as `t[2, 3]`.
>
> No numbers moved because swapping the shape and stride entries is enough to describe the transposed grid.

> [!question] 2. Discrimination  
> For a 2×3 tensor `x`, which of these share its buffer?  
> `y = x`, `x[0:1]`, `x[[0]]`, `x[:, 0].clone()`, `x.T`, `x.reshape(6)`, `x.T.reshape(6)`

> [!check]- Answer & Why  
> **Share:**
>
> - `y = x`: not even a new tensor object, just a second name.
> - `x[0:1]`: a slice.
> - `x.T`: only shape and stride change.
> - `x.reshape(6)`: `x` is contiguous, so a stride of 1 works.
>
> **Do not share:**
>
> - `x[[0]]`: list indexing copies, although it has the same shape and values as `x[0:1]`.
> - `x[:, 0].clone()`: an explicit copy.
> - `x.T.reshape(6)`: no single stride fits.

> [!question] 3. Novel transfer  
> `expand` repeats a size-1 axis without duplicating data:
>
> 
>
```python
base = torch.tensor([[1, 2, 3]])   # shape (1, 3)
e = base.expand(2, 3)              # shape (2, 3)
```
>
> What must the stride of `e` be? After `e[0, 0] = 99`, what are `e` and `base`?

> [!check]- Answer & Why  
> The stride is **(0, 1)**. Both rows must read the same three slots, so moving down a row must jump 0.
>
> `e` becomes `[[99, 2, 3], [99, 2, 3]]` and `base` becomes `[[99, 2, 3]]`. One slot appears at two indices in `e` and also belongs to `base`. Use `e.clone()` first if you need six independent slots.

> [!question] 4. Build it  
> Without using `.stride()` inside your function, write `flat_position(offset, stride, index)` using a loop. Then write one `assert` that checks it against element `[1, 2]` of `x.T`, where `x = torch.arange(10, 22).reshape(3, 4)`.

> [!check]- Answer & Why
>
> 
>
```python
def flat_position(offset, stride, index):
    position = offset
    for s, i in zip(stride, index):   # zip pairs items up in order
        position += i * s
    return position

x = torch.arange(10, 22).reshape(3, 4)
pos = flat_position(0, (1, 4), (1, 2))   # x.T has stride (1, 4)
assert pos == 9
assert x.T[1, 2] == x.flatten()[pos]     # both are 19
```
>
> The loop is the position rule written as an accumulator. `x.flatten()` reads the buffer in slot order here only because `x` is contiguous, starts at offset 0 and uses the whole buffer.

> [!question] 5. Spiral link (ch00.it02)
>
> 
>
```python
class Window:
    def __init__(self, data, offset):
        self.data = data
        self.offset = offset
    def write(self, i, value):
        self.data[self.offset + i] = value

data = [10, 11, 12, 13]
a = Window(data, 0)
b = Window(data, 2)
b.write(0, 99)
```
>
> Is `a is b`? What is `a.data[2]`? Which tensor idea does this model?

> [!check]- Answer & Why  
> `a is b` is **False**, yet `a.data[2]` is **99**. These are two separate instances whose attributes refer to one list.
>
> That models a **view**: separate tensor objects with their own offset, shape and stride, over a shared buffer. So `is` cannot tell you whether two tensors share data.

---

### Retention Anchors

**Primitives**

- Tensor = reference to a buffer + shape + stride + offset.
- Position = offset + sum of (index × stride).
- View = same buffer. Copy = new buffer.
- In-place = writes into the existing buffer.

**Causal edges**

- Only the reading card needs to change → a view is possible.
- No set of strides fits the new shape → `reshape` copies and `view` raises an error.
- Shared buffer + in-place write → every tensor reading that slot sees the change.

**Refuted misconceptions**

- ~~Transpose equals reshape when shapes match.~~ Transpose swaps axes; reshape keeps reading order.
- ~~Slicing copies.~~ PyTorch basic slicing returns a view.
- ~~Non-contiguous means `reshape` must copy.~~ It depends on whether suitable strides exist.

**One habit:** before an in-place write, ask "who else reads this buffer?"
