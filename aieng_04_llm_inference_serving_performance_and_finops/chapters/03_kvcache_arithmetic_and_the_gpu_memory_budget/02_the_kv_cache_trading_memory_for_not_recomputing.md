## The KV Cache: Trading Memory for Not Recomputing

### Advance Organizer

You already have two pieces of the picture:

- **Decode is bandwidth-limited:** producing one token means reading all the model weights from GPU memory for very little arithmetic.
- **Attention looks back:** each token's *query* vector is compared with the *key* vectors of itself and earlier tokens, and the results decide how to mix their *value* vectors.

This raises a practical question. If every new token looks back at all earlier tokens, where do their keys and values come from? The server can **recompute** them on every step, or **store** them once and **reuse** them.

A store of already-computed results, kept so they need not be computed again, is called a **cache**. The one holding keys and values is the **KV cache**. It buys speed with GPU memory (VRAM), and the amount of memory it takes keeps growing while a request runs.

In this unit, **step $n$** means the model pass that produces output token number $n$. Step 1 is therefore the pass over the prompt (prefill).

> [!question] Entry Prediction  
> One request has a 2,000-token prompt. The server has produced 999 output tokens and is about to run step 1,000.
>
> Use this hardware card:
>
> - Each token needs 16 GFLOP of weight arithmetic.
> - The weights occupy 16 GB.
> - The GPU does 200 TFLOP/s and reads memory at 1,000 GB/s.
>
> If the server saved **nothing** from earlier steps:
>
> 1. How many tokens must go through the layers at step 1,000?
> 2. Compared with a server that saves keys and values, is this step about the same, about 15× slower, or about 3,000× slower?

> [!check]- Answer & Why
>
> 1. **2,999 tokens:** 2,000 prompt tokens plus the 999 generated so far. The new token has to look back at all of them, and without saved keys and values the only way to get them is to run those tokens through the layers again.
> 2. **About 15× slower.** The token count is about 3,000× larger, but the time is not. A one-token step leaves the GPU's arithmetic units mostly idle while it waits for weights to arrive. A 2,999-token pass shares one read of the weights and keeps the arithmetic units busy. The worked example below shows the calculation.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what the server would log

This is an illustrative trace computed from the hardware card, not a measurement. The request runs alone on the GPU.

```text
prompt_tokens=2000   output_tokens=1000

          ---- reuse OFF ----     ---------- reuse ON ----------
step      tokens in  step time    tokens in  step time  stored per layer
   1        2,000      160 ms       2,000      160 ms        2,000
   2        2,001      160 ms           1       16 ms        2,001
 100        2,099      168 ms           1       16 ms        2,099
 500        2,499      200 ms           1       16 ms        2,499
1000        2,999      240 ms           1       16 ms        2,999
```

With reuse off, each step is slower than the one before. With reuse on, only one token enters the layers per step, but the last column keeps climbing. That column is the price. The 16 ms values are lower bounds, for a reason covered below.

#### Recompute vs reuse on one sentence

Treat each word as one token (real tokenizers may split differently). The prompt is "The cat sat", and the model goes on to produce "on", "the", "mat".

| Step produces | Recompute: tokens run through the layers | Reuse: tokens run through the layers | Reuse: stored tokens read back |
| --- | --- | --- | --- |
| "on" | The, cat, sat | The, cat, sat | none yet |
| "the" | The, cat, sat, on | **on** | The, cat, sat |
| "mat" | The, cat, sat, on, the | **the** | The, cat, sat, on |

The first row is identical because there is nothing to reuse yet. After that, recompute repeats old work, while reuse handles only the newest token.

#### Representational: the filing cabinet

Picture one request's KV cache as a cabinet with **one drawer per layer**. Each time a token is processed, every drawer receives a **key card** and a **value card** for that token. That pair in one drawer is a **slice**. Cards for **prompt tokens** go in during prefill, and cards for **generated tokens** follow one step at a time.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A three-drawer cabinet. Each drawer holds a row of paired key and value cards, coloured by prompt or generated token, while one new pair is added to every drawer at once.](Attachments/ch03_it02_v1.png)
*One request's KV cache: every processed token adds a key and value pair to every layer's drawer.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

The cabinet maps like this: cabinet = one request's cache, drawer = layer, card pair = slice. The analogy breaks in one important place. You normally open a filing cabinet to find *one* card, but attention reads **every** card in the drawer on every step.

The same idea as a grid, for a toy 3-layer model after processing "The cat sat on":

|  | The | cat | sat | on (newest) |
| --- | --- | --- | --- | --- |
| **Layer 3** | K, V | K, V | K, V | **K, V** |
| **Layer 2** | K, V | K, V | K, V | **K, V** |
| **Layer 1** | K, V | K, V | K, V | **K, V** |

Each new token adds **one column**, which means one slice in every layer.

Here is what one step with reuse does:

```mermaid
flowchart TD
    A["Newest token enters the layers"] --> B["Layer 1: compute its query, key and value"]
    B --> C["Add its key and value to the Layer 1 store"]
    S["Layer 1 store: slices of earlier tokens"] --> C
    C --> D["Compare its query with all stored keys and mix the stored values"]
    D --> E["Repeat in every later layer, each with its own store"]
    E --> F["Pick the next token"]
    F -->|"it becomes the newest token"| A
```

#### Worked example: the cost of step 1,000

The model has 8 billion weights at 2 bytes each, which gives the 16 GB and 16 GFLOP on the hardware card.

**Without the cache**

1. **Count the tokens.** $2{,}000 + 999 = 2{,}999$. All of them are needed because the new token looks back at all of them.
2. **Estimate arithmetic time.** One token takes $16 \text{ GFLOP} \div 200 \text{ TFLOP/s} = 0.08$ ms. So $2{,}999 \times 0.08 \approx 240$ ms.
3. **Estimate weight-reading time.** $16 \text{ GB} \div 1{,}000 \text{ GB/s} = 16$ ms. The tokens are processed in parallel, so they share this read.
4. **Take the slower limit.** 240 ms. This step behaves like a long prefill: it is compute-limited.

**With the cache**

1. **Count the tokens.** Only output token 999 enters the layers.
2. **Arithmetic time.** 0.08 ms.
3. **Weight-reading time.** 16 ms.
4. **Take the slower limit.** At least 16 ms. The step is bandwidth-limited.

The ratio is $240 \div 16 = 15$. This estimate counts only weight arithmetic and weight reads. It leaves out the arithmetic of the look-back itself and, with the cache, the time to read the stored slices.

**Over the whole request**, the recompute pass grows evenly from 2,000 to 2,999 tokens, so you can use the average:

$$
\frac{2{,}000 + 2{,}999}{2} \times 1{,}000 = 2{,}499{,}500 \text{ token passes}
$$

At 0.08 ms each, that is about **200 seconds**. With the cache it is $160 + 999 \times 16 \approx 16{,}100$ ms, or about **16 seconds**.

> [!question] Faded example: your turn  
> Use the same model and GPU. The prompt is now 5,000 tokens, and you are at step 200.
>
> 1. Without the cache, how many tokens go through the layers?
> 2. How long does that step take?
> 3. With the cache, what is the lower bound, and how many slices does each layer hold after the step?

> [!check]- Answer & Why
>
> 1. $5{,}000 + 199 = 5{,}199$. Output token 200 is being produced now, so only 199 generated tokens exist to be processed.
> 2. $5{,}199 \times 0.08 \approx 416$ ms. This far exceeds the 16 ms weight read, so arithmetic sets the time.
> 3. At least 16 ms, with **5,199 slices per layer**: one for each token processed. Token 200 has been chosen but has not yet gone through the layers. The step is about 26× faster than recomputing.

#### The abstract rule

> **Once a token has been processed, its key and value in every layer stay the same as long as that token and all tokens before it stay the same. So compute them once, store them, and reuse them.**

For step $n \ge 2$ with a $P$-token prompt:

|  | Tokens run through the layers | What is stored |
| --- | --- | --- |
| Recompute | $P + n - 1$ | nothing carried between steps |
| Reuse | 1 | one slice per layer for every token processed so far |

### First-Principles Mechanism & Misconceptions

#### Why reuse is safe

A token looks only **backward**, never forward.

- In layer 1, a token's key and value come from that token and its position.
- In layer 2, they come from layer 1's output for that token, which depends only on it and earlier tokens.
- The same argument repeats up the stack.

Adding a later token therefore changes nothing already stored. The weights are also fixed while serving. Reuse is not a shortcut that lowers quality: it gives the same result as recomputing, apart from possible tiny rounding differences.

**Why are queries not stored?** A query is a token's own question about the past. It is used when that token is processed and never again. Later tokens bring their own queries, but they need the old keys and values.

#### Boundaries of the trade

- **Step 1 gets no help.** A fresh request has nothing to reuse, so prefill must fill the cache. In this basic form, the cache does not shorten that request's prefill, and so does not improve its time to first token (TTFT). It acts on the later steps, and so on time per output token (TPOT).
- **Changing an earlier token breaks what follows.** Slices before the change remain valid. Slices from the changed token onward do not.
- **Decode cost does not become constant.** Each step still reads all the weights, and also reads the stored slices, which grow with history. That is why 16 ms is a floor.
- **More FLOP/s does not lower that floor.** Doubling arithmetic speed would roughly halve the recompute times, but a one-token step would still wait about 16 ms for the weights alone.
- **The memory must be available.** The slices sit in VRAM beside the weights. The weights stay one size, while the cache grows.

#### Misconception 1: "The KV cache stores answers to repeated questions"

> [!question] Predict  
> A user sends a question and receives the full reply. A minute later the same user sends the identical question as a new request. Under the basic mechanism in this unit, does the KV cache return the earlier reply immediately?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** The KV cache holds vectors of numbers for tokens, not question-and-answer pairs. It serves the look-back inside one request's generation loop, and in this basic form it is freed when the request ends. The second request runs prefill and decode again.
>
> **Repair:** Think "working notes on tokens already processed", not "saved answers". Some servers keep slices longer so a later request starting with the same tokens can reuse them, which a later chapter covers. Even then, the model reuses keys and values, not a finished reply.

#### Misconception 2: "Only prompt tokens occupy cache"

> [!question] Predict  
> A request has a 200-token prompt and produces 4,000 output tokens. Just after the last token is produced, about how many slices does each layer hold: 200, 4,000 or 4,199?

> [!check]- Answer & Why  
> **4,199.**
>
> **Refute:** A generated token becomes the input of the next step. Later tokens must look back at it, so its key and value are stored like any prompt token's. Only the final token is missing, because it is never fed back in.
>
> **Repair:** The cache grows with **every token processed**, prompt or generated. Here the output accounts for about 95% of it.

### Contrasting Cases

| Case | Slices per layer filled by prefill | Added during decode | Total per layer at the end | What reuse buys |
| --- | --- | --- | --- | --- |
| **A: long document, short summary** (8,000 in, 100 out) | 8,000 | 99 | 8,099 | Avoids re-running a long history on 99 steps |
| **B: short instruction, long report** (200 in, 4,000 out) | 200 | 3,999 | 4,199 | Avoids re-running a growing history on 3,999 steps |
| **C: long input, one-token label** (8,000 in, 1 out) | 8,000 | 0 | 8,000 | No later step, so nothing is saved across steps |

A and B both build large caches, but at different times. A takes most of its memory at once during prefill. B starts small and grows while it streams. C shows that using memory and gaining speed from reuse are separate things.

**Non-examples**

| Item | What it holds | Grows as tokens are processed? | Is it the KV cache? |
| --- | --- | --- | --- |
| Model weights | Learned numbers, the same for every request | No | No |
| A gateway that saves finished replies (a *response cache*) | Reply text, looked up by request | Not token by token within a generation | No |
| Stored keys and values in each layer | Vectors for this request's processed tokens | Yes | **Yes** |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain why old keys and values can be reused, and why old queries are not kept.

> [!check]- Answer & Why  
> Tokens look only backward, so appending a new token cannot change the key or value of an earlier one in any layer. They can therefore be computed once. A query is used only for its own token's look-back, so keeping it would serve no later step.

> [!question] 2. Discrimination  
> A conversation history holds 3,000 processed tokens. The application then edits token number 50. How many stored slices per layer are still valid, and why is the answer neither 2,999 nor 0?

> [!check]- Answer & Why  
> **49 slices**, for tokens 1 to 49. They never depended on token 50. Token 50 and every later token did, directly or through what came before them in the layer stack, so the remaining 2,951 must be recomputed. It is not 2,999 because later slices depend on the edit. It is not 0 because earlier slices cannot see forward.

> [!question] 3. Novel transfer  
> The same model and GPU serve one request alone. The telemetry shows:
>
| Step | Step time |
| --- | --- |
| 101 | 88 ms |
| 501 | 120 ms |
| 901 | 152 ms |
>
> What is the likely fault? How long was the prompt? What should a healthy step take at least?

> [!check]- Answer & Why  
> **Likely fault:** keys and values are being recomputed instead of reused. Time rises by the same amount for each added token (32 ms per 400 steps, or 0.08 ms per step), which is exactly the arithmetic cost of one more token pass.
>
> **Prompt length:** at step 101, the pass holds $P + 100$ tokens.
>
> $$
> (P + 100) \times 0.08 = 88 \quad\Rightarrow\quad P = 1{,}000
> $$
>
> **Healthy step:** at least 16 ms, the weight-reading floor, plus some time for reading the stored slices.

> [!question] 4. Spiral link: the one-token-at-a-time loop  
> In the generation loop, the model picks a token, appends it and runs again. With a KV cache, what exactly is fed into the layers on the next turn? When does the picked token's slice come into existence?

> [!check]- Answer & Why  
> Only the **newly picked token** is fed in. The history is still used, but through its stored slices. The picked token's slice is created when that token **goes through the layers** on the next turn, not at the moment it is picked. That is why a final output token that is never fed back has no slice.

### Retention Anchors

**Primitives**

- **KV cache:** stored keys and values, per layer, for tokens already processed.
- **Slice:** one token's key and value in one layer.
- **Recompute vs reuse:** run the whole history again, or run only the newest token and read the rest.

**Causal edges**

- Tokens look only backward → old keys and values do not change → they can be reused.
- Each token processed → one more slice in every layer → more VRAM used.
- Reuse → one token per decode step → the step is limited by memory bandwidth again.
- Longer history → more stored slices to read on each step.

**Refuted**

- "It stores answers." It stores vectors for tokens.
- "Only the prompt takes space." Generated tokens that are fed back take space too.

**Next:** you can now count slices. The next unit reads a real model's configuration file to work out how many bytes one token's slices take.
