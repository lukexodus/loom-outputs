---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / BPE merge order] The learned merges are, in order, `(a,b)→X`, then `(b,c)→Y`. How is `abc` encoded?
A: `[X, c]`
Extra: The earlier merge consumes `b`, so the pair `(b,c)` no longer exists when its turn comes.

---

Q: [Ch6 / BPE testing] An encoder silently skips some learned merges. Why can its encode-decode round-trip test still pass?
A: Decoding concatenates each token's bytes, so any segmentation that preserves the bytes reconstructs the input.
Extra: Test exact expected IDs as well as round trips.

---

Q: [Ch6 / BPE pair counts] Merging `(a,a)→Z` in `aaa` finds how many pair occurrences, and performs how many replacements?
A: Two occurrences, one replacement.
Extra: The occurrences overlap on the middle `a`, which can be consumed only once.

---

Q: [Ch6 / Vocabulary size] A byte-level tokenizer learns 500 merges and adds 3 special tokens. How many rows must its embedding table have at minimum?
A: $256 + 500 + 3 = 759$
Extra: Every token ID needs its own row to look up.

---

Q: [Ch6 / Token IDs] A model was trained with tokenizer A. Why is feeding it IDs from tokenizer B wrong even if every ID is in range?
A: The same ID can stand for different bytes, so the model looks up rows learned for other tokens.
Extra: An ID is an arbitrary label, so an in-range value can fail silently.

---

Q: [Ch6 / Special tokens] A user's text contains the literal spelling of your end-of-text marker. Should it become the special token's ID?
A: No. Encode it as ordinary bytes; only your program should insert the special ID.
Extra: Otherwise input text could forge control boundaries.

---

Q: [Ch6 / Shifted pairs] For `ids = [5, 2, 9, 4]`, what is the target at the position whose input is `2`?
A: `9`
Extra: `x = ids[:-1]` and `y = ids[1:]`, so each position predicts its successor.

---

Q: [Ch6 / Training targets] A batch has `x` of shape `(8, 32)`. How many next-token predictions does the loss score?
A: $8 \times 32 = 256$
Extra: Every position has a target, not only the final one.

---

Q: [Ch6 / Unsmoothed bigram] Why can one unseen pair make the perplexity of a whole evaluation text infinite?
A: It gets probability 0, so its negative log-likelihood is infinite and so is the mean.
Extra: Smoothing gives unseen pairs nonzero probability.

---

Q: [Ch6 / Perplexity across tokenizers] On the same text, model A has 100 tokens with mean NLL 2.0 nats, and model B has 200 tokens with mean NLL 1.2. Which assigns the text higher probability?
A: A, with total NLL 200 nats against B's 240.
Extra: B's lower per-token perplexity is misleading because it splits the text into more predictions.

---

Q: [Ch6 / Bigram limit] Two histories differ widely but end in the same token. How do a bigram model's next-token distributions compare?
A: They are identical.
Extra: The current token is the model's entire memory.

---

Q: [Ch6 / Embedding lookup] Why can `E[token_id]` replace multiplying a one-hot vector by $E$?
A: The one-hot product selects exactly that row and multiplies every other row by zero.
Extra: Lookup gives the same result without the wasted arithmetic.

---

Q: [Ch6 / Embedding gradients] In the input IDs `[7, 3, 7]`, how is the loss gradient for embedding row 7 formed?
A: The gradients from its two uses are added.
Extra: Both positions share one parameter row; unused rows get zero loss gradient, though weight decay can still change them.

---

Q: [Ch6 / Concatenate vs average] For a fixed-window LM, what does concatenating embeddings preserve that averaging them loses?
A: Which token occupied which position.
Extra: Each position has its own input slot, while an average is unchanged by reordering.

---

Q: [Ch6 / Fixed window] A 3-token-window model needs a fact that appeared 10 tokens ago and is not reflected in the last 3. Will a wider hidden layer help?
A: No. The fact never enters the input.
Extra: More capacity or training cannot recover missing information.

---

Q: [Ch6 / Query-key-value] You change only $v_j$, holding queries and keys fixed. What happens to the attention weights?
A: Nothing. Only the output changes, by $\alpha_j \Delta v_j$.
Extra: Keys determine how much is mixed; values determine what is mixed.

---

Q: [Ch6 / Soft lookup] Two tokens have scores $[0, \ln 3]$ and scalar values $[4, 8]$. What is the attention output?
A: $7$
Extra: The weights are $[0.25, 0.75]$.

---

Q: [Ch6 / Score gradient] Token $j$ has nonzero weight. When does a small increase in its score leave the output unchanged to first order?
A: When $v_j = o$.
Extra: $\partial o/\partial s_j = \alpha_j(v_j - o)$, so shifting weight toward the current average changes nothing.

---

Q: [Ch6 / Output range] One head mixes scalar values 2 and 6. Can any query make the weighted average equal 8?
A: No. It stays within $[2, 6]$.
Extra: Softmax weights are nonnegative and sum to 1; later transformations are not bound by this range.

---

Q: [Ch6 / Weights as explanation] A token receives attention weight 0.9. How do you test whether it actually influences the prediction?
A: Intervene on its contribution and measure how the prediction changes.
Extra: A weight is a mixing share and says nothing alone about the effect of what is mixed.

---

Q: [Ch6 / Scaling] Why are dot-product scores divided by $\sqrt{d_k}$?
A: Their typical size grows like $\sqrt{d_k}$, which can saturate softmax and shrink gradients.
Extra: This follows when query and key components are independent with mean 0 and variance 1.

---

Q: [Ch6 / Mask timing] Why is zeroing future weights after softmax not equivalent to masking scores before it?
A: Future scores remain in the softmax denominator and still affect the visible weights.
Extra: Without renormalization, the surviving row also sums to less than 1.

---

Q: [Ch6 / Why causal] In next-token training, what goes wrong if position $i$ can attend to position $i+1$?
A: It can read its own target.
Extra: Training loss then looks better than what the model can achieve when generating.

---

Q: [Ch6 / Mask diagonal] After causal masking, the first row of attention weights is all `NaN`. What mask error should you suspect?
A: The diagonal was masked along with the future.
Extra: Row 0 then has only $-\infty$ scores; `triu(..., diagonal=1)` marks just the future.

---

Q: [Ch6 / Softmax axis] Masked `(B,T,T)` scores are normalized over `dim=1` instead of `dim=-1`. Why can this leak future information?
A: Each key column is normalized across queries, so an early query's weight depends on later queries' scores.
Extra: Rows are queries and columns are keys, and each row must be normalized.

---

Q: [Ch6 / Future-edit test] You have built an attention layer. After editing only tokens after position $i$, what must stay unchanged?
A: All outputs from position 0 through $i$.
Extra: Run it in training mode too, with randomness such as dropout controlled.

---

Q: [Ch6 / Head split] When attention is split into $h$ heads, what is divided: the tokens or each token's projected features?
A: Each token's projected features.
Extra: Every head still sees the whole sequence, subject to the mask.

---

Q: [Ch6 / Head reshape] Why is `view(B,h,T,d)` directly on a `(B,T,h·d)` tensor wrong, even though the output shape is right?
A: It regroups elements in memory order and does not swap the token and head axes.
Extra: Use `view(B,T,h,d).transpose(1,2)`.

---

Q: [Ch6 / Head merge] Starting from `(B,h,T,d)`, what must happen before reshaping to `(B,T,h·d)`?
A: Transpose the head and token axes to get `(B,T,h,d)`.
Extra: Reshaping first can produce the right shape while mixing different tokens' features.

---

Q: [Ch6 / Head size] With $C=768$ and $h=12$, what should each head's scores be divided by?
A: $\sqrt{64} = 8$
Extra: Scale by the head size $d=C/h$, not the model width $C$.

---

Q: [Ch6 / Head count] At fixed width $C$ with $d=C/h$, what happens to the attention parameter count when $h$ doubles?
A: It stays the same.
Extra: There are twice as many heads, each with half the size.

---

Q: [Ch6 / `nn.Linear` head weights] You copy head $i$'s query weights from `nn.Linear` into an `x @ W` reference loop. Which slice do you take?
A: `linear.weight[i*d:(i+1)*d, :].T`
Extra: `nn.Linear` stores weights as `(out, in)`, so a head owns rows there and columns in `W`.

---

Q: [Ch6 / Multi-head testing] A vectorized layer passes the future-edit test. What additional check verifies that its heads are computed correctly?
A: Compare its outputs numerically with a per-head loop using the same weights.
Extra: A layer can be perfectly causal and still slice or scale its heads incorrectly.

---

Q: [Ch6 / Permutation] With no positional information and no mask, what happens to self-attention outputs when you shuffle the input tokens?
A: They are shuffled the same way.
Extra: Nothing in the calculation reads the tensor index.

---

Q: [Ch6 / Order under causal mask] In one causal attention layer without positional information, does swapping two earlier tokens change the current token's output?
A: No, in exact arithmetic.
Extra: The visible set is the same; stacked layers can pick up some order because earlier prefixes change.

---

Q: [Ch6 / RoPE relative position] With RoPE, the query and key positions both increase by 100. What happens to their score?
A: It is unchanged, holding $q$ and $k$ fixed.
Extra: The score depends on the gap: $q^\top R((s-p)\theta)k$, applied pair by pair.

---

Q: [Ch6 / Learned position vs RoPE] Where does each method inject position into the computation?
A: Learned positions add a row to the input embedding; RoPE rotates queries and keys.
Extra: RoPE rotation preserves each pair's length and leaves values unrotated.

---

Q: [Ch6 / Length extrapolation] Why does a learned position table fail outright beyond its size, while RoPE can still compute?
A: The table has no row for the new index, whereas a rotation is defined for any position.
Extra: Being computable does not guarantee quality at unfamiliar gaps.
