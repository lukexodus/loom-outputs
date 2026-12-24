---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Transformer Block] A forward method runs `x = self.ln1(x)` and then `x = x + self.attn(x)`. What has gone wrong compared with pre-norm?
A: The skip path now carries the normalized tensor, so the un-normalized residual is lost.
Extra: Pre-norm normalizes only the branch input: `x = x + self.attn(self.ln1(x))`.

---

Q: [Ch07 / LayerNorm] For activations of shape `(B, T, C)`, which values share one mean and variance in a Transformer's LayerNorm?
A: The `C` features of a single token.
Extra: No statistics cross tokens or batch items, so LayerNorm cannot leak future information.

---

Q: [Ch07 / Position Mixing] You remove the attention sublayer and keep the FFN sublayer. Can the block's output at position 3 still depend on its input at position 1?
A: No. The FFN and LayerNorm act on each position separately.
Extra: The FFN shares weights across positions, but sharing weights is not sharing information.

---

Q: [Ch07 / Causality Probe] You add 5.0 to every feature of token `j` in a pre-norm block's input, and earlier outputs do not change. Why is this no evidence that the causal mask works?
A: LayerNorm removes the uniform shift, so attention sees essentially the same input and has nothing to leak.
Extra: Perturb features by different amounts; position `j` still moves under a uniform shift because of the residual path.

---

Q: [Ch07 / Pre-Norm vs Post-Norm] A checkpoint's block weights load into the other norm ordering without errors. Why can the outputs still be wrong?
A: Matching parameter names and shapes do not encode where LayerNorm is applied, so the computation differs.
Extra: A clean load checks the parameter inventory, not the forward graph.

---

Q: [Ch07 / Initial Loss] A new language model has vocabulary size 1000. What first-batch cross-entropy do you expect?
A: About `ln 1000 ≈ 6.9`.
Extra: This assumes near-uniform initial predictions and loss averaged per target.

---

Q: [Ch07 / Initial Loss] A tied-weight GPT starts with a loss far above `ln V`. Which initialization should you inspect first?
A: The token embedding scale, for example a default standard deviation of 1.
Extra: The tied output head reuses those large weights, giving large logits and confident wrong predictions.

---

Q: [Ch07 / Loss Debugging] A new GPT's training loss drops implausibly close to zero on varied text. What do you suspect first?
A: The model can see its answers, for example through a missing causal mask or misaligned targets.
Extra: Generation has no future tokens to copy, so the good loss will not carry over.

---

Q: [Ch07 / Overfit One Batch] What does successfully overfitting one batch establish, as opposed to model quality?
A: That the model and training loop can learn that batch.
Extra: It is a wiring test and says nothing about held-out performance.

---

Q: [Ch07 / Parallel Targets] Why can one forward pass over `(B, T)` tokens train `B × T` next-token predictions?
A: The causal mask lets each position predict using only its own prefix.
Extra: Logits have shape `(B, T, V)`, one distribution per target.

---

Q: [Ch07 / Weight Tying] Your parameter count exceeds the tied-model prediction by exactly `V × d`. What is the likely bug?
A: The output head has its own weight matrix instead of sharing the token embedding.
Extra: A tied matrix is counted once.

---

Q: [Ch07 / Weight Tying] What gradient does a matrix tied between the embedding and output head receive?
A: The sum of the gradients from both uses.
Extra: It is one parameter appearing twice in the computation graph.

---

Q: [Ch07 / Temperature] Why does lowering temperature `τ` put more probability on the leading token?
A: Dividing logits by a smaller `τ` widens their gaps before softmax.
Extra: For any `τ > 0` the ranking is unchanged.

---

Q: [Ch07 / Top-k vs Top-p] When the next-token distribution gets flatter, which filter automatically keeps more tokens?
A: Top-p, because more tokens are needed to reach the same total probability.
Extra: Top-k keeps a fixed number, ties aside.

---

Q: [Ch07 / Top-p] Token probabilities are 0.5, 0.3, 0.15 and 0.05. Which survive `p = 0.7`?
A: Those with 0.5 and 0.3.
Extra: The token that carries the total past `p` is included.

---

Q: [Ch07 / Greedy Decoding] A has probability 0.6 and its best continuation 0.5; B has 0.4 and its best continuation 0.9. Which two-token path does greedy miss?
A: The path through B, with probability 0.36 against 0.30 through A.
Extra: The best choice at each step need not give the most probable sequence.

---

Q: [Ch07 / Decoding Limits] A model lacks a fact. Can tuning temperature, top-k or top-p supply it?
A: No. Decoding only chooses among the probabilities the model produces.
Extra: Sampling settings change selection, not parameters.

---

Q: [Ch07 / Reproducibility] You reuse the sampling seed but get different text on different hardware. Why is that possible?
A: Reproducibility also depends on the compute environment, as well as the model and settings.
Extra: Small numerical differences can change one chosen token, which changes every later input.

---

Q: [Ch07 / KV-Cache] Why does a KV-cache keep past keys and values but not past queries?
A: New queries must attend to old keys and values, while old queries have already produced their outputs.
Extra: Causality guarantees that later tokens cannot change those old outputs.

---

Q: [Ch07 / Cached Mask] With `T_past > 0` and several new tokens, which keys may new row `i` see?
A: Every key `j ≤ T_past + i`.
Extra: Use `tril(diagonal=T_past)` on the `(T_new, T_past + T_new)` mask; PyTorch's `is_causal=True` is wrong for this rectangle.

---

Q: [Ch07 / Cached Positions] A decode call receives one token after 20 cached tokens. Which zero-based position embedding does it use?
A: Position 20.
Extra: A length-one input is not at position 0, and a wrong offset gives wrong numbers without crashing.

---

Q: [Ch07 / Cache Length] A loop prefills `P` tokens and has sampled `n ≥ 1` new ones, without processing the last. How long is the cache?
A: `P + n − 1`.
Extra: Cache length counts processed tokens, not tokens stored in `ids`.

---

Q: [Ch07 / Cache Invalidation] The token at zero-based index 7 is edited, with weights unchanged. How much of the KV-cache can you reuse?
A: The first 7 columns, indices 0 to 6.
Extra: If the weights change, discard the whole cache.

---

Q: [Ch07 / Cache Testing] A cached path applies no mask at all. Why can one-token decode tests still pass?
A: A single new token is allowed to see every cached key and itself, so no masking is needed.
Extra: Append several tokens to a non-empty cache to expose the leak.

---

Q: [Ch07 / Cache Memory] In `2·L·B·H·T·d_h·b`, what is the cache size for `L=12, B=1, H=12, T=1024, d_h=64, b=2`?
A: 36 MiB (37,748,736 bytes).
Extra: The leading 2 accounts for storing both keys and values.

---

Q: [Ch07 / Cache vs Weights] For this block design, at about what `B × T` does the KV-cache outgrow the weights, ignoring the `V·d` term?
A: When `B × T > 6d`.
Extra: This follows from `2·L·B·T·d > 12·L·d²` with `d = H·d_h` and equal bytes per number.

---

Q: [Ch07 / Attention Scaling] Full-sequence length doubles. How does attention score-and-mix compute change?
A: It becomes four times larger.
Extra: `2T²d` per layer is quadratic in `T`; this count excludes the linear-cost projections.

---

Q: [Ch07 / Cached Step Cost] Why do later KV-cached decode steps still cost more than earlier ones?
A: Each new query scores a key history that keeps growing.
Extra: Per layer, attention is about `2td` multiply-adds at length `t`.

---

Q: [Ch07 / Cache Trade-off] What resource does a KV-cache spend, and what does it save?
A: It spends retained memory to save repeated arithmetic.
Extra: It is a speed optimization, not a memory optimization.

---

Q: [Ch07 / Batching] Why can a larger decoding batch raise throughput even while latency rises?
A: Sequences share the same weight reads, spreading that memory traffic over more tokens.
Extra: The gain has limits, since cache traffic and arithmetic grow with batch size.

---

Q: [Ch07 / Memory Bound] Why can a multiply-add count badly underestimate decoding time?
A: When many bytes must be fetched per operation, memory bandwidth sets the pace.
Extra: Arithmetic counts give a time estimate only if compute is the bottleneck.

---

Q: [Ch07 / Head Splitting] Why can `view(B, H, T, d_k)` applied directly to a `(B, T, C)` tensor be wrong despite giving the expected shape?
A: It regroups values without swapping axes, mixing token and head data.
Extra: Use `view(B, T, H, d_k).transpose(1, 2)`.

---

Q: [Ch07 / Equivalence Testing] You add a cached path beside the full forward pass. What should a test compare to show they agree?
A: Their logits at corresponding positions, within numerical tolerance.
Extra: Run in eval mode; readable generated text can hide wrong numbers.

---

Q: [Ch07 / Mismatch Localization] Cached and uncached logits disagree. After finding the first bad time position, what do you locate next?
A: The first layer whose output differs at that position.
Extra: Later differences may only be consequences of the first one.

---

Q: [Ch07 / Test Coverage] Every cache test passes. What is the strongest claim you can make?
A: The tested behaviors are correct on the tested inputs.
Extra: Untested cases, such as multi-token appends, remain unverified.
