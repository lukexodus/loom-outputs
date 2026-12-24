## Chapter 8 Synthesis: Fine-Tuning, Scaling, and Quantization

The chapter answers one question: **how do you adapt and run a large model with limited data, memory and compute, and how do you check what you lost?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Pretrained checkpoint + matching tokenizer"] --> C{"What may change?"}
    C --> F["Freeze selected parameters"]
    C --> L["LoRA: freeze W, train A and B"]
    C --> Full["Train all parameters"]

    D["Prompt and response pairs"] --> T["Template, encode, pad"]
    T --> M["Mask ungraded labels with -100"]
    M --> Loss["Shift once, sum loss over N graded tokens"]

    F --> Loss
    L --> Loss
    Full --> Loss

    Loss --> Fit{"Fits in memory?"}
    Fit -->|"batch too large"| Acc["Micro-batches + accumulation"]
    Fit -->|"number format"| MP["Mixed precision, scaler for float16"]
    Fit -->|"model or state too large"| Par["Parallelism or sharding"]
    Fit -->|"yes"| Step["One optimizer step"]
    Acc --> Step
    MP --> Step
    Par --> Step

    Step --> Eval["Measure source and target, before and after"]
    Eval --> Q["Quantize for inference"]
    Q --> R["Report quality, memory and speed"]

    L -.->|"4-bit frozen base"| QL["QLoRA"]
    QL -.-> Loss
    S["Scaling-law fit + compute budget"] -.->|"guides size N and tokens D when pretraining"| P
```

### Side-by-Side Discrimination Table

| Confusable pair | First idea | Second idea | Failure if confused |
| --- | --- | --- | --- |
| Freezing vs LoRA | **Freezing** stops updates to selected parameters | **LoRA** freezes $W$ and adds a trainable low-rank change | Assuming either one guarantees no forgetting |
| `attention_mask` vs `-100` | The mask controls what is **seen** | `-100` in `labels` controls what is **graded** | Padding is graded, or `<eos>` is never learned |
| `float16` vs `bfloat16` | `float16` has a narrow range, so use `GradScaler` | `bfloat16` has a wide range but coarser rounding | Small gradients vanish, or a scaler is expected to fix forward overflow |
| Accumulation vs data parallelism | **Accumulation** combines micro-batches over time | **Data parallelism** combines workers at the same time | Averaging means with unequal token counts |
| Data vs tensor vs pipeline parallelism | **Data** splits examples | **Tensor** splits inside a layer; **pipeline** splits the layer sequence | Expecting data parallelism to shrink the model on each GPU |
| Mixed precision vs quantization | **Mixed precision** uses lower-precision floats for suitable operations | **Quantization** stores integer codes with scales | Expecting mixed-precision training to produce an `int8` model |
| Weight-only vs activation quantization | **Weight-only** keeps activations in float | **Activation** quantization needs scales for activations, often from calibration | Forgetting that the KV cache may stay large |
| Symmetric vs asymmetric | Zero-point is 0; suits data centred on zero | Nonzero zero-point; suits one-sided data | Wasting codes on values that never occur |
| Per-tensor vs per-channel | One scale for everything | One scale per channel | One large channel erases detail in small ones |
| LoRA vs QLoRA | Adapters on a higher-precision base | Adapters on a frozen 4-bit base | Thinking the adapters themselves must be 4-bit |

### Interleaved Practice Set

> [!question] Problem 1: Two GPUs, four unequal micro-batches  
> You use data parallelism on 2 GPUs, with 2 micro-batches each. PyTorch DDP **averages** gradients across the 2 workers.
>
| GPU | Micro-batch | Graded tokens | Mean loss |
| --- | --- | --- | --- |
| 0 | a | 10 | 2.0 |
| 0 | b | 30 | 1.0 |
| 1 | c | 20 | 3.0 |
| 1 | d | 40 | 0.5 |
>
> 1. What is the correct loss for the effective batch?
> 2. What do you get by averaging the four means?
> 3. What value should each micro-batch call `backward()` on?

> [!check]- Answer & Why
>
> 1. The loss sums are 20, 30, 60 and 20, for a total of 130. $N = 100$, so the loss is **1.30**.
> 2. $(2.0 + 1.0 + 3.0 + 0.5)/4 = 1.625$. This is wrong because it gives 10 tokens the same weight as 40.
> 3. Call `backward()` on `2 * loss_sum / 100`. The factor 2 cancels DDP's division by the number of workers.
>
> $N$ is the count across **both** GPUs and **all** micro-batches, so the workers must combine their counts. Masked tokens (`-100`) are not part of $N$.

> [!question] Problem 2: "It's frozen, so it's safe"  
> A linear layer has a $4096 \times 4096$ weight. You freeze the whole base model, add rank-8 LoRA with $B = 0$, and train on customer-support data.
>
> 1. How many values does this adapter train, compared with $W$?
> 2. What gradient does $A$ receive on the very first backward pass?
> 3. A teammate says, "The base is frozen, so general ability cannot drop." Are they right?

> [!check]- Answer & Why
>
> 1. $2 \times 8 \times 4096 = 65{,}536$ values, compared with $16{,}777{,}216$. That is about **0.39%**.
> 2. **Zero.** The gradient reaching $A$ passes through $B$, which is zero. $B$ learns first.
> 3. **No.** The adapter sits on the source path, so once $B$ is nonzero, source outputs can change. Measure source and target before and after training.
>
> Because $W$ itself is untouched, you can disable an unmerged adapter and get the original behaviour back. This assumes nothing else on the path changed, including buffers, and the model is in evaluation mode.

> [!question] Problem 3: The model that never stops talking  
> Your tokenizer uses the same ID for `<pad>` and `<eos>`. One right-padded example looks like this:
>
> 
>
```text
tokens:         <user>  Hi  <asst>  Hello  !  <eos>  <pad>  <pad>
attention_mask:    1     1     1      1    1    1      0      0
```
>
> Your code is `labels[input_ids == pad_token_id] = -100`, followed by masking the prompt. Training loss falls, but replies never stop. Why, and how do you fix it?

> [!check]- Answer & Why  
> Masking by token ID also masks the **real** `<eos>`, so the model is never graded on stopping.
>
> Mask by position instead:
>
> 
>
```python
labels = input_ids.clone()
labels[attention_mask == 0] = -100   # padding only
labels[:, :3] = -100                 # this example's prompt
```
>
> This assumes your loss function does the shift, so do not shift here. After the shift, the outputs at `<asst>`, `Hello` and `!` are scored against `Hello`, `!` and `<eos>`.
>
> At inference, the prompt should end exactly at `<asst>`. A falling loss could not reveal this bug, so decode the scored tokens and read them.

> [!question] Problem 4: The outlier and the memory bill  
> A weight matrix has these two rows (output channels):
>
> 
>
```text
row 0: [0.52,  -1.0, 0.04]
row 1: [3.0,  -12.7, 6.0 ]
```
>
> 1. With one symmetric `int8` scale, what does row 0 become after quantizing and dequantizing?
> 2. What changes with one scale per row?
> 3. A model has 8 billion `float16` weights and a 6 GB `float16` KV cache. How much total memory does `int8` weight-only quantization save? Ignore scales and other overhead.

> [!check]- Answer & Why
>
> 1. $s = 12.7/127 = 0.1$. The codes are `[5, -10, 0]`, giving **`[0.5, -1.0, 0.0]`**. The value 0.04 is lost entirely: a small absolute error, but a 100% relative error.
> 2. $s_0 = 1.0/127$. The codes are `[66, -127, 5]`, giving about `[0.520, -1.0, 0.039]`. For this matrix, compute the scales with `amax(dim=1, keepdim=True)`.
> 3. Weights go from 16 GB to 8 GB. The total goes from 22 GB to 14 GB, a saving of about **36%**, not 50%, because the cache did not shrink.
>
> None of this shows that the model got faster or kept its quality. Measure both.

### Novel Transfer Challenge

> [!question] The offline ship assistant  
> A research ship wants an offline assistant that turns crew notes into structured log entries. You have:
>
> - A pretrained model with 7 billion weights, stored in `float16`
> - 3,000 (note, log entry) pairs, about 500 tokens each
> - One 16 GB GPU for training, and one 8 GB GPU on the ship
>
> A colleague proposes: "Train a 1-billion-parameter model from scratch with a budget of $6 \times 10^{18}$ FLOPs. Scaling laws say it will work. Then we simulate `int8` on the server and report its speed."
>
> 1. Find the flaws in the proposal.
> 2. Propose a better training and deployment plan.
> 3. What must you measure before the ship leaves?

> [!check]- Answer & Why  
> **1. Flaws**
>
> - With $C \approx 6ND$, the budget gives $D = 10^9$ tokens. The pairs hold only about $1.5 \times 10^6$ tokens, roughly 667 times fewer. Repeating them that often invites memorization.
> - A scaling law fitted on other data, tokenizers or recipes may not apply. It also does not promise success on your log format.
> - A simulated format can estimate quality, but not real speed or memory.
>
> **2. A reasonable plan**
>
> - Try **QLoRA** first. The 4-bit base weights take about 3.5 GB, compared with 14 GB in `float16`.
> - Check that the full training run fits in 16 GB, including activations, adapters and optimizer state. If it does not, reduce the micro-batch and accumulate.
> - Use the matching tokenizer and template. Grade only the log entry and its `<eos>`.
> - On the 8 GB GPU, 4-bit weights leave far more room for the KV cache and runtime than `int8` weights, which alone need about 7 GB.
> - Deploy exactly what you evaluated. Merging adapters into a quantized base and quantizing again can change the outputs.
>
> **3. Before departure**
>
> - Held-out quality on log entries, such as correct fields and values, and not only perplexity
> - General ability before and after adaptation
> - Peak memory with the longest realistic note and reply
> - Speed on the ship's GPU type, with the real kernel, batch size and context length
> - A from-scratch or unadapted baseline as a control, so you know what adaptation actually gained
>
> QLoRA is a starting hypothesis, not a guaranteed winner. The measurements decide.
