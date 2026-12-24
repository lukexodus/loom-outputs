---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Local Connectivity vs Weight Sharing] A layer reads only 3×3 patches but learns separate weights at every position. Which convolution idea does it have, and which does it lack?
A: It has local connectivity but lacks weight sharing.
Extra: Small patches cut connections; reusing one kernel is what further cuts the number of distinct weights.

---

Q: [Ch5 / Weight Sharing] Why does an identical patch get the same score at two different image positions in one convolution output channel?
A: Both positions are scored with the same kernel and bias.
Extra: This assumes the same input patch values and the same output channel; another channel has its own kernel and bias.

---

Q: [Ch5 / Equivariance vs Invariance] An object moves 2 pixels right, away from all borders. What should a stride-1 convolution's feature map do?
A: Its response should also move 2 pixels right.
Extra: That is equivariance; invariance would mean the output does not change.

---

Q: [Ch5 / Equivariance and Stride] Why can a stride-2 convolution fail to shift its output cleanly when the input shifts by 1 pixel?
A: The kernel samples a different set of windows, and a 1-pixel input shift has no whole-position output equivalent.
Extra: Away from borders, shifts by multiples of the stride still give corresponding output shifts.

---

Q: [Ch5 / Convolution Assumptions] You reorder unrelated tabular columns into a 1D sequence. Why is convolution across them a poor fit?
A: Adjacency is arbitrary, so local neighbourhoods carry no reliable meaning.
Extra: Convolution assumes nearby inputs are related and that a useful local pattern can recur across positions.

---

Q: [Ch5 / Cross-Correlation] You copy a kernel from a textbook's mathematical convolution into PyTorch's `conv2d`. What must you do to reproduce the textbook operation?
A: Flip the kernel along both spatial axes first.
Extra: PyTorch computes cross-correlation; a learned kernel can simply learn the orientation it needs.

---

Q: [Ch5 / Output Size] A side of length 32 passes through a convolution with $k=5$, $s=2$, $p=0$. What is the output length?
A: $\lfloor(32-5)/2\rfloor+1=14$.
Extra: The floor drops an incomplete final step; apply the formula separately to height and width.

---

Q: [Ch5 / Convolution Parameters] How many parameters does `Conv2d(3, 16, kernel_size=3)` have with its default bias?
A: $16\cdot3\cdot3^2+16=448$.
Extra: Each output channel has a kernel spanning all 3 input channels, plus one bias (default `groups=1`).

---

Q: [Ch5 / Parameters vs Image Size] Why does doubling an image's height and width leave a convolution layer's parameter count unchanged?
A: The same kernels and biases are reused at the additional positions.
Extra: Compute and activation memory still grow because there are more output positions.

---

Q: [Ch5 / Pooling vs Strided Convolution] Both can halve height and width. What is the key difference in how they combine values?
A: Pooling uses a fixed rule; strided convolution uses learned weights.
Extra: Standard max and average pooling have 0 parameters and process each channel separately.

---

Q: [Ch5 / Receptive Field] Starting with $r=1,j=1$, apply a $k=3,s=2$ layer and then a $k=3,s=1$ layer. What is the final receptive field width?
A: 7.
Extra: First $r=3,j=2$; then $r=3+2\cdot2=7$, because the second layer's steps span 2 input pixels.

---

Q: [Ch5 / Theoretical vs Effective Receptive Field] A pixel lies inside a unit's theoretical receptive field. Why does that not show it strongly affects the unit?
A: The theoretical field marks only which pixels can have an influence, not how much.
Extra: Influence is typically concentrated near the centre, where more paths lead to the unit.

---

Q: [Ch5 / Shared-Weight Gradients] Why must a kernel weight's gradient sum contributions from every position where it was used?
A: Each use is a separate path from that weight to the loss, and the chain rule adds paths.
Extra: In a manual backward loop, using `=` instead of `+=` keeps only the last position's contribution.

---

Q: [Ch5 / Unfold Shapes] Input `(2, 3, 5, 7)` is unfolded with a 3×3 kernel, stride 1, no padding. What is the output shape?
A: `(2, 27, 15)`.
Extra: Each column is one patch of $3\cdot3\cdot3$ values, and there are $3\cdot5=15$ positions.

---

Q: [Ch5 / Fold in Backward] Why does the manual convolution's input gradient use `fold`?
A: It adds patch gradients back onto their input pixels, summing overlaps.
Extra: `fold` is not the inverse of `unfold`: applying both can multiply pixels by their overlap counts.

---

Q: [Ch5 / Gradient Checking] Your custom Conv2d matches `nn.Conv2d` outputs. With a hand-written backward, why must you also compare gradients?
A: Correct forward values do not test the separate backward computation.
Extra: Compare both input and weight gradients; matching shapes alone does not establish matching values.

---

Q: [Ch5 / Test Design] Why test a custom Conv2d with unequal height and width and several channels?
A: Symmetric or single-channel cases can hide swapped axes or wrong channel handling.
Extra: Distinct sizes make many indexing errors visible as shape or value mismatches.

---

Q: [Ch5 / Model Selection] You pick each model's learning rate by test accuracy, then compare those accuracies. What is wrong?
A: The test set was used for selection, so its scores are no longer unbiased estimates.
Extra: Tune on a validation set and keep the test set for the final evaluation.

---

Q: [Ch5 / Fair Comparison] A CNN beats an MLP in one training run each. Why is that weak evidence that the CNN is better?
A: The gap could come from run-to-run randomness.
Extra: Repeat over several seeds; the conclusion still applies only to the tested data and budget.

---

Q: [Ch5 / Equal Budgets] Why can a CNN and an MLP with equal parameter counts have very different compute costs?
A: Parameters may be reused a different number of times.
Extra: A convolution applies each kernel weight at many positions, so report compute alongside parameter count.

---

Q: [Ch5 / BatchNorm Axes] In training, how many means does `BatchNorm2d(16)` compute for input `(8, 16, 32, 32)`?
A: 16, one per channel.
Extra: Each mean pools across examples and spatial positions $(N,H,W)$.

---

Q: [Ch5 / LayerNorm Axes] How many means does `nn.LayerNorm(64)` compute for a token tensor shaped `(8, 10, 64)`?
A: 80, one per token position in each example.
Extra: LayerNorm normalizes the named trailing axes, so "one per example" holds only if they cover all non-batch axes.

---

Q: [Ch5 / Learned Scale and Shift] Why follow normalization with learned $\gamma$ and $\beta$?
A: They let the layer choose a useful scale and mean instead of fixing them near 1 and 0.
Extra: Normalization controls the statistics; the affine step restores representational freedom.

---

Q: [Ch5 / Normalization Epsilon] What failure does $\varepsilon$ in $\sqrt{\sigma^2+\varepsilon}$ prevent?
A: Division by zero when the normalized values have zero variance.
Extra: It also limits amplification when the variance is extremely small.

---

Q: [Ch5 / BatchNorm Batch Dependence] In training mode, why can one image's BatchNorm output change when its batchmates change?
A: Batchmates change the mean and variance used to normalize it.
Extra: With tiny batches these statistics are noisy, making BatchNorm unreliable.

---

Q: [Ch5 / BatchNorm Modes] A default BatchNorm model gives different predictions for the same image depending on inference batch composition. What is the likely fix?
A: Call `model.eval()` so it uses stored running statistics.
Extra: `torch.no_grad()` alone does not switch modes; it only disables gradient recording.

---

Q: [Ch5 / Choosing Normalization] You must train with batch size 1 and need normalization independent of other examples. BatchNorm or LayerNorm?
A: LayerNorm.
Extra: Its statistics come from within each example, so they do not depend on batch size.

---

Q: [Ch5 / Residual Gradient] For $y=x+f(x)$, why can gradient reach $x$ even when the branch derivative is near zero?
A: Addition passes the upstream gradient directly through the identity shortcut.
Extra: With upstream gradient $g$, the input gradient is $g+J_f(x)^\top g$.

---

Q: [Ch5 / Residual Limits] In a scalar residual block, what branch derivative makes the total input gradient vanish despite the shortcut?
A: $f'(x)=-1$, giving $dy/dx=0$.
Extra: A direct path is no guarantee: branch paths can cancel it, and products across blocks can still grow.

---

Q: [Ch5 / Scaled Shortcut] Ten blocks use $y=0.5x+f(x)$. What factor multiplies the gradient along the shortcut-only path?
A: $0.5^{10}\approx0.001$.
Extra: Any operation on the shortcut also acts on the direct gradient, so its effect compounds with depth.

---

Q: [Ch5 / Projection Shortcut] A residual branch changes both channel count and spatial stride. What must the shortcut do before addition?
A: Project $x$ to the branch's output shape, commonly with a strided 1×1 convolution.
Extra: Unlike an identity shortcut, this adds parameters and transforms the direct gradient.
