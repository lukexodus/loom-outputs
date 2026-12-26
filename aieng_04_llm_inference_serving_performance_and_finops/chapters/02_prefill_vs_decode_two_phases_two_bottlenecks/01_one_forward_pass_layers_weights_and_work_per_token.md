## One Forward Pass: Layers, Weights, and Work per Token

### Advance Organizer

You have already read request timelines, and you have seen prefill and decode as two separate intervals on them. This chapter explains why those intervals behave differently. The first step is to size the work: **how much does the GPU have to do to add one token to a response?**

Capacity and cost estimates depend on this number. A gateway log counts tokens, but it does not show the data and arithmetic behind each one.

Two refreshers:

- **Which limit binds:** a chip has a compute speed limit and a memory-traffic speed limit, and the slower one sets the runtime.
- **The token loop:** a model produces one token (a word or word piece), appends it to the text, and repeats.

Here is an illustrative log record:

```json
{"request_id": "r-7f3a", "model": "8b-chat", "dtype": "BF16",
 "prompt_tokens": 900, "output_tokens": 200, "status": 200}
```

This unit sizes the work for one loop step that adds one token. The cost of handling the 900 prompt tokens comes next.

> [!question] Entry Prediction  
> An 8-billion-parameter model stored in BF16 (2 bytes per number) produces the word "the" as its next token. About how much weight data does the GPU read from its memory (VRAM) to do this?
>
> - A. A few kilobytes, only what relates to "the"
> - B. About 0.4 GB, roughly one slice of the model
> - C. About 16 GB, essentially the whole model
> - D. Nothing, because the weights are already loaded
>
> Commit to one answer and a reason.

> [!check]- Answer & Why  
> **C.** "Loaded" means the weights sit in VRAM. The GPU's arithmetic units still have to read them from VRAM to use them. The model also cannot know the word will be "the" until the arithmetic is finished, so it has no way to read only the parts for "the".

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a toy model you can count by hand

A **transformer** is the neural network design behind today's LLMs. For sizing purposes, treat it as a **stack of layers**: blocks of the same shape, applied one after another. Each layer holds weight matrices, and its output is the next layer's input.

A **forward pass** is one trip of data through the whole stack, from input to output. The weights are used but not changed.

Take a toy stack with 3 layers. Each layer is one 4 × 4 matrix, and the data moving through is a vector of 4 numbers.

| Step | What happens | Weights used | FLOPs (2 per weight) |
| --- | --- | --- | --- |
| Layer 1 | matrix × input vector | 16 | 32 |
| Layer 2 | matrix × layer 1 output | 16 | 32 |
| Layer 3 | matrix × layer 2 output | 16 | 32 |
| **One pass** | all three, in order | **48** | **96** |

In BF16, 48 weights take 48 × 2 = **96 bytes**. So one pass reads 96 bytes of weights and does 96 FLOP (floating-point operations: individual multiplies and adds).

Layer 2 cannot start without layer 1's output, and no layer can be left out.

#### Representational: the real stack

A real 8B model has the same structure with far bigger matrices. The figures below use the published shapes of Llama 3.1 8B.

Two new parts sit at the ends:

- The **embedding table** turns the incoming token's ID number into a vector by looking up one row.
- The **output head** is a final matrix that turns the last vector into one score for every token in the vocabulary. The next token is chosen from those scores.

```mermaid
flowchart TD
    A["Latest token ID"] --> B["Embedding table<br/>looks up 1 row"]
    B -->|"vector of 4,096 numbers"| L1["Layer 1<br/>218M weights, all used"]
    L1 --> L2["Layer 2<br/>218M weights, all used"]
    L2 --> M["Layers 3 to 31<br/>same shape, all used"]
    M --> L32["Layer 32<br/>218M weights, all used"]
    L32 --> H["Output head<br/>525M weights, all used"]
    H --> S["One score per vocabulary token"]
    S --> N["Pick the next token"]
    N -.->|"next loop step: a full pass again"| A
```

| Part | Weights stored | Weights read for one new token |
| --- | --- | --- |
| Embedding table (128,256 rows × 4,096) | 525M | 4,096 (one row) |
| 32 layers × 218M | 6,980M | 6,980M |
| Output head (4,096 × 128,256) | 525M | 525M |
| **Total** (a tiny final vector of 4,096 is left out of the rows) | **8,030M** | **about 7,505M** |

Each of the 218M weights in a layer comes from element counts you already know how to do. A layer has two 4,096 × 4,096 matrices, two 4,096 × 1,024, three 4,096 × 14,336, and two small vectors of 4,096.

#### Abstract: the invariant rule

For a model with $N$ parameters stored at $b$ bytes each, processing one new token on its own:

$$
\text{weight bytes read per token} \approx N \times b
$$

$$
\text{FLOPs per token} \approx 2 \times N
$$

For 8B in BF16:

- $8\times10^9 \times 2 = 16 \times 10^9$ bytes, or **about 16 GB** read
- $2 \times 8\times10^9 = 16\times10^9$ FLOP, or **about 16 GFLOP** (billion floating-point operations)

GFLOP is an *amount* of work. FLOP/s is a *rate* of doing it.

This rule counts the whole embedding table, although only one row is read. For the model above, the closer figure is 15 GB and 15 GFLOP. The rule is about 7% high, which is fine for a first estimate.

#### Worked example: request `r-7f3a`

**Question:** For its 200 output tokens, how much weight data is read and how much arithmetic is done? Count one pass per output token.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find $N$ and $b$ | $N = 8\times10^9$, $b = 2$ | The model name gives the size, and `dtype` gives the bytes per weight. |
| 2. Bytes per token | $8\times10^9 \times 2 = 16$ GB | Each weight is read for the pass. |
| 3. FLOPs per token | $2 \times 8\times10^9 = 16$ GFLOP | Each weight takes part in one multiply and one add. |
| 4. Bytes per request | $200 \times 16$ GB $= 3.2$ TB | Every loop step is a new full pass. |
| 5. FLOPs per request | $200 \times 16$ GFLOP $= 3.2$ TFLOP | The same reason applies (1 TFLOP = 1,000 GFLOP). |

The model occupies only 16 GB of VRAM, yet this request causes about 3.2 TB of weight reads. The same 16 GB is read 200 times.

> [!question] Faded example: you finish it  
> A log shows a 13B-parameter BF16 model returning 50 output tokens. Step 1 is done: $N = 13\times10^9$, $b = 2$. Find the bytes and FLOPs per token, then the totals for the request.

> [!check]- Answer & Why
>
> - Per token: $13\times10^9 \times 2 = 26$ GB, and $2 \times 13\times10^9 = 26$ GFLOP.
> - Per request: $50 \times 26$ GB $= 1.3$ TB, and $50 \times 26$ GFLOP $= 1.3$ TFLOP.
>
> Multiply by 50 because each new token needs its own pass. Storage stays at 26 GB however long the response is.

### First-Principles Mechanism & Misconceptions

#### Why every weight is touched

In a matrix–vector product, each output number is one matrix row combined with the whole input vector. Every row produces an output, so every weight is used. The next layer then needs that whole output vector. No step asks which weights are relevant to this word.

The weights also cannot stay close to the arithmetic units between passes. A GPU's **on-chip cache** (a small, very fast memory on the processor itself) holds tens of megabytes, hundreds of times less than 16 GB. So each pass streams the weights from VRAM again.

#### Misconception: "Each new token needs only a small part of the model"

> [!question] Predict  
> Request X's next token is "the". Request Y's next token is a rare chemistry term. Both use the same 8B model. Which pass reads more weights?

> [!check]- Answer & Why  
> **Neither. They read the same amount.** The matrices have the same shapes in both passes. The token is the *result* of the pass, so how easy or rare it turns out to be cannot shrink the work that produced it.

**Refute.** The belief comes from how lookups work. A Python dictionary jumps to one key and ignores the rest. A matrix–vector product has no key to jump to.

**Repair.** Work per token is set by the **model's shape**, not by the token's meaning or difficulty. The embedding table is the one true lookup in this picture.

**Figure: lookup vs. full read (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="100%" role="img">  
<title>Lookup versus full read (svg_diagram)</title>  
<desc>On the left, one row of the embedding table is highlighted. On the right, every row of a layer matrix is highlighted and combines with the whole input vector.</desc>  
<g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
<text x="140" y="28">Embedding table: lookup</text>  
<text x="440" y="28">Layer matrix × vector</text>  
<text x="140" y="220">Reads one row</text>  
<text x="440" y="220">Reads every row</text>  
<text x="590" y="50">Input</text>  
</g>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<rect x="40" y="60" width="200" height="22" />  
<rect x="40" y="82" width="200" height="22" />  
<rect x="40" y="104" width="200" height="22" fill="`#e8930c`" fill-opacity="0.7" />  
<rect x="40" y="126" width="200" height="22" />  
<rect x="40" y="148" width="200" height="22" />  
<rect x="40" y="170" width="200" height="22" />  
</g>  
<g stroke="currentColor" stroke-width="1" fill="`#e8930c`" fill-opacity="0.7">  
<rect x="340" y="60" width="200" height="22" />  
<rect x="340" y="82" width="200" height="22" />  
<rect x="340" y="104" width="200" height="22" />  
<rect x="340" y="126" width="200" height="22" />  
<rect x="340" y="148" width="200" height="22" />  
<rect x="340" y="170" width="200" height="22" />  
</g>  
<g stroke="currentColor" stroke-width="1" fill="`#3b82c4`" fill-opacity="0.6">  
<rect x="578" y="60" width="24" height="132" />  
</g>  
<text x="559" y="131" fill="currentColor" font-family="sans-serif" font-size="18" text-anchor="middle">×</text>  
</svg>

#### Boundary conditions

The rule holds under these conditions:

- **Dense model:** every layer weight is used for every token. Some designs, called **mixture-of-experts**, send each token through only a chosen subset of the weights. For those, count the *active* weights per token. Even then, the subset is often billions of weights.
- **One token on its own:** the figures describe the pass for a single new token.
- **Weight arithmetic only:** a real pass also does some work beyond these weight multiplications, which this estimate leaves out.

#### Connecting to arithmetic intensity

Arithmetic intensity is FLOPs per byte moved. Here it is:

$$
\frac{2N}{N \times b} = \frac{2}{b}
$$

For BF16 this is **1 FLOP per byte**, whether the model has 1B or 70B parameters. A bigger model raises both amounts of work by the same factor.

### Contrasting Cases

| Case (one new token) | Weight bytes read | FLOPs | What it shows |
| --- | --- | --- | --- |
| 8B, BF16 | 16 GB | 16 GFLOP | The baseline |
| 70B, BF16 | 140 GB | 140 GFLOP | Both grow with $N$ |
| 8B, 8-bit format (1 byte per weight) | 8 GB | 16 GFLOP | Fewer bytes, same count of multiplies and adds |
| 8B, BF16, common word vs. rare word | 16 GB each | 16 GFLOP each | The word does not matter |
| **Non-example:** one embedding row lookup | 8 KB | none | A lookup selects data; a layer uses all of it |

Keep two quantities apart, even though both can read "16 GB":

| Quantity | Question it answers | Grows with output length? |
| --- | --- | --- |
| **Footprint** (weights stored) | Does the model fit in VRAM? | No |
| **Weight traffic** (bytes read) | How much data moves to produce the response? | Yes, one pass per token |

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why one new token from a dense model uses all the layer weights.

> [!check]- Answer & Why  
> A forward pass sends a vector through every layer in order. Each layer is matrix–vector arithmetic, where every row of the matrix combines with the input vector, so every weight takes part. Nothing in that arithmetic selects weights by the word, which is not known until the pass ends.
>
> A strong answer includes both "every layer" and "every weight within the layer".

> [!question] 2. Discrimination  
> For each change, say whether **per-token** bytes read, FLOPs, both, or neither change:
>
> - (a) Weights are stored at 1 byte instead of 2.
> - (b) The model has twice the parameters.
> - (c) The next token is punctuation instead of a long word.
> - (d) The response is 4,000 tokens instead of 400.

> [!check]- Answer & Why
>
> - **(a) Bytes only.** They halve. The number of multiplies and adds still follows $N$.
> - **(b) Both.** Each doubles.
> - **(c) Neither.** The matrix shapes are unchanged.
> - **(d) Neither per token.** The *request totals* grow tenfold, because there are ten times as many passes.

> [!question] 3. Novel transfer  
> Your gateway can send a summarization request to a 3B or a 30B dense BF16 model. Each response has 400 output tokens. Count output tokens only.
>
> - (a) Find the weight traffic per request for each model.
> - (b) If 90% of requests go to the 3B model and 10% to the 30B model, what is the average traffic per request?
> - (c) What share of all traffic comes from the 30B model?

> [!check]- Answer & Why
>
> - **(a)** 3B: $6$ GB $\times 400 = 2.4$ TB. 30B: $60$ GB $\times 400 = 24$ TB.
> - **(b)** $0.9 \times 2.4 + 0.1 \times 24 = 2.16 + 2.4 = 4.56$ TB.
> - **(c)** $2.4 / 4.56 \approx 53\%$.
>
> One request in ten causes more than half the weight traffic, because each of its tokens is ten times the work. This is why the choice of model is a strong lever on serving load. These are amounts of work, not yet times or prices.

> [!question] 4. Spiral link: matrix–vector products and footprints  
> One matrix in a layer has shape 4,096 × 14,336, stored in BF16. For one input vector, find the FLOPs, the bytes read, and the arithmetic intensity. How does the byte figure relate to the footprint formula?

> [!check]- Answer & Why
>
> - Elements: $4{,}096 \times 14{,}336 = 58{,}720{,}256$.
> - FLOPs: $2 \times$ elements $\approx 117$ MFLOP (million floating-point operations).
> - Bytes: elements $\times 2 \approx 117$ MB.
> - Intensity: about 1 FLOP per byte.
>
> The byte figure *is* the footprint formula, element count × bytes per element, applied to one matrix. The footprint counts it once as storage. Weight traffic counts it again on every pass.

### Retention Anchors

**Primitives**

- A transformer is a stack of layers holding weight matrices.
- A forward pass is one full trip through the stack and produces scores for the next token.
- Per new token: bytes read $\approx N \times b$, and FLOPs $\approx 2N$.
- Anchor number: **8B in BF16 means about 16 GB read and 16 GFLOP per new token.**

**Causal edges**

- Matrix–vector arithmetic in every layer → every layer weight is used.
- More parameters → proportionally more bytes and FLOPs per token.
- Fewer bytes per weight → fewer bytes read, same FLOPs.
- More output tokens → more passes → more total work, same footprint.

**Refuted**

- "A token needs only a small part of the model." In a dense model it needs essentially all of it. The embedding lookup is the small exception.
- "An easy word is cheaper." The model's shape sets the work.
- "16 GB stored means 16 GB read per request." It is about 16 GB per *new token*.
