---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Freezing] A trainable layer sits before a frozen one. Can it still learn from a loss computed after the frozen layer?
A: Yes. Gradient passes through the frozen operation to the earlier trainable parameters.
Extra: Freezing stops parameter updates, but running the frozen layer under `torch.no_grad()` would cut this gradient path.

---

Q: [Ch08 / Freezing] You freeze every source-path parameter and train only a new target head, yet source outputs change. If the source path has BatchNorm, what is the likely cause?
A: The source path ran in training mode, so BatchNorm updated its running-statistic buffers.
Extra: `requires_grad=False` does not stop buffer updates, so keep those modules in evaluation mode.

---

Q: [Ch08 / Forgetting] Why can source-domain loss rise during fine-tuning even though target loss falls steadily?
A: A target-only objective has no term asking the model to preserve source behavior.
Extra: Freezing only some layers does not rule this out, because changes elsewhere on the source path still alter outputs.

---

Q: [Ch08 / Transfer Evaluation] Your fine-tuned pretrained model reaches a good target score. What comparison is needed before crediting pretraining?
A: A from-scratch control evaluated on the same target task.
Extra: Pretraining is not automatically better, and only a controlled comparison shows what it contributed.

---

Q: [Ch08 / Fine-Tuning Facts] A model answers every training question about a new fact correctly. Why does this not show it has learned the fact?
A: It may only fit the training wording, so test recall through other forms of the question.
Extra: Fitting prompt-response pairs and reliably using a fact elsewhere are different claims.

---

Q: [Ch08 / SFT Masking] How does `attention_mask=0` differ from `labels=-100`?
A: `attention_mask` controls what the model sees, while `-100` controls what the loss grades.
Extra: Prompt tokens are normally attended to but not graded.

---

Q: [Ch08 / SFT Masking] `pad_token` equals `eos_token`, and you set every label with that ID to `-100`. Replies now never stop. Why?
A: The real end-of-response `<eos>` was masked along with the padding, so stopping was never trained.
Extra: Mask padding by position, not by token ID alone.

---

Q: [Ch08 / SFT Shift] You shift `labels` yourself and pass them to a causal LM that also shifts internally. What does position $t$ now learn to predict?
A: Token $t+2$ instead of token $t+1$.
Extra: The shift must happen exactly once, and a falling loss will not reveal that it happened twice.

---

Q: [Ch08 / SFT Templates] Training loss is good but replies are poor. Which comparison checks for a prompt-format mismatch?
A: Compare inference prompt token IDs one by one with the training IDs up to where the graded response began.
Extra: The chat template is model input, so one missing or extra token changes what the model is conditioned on.

---

Q: [Ch08 / LoRA] For a $4096 \times 4096$ layer with rank $r=8$, what fraction of the dense weight count do the LoRA matrices train?
A: $1/256$, which is $65{,}536$ out of $16{,}777{,}216$ values.
Extra: The count is $r(d_{in}+d_{out})$, but the frozen $W$ must still be stored.

---

Q: [Ch08 / LoRA Initialization] With $B=0$ and nonzero $A$, why does `A` receive zero gradient on the first step?
A: The gradient reaching `A` passes back through `B`, which is zero.
Extra: `B` still gets gradient through the nonzero $Ax$, so `A` can learn once `B` moves.

---

Q: [Ch08 / LoRA Rank] A rank-1 update changes every entry of $W$. Why can it still be too weak for a task?
A: All those changes follow one row and column pattern, while the task may need several independent patterns.
Extra: The number of changed entries says nothing about the rank of the change.

---

Q: [Ch08 / LoRA Merging] When should a merged LoRA adapter be unmerged?
A: Before training the adapter further or swapping it for another.
Extra: Merging computes the same function for inference, though repeated merge and unmerge cycles can leave small rounding drift.

---

Q: [Ch08 / Mixed Precision] Why does `float16` training usually need loss scaling while `bfloat16` usually does not?
A: `float16` has a narrower exponent range, so small gradients are more likely to underflow to zero.
Extra: `bfloat16` keeps roughly the `float32` range but pays with coarser rounding.

---

Q: [Ch08 / Loss Scaling] Why must gradients be unscaled before gradient clipping?
A: The clipping threshold is meant for true gradient norms, not norms multiplied by the loss scale.
Extra: Loss scaling also cannot repair an overflow that already happened in the forward pass.

---

Q: [Ch08 / Gradient Accumulation] Two micro-batches have 10 and 30 counted tokens. What should each token loss be divided by to match one large mean-loss batch?
A: $40$, the total counted tokens in the effective batch.
Extra: Averaging the two micro-batch means would overweight every token in the smaller one.

---

Q: [Ch08 / Gradient Accumulation] With $K=4$ accumulation, what goes wrong if the scheduler steps after every micro-batch?
A: The learning-rate schedule advances four times too fast.
Extra: Step the scheduler per optimizer update when its length is defined in updates.

---

Q: [Ch08 / Data Parallelism] A model is too large for one GPU. Why does adding replicated data parallelism not solve this?
A: Every worker still holds the full model and processes only different examples.
Extra: Fitting the model requires splitting or sharding state, for example with FSDP, tensor parallelism or pipeline parallelism.

---

Q: [Ch08 / Parallelism Types] How does tensor parallelism differ from pipeline parallelism?
A: Tensor parallelism splits the work inside a layer, while pipeline parallelism assigns different layers to different devices.
Extra: Both split a model, but along different axes and with different communication patterns.

---

Q: [Ch08 / Tensor Parallelism] Each device multiplies its own slice of input features and holds a partial output. Should the partial outputs be summed or averaged?
A: Summed.
Extra: Each result is one group of terms in the same matrix product, not an independent estimate of it.

---

Q: [Ch08 / Distributed Scaling] Why can adding more GPUs eventually make each training step slower?
A: The compute saved per worker becomes smaller than the added communication and waiting cost.
Extra: Twice the GPUs therefore does not imply twice the speed.

---

Q: [Ch08 / Distributed Checkpoints] You resume with the correct weights but a fresh AdamW optimizer. Why can training follow a different path?
A: AdamW's moment estimates and step count were lost, so the same gradients produce different updates.
Extra: Exact continuation may also need scheduler, scaler, random-number and data-loader state.

---

Q: [Ch08 / Compute Budgets] Under $C \approx 6ND$ with fixed compute, what happens to training tokens if parameter count doubles?
A: The token count $D$ halves.
Extra: This is an approximation of training FLOPs, so it does not give wall-clock time or memory use.

---

Q: [Ch08 / Scaling Laws] At fixed compute, why can a larger model finish with higher loss?
A: It trains on fewer tokens, and the added data penalty can outweigh the gain from size.
Extra: In $L = E + A/N^{\alpha} + B/D^{\beta}$, both $N$ and $D$ matter.

---

Q: [Ch08 / Scaling Laws] Why does a positive loss floor $E$ make total loss bend on log-log axes?
A: As the size penalties shrink, $E$ makes up more of the total, so the curve flattens toward it.
Extra: A pure power law $aN^{-b}$ is straight on these axes, but adding a constant breaks that.

---

Q: [Ch08 / Scaling Extrapolation] You change the tokenizer and training recipe. Why should the old scaling fit be rechecked before planning a large run?
A: Its constants summarize the earlier setup and may not apply to the new one.
Extra: The risk grows the farther you extrapolate beyond measured runs.

---

Q: [Ch08 / Symmetric Quantization] Values lie within $\pm1.27$, then one outlier of $12.7$ appears. What happens to the other values under one symmetric `int8` scale?
A: Their step size grows tenfold, from $0.01$ to $0.1$, so their representation becomes coarser.
Extra: Per-channel scales confine an outlier's effect to its own channel.

---

Q: [Ch08 / Asymmetric Quantization] Why might asymmetric quantization suit non-negative activations better than symmetric signed quantization?
A: A zero-point lets the integer codes cover the observed range instead of leaving the negative half unused.
Extra: Symmetric quantization is the natural starting point for data centered around zero.

---

Q: [Ch08 / Quantization Error] With scale $0.1$ and zero-point $0$, what relative error does $x=0.04$ suffer after round-trip quantization?
A: $100\%$, because it rounds to zero.
Extra: The absolute error still satisfies the $s/2$ bound, which says nothing about relative error.

---

Q: [Ch08 / Per-Channel Quantization] For a weight matrix shaped `[rows, cols]`, which `amax` dimension gives one maximum per row?
A: `dim=1`, as in `W.abs().amax(dim=1)`.
Extra: The named dimension is the one reduced away, so `dim=0` gives one value per column.

---

Q: [Ch08 / Dequantization] Why must `uint8` codes be converted to a wider signed or floating type before subtracting the zero-point?
A: A negative difference can wrap around to a large positive value in unsigned arithmetic.
Extra: For example, `uint8` arithmetic can turn $3-10$ into $249$.

---

Q: [Ch08 / Activation Calibration] What is the trade-off when you choose a narrower calibration range?
A: Steps become finer inside the range, but more values are clipped.
Extra: The $s/2$ error bound does not apply to clipped values, so calibration inputs must be representative.

---

Q: [Ch08 / Quantized Memory] Why can weight-only quantization save little total memory when serving many long sequences?
A: The KV cache grows with sequence count and context length and is not shrunk by quantizing only the weights.
Extra: Report total peak memory under the intended workload, not just weight size.

---

Q: [Ch08 / Quantized Speed] A quantized model uses far fewer bytes but is no faster. What condition for speedup may be missing?
A: Speed must be limited by byte movement and the kernel must exploit the quantized format.
Extra: A speed result applies to the measured hardware, kernel, batch size and context size.

---

Q: [Ch08 / Simulated Quantization] You quantize and immediately dequantize weights to float, then run the model. What can this experiment estimate?
A: The effect on output quality, but not the real format's memory or speed.
Extra: The computation still uses float tensors and float kernels.

---

Q: [Ch08 / Quantization Evaluation] Perplexity barely changes after quantization. Why must you still evaluate the target task?
A: A small average change can hide large damage on a specific task.
Extra: A per-weight error bound likewise does not guarantee whole-model quality.

---

Q: [Ch08 / QLoRA] In QLoRA, which parameters are updated during training?
A: The higher-precision adapter parameters, while the 4-bit base stays frozen.
Extra: The base still takes part in the forward and backward computation so that the adapters receive gradient.
