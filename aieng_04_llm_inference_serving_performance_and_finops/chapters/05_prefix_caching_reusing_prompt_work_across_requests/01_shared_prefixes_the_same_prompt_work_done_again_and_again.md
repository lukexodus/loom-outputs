## Shared Prefixes: The Same Prompt Work Done Again and Again

### Advance Organizer

You can already budget KV-cache bytes, cut the cache into blocks, and separate **prefill** from **decode**. This unit spots a source of waste that sits across those three ideas: many requests often begin with the same text, and a basic server processes that text again for every one of them.

Two quick refreshers:

- **Prefill** is the phase where the model processes all the prompt tokens before the first output token, writing a key and a value for each into the KV cache.
- **PagedAttention** stores the KV cache in fixed-size blocks, and each request has a **block table** that says which physical block in VRAM holds its 1st, 2nd, 3rd (and so on) stretch of tokens.

> [!question] Entry Prediction  
> A support bot puts the same 3,000-token **system prompt** (standing instructions placed at the start of every request) in front of each user's 200-token question. The server has **prefix caching** turned on, which means it can reuse some earlier work.
>
> Request 1 asks, "How do I reset my password?" Request 2 asks, "I forgot my password, what now?"
>
> 1. What does the server reuse for request 2: request 1's answer, the work on the system prompt, or both?
> 2. Across ten such requests, how many prompt tokens do you think get prefilled?

> [!check]- Answer & Why
>
> 1. Only the **work on the system prompt**. Request 2's question is made of different tokens, so it is prefilled, and its answer is generated from scratch.
> 2. **5,000** tokens: 3,000 once, plus 200 for each of the ten requests. Without reuse it would be 32,000.
>
> The server stores the intermediate numbers the model computed while reading. It does not store a list of questions with their answers.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a server trace with no reuse

Here is an illustrative request log. The field names are made up for teaching.

```json
{"req":1,  "t_arrive_s":0.0, "system_tokens":3000, "question_tokens":200, "prefilled_tokens":3200, "output_tokens":300}
{"req":2,  "t_arrive_s":1.0, "system_tokens":3000, "question_tokens":200, "prefilled_tokens":3200, "output_tokens":300}
{"req":3,  "t_arrive_s":1.2, "system_tokens":3000, "question_tokens":200, "prefilled_tokens":3200, "output_tokens":300}
...
{"req":10, "t_arrive_s":2.6, "system_tokens":3000, "question_tokens":200, "prefilled_tokens":3200, "output_tokens":300}
```

The `system_tokens` are the same text all ten times. The server computes the same keys and values ten times and stores ten copies of them.

The opening stretch of tokens that several prompts have in common, counted from the very first token, is their **shared prompt prefix**. Here it is the 3,000-token system prompt.

#### Representational: one copy, many readers

Picture each request's KV cache as a ledger. In the image below, the **one shared prefix copy** is a single stack of opening pages. **Request A's, B's, and C's own pages** continue separately from it.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Three ledgers branching from one shared stack of opening pages, each continuing with its own differently colored pages.](Attachments/ch05_it01_v1.png)
*The opening pages exist once; each request adds only its own pages after them.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

In this picture, a page stands for a KV block. Three ledgers stand in for our ten requests. The analogy breaks in two places:

- The pages hold numbers (keys and values), not readable words.
- Nothing is physically bound together. Each request's block table simply **points** to the same physical blocks.

Now the same thing as block tables. We use 100-token blocks so every count comes out whole (real engines usually use much smaller blocks). "P7" means physical block number 7.

| Request | Logical blocks 1–30 (system prompt) | Blocks 31–32 (question) | Blocks 33–35 (answer) |
| --- | --- | --- | --- |
| 1 | P1–P30 | P31–P32 | P33–P35 |
| 2 | **P1–P30** (same blocks) | P36–P37 | P38–P40 |
| … | **P1–P30** | its own | its own |
| 10 | **P1–P30** | P76–P77 | P78–P80 |

This is **reuse of cached KV blocks**: a new request's block table points at blocks that already hold the keys and values for its prefix. Because those numbers already exist, **prefill is skipped for the cached tokens**.

#### Worked example: count tokens, blocks, and bytes

**Setup.** Ten requests, a 3,000-token shared prefix, 200 question tokens and 300 output tokens each, and 100-token blocks. Assume request 1 finishes its prefill before the others arrive, and that all ten are then in flight at once.

The model has a Llama 3.1 8B-class configuration: 32 layers, 8 key/value heads, head dimension 128, and a 16-bit (2-byte) KV cache.

**Step 1: Prefill tokens.** Count what the model actually has to process.

- Without reuse: $10 \times 3{,}200 = 32{,}000$
- With reuse: $3{,}000 + 10 \times 200 = 5{,}000$
- Skipped: $27{,}000 = 9 \times 3{,}000$

It is nine times, not ten, because someone has to compute the prefix first.

**Step 2: KV blocks held at full length.** Each request holds prompt plus output tokens.

- Without reuse: each request needs $3{,}500 / 100 = 35$ blocks, so $350$ in total.
- With reuse: $30$ shared blocks, plus $10 \times 5$ private blocks, so $80$ in total.
- Not allocated: $270 = 9 \times 30$

**Step 3: Bytes.** Turn blocks into VRAM, since that is what your budget is written in.

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072
$$

One block is $100 \times 131{,}072 = 13{,}107{,}200$ bytes.

|  | Blocks | KV bytes (decimal GB) |
| --- | --- | --- |
| Without reuse | 350 | 4.59 GB |
| With reuse | 80 | 1.05 GB |
| Difference | 270 | 3.54 GB |

**Step 4: What the memory buys.** Suppose your KV budget is exactly 350 blocks. Without reuse, 10 requests fit. With reuse, solve for the number of requests $N$:

$$
30 + 5N = 350 \quad\Rightarrow\quad N = 64
$$

This is a **memory** limit only. It does not show that the GPU can serve 64 requests within your latency targets.

#### Your turn (faded example)

> [!question] Fill in the blanks  
> Six requests share a 1,500-token prefix. Each adds 100 question tokens and 200 output tokens. The model, block size, and timing assumptions are unchanged.
>
> 1. Prefill without reuse: $6 \times 1{,}600 =$ ____
> 2. Prefill with reuse: $1{,}500 + 6 \times$ ____ $=$ ____
> 3. Blocks without reuse: $6 \times$ ____ $=$ ____
> 4. Blocks with reuse: ____ shared $+\ 6 \times$ ____ $=$ ____
> 5. GB not allocated: ____

> [!check]- Answer & Why
>
> 1. **9,600.** Every request processes its whole prompt.
> 2. $1{,}500 + 6 \times 100 =$ **2,100.** The prefix is computed once, and the questions are all different.
> 3. $6 \times 18 =$ **108.** Each request holds 1,800 tokens.
> 4. $15 + 6 \times 3 =$ **33.** Answer blocks are private too.
> 5. $(108 - 33) \times 13{,}107{,}200 \approx$ **0.98 GB.** The 75 blocks avoided are five copies of the 15-block prefix.

#### Abstract: the rule

Let $N$ be the number of requests, $S$ the shared prefix tokens, $u$ each request's own prompt tokens, $o$ its output tokens, and $B$ the tokens per block.

| Quantity | Without reuse | With reuse |
| --- | --- | --- |
| Prefill tokens | $N(S+u)$ | $S + Nu$ |
| KV blocks held | $N(S+u+o)/B$ | $(S + Nu + No)/B$ |

The savings are $(N-1)S$ prefill tokens and $(N-1)S/B$ blocks.

These formulas assume that the prefix starts uncached, that it is computed before the others need it, that all requests hold their blocks at once, and that token counts fill blocks exactly.

### First-Principles Mechanism & Misconceptions

#### Why reuse is safe

In this kind of model, attention looks only **backwards**. A token's key and value depend on that token, the tokens before it, and the model weights. They do not depend on anything that comes later.

So if two requests to the same model begin with the same 3,000 tokens, those 3,000 positions produce the same keys and values. What differs afterwards cannot reach back and change them.

This extends the trade you met in **The KV Cache**. Within one request, you store keys and values so that later decode steps need not recompute them. Prefix caching lets **other requests** use that stored work too.

```mermaid
flowchart TD
    A[New request arrives] --> B{KV blocks for its opening tokens<br/>already in memory?}
    B -- Yes --> C[Point block table at those blocks<br/>and skip their prefill]
    C --> D[Prefill only the remaining prompt tokens]
    B -- No --> E[Prefill the whole prompt<br/>and write new KV blocks]
    D --> F[Decode every output token fresh]
    E --> F
```

#### What is skipped, and what is not

| Work | Effect of reuse |
| --- | --- |
| Prefill computation for cached prefix tokens | Skipped |
| New KV blocks for those tokens | Not allocated |
| Later tokens attending to the prefix | **Still happens** |
| Prefill of the request's own prompt tokens | **Still happens** |
| Decoding each output token | **Still happens** |

The system prompt is still part of the context and still shapes the answer. The model just does not have to compute its keys and values again. Reuse also leaves the model weights unchanged, so it does not lower the per-token decode floor (weight bytes ÷ bandwidth).

#### Boundary conditions

- **The blocks must already exist.** If all ten requests arrive together with nothing cached, some or all may compute the prefix themselves, depending on how the engine schedules them.
- **The blocks must still be there.** You can only point at a block that is still held in memory.
- **The keys and values must come from the same model.** Numbers computed by one set of weights mean nothing to another.

#### Misconception: "It returns a saved answer to a similar question"

> [!question] Predict  
> Two requests share the system prompt. One asks, "Please cancel my order." The other asks, "Please do **not** cancel my order." The two sentences look very similar. What does prefix caching do?

> [!check]- Answer & Why  
> Both reuse the 30 system-prompt blocks. Each prefills its own question and generates its own answer. Similar wording does not cause an answer to be handed over.

**Refute.** Look at what is stored: tensors of keys and values, 131,072 bytes per token in our model. Nothing in the mechanism compares meanings or looks up a finished reply. Every output token still goes through decode. Even two identical prompts can produce different answers if the model samples (picks tokens with some randomness).

**Repair.** Prefix caching reuses the **reading**, not the **answering**. A system that stores finished replies and returns them for later questions is a different tool, usually called a response cache.

### Contrasting Cases

| Case | What the requests look like | Shared prefix? | What happens |
| --- | --- | --- | --- |
| **Example 1: support bot** | Same system prompt, then different questions | Yes, the system prompt | The prompt's blocks are reused and each question is prefilled. |
| **Example 2: follow-up chat turn** | New prompt begins with the earlier system prompt, question, and answer, then adds a question | Yes, the conversation so far | Nearly all of the history can be reused, so the shared part grows as the chat grows. |
| **Non-example 1: shared text in the middle** | Each prompt starts with a different customer profile, followed by the same policy document | No, they differ from the start | The policy's keys and values depend on the profile before it, so these blocks are not reused. |
| **Non-example 2: same meaning** | "Summarize this refund rule" and "Give me the gist of our returns policy," with no common opening | No | Similar meaning gives nothing to reuse. |

In Example 2, suppose the history is 3,500 tokens and the new question is 100. If the history's blocks are still in memory, the server prefills about 100 tokens instead of 3,600.

### Exit Check (Unassisted Production)

Answer these from memory, without a sizing calculator.

> [!question] 1. Mechanism recall  
> Why can one request safely use keys and values that another request computed? What work remains?

> [!check]- Answer & Why  
> Attention looks only backwards, so the same opening tokens on the same model give the same keys and values, whatever follows them. The request still prefills its own prompt tokens and decodes all of its output, with later tokens attending to the shared blocks.

> [!question] 2. Discrimination  
> Which of these has a large shared prefix?
>
> - **A.** 50 requests: one long instruction manual, then a different question each.
> - **B.** 50 requests: a different uploaded contract each, then the same closing instruction.
> - **C.** 50 users asking the same short question in their own words, with no system prompt.

> [!check]- Answer & Why  
> **Only A.** Its requests have the same long opening. In B the common text comes after different content, so it is not a prefix. C has similar meaning but no long common opening.

> [!question] 3. Novel transfer  
> Twenty requests share a 2,400-token prefix. Each adds 150 prompt tokens and 250 output tokens. Blocks hold 50 tokens. The model has 40 layers, 8 key/value heads, head dimension 128, and a 2-byte KV cache. The prefix starts uncached, is computed first, and all requests are then in flight together.
>
> 1. Find prefill tokens with and without reuse.
> 2. Find KV blocks and GB with and without reuse.
> 3. With a 400-block KV budget, how many requests of this shape fit in each case?
> 4. If the prefix were already cached before request 1, how many tokens would be prefilled?

> [!check]- Answer & Why
>
> 1. Without: $20 \times 2{,}550 = 51{,}000$. With: $2{,}400 + 20 \times 150 = 5{,}400$.
> 2. Bytes per token are $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$, so one block is 8,192,000 bytes.
>    - Without: $20 \times 56 = 1{,}120$ blocks, about **9.18 GB**.
>    - With: $48 + 20 \times 8 = 208$ blocks, about **1.70 GB**.
> 3. Without: $400 / 56 = 7.14$, so **7** whole requests. With: $48 + 8N = 400$, so $N =$ **44**.
> 4. $20 \times 150 =$ **3,000**. Request 1 can now reuse the prefix too, so it is skipped 20 times instead of 19.

> [!question] 4. Spiral link: The KV Cache  
> The KV cache was introduced as spending memory to avoid recomputing. A teammate says, "Sharing across ten running requests must therefore cost even more memory." Correct them.

> [!check]- Answer & Why  
> Among requests that are running together, sharing **lowers** memory use: one copy of the prefix replaces ten, and its computation happens once. The original trade still holds, because that one copy occupies VRAM. Keeping it around when no request is using it would also take space that something else could use.

### Retention Anchors

- **Shared prompt prefix:** the common opening tokens of several prompts, counted from the first token.
- **Why it works:** backward-only attention → same model and same opening give the same keys and values.
- **Block reuse:** many block tables point to one physical copy.
- **Savings for $N$ requests, starting uncached:** $(N-1)S$ prefill tokens and $(N-1)S/B$ blocks.
- **Unchanged:** each request's own prefill and all of its decode.
- **Refuted:** prefix caching does **not** return a saved answer to a similar question.
