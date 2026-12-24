## Chapter 6 Synthesis: Tokens, Embeddings, and Self-Attention

This chapter answers one question: **given the text so far, what comes next?** Each model in it addresses a limit of the one before.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Text as bytes"] -->|"byte-pair merges, in training order"| B["Token IDs"]
    B -->|"shift by one"| C["Input and target pairs"]
    B --> D["Bigram model: table of counts"]
    B -->|"row lookup"| F["Embeddings (B,T,C)"]
    D -->|"only 1 token of memory"| E["Fixed-window LM: concatenate last n embeddings"]
    F --> E
    E -->|"blind beyond n tokens"| G["Attention: soft lookup with Q, K, V"]
    F --> G
    P["Learned position: added to embeddings"] --> F
    R["RoPE: rotates Q and K"] --> G
    G --> H["Divide by sqrt(d_k), mask future, softmax"]
    H --> I["Multi-head: several lookups in parallel"]
    I --> J["Output layer: V logits per position"]
    C -->|"targets"| L["Mean negative log-likelihood and perplexity"]
    D --> L
    E --> L
    J --> L
```

### Side-by-Side Discrimination Table

| Confusable pair | A: what it is and when to use it | B: what it is and when to use it | Failure if you mix them up |
| --- | --- | --- | --- |
| **Token ID** vs **embedding** | An integer that names a chunk of bytes | A trainable vector looked up by that ID | Treating ID 500 as "close to" ID 501 in meaning |
| **Bigram** vs **fixed window** vs **attention** | Bigram uses 1 token; a fixed window uses exactly the last $n$, each in its own slot | Attention takes a weighted average over all visible tokens, with weights that depend on the input | Expecting more width or training to recover a token the model never receives |
| **Embedding lookup** vs **soft lookup** | Picks exactly one row, chosen by ID | Blends values, weighted by query-key match | Expecting attention to return one stored value unchanged |
| **Learned projections** vs **attention weights** | Parameters that training updates | Numbers computed fresh for each input | Looking for the weight matrix $\alpha$ among the saved parameters |
| **Causal mask** vs **position information** | Controls *which* tokens are visible | Lets the model tell *in what order or how far apart* they are | Assuming a masked layer already knows word order |
| **Learned position** vs **RoPE** | Adds a row chosen by absolute position | Rotates $q$ and $k$, so the score depends on the gap | Thinking RoPE adds a vector to the embedding |
| **$\sqrt{d_k}$ scaling** vs **masking** | Controls how sharp the weights are | Removes future tokens before softmax | Zeroing after softmax, which leaves future scores in the denominator |
| **Splitting heads** vs **reshaping to the same shape** | `view(B,T,h,d)` then `transpose` keeps each token together | `view(B,h,T,d)` directly regroups numbers across tokens | Correct shapes with scrambled content |
| **Per-token** vs **per-byte perplexity** | Fine when the tokenizer and text are the same | Needed when tokenizers differ | Picking the worse model |

### Interleaved Practice Set

> [!question] Problem 1: Which model is better?  
> Two models are scored on the **same 1,000-byte text**. Losses use natural logs.
>
| Model | Tokens in the text | Mean loss per token |
| --- | --- | --- |
| A | 400 | 2.0 |
| B | 250 | 3.0 |
>
> A teammate picks A because $e^{2} \approx 7.4$ is much lower than $e^{3} \approx 20.1$. Do you agree?

> [!check]- Answer & Why  
> **No. B is better on this text.**
>
> The models make different numbers of predictions, so compare the total loss, or the loss per byte:
>
> - A: $400 \times 2.0 = 800$ total, or $0.80$ per byte, giving per-byte perplexity $e^{0.80} \approx 2.23$.
> - B: $250 \times 3.0 = 750$ total, or $0.75$ per byte, giving per-byte perplexity $e^{0.75} \approx 2.12$.
>
> B assigns a higher probability to the text as a whole. Each of its predictions is harder because each token covers more bytes on average (4 versus 2.5).

> [!question] Problem 2: Who can tell these apart?  
> Consider the prompts `dog bites man and` and `man bites dog and`. Each word is one token. Which of these models **can** give different next-token predictions for the two prompts?
>
> 1. A bigram model
> 2. A fixed-window neural LM with $n = 4$
> 3. One causal self-attention layer with no position information, followed by an output layer

> [!check]- Answer & Why  
> **Only model 2.**
>
> 1. **Bigram: no.** It sees only `and`, which is the same in both.
> 2. **Fixed window: yes.** Concatenation gives each position its own slot, so `dog` in slot 1 and `man` in slot 1 produce different inputs.
> 3. **Attention without position: no.** The last token has the same query in both prompts. It sees the same set of keys and values, only reordered, and a weighted sum does not care about order.
>
> The causal mask does not rescue model 3, and neither does adding heads. Give it learned positions or RoPE. Note the lesson: a more flexible model can lack something a simpler one has.

> [!question] Problem 3: Compute the masked output  
> You are computing the output for position 1 (the second of 3 tokens), with $d_k = 4$.
>
> - Raw scores $q \cdot k_i$: `[0, 2, 6]`
> - Values: $v_0 = [4, 0]$, $v_1 = [0, 2]$, $v_2 = [10, 10]$
>
> (a) Find the correct causal output.  
> (b) A buggy version applies softmax to all three scaled scores and *then* zeroes the future weight. What does it output, and why is that a leak even though $v_2$ is never used?

> [!check]- Answer & Why  
> **(a)** Scale by $\sqrt{4} = 2$ to get `[0, 1, 3]`. Mask to get `[0, 1, -inf]`. Softmax gives weights $\approx [0.269, 0.731, 0]$.
>
> $$
> o \approx 0.269\,[4,0] + 0.731\,[0,2] = [1.08,\ 1.46]
> $$
>
> **(b)** Softmax over `[0, 1, 3]` gives $\approx [0.042, 0.114, 0.844]$. Zeroing the last weight leaves `[0.042, 0.114, 0]`, so the output is $\approx [0.17,\ 0.23]$.
>
> The row no longer sums to 1. It also leaks: the future key $k_2$ set the score 6, which is in the denominator. Change token 2 and the output at position 1 changes.

> [!question] Problem 4: All tests pass  
> Here `C = h * d`, with `B=2, T=5, h=3, d=4`.
>
> 
>
```python
q = self.q(x).view(B, h, T, d)
k = self.k(x).view(B, h, T, d)
v = self.v(x).view(B, h, T, d)
# scaled, causally masked attention gives `out` with shape (B, h, T, d)
out = out.view(B, T, C)
```
>
> The output shape is right, every weight row sums to 1, future weights are 0, and the future-edit test (change a later token, check that earlier outputs stay the same) passes. Is the layer correct?

> [!check]- Answer & Why  
> **No. The heads are scrambled.**
>
> `view` keeps the numbers in memory order and only redraws the boundaries. Each token has 3 chunks of 4 numbers. Head 0's five "positions" are therefore:
>
> - three chunks from token 0,
> - then two chunks from token 1.
>
> So head 0 attends across chunks of the same token and never sees tokens 2 to 4.
>
> **Why the causality test still passes:** the merge undoes the layout in the same memory order, and attention only looks at earlier chunks. Earlier chunks never belong to later tokens.
>
> **Fix:** split with `view(B,T,h,d).transpose(1,2)` and merge with `transpose(1,2).reshape(B,T,C)`. **Catch it** by comparing against a per-head loop.

### Novel Transfer Challenge

> [!question] The factory monitor  
> A machine emits a stream of events drawn from 200 names, such as `VALVE_OPEN`, `PUMP_ON`, and `ALARM_3`. You must predict the next event **live**. Two facts about the machine:
>
> - Opening the valve before starting the pump leads to different behavior than the reverse order.
> - About 50 events after `ALARM_x`, a matching `RESET_x` occurs.
>
> 1. What would you use as a token, and what baseline would you build first?
> 2. Would a fixed-window model with $n = 8$ handle the reset rule?
> 3. What does an attention model need in order to handle both facts while running live?
> 4. A colleague's attention model reaches a validation perplexity of 1.05 but performs badly live. What do you check first?

> [!check]- Answer & Why  
> **1. Tokens and baseline.** A sensible choice is one token per event name, because events are the units you care about. Reserve a special "unknown" token for new events. Byte-level BPE is an alternative that can spell unseen names, at the cost of several predictions per event.
>
> Start with a bigram model: a $200 \times 200$ count table. Smooth it, so an unseen pair does not make perplexity infinite. Score every later model on the same data with the same tokenizer.
>
> **2. Fixed window.** No. The alarm is about 50 events back, outside the input. Two histories with the same last 8 events get the same prediction, however long you train.
>
> **3. What attention needs.**
>
> - A context long enough to include the alarm, with training sequences comfortably longer than 50.
> - A causal mask, because the future does not exist when running live.
> - Position information (learned or RoPE), so that valve-then-pump differs from pump-then-valve.
>
> This gives the model *access* to the facts. It still has to learn to use them, so test reset cases separately. An average perplexity can hide failures on rare events.
>
> **4. Suspect future leakage.** A perplexity of 1.05 means the model puts about 95% probability (geometric mean) on each true next event, which is suspicious for a real machine.
>
> Training and offline validation process whole sequences at once, and the target for position $t$ sits at input position $t+1$. With a missing or wrong mask, the model can copy the answer. Live, that answer is not there.
>
> Run the future-edit test in **both** training and evaluation modes. If it passes, check other causes, such as live data being tokenized differently or differing from the validation data.
