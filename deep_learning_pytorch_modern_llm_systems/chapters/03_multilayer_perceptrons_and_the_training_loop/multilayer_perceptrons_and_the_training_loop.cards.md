---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Linear Layers] Why does inserting ReLU between two affine layers stop them from collapsing into one?
A: ReLU is not affine, so the matrix products on either side of it can no longer be regrouped into a single $xW + b$.
Extra: The bend lets the hidden layer rearrange points so that a final affine layer may separate them.

---

Q: [Ch3 / Linear Layers] What single weight and bias reproduce $(xW_1 + b_1)W_2 + b_2$?
A: $W = W_1W_2$ and $b = b_1W_2 + b_2$.
Extra: Depth without a nonlinearity adds parameters but no new input-output functions.

---

Q: [Ch3 / ReLU] A first-layer ReLU unit is off for every training example. Under plain SGD, what happens to its incoming weights?
A: They stay unchanged, because the ReLU passes zero gradient back to them.
Extra: A unit that is off for only some examples still learns from the examples that activate it.

---

Q: [Ch3 / Representation vs Training] An MLP with suitable weights for a task is known to exist. Why can training still fail?
A: Existence does not guarantee that the optimizer will reach those weights.
Extra: Representability is a property of the architecture, while reachability also depends on initialization, data and optimization.

---

Q: [Ch3 / Softmax] Adding 100 to every logit versus doubling every logit: which changes the softmax probabilities?
A: Doubling changes them (unless all logits are equal). Adding 100 does not.
Extra: A shared shift cancels as a common factor, while scaling widens the logit differences and sharpens the distribution.

---

Q: [Ch3 / Numerical Stability] Why subtract the maximum logit before exponentiating in log-sum-exp?
A: It makes the largest exponent 0, which prevents overflow.
Extra: Adding $m$ back outside the logarithm keeps the result mathematically unchanged.

---

Q: [Ch3 / Cross-Entropy] Why is the loss over independent examples written as a sum of $-\ln p_c$ rather than a product of probabilities?
A: Independent likelihoods multiply, and the logarithm turns that product into a sum.
Extra: A sum also averages naturally over batches and avoids underflow from multiplying many small numbers.

---

Q: [Ch3 / CrossEntropyLoss] A 10-class model applies softmax and then `nn.CrossEntropyLoss`. Why can its loss never fall below about 1.46?
A: Softmax is applied twice. The loss sees inputs confined to $[0,1]$, so the true-class probability can be at most $e/(e+9) \approx 0.23$.
Extra: `nn.CrossEntropyLoss` expects raw logits, and passing probabilities raises no error.

---

Q: [Ch3 / Softmax Boundary] An image can be tagged both "beach" and "sunset". Why is a single softmax over the tags the wrong output?
A: Softmax assumes exactly one listed class is true, so the tags compete for a total probability of 1.
Extra: For independent yes/no labels, use one sigmoid per label, typically through `nn.BCEWithLogitsLoss`.

---

Q: [Ch3 / Probabilities] A classifier outputs 0.99. What evidence would justify reading this as 99% reliable?
A: Held-out data showing that predictions at about 0.99 confidence are correct about 99% of the time.
Extra: Softmax guarantees values that sum to 1, not that they are calibrated.

---

Q: [Ch3 / Backprop] With mean cross-entropy over $N$ examples and one-hot targets $Y$, what is the gradient with respect to the logits?
A: $(P - Y)/N$
Extra: With sum reduction there is no division by $N$.

---

Q: [Ch3 / Backprop] You replace cross-entropy with another loss but keep `(P - Y) / N` as the top gradient. Why might a shape check miss the bug?
A: The old gradient still has the shape of the logits, but its values belong to the wrong loss.
Extra: Derive the top gradient from the new loss and compare values, for example against autograd.

---

Q: [Ch3 / Backprop] For $Z = XW + b$ with incoming gradient `dZ`, what is `dW`?
A: `X.T @ dZ`
Extra: The result has shape `(d_in, d_out)`, matching `W`.

---

Q: [Ch3 / Backprop] For $Z = XW + b$, what gradient do you pass back to the previous layer from `dZ`?
A: `dZ @ W.T`
Extra: The result has shape `(N, d_in)`, matching $X$.

---

Q: [Ch3 / Backprop] Why is the bias gradient `dZ.sum(0)` and not `dZ.mean(0)` when `dZ` comes from a mean loss?
A: The bias is shared by all rows, so their gradient contributions add.
Extra: `dZ` already includes the $1/N$, so taking a mean would divide by $N$ a second time.

---

Q: [Ch3 / Backprop] In a manual backward pass, how is the gradient carried through `H = relu(Z)`?
A: `dZ = dH * (Z > 0)`
Extra: The mask comes from the ReLU's input saved in the forward pass, and it blocks gradient through inactive entries.

---

Q: [Ch3 / Gradient Checks] For softmax with one-hot cross-entropy, what should each row of the logit gradient sum to?
A: 0
Extra: Each row of $P$ and of $Y$ sums to 1, so their difference cancels.

---

Q: [Ch3 / Debugging] Compared with autograd on a mean loss, every manual gradient is exactly $N$ times too large. What is the likely bug?
A: The top gradient is missing its division by $N$.
Extra: An error at the top of the backward pass propagates to every gradient computed from it.

---

Q: [Ch3 / Training Loop] What is the difference between the jobs of `backward()` and `step()`?
A: `backward()` computes gradients and adds them into `.grad`. `step()` uses `.grad` to change the weights.
Extra: Calling `backward()` alone never updates a weight.

---

Q: [Ch3 / Training Loop] Weights never change, and the loop runs `backward()`, then `zero_grad()`, then `step()`. Why?
A: The gradient is cleared before the optimizer can use it.
Extra: Zero before `backward()` (or after `step()`), never between `backward()` and `step()`.

---

Q: [Ch3 / Mini-Batch SGD] Batch loss rises on one step during otherwise healthy training. Why is that not enough to diagnose a bug?
A: Each batch gradient is a noisy estimate, and each batch loss is measured on different examples.
Extra: Judge progress by comparing the loss on the same fixed set of examples.

---

Q: [Ch3 / Mini-Batch SGD] With $N = 1000$ and $B = 64$, how many updates does one epoch make if the short batch is kept?
A: 16
Extra: This is $\lceil 1000/64 \rceil$; skipping the final batch of 40 gives 15.

---

Q: [Ch3 / Gradient Accumulation] A 96-example batch is split into chunks of 64 and 32, each using mean loss. How should the two losses be scaled before `backward()`?
A: By $2/3$ and $1/3$, then call `step()` once.
Extra: Weighting by chunk size recovers the full-batch mean for models whose per-example outputs do not depend on the rest of the batch.

---

Q: [Ch3 / nn.Module] Layers are stored in a plain Python list on `self`. Why does the optimizer built from `model.parameters()` never update them?
A: A plain list does not register its modules, so their parameters are not returned.
Extra: Use `nn.ModuleList` when a model needs a list of layers.

---

Q: [Ch3 / Optimizer] A layer is added to the model after the optimizer is created. It receives gradients, so why does it not update?
A: Its parameters are not in the optimizer's list.
Extra: The optimizer takes its parameter list at creation, so define all layers first.

---

Q: [Ch3 / Model Audit] A registered layer's parameters still have `.grad is None` after the first backward pass. What should you suspect?
A: The layer did not contribute to the loss.
Extra: Registration makes a parameter visible to the optimizer, while use in the loss gives it a gradient (assuming it is not frozen).

---

Q: [Ch3 / Model Audit] How many parameters should an MLP with layers 784 → 128 → 10, including biases, have?
A: 101,770
Extra: $(784 \cdot 128 + 128) + (128 \cdot 10 + 10)$; a mismatch suggests a missing, extra or wrongly sized parameter.

---

Q: [Ch3 / Data Loading] `Dataset` versus `DataLoader`: which one turns individual examples into a batch?
A: `DataLoader`, which groups and collates what `Dataset` returns one at a time.
Extra: If example shapes differ, default collation fails and you need a `collate_fn`, for example one that pads.

---

Q: [Ch3 / Validation] Two validation batches have sizes 64 and 16 with mean losses 0.5 and 1.0. What is the dataset mean loss?
A: 0.6
Extra: Weight by batch size, $(64 \cdot 0.5 + 16 \cdot 1.0)/80$; a plain average of batch means gives 0.75.

---

Q: [Ch3 / Validation] `torch.no_grad()` versus `model.eval()`: which one changes how dropout and batch normalization behave?
A: `model.eval()`
Extra: `no_grad()` only stops gradient tracking, so models with those layers need both during validation.
