---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Computation Graphs] Why can a multiply node `c = a * b` be evaluated and differentiated without knowing the rest of the formula?
A: Its value and local derivatives depend only on its own operation and direct input values.
Extra: This locality lets backpropagation build a large derivative from small, independent rules.

---

Q: [Ch02 / Local vs Global Derivative] With `y = 3 * x`, `L = y * y` and `x = 2`, what is $\partial L/\partial x$?
A: $36$: the upstream gradient $2y = 12$ times the local derivative $3$.
Extra: The local derivative $3$ describes only the step from `x` to `y`.

---

Q: [Ch02 / Dynamic Graphs] In `y = x * x if x > 0 else -x`, what does the graph record when `x = -2`?
A: Only the negation.
Extra: An untaken branch produces no values, so it adds no nodes and receives no gradient.

---

Q: [Ch02 / Forward Pass] Why must the forward pass keep intermediate values for the backward pass?
A: Many local derivatives are computed from them.
Extra: For `c = a * b`, $\partial c/\partial a = b$, so the backward rule needs the value of `b`.

---

Q: [Ch02 / Gradient Accumulation] With `c = a * b`, `L = c + a` and `b = 3`, what is $\partial L/\partial a$?
A: $4$: $3$ through `c`, plus $1$ through the direct arrow.
Extra: Separate paths from one value to the output add.

---

Q: [Ch02 / Repeated Input] For `y = x * x` with $x = 3$ and upstream gradient $g_y = 5$, what is added to $g_x$?
A: $30$: each of the two input slots adds $3 \times 5 = 15$.
Extra: A value used twice in one step has two incoming gradient contributions.

---

Q: [Ch02 / Traversal Order] Why must a node wait for all of its users before passing its gradient back?
A: Its gradient is incomplete until every use has added its contribution.
Extra: A partial total passed back early makes the upstream gradients wrong.

---

Q: [Ch02 / Output Seed] Why does backpropagation start by setting the output's gradient to $1$?
A: Because $\partial L/\partial L = 1$.
Extra: A seed of $0$ would make every gradient computed from it $0$.

---

Q: [Ch02 / Upstream vs Value] In a local backward rule, should the local derivative be multiplied by the output's value or the output's gradient?
A: The output's gradient.
Extra: The chain rule needs how the loss changes with the output, not how large the output is.

---

Q: [Ch02 / Reverse vs Forward Mode] Why does training a network with one scalar loss and millions of parameters favor reverse mode?
A: One backward pass yields the gradient of the loss for all parameters.
Extra: With one input and many outputs the advantage flips, so consider forward mode.

---

Q: [Ch02 / Scalar Engine] Why does each new node in a scalar autograd engine store a backward closure?
A: To remember its local rule and the nodes involved until the backward pass runs.
Extra: `data` is filled in going forward, while `grad` is filled in going backward.

---

Q: [Ch02 / Scalar Engine Bug] An engine uses `=` instead of `+=` in its backward rules. What gradient can it give `x` for `y = x + x`?
A: $1$ instead of $2$.
Extra: The second path overwrites the first contribution.

---

Q: [Ch02 / Closure Bug] What is wrong with `out._backward = _backward()`?
A: It runs the rule immediately and stores its return value instead of the function.
Extra: Use `out._backward = _backward`, so the rule runs only after the upstream gradient is ready.

---

Q: [Ch02 / Deep Graphs] A recursive topological sort raises `RecursionError` on a long chain. What change fixes the cause?
A: Traverse the graph with an explicit stack.
Extra: The graph can be valid even when it is deeper than Python's recursion limit.

---

Q: [Ch02 / Matrix Gradients] For `Y = X @ W` with upstream gradient `G`, what is the gradient for `W`?
A: `X.T @ G`
Extra: This formula assumes `X` is the left operand.

---

Q: [Ch02 / Matrix Gradients] For `Y = X @ W` with upstream gradient `G`, what is the gradient for `X`?
A: `G @ W.T`
Extra: With a scalar loss, the result must have the same shape as `X`.

---

Q: [Ch02 / Shape Checks] Why can a wrong matrix backward rule still pass a shape check?
A: A matching shape says nothing about the values inside.
Extra: Square matrices are especially deceptive because a missing transpose keeps the same shape.

---

Q: [Ch02 / Broadcasting] A bias of shape `(1, n)` is broadcast over `m` rows. How is its gradient recovered from `G` of shape `(m, n)`?
A: `G.sum(dim=0, keepdim=True)`
Extra: Each bias entry is used `m` times, and `keepdim=True` restores its original size-1 axis.

---

Q: [Ch02 / Vector-Jacobian Product] Why does backward compute a vector-Jacobian product without first building the Jacobian?
A: Only the product is needed, and the full Jacobian is usually far too large and unnecessary to store.
Extra: The "vector" is the upstream gradient, possibly arranged as a tensor.

---

Q: [Ch02 / Leaf Tensors] After `w = torch.ones(3, requires_grad=True) * 2` and a backward pass through `w`, why is `w.grad` equal to `None`?
A: `w` is the result of a tracked operation, so it is not a leaf.
Extra: Call `w.retain_grad()` before backward if you need a non-leaf gradient.

---

Q: [Ch02 / Gradient Reset] A training loop runs a fresh forward and `backward()` each step but never clears gradients. What does `.grad` hold?
A: The sum of the gradients from all steps so far.
Extra: `backward()` adds into leaf `.grad`, so clear it between steps unless accumulation is intended.

---

Q: [Ch02 / no_grad vs detach] How does `detach()` differ in scope from `no_grad()`?
A: `detach()` cuts history for one returned tensor, while `no_grad()` stops recording for operations inside a block.
Extra: A detached tensor still shares storage with the original, so it is not a copy.

---

Q: [Ch02 / Saved Values] Why does a second `backward()` through `y = x * x` raise by default?
A: The first call released the saved values that the backward rule needs.
Extra: `retain_graph=True` on the first call keeps them, and the second pass then adds into `.grad`.

---

Q: [Ch02 / In-place Edits] With `x` requiring gradients, why does backward fail after `y = x.exp(); y.add_(1)`?
A: The backward rule for `exp` needs its saved output, which was changed in place.
Extra: Not every in-place edit raises; it depends on what backward needs.

---

Q: [Ch02 / Silent Gradient Errors] Why can editing a saved tensor through `.data` be more dangerous than an ordinary in-place edit?
A: It can bypass the edit-counter check and produce wrong gradients without an error.
Extra: Edits through a NumPy view carry the same risk.

---

Q: [Ch02 / Central Difference] When is a small gap between autograd and a finite-difference estimate not evidence of a bug?
A: When it is within the expected numerical error of the approximation.
Extra: Finite differences include both truncation error from $h$ and floating-point rounding error.

---

Q: [Ch02 / Step Size] Why can making $h$ extremely small worsen a gradient check?
A: $f(x+h)$ and $f(x-h)$ become so close that rounding error dominates their difference.
Extra: A common starting setup is `float64` with $h = 10^{-6}$.

---

Q: [Ch02 / Kinks] For ReLU at $x = 0$, why does a central difference disagree with PyTorch's gradient of $0$?
A: It averages the two sides of the kink and returns $0.5$.
Extra: Test away from kinks before blaming the backward formula.

---

Q: [Ch02 / Custom Backward] Why should a gradient check use uneven upstream values instead of only ones?
A: Ones can hide a backward rule that forgets to multiply by the upstream gradient.
Extra: For squaring, returning `2 * x` looks right only when the upstream gradient is $1$.

---

Q: [Ch02 / Check Coverage] A custom function with two branches passes a gradient check on positive inputs. What remains untested?
A: The backward rule on the other branch.
Extra: A passing check is evidence only for the points and paths it exercised.

---

Q: [Ch02 / Loss vs Correctness] Why does a falling loss not prove that a custom gradient is correct?
A: A wrong gradient can still point in a direction that lowers the loss.
Extra: Check the backward rule numerically before training with it.

---

Q: [Ch02 / Numeric vs Autograd] Why is central differencing practical for spot checks but not for training large networks?
A: It needs two forward evaluations for every parameter entry.
Extra: Reverse mode gets all parameter gradients of a scalar loss in one backward pass.
