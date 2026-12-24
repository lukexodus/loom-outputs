## Chapter 7 Synthesis: Transformer Language Models, Decoding, and KV-Cache

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    IDS["Token ids (B,T)"] --> EMB["Token + position embeddings (B,T,C)"]
    EMB --> BLK["N pre-norm blocks"]
    MASK["Causal mask"] --> BLK
    BLK --> OUT["Final LayerNorm + tied head: logits (B,T,V)"]
    OUT --> TRAIN["Training: score B x T shifted targets"]
    TRAIN -->|"gradients update weights"| BLK
    OUT --> LAST["Generation: take last row (B,V)"]
    LAST --> DEC["Temperature, then top-k / top-p, then choose"]
    DEC -->|"append token, run again"| IDS
    MASK -->|"new tokens cannot change old positions"| KV["KV-cache: keep past K and V"]
    KV -->|"process only new tokens, offset positions"| BLK
    KV --> COST["Less arithmetic, more retained memory"]
```

The causal mask does two jobs. In training, it lets one forward pass score every position without seeing the answers. In generation, it guarantees that appending a token leaves earlier keys and values unchanged, so they can be reused while the weights and history stay fixed.

### Side-by-Side Discrimination Table

| Confusable pair | A | B | Failure if confused |
| --- | --- | --- | --- |
| **Attention** vs **FFN** | Mixes information across positions | Transforms each position separately, with shared weights | You look for a cross-token bug inside the FFN |
| **Pre-norm** vs **post-norm** | Normalizes inside the branch, then adds the residual | Adds the residual, then normalizes the sum | A checkpoint loads cleanly but computes a different function |
| **Training pass** vs **generation step** | Uses all $T$ rows of logits | Chooses from the last row only | Wrong output shape, or a token chosen from an old position |
| **Temperature** vs **top-k / top-p** | Reshapes all probabilities, keeping their ranking | Removes candidates, then renormalizes | Expecting temperature alone to exclude a token |
| **Top-k** vs **top-p** | Fixed number of survivors | Number of survivors depends on the distribution | Assuming the same `p` always keeps the same count |
| **Greedy** vs **sampling** | Takes the highest-scoring token | Draws from the distribution | Treating greedy as best over the whole sequence |
| **Cached** vs **uncached** | Reuses past $K, V$ and processes new tokens | Recomputes the whole history | A wrong offset in the cached path silently gives wrong numbers |
| **Weight memory** vs **cache memory** | Fixed by the model and number format | Grows with batch size and history length | Sizing hardware for the weights and running out during long chats |
| **Shape test** vs **equivalence test** | Checks tensor dimensions | Compares logits from two computation paths | Passing tests while the wrong numbers are in the right shapes |

### Interleaved Practice Set

> [!question] Problem 1: The suspiciously good run  
> You build a tied mini-GPT with $V=1000$, $T_\text{max}=128$, $d=64$, $N=4$, $H=4$ and no linear biases. Your script reports **333,952** parameters and an initial loss of 6.93. After 200 steps, training and validation loss are both 0.03, but generated text is repetitive nonsense.
>
> 1. Is the parameter count right?
> 2. Is the initial loss right?
> 3. What do you suspect about the loss curve, and how do you test it?
> 4. Will lowering the temperature fix the text?

> [!check]- Answer & Why
>
> 1. **No.** The tied count is $64000 + 8192 + 4(12 \cdot 64^2 + 4 \cdot 64) + 2 \cdot 64 = 269{,}952$. The excess is exactly $64{,}000 = Vd$, so the token matrix and output head are probably separate (or the shared matrix is counted twice). Stop and find out which.
> 2. **Yes.** $\ln 1000 \approx 6.91$, so 6.93 is consistent with a near-uniform start.
> 3. **Leaked answers**, most likely a missing causal mask. Position $t$ can then copy token $t+1$, which is its target, in both training and validation. During generation that future token does not exist. Test it in evaluation mode: change token $j$ and confirm that logits before position $j$ stay the same. Also check the target shift.
> 4. **No.** Temperature changes neither the parameters nor the token ranking. It cannot repair a model trained with leaked answers.

> [!question] Problem 2: Right once, then wrong  
> Cached and uncached logits match on a 6-token prompt call, but differ from the first one-token decode step onward.
>
> 
>
```python
pos = torch.arange(T_new, device=ids.device)
x = self.tok(ids) + self.pos(pos)
mask = torch.ones(T_new, T_past + T_new, dtype=torch.bool,
                  device=ids.device).tril(diagonal=T_past)
```
>
> 1. Find the bug and explain why the prompt call hid it.
> 2. After the fix, the loop processes the prompt and generates 4 tokens in total (the first comes from the prompt call). How long are `ids` and the cache?

> [!check]- Answer & Why
>
> 1. **The position offset is missing.** It should be `torch.arange(T_past, T_past + T_new, device=ids.device)`. On the prompt call $T_\text{past}=0$, so both versions give positions 0 to 5. The first decode token should be at position 6 but gets position 0. The mask is correct, and nothing crashes because every shape is valid.
> 2. `ids` has **10** tokens and the cache has **9**. The fourth generated token has been chosen but not yet processed.

> [!question] Problem 3: Same model, different dial  
> At $\tau=1$, the next-token probabilities are A 0.50, B 0.30, C 0.15, D 0.05. Temperature is applied before top-p, with $p=0.75$.
>
> 1. Which tokens survive at $\tau=1$, and with what probabilities?
> 2. What changes at $\tau=0.25$?
> 3. You change $\tau$ halfway through a generation. Must you discard the KV-cache?

> [!check]- Answer & Why
>
> 1. A alone totals 0.50, so B is also needed, giving 0.80. Renormalized: **A 0.625, B 0.375**.
> 2. Since $\tau = 0.25$, each probability is raised to the power $1/\tau = 4$ and then renormalized. A becomes about **0.88**, which already reaches 0.75. Only A survives, so this step behaves like greedy.
> 3. **No.** Temperature acts on the logits after the model has run. History, positions and weights are unchanged, so the cached $K, V$ remain valid.

> [!question] Problem 4: Where did the memory go?  
> A model has $L=6$, $d=512$, $H=8$, $d_h=64$, $V=32{,}000$, with 4 bytes per number for weights and cache. Use this chapter's cost formulas.
>
> 1. At $B=8$ and $T=1024$, which is larger, the weights or the cache?
> 2. At $t=T=1024$, how much attention arithmetic does a cached step save compared with recomputing the full sequence?
> 3. Does processing a token alone at decode time mean other positions no longer affect it?

> [!check]- Answer & Why
>
> 1. Weights: $(12 \cdot 6 \cdot 512^2 + 32000 \cdot 512) \cdot 4 \approx$ **141 MB**. Cache: $2 \cdot 6 \cdot 8 \cdot 8 \cdot 1024 \cdot 64 \cdot 4 \approx$ **201 MB**. The cache is larger.
> 2. Per layer, full recomputation costs $2T^2d$ and a cached step costs $2td$. The ratio is $T =$ **1024**. This compares attention score and value-mixing arithmetic only, not total running time.
> 3. **No.** Its query still attends to all cached keys and values. The FFN treats it alone, but attention carries information from the history.

### Novel Transfer Challenge

> [!question] The shared manual  
> A service answers questions about one fixed 4,000-token manual. Each request contains the manual, then a question of about 50 tokens, then an answer of up to 200 tokens. Ten users are active at once. The model is the one in Problem 4, with a position table large enough for these lengths.
>
> A teammate proposes: "Process the manual once and let every request reuse its cache."
>
> 1. Why can this be valid?
> 2. Estimate peak cache memory with and without one shared copy of the manual.
> 3. Product wants today's date added. Should it go before or after the manual?
> 4. The weights are updated overnight. What happens to the shared cache?
> 5. Design a test that would catch a broken implementation.

> [!check]- Answer & Why
>
> 1. All requests start with the **same tokens at the same positions**, under the same weights. The causal mask means a user's later question cannot change the manual's keys or values. Each question starts at position 4,000 and may attend to the whole manual.
> 2. Each token costs $2 \cdot 6 \cdot 512 \cdot 4 = 24{,}576$ bytes.
>    - Without sharing: $10 \times 4250 \times 24{,}576 \approx$ **1.04 GB**.
>    - With sharing: $(4000 + 10 \times 250) \times 24{,}576 \approx$ **160 MB**.
>
>    The saving requires the implementation to keep **one physical copy**. Concatenating the manual's cache into a new tensor for each user would reuse the computation but lose most of the memory saving.
> 3. **After.** A date at the front changes the first token, so the unchanged prefix is empty and the cache must be rebuilt whenever the date changes. After the manual, the 4,000-token prefix stays reusable, and only the date and later tokens are processed. The date's tokens shift the question to later positions.
> 4. **Discard and rebuild it.** The stored $K, V$ came from the old weights.
> 5. Interleave two users with different questions. At each step, compare each user's cached logits with a full uncached run on that user's sequence, within a small floating-point tolerance. Include both one-token and multi-token appends. Interleaving exposes one user's tokens leaking into the shared prefix, and the logit comparison exposes wrong offsets or masks that shape tests miss.
