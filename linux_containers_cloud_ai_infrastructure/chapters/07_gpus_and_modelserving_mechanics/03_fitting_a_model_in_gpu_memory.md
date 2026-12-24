## Fitting a Model in GPU Memory

> **[Inference] This label covers the whole unit.** The sizes here are estimates from arithmetic, not readings from a GPU. The 3 GiB reserve is a planning assumption, and statements about model behavior are based on observed patterns in published documentation. Confirm any real deployment by measurement.

### Advance Organizer

You are in Chapter 7, on GPUs and model serving. This unit answers a question you face before deploying: **will this model, with this much traffic, fit on this GPU?**

| You already know | One-sentence refresher |
| --- | --- |
| Inside an inference request (ch07.it02) | A model is stored numbers (weights) plus computation; it reads your prompt (prefill), then writes one token (a small piece of text) at a time (decode). |
| Units (ch00.it12) | 1 GB is $10^9$ bytes, while 1 GiB is $1024^3 = 1{,}073{,}741{,}824$ bytes. |
| Rearranging an equation | You can solve an inequality for one unknown, such as the number of requests. |
| GPU memory | It is separate from the computer's main memory (host RAM). |

We build in this order:

1. **Weights**, because they are the fixed cost.
2. **The KV cache**, the memory that grows as requests are served.
3. **Headroom**, what you hold back.
4. **Quantization**, a way to shrink the numbers, which only makes sense once you can count them.

> [!question] Entry Prediction  
> A GPU has 24 GiB of memory. A model's weights take 14.9 GiB, leaving 9.1 GiB. **One** user sends a very long document, and the request reaches 131,072 tokens, the model's stated maximum.
>
> Will it fit? Choose one and write down why:  
> (a) Yes, the weights already fit.  
> (b) No.  
> (c) Yes, because one user is a light load.

> [!check]- Answer & Why  
> **(b) No.** For the model in this unit, that one request needs about 16 GiB of extra working notes, on top of the 14.9 GiB of weights. You will calculate this in Step 2.
>
> If you chose (a) or (c), you counted the cost of *loading* the model but not the cost of *using* it. Load depends on how long requests are, as well as how many there are.

---

### Concrete-to-Abstract Model

#### The grounded case

Our model is **Llama 3.1 8B**. A model ships with a small settings file, often `config.json`, that describes its shape. These are the lines we need:

```json
"num_hidden_layers": 32,
"num_attention_heads": 32,
"num_key_value_heads": 8,
"head_dim": 128,
"torch_dtype": "bfloat16"
```

A publicly posted copy of this configuration lists these values. Each term is explained when we use it. "8B" means about 8 billion parameters. [huggingface](https://huggingface.co/Replete-AI/L3.1-Pneuma-8B/blob/60a51df40436679c16777072624eb38f842e7035/config.json)

Our GPU is a teaching example with exactly **24 GiB** of usable memory.

#### Step 1: Weight memory

A **parameter** (or weight) is one stored number that the model learned. **Precision** is how many bits are used to store each number. 8 bits make 1 byte.

Start tiny. Four numbers in a 16-bit format take $4 \times 2 = 8$ bytes. `bfloat16` is one such 16-bit format. Now scale up:

$$
8{,}000{,}000{,}000 \times 2 \text{ bytes} = 16 \text{ GB} \approx 14.9 \text{ GiB}
$$

The rule is:

$$
\text{weight memory} = \text{number of parameters} \times \text{bytes per parameter}
$$

This cost is paid once when the model loads. One request or six requests share the same weights.

> [!question] Checkpoint 1  
> A model has 3 billion parameters stored at 16 bits. About how many GiB do the weights take?

> [!check]- Answer & Why  
> $3 \times 10^9 \times 2 = 6 \times 10^9$ bytes, which is about **5.6 GiB**. Answering "6 GiB" mixes up GB and GiB. The gap is about 7%, enough to matter when memory is tight.

#### Step 2: KV cache growth

**The problem.** To write the next token, the model looks back at every earlier token in that request. Recalculating information about all of them each time would repeat a great deal of work.

**The fix.** The model saves notes. Its computation is a stack of repeated stages called **layers** (32 here). In each layer, every token gets two lists of numbers:

- a **key**, used to judge how relevant that token is, and
- a **value**, the information it contributes if relevant.

These saved lists are the **KV cache** (key-value cache). Each layer splits them into several parallel parts called **heads**.

```
One new token
 ├─ layer 1:  8 heads × (128 key numbers + 128 value numbers)
 ├─ layer 2:  8 heads × (128 key numbers + 128 value numbers)
 │   ...
 └─ layer 32: 8 heads × (128 key numbers + 128 value numbers)
```

**Count the bytes for one token:**

$$
\underbrace{2}_{\text{key and value}} \times \underbrace{32}_{\text{layers}} \times \underbrace{8}_{\text{KV heads}} \times \underbrace{128}_{\text{numbers per head}} \times \underbrace{2}_{\text{bytes}} = 131{,}072 \text{ bytes} = 128 \text{ KiB}
$$

Use `num_key_value_heads` (8), not `num_attention_heads` (32). Using 32 would overstate this model's cache four times.

**Now let the request grow.** **Context length** is the number of tokens held for one request: the prompt plus everything generated so far.

| Tokens in one request | KV cache for that request |
| --- | --- |
| 1,024 | 0.125 GiB |
| 8,192 | 1 GiB |
| 32,768 | 4 GiB |
| 131,072 | 16 GiB |

**Then add more requests.** **Concurrency** is the number of requests in progress at the same moment. In this estimate, each needs its own cache.

$$
\text{KV memory} = \text{bytes per token} \times \text{tokens per request} \times \text{concurrent requests}
$$

Six requests of 8,192 tokens each need $1 \text{ GiB} \times 6 = 6$ GiB.

> [!question] Checkpoint 2  
> You double the context length *and* double the concurrency. What happens to KV memory? What happens to weight memory?

> [!check]- Answer & Why  
> KV memory becomes **4 times** larger, because the two factors multiply. Weight memory **does not change**, because the model's stored numbers are the same however much traffic arrives.

#### Step 3: Headroom

Weights and cache are not the only things in GPU memory. NVIDIA's documentation for one of its serving products also lists temporary calculation results and communication buffers. [docs.nvidia.com](https://docs.nvidia.com/nim/large-language-models/latest/troubleshooting/memory.html)

**Headroom** is memory you deliberately do not give to weights or cache. In this unit it covers that other working memory plus a safety margin.

We assume **3 GiB**. I cannot verify that this is right for your setup; it is a starting value to replace with a measurement.

#### The structure

```mermaid
flowchart TD
    P["Parameter count"] --> W["Weight memory (fixed)"]
    BW["Bytes per weight"] --> W
    S["Model shape: layers, KV heads, head size"] --> K["KV cache (grows)"]
    BK["Bytes per cache number"] --> K
    T["Tokens per request"] --> K
    N["Concurrent requests"] --> K
    W --> SUM["Total needed"]
    K --> SUM
    H["Headroom (reserved)"] --> SUM
    SUM --> D{"Total at most GPU memory?"}
    D -->|yes| Y["Fits on paper: now measure"]
    D -->|no| X["Change precision, context, concurrency, or GPU"]
```

**The invariant**, the condition that must stay true:

$$
\text{weights} + \text{KV cache} + \text{headroom} \le \text{GPU memory}
$$

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: how many requests can we plan for?

**Given:** 24 GiB card, 16-bit weights and cache, 8,192 tokens per request, 3 GiB headroom.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Reserve headroom | $24 - 3 = 21$ GiB | Set it aside first, so you are not tempted to spend it. |
| 2. Subtract weights | $21 - 14.90 = 6.10$ GiB | Weights are fixed and must load before anything runs. |
| 3. Cost of one request | 128 KiB × 8,192 = 1 GiB | Plan for each request reaching its full length. |
| 4. Divide, round **down** | $6.10 / 1 \rightarrow 6$ requests | A part of a request's cache is not enough. |
| 5. Check | $14.90 + 6 + 3 = 23.90 \le 24$ | A seventh would give 24.90, which is too much. |

**Result:** plan for at most 6 concurrent requests of up to 8,192 tokens. The design must actually keep traffic within those numbers, or the estimate no longer applies.

The same arithmetic as a short script:

```python
GIB = 1024**3

params, layers, kv_heads, head_dim = 8_000_000_000, 32, 8, 128
weight_bytes, kv_bytes = 2, 2          # 16-bit = 2 bytes
tokens, headroom, card = 8192, 3, 24   # headroom and card are in GiB

weights = params * weight_bytes / GIB
per_request = 2 * layers * kv_heads * head_dim * kv_bytes * tokens / GIB

for requests in (1, 6, 7):
    total = weights + per_request * requests + headroom
    verdict = "fits" if total <= card else "does NOT fit"
    print(f"{requests} requests: {total:.2f} GiB, {verdict}")
```

It prints:

```
1 requests: 18.90 GiB, fits
6 requests: 23.90 GiB, fits
7 requests: 24.90 GiB, does NOT fit
```

#### Misconception 1: "If the weights fit, the server can handle any load"

The weights (14.9 GiB) fit on the card in every row below:

| Situation | Weights + cache + headroom | Fits in 24 GiB? |
| --- | --- | --- |
| 1 request, 8,192 tokens | 14.9 + 1 + 3 = 18.9 | Yes |
| 10 requests, 8,192 tokens | 14.9 + 10 + 3 = 27.9 | **No** |
| 1 request, 131,072 tokens | 14.9 + 16 + 3 = 33.9 | **No** |

**Repair:** "the model loads" is a statement about zero traffic. What happens past the limit depends on the serving program: for example, an out-of-memory error, or requests being made to wait.

#### Quantization: shrinking the numbers

**Quantization** means storing numbers with fewer bits. With 4 bits there are only 16 possible patterns, and with 8 bits there are 256, so many different original values must share one stored value.

| Weight precision | Bytes per parameter | Weight memory | Max requests (8,192 tokens, 16-bit cache) |
| --- | --- | --- | --- |
| 16-bit | 2 | 14.9 GiB | 6 |
| 8-bit | 1 | 7.45 GiB | 13 |
| 4-bit | 0.5 | 3.73 GiB | 17 |

[Inference] Real quantized model files are often somewhat larger than this, because they store extra scaling numbers and may keep some parts at higher precision.

Notice that only the **weights** shrank. The cache has its own bytes-per-number term, so it stays at 1 GiB per request unless you also change cache precision.

#### Misconception 2: "Lower precision saves memory with no possible effect on quality"

Here is a toy calculation. A model computes a score from two weights:

|  | Weight A | Weight B | Score = A × 10 − B × 16 |
| --- | --- | --- | --- |
| Original | 0.62 | 0.38 | 6.20 − 6.08 = **+0.12** |
| Rounded to the nearest 0.25 | 0.50 | 0.50 | 5.00 − 8.00 = **−3.00** |

The score changed sign. If the sign decided between two words, the model would now pick the other one. Real quantization methods are far more careful than this toy, but reducing precision still introduces small errors. [huggingface](https://huggingface.co/docs/transformers/quantization/concept_guide)

[Inference] Based on published observations, the size of the effect depends on the method, the model and the task. Hugging Face's comparison reports 8-bit results very close to the 16-bit original, and relatively high accuracy at 4-bit. That is not a promise about your task, so test the quantized model's accuracy on your own work and hardware. [huggingface](https://huggingface.co/docs/transformers/main/en/quantization/selecting)[huggingface](https://huggingface.co/docs/transformers/v5.17.0/quantization/selecting)

#### Faded practice

> [!question] Fill in the blanks  
> Same model and card. Use **8-bit weights**, a **16-bit cache**, **16,384 tokens** per request and 3 GiB headroom.
>
> 1. Memory after headroom: $24 - 3 = 21$ GiB
> 2. Weight memory: ______ GiB
> 3. Left for cache: ______ GiB
> 4. Cache per request: ______ GiB
> 5. Maximum concurrent requests: ______

> [!check]- Answer & Why  
> 2. $8 \times 10^9 \times 1$ byte ≈ **7.45 GiB**.  
> 3. $21 - 7.45 =$ **13.55 GiB**.  
> 4. Twice the tokens of the worked example, so **2 GiB**. The cache is still 16-bit.  
> 5. $13.55 / 2 = 6.77$, rounded down to **6**.
>
> If you got 1 GiB in line 4, you carried over the old context length. If you got 13 requests in line 5, you also halved the cache because the weights were halved.

---

### Confirm by Measurement

The formula is a first pass. On a Linux machine with an NVIDIA GPU and its driver, this prints memory readings once per second until you press Ctrl+C:

```bash
nvidia-smi --query-gpu=memory.total,memory.used --format=csv -l 1
```

`nvidia-smi` is NVIDIA's command-line reporting tool. If your lab VM has no GPU, treat this part as a walkthrough.

1. Record used memory before loading the model.
2. Load the model and record it again.
3. Send your worst case: the planned number of requests, at the planned length, at the same time.
4. Record the highest value, and check the program's log for errors. A once-per-second reading can miss a short spike.

**A trap:** some programs reserve a large block at startup. vLLM, a program that serves models, allocates a large KV cache up front, so `nvidia-smi` shows very high use even when idle. In that case "used" means *reserved*, and you need the program's own logs or reports to learn how much cache is occupied or how much it can hold. [discuss.vllm.ai](https://discuss.vllm.ai/t/active-vs-reserved-gpu-memory/2186.md)

---

### Exit Check (Production & Transfer)

Try these without looking back.

> [!question] 1. Explain the cause  
> A colleague says: "The weights are 14.9 GiB and the card has 24 GiB. We have 9 GiB spare, so we're safe." Explain what is wrong, and list the information you would ask for.

> [!check]- Answer & Why  
> The 9 GiB is not spare. It must hold the KV cache, which grows with tokens per request multiplied by concurrent requests, and also the other working memory and a margin.
>
> Ask for: the longest request allowed (prompt plus output), the number of requests in progress at once, the model's layers, KV heads and head size, the cache precision, and the headroom assumed. Then measure.

> [!question] 2. A new model and card  
> A hypothetical model has 14 billion parameters, 40 layers, 8 KV heads and a head size of 128, with a 16-bit cache. The card has 48 GiB, and you reserve 5 GiB. You need **10 concurrent requests of 16,384 tokens**.
>
> (a) Does it fit with 16-bit weights?  
> (b) Give two ways to make it fit, and what each costs.

> [!check]- Answer & Why  
> **(a)**
>
> - Weights: $14 \times 10^9 \times 2$ bytes ≈ 26.08 GiB.
> - Cache per token: $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$ bytes = 160 KiB.
> - Per request: 160 KiB × 16,384 = 2.5 GiB, so 10 requests need 25 GiB.
> - Total: $26.08 + 25 + 5 = 56.08$ GiB. **It does not fit** in 48 GiB.
>
> **(b)** Any two of these:
>
| Change | New total | What it costs |
| --- | --- | --- |
| 8-bit weights | 43.04 GiB | Possible quality change, so evaluate it. |
| 8,192 tokens per request | 43.58 GiB | Longer documents can no longer be handled. |
| At most 6 concurrent requests | 46.08 GiB | Less traffic served at once. |
| A larger GPU | Still 56.08 GiB, so it needs a card above that | Money and availability. |
>
> Each change targets a different term in the invariant. Choosing between them is a product decision about quality, request length, traffic and cost.

> [!question] 3. Read the evidence  
> Right after startup, with no requests, `nvidia-smi` shows 21.6 GiB used on a 24 GiB card. The weights are 14.9 GiB. A teammate concludes there is a memory leak. What do you say?

> [!check]- Answer & Why  
> That conclusion does not follow. The program may have **reserved** memory for the KV cache in advance: 21.6 GiB is 90% of 24 GiB, which fits that pattern. Check the program's memory settings and startup log. A leak would need evidence such as use that keeps rising over time without being released under comparable load.

---

### Retention Anchors

**Core primitives**

- **Weights:** parameters × bytes per parameter. Fixed once loaded.
- **KV cache:** $2 \times \text{layers} \times \text{KV heads} \times \text{head size} \times \text{bytes} \times \text{tokens} \times \text{requests}$.
- **Quantization:** fewer bits per number, so less memory, with possible quality effects.
- **Headroom:** memory held back for what the other terms do not cover.

**Causal edges**

- Longer requests → bigger cache.
- More concurrent requests → bigger cache.
- Fewer weight bits → smaller weight memory → more room for cache.

**Where the estimate can break**

- [Inference] Some model designs store or reuse the cache differently, so this formula can overstate or miss what they use.
- Other programs using the same GPU take memory you did not count.
- Splitting one model across several GPUs is not covered here.
- The cgroup limit `memory.max` counts host memory, not the GPU's own memory. A GPU running out is therefore a different failure from the exit-code-137 kill you studied.
- Fitting says nothing about **speed**. Next, ch07.it04 looks at what happens to speed when requests share a GPU.

**Your progression:** you started by counting stored numbers, added the notes each request accumulates, reserved a margin, and then saw what changing the size of each number buys and risks.
