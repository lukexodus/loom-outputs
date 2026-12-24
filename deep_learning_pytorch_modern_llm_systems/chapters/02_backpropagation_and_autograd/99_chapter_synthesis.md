## Chapter 2 Synthesis: Backpropagation and Autograd

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Forward pass runs operations"] -->|records only what executes| B["Computation graph"]
    A -->|produces values| C["Local rule: upstream x local slope"]
    B -->|determines| D["Reverse topological order"]
    C --> E["Reverse-mode accumulation: add every contribution"]
    D --> E
    E -->|automated for scalars| F["Your engine: data, grad, _backward"]
    E -->|extended to arrays| G["Matrix rules: grad shape equals variable shape"]
    F -->|same idea at scale| H["PyTorch Autograd: backward adds into leaf .grad"]
    G --> H
    I["Custom backward"] -->|supplies one local rule| H
    J["Central difference"] -->|independently tests| I
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** local derivative **B:** $\partial L/\partial v$ | Describing one operation | Describing the effect of $v$ on the loss through every path | You stop after one link of the chain |
| **A:** reverse mode **B:** forward mode | One loss, many parameters | One input, many outputs | Far more passes than needed |
| **A:** adding within one backward pass **B:** adding across `backward()` calls | A value has several uses (always add) | You want to combine batches on purpose (otherwise reset) | `=` loses paths; a missing reset mixes in old gradients |
| **A:** `X @ W` rule **B:** `X * W` rule | Matrix product: `G @ W.T`, `X.T @ G` | Elementwise: `G * W`, `G * X`, then undo any broadcasting | Wrong numbers, sometimes with the right shape |
| **A:** `no_grad()` **B:** `detach()` | A whole block should not be recorded | One tensor should carry no history | Gradients go missing, or unwanted history is kept |
| **A:** leaf **B:** non-leaf | You expect `.grad` after backward | You need `retain_grad()` to inspect it | You read `None` and think backward failed |
| **A:** analytic backward **B:** central difference | Training | Testing a few chosen points | Very slow training, or an untested formula |

### Interleaved Practice Set

> [!question] 1. The ledger meets PyTorch
>
> 
>
```python
x = torch.tensor(2.0, requires_grad=True)
w = torch.tensor(3.0, requires_grad=True)
for _ in range(2):
    a = w * x
    b = a + x
    L = b * b
    L.backward()
```
>
> Give `x.grad` and `w.grad` after the first and second iterations. What is `a.grad`? Why does the second `backward()` not raise?

> [!check]- Answer & Why  
> Forward: $a=6$, $b=8$, $L=64$.
>
> - $b$ feeds both inputs of the multiplication, so $g_b = 8 + 8 = 16$.
> - $g_a = 16$.
> - $x$ has two uses: $16$ (into $b$) $+\ 16 \times 3$ (into $a$) $= 64$.
> - $g_w = 16 \times 2 = 32$.
>
| After iteration | `x.grad` | `w.grad` |
| --- | --- | --- |
| 1 | 64 | 32 |
| 2 | 128 | 64 |
>
> The second row doubles because backward accumulates gradients in the leaves. It does not raise because each iteration builds a **new** graph. `a.grad` is `None`: only leaf tensors have `.grad` filled in by default (PyTorch may also warn when you read it). [docs.pytorch.org](https://docs.pytorch.org/docs/main/generated/torch.Tensor.backward.html)[pytorch](https://pytorch.org/docs/1.0.1/autograd.html)

> [!question] 2. The bug that passes its test  
> Your engine has this multiplication rule:
>
> 
>
```python
def __mul__(self, other):
    out = Value(self.data * other.data, (self, other))
    def _backward():
        self.grad = other.data * out.grad
        other.grad = self.data * out.grad
    out._backward = _backward
    return out
```
>
> The test `y = a * b` passes. What does `y = x * x` report at $x=3$? Why did the test miss the bug?

> [!check]- Answer & Why  
> It reports **3**; the correct value is **6**. Here `self` and `other` are the same object, so the second assignment overwrites the first.
>
> The test `a * b` uses each value once, so there was nothing to overwrite. Fix both lines with `+=`.
>
> A good test reuses a value, both inside one operation (`x * x`) and across two (`x*z + x*w`).

> [!question] 3. Shapes, then numbers
>
> 
>
```python
X = torch.tensor([[1., 2.], [3., 4.], [5., 6.]], requires_grad=True)
W = torch.tensor([[2.], [-1.]], requires_grad=True)
b = torch.tensor([1.], requires_grad=True)
Y = X @ W + b
L = 0.5 * (Y ** 2).sum()
L.backward()
```
>
> Find `W.grad`, `X.grad` and `b.grad`. State each shape before computing.

> [!check]- Answer & Why  
> Shapes match the variables: `W.grad` is (2, 1), `X.grad` is (3, 2), `b.grad` is (1,).
>
> $Y = [1, 3, 5]^T$. Since $L = \tfrac12\sum Y^2$, the upstream gradient is $G = Y$.
>
> - `W.grad = X.T @ G` $= [35, 44]^T$
> - `X.grad = G @ W.T` $= \begin{bmatrix}2&-1\quad 6&-3\quad 10&-5\end{bmatrix}$
> - `b.grad = G.sum(dim=0)` $= [9]$
>
> `b` was broadcast from (1,) to (3, 1). The leading axis was **added** by broadcasting, so you sum it away without `keepdim`. Using `keepdim=True` here would give shape (1, 1).
>
> One-element check: `X[1,0]` affects only `Y[1]`, with slope 2. The upstream value there is 3, so the gradient is 6.

> [!question] 4. A green check you should not trust
>
> 
>
```python
class Leaky(torch.autograd.Function):
    @staticmethod
    def forward(ctx, x):
        ctx.save_for_backward(x)
        return torch.where(x > 0, x, 0.1 * x)

    @staticmethod
    def backward(ctx, upstream):
        (x,) = ctx.saved_tensors
        return upstream * (x > 0).to(x.dtype)
```
>
> A `float64` check at `x = [2, 5]` passes. (a) Why? (b) Compare analytic and central-difference gradients at `x = [2, -3]` with upstream `[1, 4]`. (c) Why not use $x=0$ as the test point?

> [!check]- Answer & Why  
> **(a)** Both inputs take the positive branch, where the rule happens to be correct.
>
> **(b)** The buggy backward gives `[1, 0]`. The central difference gives `[1, 0.4]`, because $4 \times 0.1 = 0.4$. The fix is:
>
> 
>
```python
return torch.where(x > 0, upstream, 0.1 * upstream)
```
>
> The shape was right all along, and a loss could still fall while negative inputs received no gradient.
>
> **(c)** At the kink, the central difference is $(h - (-0.1h))/2h = 0.55$. That matches neither side's slope, so it cannot tell you which rule is right.

### Novel Transfer Challenge

> [!question] The tied-weight mini-model  
> Some language models reuse one set of weights in two places. Here is a one-number version: $w$ encodes, then the **same** $w$ decodes. You want one gradient step on the **mean** loss of two micro-batches.
>
> 
>
```python
w = torch.tensor(2.0, dtype=torch.float64, requires_grad=True)
for x, t in [(1.0, 3.0), (2.0, 6.0)]:
    z = w * x
    y = w * z
    loss = 0.5 * (y - t) ** 2
    loss.backward()
w -= 0.1 * w.grad
```
>
> 1. By hand, find the correct gradient of the mean loss. Split it by the two uses of `w`.
> 2. What is in `w.grad` after the loop, and what happens on the last line?
> 3. A teammate writes `w = w - 0.1 * w.grad` instead. What goes wrong?
> 4. Write the corrected step.

> [!check]- Answer & Why  
> **1.** Let $r = y - t$. The decoder use contributes $r \cdot z$, and the encoder use contributes $r \cdot w \cdot x$.
>
| Batch | $z$, $y$, $r$ | Decoder | Encoder | Total |
| --- | --- | --- | --- | --- |
| 1 | 2, 4, 1 | 2 | 2 | 4 |
| 2 | 4, 8, 2 | 8 | 8 | 16 |
>
> The mean is $(4+16)/2 = \mathbf{10}$. Tying needs no special rule: two uses, two contributions, added.
>
> **2.** `w.grad` is **20**, the sum of the two gradients, because nothing divided by 2. The last line then raises a `RuntimeError`, since PyTorch doesn't allow in-place operations on leaf variables that have `requires_grad=True`.  
> [discuss.pytorch.org](https://discuss.pytorch.org/t/leaf-variable-was-used-in-an-inplace-operation/308/2?u=elqadasi)  
> **3.** The name `w` now points to a new **non-leaf** tensor with no `.grad`. A later backward would send gradients to the old leaf, and `w.grad` would be `None` at the next update.
>
> There is a second trap. With the gradient of 20, this step lands on $w = 2 - 2 = 0$. In this tied model the gradient at $w=0$ is exactly zero, so training would stay stuck there.
>
> **4.**
>
> 
>
```python
batches = [(1.0, 3.0), (2.0, 6.0)]
w.grad = None
for x, t in batches:
    y = w * (w * x)
    loss = 0.5 * (y - t) ** 2
    (loss / len(batches)).backward()
with torch.no_grad():
    w -= 0.1 * w.grad
```
>
> Starting from $w=2$, `w.grad` is 10 and the new $w$ is 1.0.

> **Verification status**
>
> - **Checked:** the key gradient values in the practice and transfer problems, using central differences in plain Python.
> - **Not executed:** the PyTorch snippets, because PyTorch isn't installed in my environment.
> - **Sourced:** the custom `backward` contract is that it returns one gradient per forward input. For your own checks, `gradcheck` defaults to `eps=1e-06, atol=1e-05, rtol=0.001`, and those defaults assume double precision.
> - **Source strength:** the leaf in-place quote comes from the PyTorch forum, and the leaf `.grad` citation is from older (1.0.1) documentation. [docs.pytorch.org +2](https://docs.pytorch.org/docs/2.0/_sources/notes/extending.rst.txt)
