---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Signal propagation] Why can a per-layer RMS factor only slightly below 1 ruin a deep network?
A: The factors multiply across layers, so the signal shrinks geometrically with depth.
Extra: The same compounding makes factors above 1 explode.

---

Q: [Ch04 / ReLU initialization] A deep fully connected ReLU net uses weight variance $\sigma^2 = 1/n_{in}$. About how much does forward RMS change over 20 layers?
A: It falls to about $1/1000$ of its starting size, since $(\sqrt{1/2})^{20} = 2^{-10}$.
Extra: This assumes zero biases and the usual random-weight approximation. He variance $2/n_{in}$ gives a factor near 1.

---

Q: [Ch04 / Xavier vs He] With $n_{in} = n_{out}$, why does He initialization preserve forward RMS through ReLU layers better than Xavier?
A: He doubles Xavier's variance, which compensates for ReLU zeroing part of the signal.
Extra: Xavier gives $\sigma^2 = 1/n_{in}$ here, so the ReLU factor is about 0.71 per layer.

---

Q: [Ch04 / Backward signal] A ReLU layer has $n_{in}=100$, $n_{out}=400$, and He variance $2/n_{in}$. What is its approximate backward RMS factor?
A: 2
Extra: The backward factor uses $n_{out}$: $\sqrt{400 \cdot 0.02/2} = 2$, although the forward factor is 1.

---

Q: [Ch04 / Symmetry] Why can't gradient descent make two identical hidden units diverge?
A: They receive identical gradients, so they receive identical updates.
Extra: This requires matching incoming and outgoing weights and biases, with no unit-specific randomness such as dropout.

---

Q: [Ch04 / Saturation] A tanh layer has a stable output RMS near 1. Why might gradients through it still be tiny?
A: Its units may be saturated near $\pm 1$, where the derivative $1-\tanh^2$ is near zero.
Extra: Bounded activations can look healthy in the forward pass, so measure gradients directly.

---

Q: [Ch04 / Momentum] With $\mu = 0.9$, how does the momentum buffer treat a steady gradient differently from one that alternates in sign?
A: A steady gradient builds to about $10g$, while an alternating one settles near $\pm 0.53g$.
Extra: With $b \leftarrow \mu b + g$, the limits are $g/(1-\mu)$ and $g/(1+\mu)$ in magnitude.

---

Q: [Ch04 / Momentum conventions] A textbook uses $b \leftarrow 0.9b + 0.1g$ with learning rate 0.1. What PyTorch SGD learning rate matches it with `momentum=0.9`?
A: 0.01
Extra: PyTorch's default omits the $(1-\mu)$ factor. This match assumes zero initial buffers, `dampening=0`, and a constant rate.

---

Q: [Ch04 / Adam first step] Two weights have first-step gradients 100 and 0.01. About how far does bias-corrected Adam move each?
A: Each moves about $\eta$, opposite to its gradient.
Extra: At step 1, $\hat m/\sqrt{\hat v} = g/|g|$, ignoring $\epsilon$ and weight decay.

---

Q: [Ch04 / Adam bias correction] Why do Adam's running averages $m$ and $v$ need bias correction early in training?
A: They start at zero, so their early values are pulled toward zero.
Extra: Each is divided by $1-\beta^t$ with its own $\beta$, and the correction fades as $t$ grows.

---

Q: [Ch04 / Adam learning rate] Adam adapts its scale per weight. Why must you still choose $\eta$?
A: Adaptation sets relative scaling from gradient history, while $\eta$ sets the overall step size.
Extra: A poorly chosen $\eta$ can still stall or destabilize training.

---

Q: [Ch04 / Adam L2 vs AdamW] Why does an L2 penalty in Adam shrink some weights less than others with the same value?
A: The penalty gradient is divided by each weight's adaptive scale, so a large gradient history weakens it.
Extra: AdamW applies shrinkage separately from that division.

---

Q: [Ch04 / Weight decay] When do an L2 penalty and weight decay give the same update?
A: In plain SGD with matching coefficients.
Extra: With penalty $\frac{\lambda}{2}\lVert w\rVert^2$, both give $w \leftarrow (1-\eta\lambda)w - \eta g$. Do not assume this carries over to Adam.

---

Q: [Ch04 / AdamW in PyTorch] You swap `Adam` for `AdamW` and pass only `lr`. What regularization setting have you silently changed?
A: Weight decay goes from 0 to 0.01.
Extra: Set `weight_decay` explicitly so the comparison is deliberate.

---

Q: [Ch04 / Training loop] Why must gradient clipping sit between `backward()` and `optimizer.step()`?
A: The current gradients exist only after `backward()`, and `step()` is what consumes them.
Extra: Zeroing before `backward()` keeps earlier batches out of the norm, unless you are accumulating on purpose.

---

Q: [Ch04 / Global-norm clipping] The only gradients are $(6, 8)$ and the maximum global norm is 5. What are they after clipping?
A: $(3, 4)$
Extra: One shared factor preserves the gradient's direction, although momentum or Adam can still make the update point elsewhere.

---

Q: [Ch04 / Norm vs value clipping] Why can element-wise value clipping turn the gradient, while global-norm clipping cannot?
A: Value clipping limits entries independently, while norm clipping scales all entries by the same factor.
Extra: Clipping $(10, 1)$ by value to 1 gives $(1, 1)$, a different direction.

---

Q: [Ch04 / Clipping diagnostics] Why log the gradient norm from before clipping?
A: The clipped norm hides how large the spikes really were.
Extra: `clip_grad_norm_` returns this pre-clip total norm.

---

Q: [Ch04 / Debugging NaN] The loss is `NaN` before any optimizer update. Why is the learning rate an unlikely cause?
A: No step has used it yet.
Extra: Inspect inputs, targets, initialization, and the forward and loss computations.

---

Q: [Ch04 / One-batch test] A model overfits a single batch. What has this shown, and only this?
A: The pipeline can learn that batch.
Extra: It says nothing about unseen data and does not rule out every bug.

---

Q: [Ch04 / Flat loss] Why check whether weights change before training a flat-loss run longer?
A: If no update reaches the weights, more epochs cannot help.
Extra: Possible causes include a zero rate, missing optimizer parameters, or a broken gradient path.

---

Q: [Ch04 / Jagged loss] Training loss is jagged, but loss on a fixed probe batch falls smoothly. What is the likelier source of the jaggedness?
A: Differences between training batches.
Extra: If the probe loss also jumps, suspect the updates, including step size. Evaluate the probe in `eval()` mode without gradients.

---

Q: [Ch04 / Generalization gap] Why can subtracting a logged epoch-average training loss from validation loss misstate the gap?
A: The two may be measured under different conditions, such as changing weights or active dropout.
Extra: Compare both using the same weights, evaluation mode, and loss definition.

---

Q: [Ch04 / Regularization] Stronger regularization narrows the gap but raises validation loss. Is this an improvement?
A: No, if validation loss is the selection criterion.
Extra: A gap can narrow simply because training performance got much worse.

---

Q: [Ch04 / Inverted dropout] With $p=0.2$, an activation of 8 survives a training pass. What value is passed on?
A: 10
Extra: Dividing by $1-p$ keeps the expected output at 8. This does not guarantee the same expectation after later nonlinear layers.

---

Q: [Ch04 / eval vs no_grad] Validation runs inside `torch.no_grad()` but the model is still in training mode. What can still go wrong?
A: Layers such as dropout and BatchNorm still behave as in training.
Extra: `no_grad()` controls graph recording, while `eval()` controls layer behavior. BatchNorm can even update its running statistics here.

---

Q: [Ch04 / Early stopping] Validation losses are $[0.9, 0.6, 0.65, 0.62, 0.5]$ with patience 2. At which epoch does training stop, counting from 1?
A: Epoch 4
Extra: 0.62 improves on 0.65 but not on the best, 0.6, so it counts as bad and the later 0.5 is never seen.

---

Q: [Ch04 / Best model] Early stopping fires after several bad epochs. Why restore a saved copy instead of keeping the current weights?
A: The current weights come after the best validation epoch.
Extra: Stopping decides when to quit, while restoring decides which model you keep.

---

Q: [Ch04 / Resume test] A resumed run matches the first loss exactly but diverges on the second. What kind of state should you suspect?
A: State used by the update, such as optimizer buffers or the learning-rate schedule.
Extra: The first loss is computed before any resumed step, so compare several later losses.

---

Q: [Ch04 / Seed vs RNG state] Why is reseeding at step 500 not the same as resuming the random number generator?
A: Reseeding returns to the start of the random sequence, not to its position at step 500.
Extra: Save and restore the state of every generator the loop uses.

---

Q: [Ch04 / Restore order] Why can restoring RNG state before building the model break an exact resume?
A: Random initialization during setup advances the restored generator.
Extra: Restore RNG state after all setup steps that draw random numbers, even if loaded weights later replace the initial ones.

---

Q: [Ch04 / Checkpoint vs config] A teammate asks how a result was produced. Why is a full checkpoint not enough?
A: It captures the run's state, not necessarily the code, data, and settings that produced it.
Extra: A configuration record supports re-creation, while a full checkpoint supports continuation.

---

Q: [Ch04 / Comparing methods] Method A beats B in one perfectly repeatable run. Why is that still weak evidence that A is better?
A: The win may depend on that particular seed.
Extra: Compare several seeds under matched conditions and report the variation.

---

Q: [Ch04 / Nondeterminism] Why can two runs with the same seed and code still differ slightly on a GPU?
A: Some parallel operations do not combine floating-point values in a fixed order.
Extra: Deterministic settings help, but do not guarantee matches across hardware or library versions.
