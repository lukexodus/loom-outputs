## PyTorch Autograd

### Advance Organizer

**Where you are:** Chapter 2, unit 5 of the backpropagation sequence. You have built backpropagation for single numbers and derived gradients for matrix operations. Now you use PyTorch's built-in version, called **autograd** (automatic gradient computation).

**Three refreshers:**

- **Scalar engine:** each node stores `data`, `grad` and a closure, and `backward()` visits nodes in reverse topological order, adding gradients with `+=`.
- **Matrix gradients:** the gradient of one final number with respect to a variable has that variable's shape.
- **Views:** a view is a second tensor object that reads the same **storage** (the block of memory holding the numbers).

**Problem solved:** PyTorch does the backward bookkeeping for you. To use it safely, you need four rules:

1. Which tensors receive a `.grad`.
2. What a second `backward()` does to that `.grad`.
3. How to stop PyTorch from tracking a calculation.
4. What is thrown away after `backward()`.

A **tensor** is PyTorch's array of numbers, and a single number is a tensor too. The **forward pass** means running the calculation. The **backward pass** means computing the gradients. All outputs below were run on PyTorch 2.16.0 on a CPU.

> [!question] Entry Prediction  
> `requires_grad=True` asks PyTorch to compute a gradient for `x`.
>
> 
>
```python
import torch
x = torch.tensor(3.0, requires_grad=True)
y1 = x * x
y1.backward()
print(x.grad)   # prints tensor(6.)
y2 = x * x
y2.backward()
print(x.grad)   # what prints here?
```
>
> Choose one and say why: **(A)** `tensor(6.)`, **(B)** `tensor(12.)`, **(C)** an error.

> [!check]- Answer & Why  
> **(B) `tensor(12.)`.** Each `backward()` computes $2x = 6$ and **adds** it to whatever `x.grad` already holds, so $6 + 6 = 12$. There is no error because `y2 = x * x` recorded a new calculation.

---

### Concrete-to-Abstract Model

#### A grounded case

You have a one-number model: prediction $= w \cdot x$. The input is $x = 2$, the target is $t = 5$, and the current parameter is $w = 3$. The loss is the squared error.

```python
w = torch.tensor(3.0, requires_grad=True)  # parameter: we want its gradient
x = torch.tensor(2.0)                      # data
t = torch.tensor(5.0)                      # data

p = w * x      # 6
e = p - t      # 1
L = e * e      # 1
L.backward()
print(w.grad)  # tensor(4.)
print(x.grad)  # None
```

While the forward lines run, PyTorch records a computation graph. Each computed tensor gets a `grad_fn`: a record of the operation that made it and how to send gradients backward. It plays the role of the closure in your scalar engine. For example, `L.grad_fn` is named `MulBackward0`.

#### Structure

Solid arrows are the forward pass. Dotted arrows are the backward pass, labelled with the gradient of $L$ that arrives at the node they point to.

```mermaid
flowchart LR
    w["w = 3<br/>LEAF, requires_grad<br/>.grad receives 4"] --> p["p = w*x = 6"]
    x["x = 2<br/>leaf, not tracked"] --> p
    p --> e["e = p - t = 1"]
    t["t = 5<br/>leaf, not tracked"] --> e
    e --> L["L = e*e = 1"]
    L -. "2" .-> e
    e -. "2" .-> p
    p -. "4" .-> w
```

#### Rule 1: only tracked leaves keep a gradient

A **leaf tensor** is one that was not produced by a tracked operation, typically one you created directly. A **leaf with `requires_grad=True`** is where `backward()` stores a result in `.grad`.

| Tensor | Leaf? | `requires_grad` | `.grad` after `backward()` |
| --- | --- | --- | --- |
| `w` | yes | `True` | `tensor(4.)` |
| `x`, `t` | yes | `False` | `None` |
| `p`, `e`, `L` | no | `True` | not kept (reading it gives `None` and a warning) |

The gradient still *passes through* `p` and `e`. PyTorch just does not save it on them.

Two boundaries:

- **A converted copy is not a leaf.** In `h = torch.tensor(3.0, requires_grad=True).double()`, the conversion `.double()` (to 64-bit floating point) is a tracked operation, so `h.grad` stays `None`.
- **Integer tensors cannot require gradients.** `torch.tensor(3, requires_grad=True)` raises `RuntimeError: Only Tensors of floating point and complex dtype can require gradients`. A derivative needs arbitrarily small changes, and integers jump in steps of 1.

#### Rule 4: the graph is freed after `backward()`

To compute gradients, some operations **save** forward values, such as `e` in `e * e`. After `backward()` finishes, PyTorch releases those saved values to reclaim memory.

```python
w = torch.tensor(3.0, requires_grad=True)
L = (w * 2.0 - 5.0) ** 2
L.backward()
L.backward()   # RuntimeError: Trying to backward through the graph a second time ...
```

The tensor `L` and its value still exist. What is gone is the saved information needed to walk backward again. You have two ways forward:

| Situation | What to do |
| --- | --- |
| New input or updated parameter | Run the forward lines again, which builds a new graph |
| You really need two backward passes over one graph | Call `L.backward(retain_graph=True)` the first time |

**Boundary:** the error appears only if backward needs something that was released. For `L = w + w`, addition saves no values, so a second call happens to succeed. Do not rely on this.

**Link to your engine:** PyTorch holds in-between gradients in temporary space during each backward pass. So two passes over one retained graph give exactly double the leaf gradient. An engine that leaves `.grad` on every in-between node, without resetting it, would pass the old values backward again and give more than double.

#### The invariant

> **Forward records. Backward walks the record, adds into the `.grad` of tracked leaves, then releases the saved values.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: two losses, one parameter

**Goal:** collect gradients from two data points, update `w` once, then reset.

```python
w = torch.tensor(3.0, requires_grad=True)

L1 = (w * 2.0 - 5.0) ** 2   # data point 1: x=2, t=5
L1.backward()
print(L1.item(), w.grad)    # 1.0 tensor(4.)

L2 = (w * 1.0 - 7.0) ** 2   # data point 2: x=1, t=7
L2.backward()
print(L2.item(), w.grad)    # 16.0 tensor(-4.)

with torch.no_grad():       # stop recording inside this indented block
    w -= 0.1 * w.grad       # gradient-descent update, learning rate 0.1
print(w)                    # tensor(3.4000, requires_grad=True)
print(w.grad)               # tensor(-4.)   still there

w.grad = None               # reset before collecting new gradients
```

`.item()` extracts a plain Python number from a one-number tensor.

| Step | Calculation | `w.grad` afterwards | Why |
| --- | --- | --- | --- |
| Create `w` | none | `None` | No backward pass yet |
| `L1.backward()` | $2(6-5)(2) = 4$ | $4$ | `None` is filled with the first result |
| `L2.backward()` | $2(3-7)(1) = -8$ | $4 + (-8) = -4$ | **Added**, not replaced |
| Update | $3 - 0.1(-4) = 3.4$ | $-4$ | Updating `w` does not clear `.grad` |
| `w.grad = None` | none | `None` | You reset it yourself |

**Why add?** The result $-4$ is the gradient of $L_1 + L_2$. This is your "sum over multiple paths" rule, applied across separate `backward()` calls.

**Misconception 1: "`backward()` overwrites `.grad`."** It does not. If it did, the second print would show `-8`. It shows `-4`. Forgetting to reset raises no error, so your updates are silently wrong.

#### Why the update needs `no_grad`

`torch.no_grad()` is a `with` block: its setting applies only to the indented lines. Operations inside are not recorded, and their new results have `requires_grad=False`.

| Attempted update | What happens |
| --- | --- |
| `w -= 0.1 * w.grad` outside the block | `RuntimeError`: a leaf that requires grad is being used in an in-place operation |
| `w = w - 0.1 * w.grad` outside the block | No error, but the name `w` now points to a **non-leaf**, so later backward passes will not fill `w.grad` |
| `w -= 0.1 * w.grad` inside the block | `w` changes, stays a leaf and still requires grad |

An **in-place** operation overwrites a tensor's existing storage, as `-=` does here.

#### `detach`: treat a value as a constant

`a.detach()` returns a new tensor object with no `grad_fn` and `requires_grad=False`. Gradients cannot travel back through it.

```python
x = torch.tensor(3.0, requires_grad=True)
y = x * x.detach()
y.backward()
print(x.grad)   # tensor(3.)   not 6
```

```mermaid
flowchart LR
    x["x = 3 (leaf)"] -->|tracked| y["y = 9"]
    x -->|".detach()"| c["constant 3"]
    c --> y
    y -. "gradient 3" .-> x
    y -. "stops here" .-x c
```

In the forward pass, both factors equal 3. In the backward pass, only the tracked factor sends a gradient. Its local derivative is the *other* factor, 3. The detached path contributes nothing, which is what "detach cuts the graph" means.

#### Misconception 2: "`detach()` copies the data"

It does not. It creates a **view**: a new tensor object on the same storage.

```python
a = torch.tensor([1.0, 2.0], requires_grad=True)
d = a.detach()
d[0] = 100.0
print(a)        # tensor([100.,   2.], requires_grad=True)   a changed!

a = torch.tensor([1.0, 2.0], requires_grad=True)
c = a.detach().clone()   # clone() allocates new storage
c[0] = 100.0
print(a)        # tensor([1., 2.], requires_grad=True)       a is safe
```

Use `detach()` to stop gradient tracking. Add `.clone()` when you also need independent numbers.

#### Why some in-place edits raise

PyTorch keeps an **edit counter** on tensor data. When an operation saves a tensor for backward, it notes the count. If the count has changed when backward reads it, the saved number has been overwritten, so PyTorch raises an error instead of using it.

```python
x = torch.tensor(0.0, requires_grad=True)
y = x.exp()     # derivative of exp(x) is exp(x), so y is SAVED
y += 1          # overwrites the saved value
y.backward()    # RuntimeError: ... modified by an inplace operation
```

Compare:

| Code after creating `x` | Result | Cause |
| --- | --- | --- |
| `y = x.exp(); y += 1` | backward raises | backward needs the old `y` |
| `y = x.exp(); y = y + 1` | works | new tensor, so the old value survives |
| `y = x * 2; y += 1` | works | the derivative is the constant 2, so the old `y` is not needed |
| `y = x.exp(); y.detach().add_(1)` | backward raises | the view shares both storage and edit counter |

(`add_(1)` adds 1 in place. A trailing underscore marks an in-place method in PyTorch.)

**Boundary: this guard can be bypassed.** Editing through `y.data` or `y.detach().numpy()` (a NumPy array on the same memory) does not advance the counter that backward checks. In the `exp` example at $x = 0$, adding 1 this way gives `x.grad = 2` with no error. The correct value is $1$.

#### Faded practice

> [!question] Fill in the missing steps
>
> 
>
```python
w = torch.tensor(2.0, requires_grad=True)

a = w * 3
L1 = a * a
L1.backward()

b = w * 3
L2 = b * b.detach()
L2.backward()
```
>
> **Step 1 (done for you):** $a = 6$, both factors are tracked, so $\partial L_1/\partial w = 2a \cdot 3 = 36$. Now `w.grad` is $36$.
>
> **Step 2:** what does `L2.backward()` contribute on its own? ____
>
> **Step 3:** what is `w.grad` at the end? ____

> [!check]- Answer & Why  
> **Step 2: 18.** Only the tracked `b` sends a gradient. The detached factor acts as the constant 6, so the contribution is $6 \cdot 3 = 18$.
>
> **Step 3: 54.** `.grad` adds: $36 + 18 = 54$.
>
> Note that $L_1$ and $L_2$ both equal 36 in the forward pass. `detach` left the value alone and changed only the gradient.

---

### Exit Check (Production & Transfer)

Answer without running code or looking back.

> [!question] 1. Explain the causes  
> In your own words:
>
> - (a) Why does `detach()` change a gradient but not the forward value?
> - (b) Why can `y += 1` break `backward()` after `y = x.exp()`, but not after `y = x * 2`?
> - (c) Why does a second `backward()` on `L = (w * 2.0 - 5.0) ** 2` raise?

> [!check]- Answer & Why
>
> - **(a)** The detached tensor reads the same numbers, so the forward arithmetic is identical. It has no link back to the operation that made them, so no gradient travels along that path.
> - **(b)** The backward rule for `exp` reuses its output `y`, and overwriting `y` destroys a number that is needed. The backward rule for multiplying by 2 needs only the constant 2.
> - **(c)** The first call released the values saved during the forward pass. The second call needs them to apply the local derivative.

> [!question] 2. Transfer: predict a new program
>
> 
>
```python
w = torch.tensor([1.0, 2.0], requires_grad=True)
x = torch.tensor([3.0, 4.0])

s1 = (w * x).sum()
s1.backward()

v = w.detach()
v[0] = 10.0

s2 = (w * w).sum()
s2.backward()
print(s2, w, w.grad)
```
>
> What are the values of `s2`, `w` and `w.grad`?

> [!check]- Answer & Why  
> **`s2` is 104, `w` is `[10., 2.]` and `w.grad` is `[23., 8.]`.**
>
> - The first backward stores `x`, which is `[3, 4]`.
> - `v` shares storage with `w`, so `v[0] = 10` also changes `w` to `[10, 2]`.
> - $s_2 = 10^2 + 2^2 = 104$.
> - The second backward computes $2w = [20, 4]$.
> - Adding gives $[3, 4] + [20, 4] = [23, 8]$.
>
> The edit raises no error: the first backward had already finished, and the second graph was built after the edit.

> [!question] 3. Transfer: repair a bug  
> A classmate writes this to fit `w`. The first update works. In round two, the line that reads `w.grad` crashes because it is `None`.
>
> 
>
```python
w = torch.tensor(3.0, requires_grad=True)
for step in range(2):
    L = (w * 2.0 - 5.0) ** 2
    L.backward()
    w = w - 0.1 * w.grad
```
>
> Explain the cause and write the corrected loop.

> [!check]- Answer & Why  
> **Cause:** `w - 0.1 * w.grad` is a tracked operation that creates a new tensor, and the name `w` is moved to it. That tensor is not a leaf, so the next backward pass does not fill its `.grad`.
>
> **Fix:**
>
> 
>
```python
for step in range(2):
    L = (w * 2.0 - 5.0) ** 2
    L.backward()
    with torch.no_grad():
        w -= 0.1 * w.grad
    w.grad = None
```
>
> The in-place update keeps the same leaf. `no_grad` permits it and keeps it out of the graph. The reset matters too: without it, round two would use the sum of both rounds' gradients.

**Exit gate:** you pass when you get all three, including the reasons, without running the code.

---

### Retention Anchors

**Core primitives**

| Primitive | Meaning |
| --- | --- |
| Tracked leaf | A tensor with `requires_grad=True` that no tracked operation produced. It keeps `.grad`. |
| `backward()` | Walks the graph in reverse and **adds** into leaf `.grad` |
| `no_grad()` | Records nothing inside the block |
| `detach()` | Same storage, no gradient history |

**Causal edges**

- Tracked operation → graph is recorded → `backward()` can send gradients to leaves.
- Second `backward()` without reset → contributions add.
- `backward()` finishes → saved values are released → going through them again raises.
- In-place edit of a saved value → edit counter changes → `backward()` raises.

**Boundary conditions**

- Only floating-point and complex tensors can require gradients.
- Non-leaf tensors do not keep `.grad` by default.
- Not every in-place edit raises: it depends on what backward needs.
- `.data` and NumPy edits can bypass the check and give wrong gradients silently.

**Next unit:** how to check that a gradient is correct, and how to write your own backward rule.
