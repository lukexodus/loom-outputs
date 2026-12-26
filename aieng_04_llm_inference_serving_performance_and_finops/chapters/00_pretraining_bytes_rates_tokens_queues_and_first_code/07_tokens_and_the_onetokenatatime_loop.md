## Tokens and the One-Token-at-a-Time Loop

### Advance Organizer

You can already size a model (element count × bytes per element) and cost its arithmetic (two FLOPs per weight). This unit adds the thing that arithmetic is spent on: the **token**.

Capacity plans, speed measurements and bills for language models are commonly counted in tokens. To use those numbers you need to know what a token is and how many times the model runs to produce an answer.

**Refresher (ch00.it04):** a model layer multiplies a matrix of weights by a vector of numbers and produces a new vector.

> [!question] Entry Prediction  
> You type `The cat` and the model continues with  `sat on the mat.`
>
> 1. Can you tell how many tokens the continuation is by counting its words?
> 2. How many times did the model run to write it: once, four times, or some other number?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. No. The count depends on the model's **tokenizer**, the component that cuts text into pieces.
> 2. With the toy tokenizer below, it ran **six** times: once each for `sat`, `on`, `the`, `mat`, the period, and an invisible end marker.
>
> If you said "once" or "four", the rest of this unit shows where that model breaks.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: text becomes numbers

A model does arithmetic, so it cannot work on letters directly. A **tokenizer** holds a fixed list of text pieces, called its **vocabulary**. Each piece is a **token**, and each token has an integer label called its **token ID**.

Here is a made-up toy vocabulary. The symbol `␣` means a space that is part of the piece.

| Piece | Token ID |
| --- | --- |
| `The` | 11 |
| `␣cat` | 42 |
| `␣sat` | 57 |
| `␣on` | 8 |
| `␣the` | 5 |
| `␣mat` | 93 |
| `.` | 2 |
| `un` | 30 |
| `believ` | 71 |
| `able` | 64 |
| `<end>` | 0 |

Three things to notice:

- `The` and `␣the` are **different tokens** with different IDs.
- `unbelievable` is one word but three tokens: `un`, `believ`, `able`.
- `<end>` is a **special token**. It stands for no ordinary text and means "the answer is finished".

The ID is only a label. Token 93 is not "bigger" or "more important" than token 2.

Going from IDs back to text is a dictionary lookup:

```python
id_to_token = {11: "The", 42: " cat", 57: " sat"}

def join_two(first_id, second_id):
    return id_to_token[first_id] + id_to_token[second_id]

join_two(11, 42)   # "The cat"
```

Going from text to IDs also needs a rule for *where to cut*. Each tokenizer comes with its own rule and vocabulary, so IDs from one model's tokenizer mean nothing to a model that uses a different one.

#### Representational: a trace of the loop

One **model pass** means running the input through the model's layers once. In the basic loop, each pass picks one new token. That token is appended to the sequence, and the longer sequence is the input for the next pass.

Illustrative trace for the prompt `The cat`, which is IDs 11 and 42:

| Pass | Sequence the pass works from | Length | New ID | New piece | Stop? |
| --- | --- | --- | --- | --- | --- |
| 1 | 11, 42 | 2 | 57 | `␣sat` | no |
| 2 | 11, 42, 57 | 3 | 8 | `␣on` | no |
| 3 | 11, 42, 57, 8 | 4 | 5 | `␣the` | no |
| 4 | 11, 42, 57, 8, 5 | 5 | 93 | `␣mat` | no |
| 5 | 11, 42, 57, 8, 5, 93 | 6 | 2 | `.` | no |
| 6 | 11, 42, 57, 8, 5, 93, 2 | 7 | 0 | `<end>` | **yes** |

```mermaid
flowchart TD
    A["Prompt text"] --> B["Tokenizer: text to token IDs"]
    B --> C["Sequence of IDs so far"]
    C --> D["One model pass"]
    D --> E["One score per vocabulary entry"]
    E --> F["Selection rule picks one ID"]
    F --> G["Append that ID to the sequence"]
    G --> H{"Stop condition met?"}
    H -- "No: run another pass" --> C
    H -- "Yes" --> I["Tokenizer: output IDs to text"]
```

This is the **autoregressive generation loop**. "Autoregressive" means that each new output depends on the outputs that came before it.

#### Abstract: the invariant rules

The **prompt tokens** are everything supplied to the model before it generates anything. The **output tokens** are the ones the loop generates.

Let $P$ be the number of prompt tokens and $N$ the number of output tokens. In the basic loop:

$$
\text{model passes} = N
$$

$$
\text{sequence length used by pass } k = P + k - 1
$$

$$
\text{final sequence length} = P + N
$$

Check against the trace: $P = 2$ and $N = 6$. Pass 6 works from $2 + 6 - 1 = 7$ tokens, and the final length is $2 + 6 = 8$.

In this unit, `<end>` counts as an output token because a pass was spent choosing it. Providers may report it differently, so check the documentation before reconciling a bill token by token.

A token that was generated stays an **output** token, even though later passes read it as input.

#### Worked example: counting and pricing one request

A **request** here means one prompt sent to the model. It contains:

- 800 tokens of standing instructions from the app
- 390 tokens of user question
- 10 tokens of markers the app's chat format adds to separate the parts

The model produces 300 output tokens. The made-up prices are $2 per million prompt tokens and $8 per million output tokens.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Prompt tokens | $800 + 390 + 10 = 1{,}200$ | The model reads all of it, including text the user never typed. |
| 2. Passes | $N = 300$ | One pass per output token. |
| 3. Length at last pass | $1{,}200 + 300 - 1 = 1{,}499$ | The last token is not yet in the sequence while it is being chosen. |
| 4. Final length | $1{,}200 + 300 = 1{,}500$ | Prompt plus output. |
| 5. Prompt cost | $1{,}200 \times 2 / 1{,}000{,}000 = 0.0024$ | Count × price per token. |
| 6. Output cost | $300 \times 8 / 1{,}000{,}000 = 0.0024$ | Same rule, different price. |
| 7. Total | $0.0024 + 0.0024 = 0.0048$ dollars | Four times fewer output tokens, yet the same cost here. |

#### Faded example: the second turn

The model keeps no memory between requests in this setup, so the app sends the history again. The new prompt holds turn 1's prompt (1,200), turn 1's reply (300), and a new question with its markers (100). This time the reply is 200 tokens.

> [!question] Fill in the steps  
> Find the prompt tokens, the number of passes, the sequence length at the last pass, and the cost at the same prices.

> [!check]- Answer & Why
>
> - Prompt: $1{,}200 + 300 + 100 = 1{,}600$. The old reply was **output** in turn 1 and is **prompt** in turn 2.
> - Passes: $200$.
> - Length at last pass: $1{,}600 + 200 - 1 = 1{,}799$.
> - Cost: $1{,}600 \times 2/1{,}000{,}000 + 200 \times 8/1{,}000{,}000 = 0.0032 + 0.0016 = 0.0048$ dollars.
>
> The reply got shorter but the cost stayed the same, because the history made the prompt longer. In a chat that resends everything, the prompt grows with every turn.

---

### First-Principles Mechanism & Misconceptions

#### Why pieces, and not words or bytes?

| Choice of piece | Vocabulary size | Passes to write a given text | Handles new strings? |
| --- | --- | --- | --- |
| Single bytes (8 bits each) | 256 | Many | Yes |
| Whole words | Huge and never complete | Few | No |
| Word fragments (typical) | Tens to hundreds of thousands | Moderate | Yes, by splitting into smaller pieces |

Fragments are a compromise. Longer pieces mean fewer passes, but covering more long pieces needs a bigger vocabulary.

#### Why only one token per pass?

Each ID first selects its own row of numbers from a table stored in the weights. The layers then combine those rows into a vector that summarizes what is needed to predict the next token. The last step is a matrix–vector product that yields **one score per vocabulary entry**.

A tiny version, with a 2-number vector $(1, 2)$ and a 4-entry vocabulary:

| Candidate | Its weight row | Score |
| --- | --- | --- |
| `␣sat` | $(2, 3)$ | $2 \times 1 + 3 \times 2 = 8$ |
| `␣ran` | $(1, 2)$ | $1 \times 1 + 2 \times 2 = 5$ |
| `.` | $(0, 1)$ | $0 \times 1 + 1 \times 2 = 2$ |
| `<end>` | $(1, 0)$ | $1 \times 1 + 0 \times 2 = 1$ |

The selection rule takes these scores and commits to one token. Here the simplest rule, "take the highest", picks `␣sat`.

The next pass depends on *which token was actually chosen*. Had it been `␣ran`, the vector computed next would differ, and so would the following scores. That is why the basic loop cannot choose token 2 before token 1 exists.

#### Boundary conditions

- **Selection can involve chance.** A system may pick randomly, favoring higher scores. The same prompt can then give different text and a different $N$.
- **There is more than one stop condition:**

| Stop condition | Who sets it | Result |
| --- | --- | --- |
| Model picks `<end>` | The model | Natural finish |
| Output token limit reached | The caller or serving system | Cut off, possibly mid-sentence |
| A chosen stop string appears | The caller | Finishes at that marker |

- **Serving optimizations exist** that can accept more than one token from a round of work. The sequence is still ordered, and this unit describes the basic loop.
- **Arithmetic reuse is a separate question.** Each choice depends on the whole sequence so far. That does not by itself mean a server recomputes everything on every pass.

#### Misconception 1: "One token is one word"

> [!question] Predict  
> Using the toy vocabulary, which has more tokens: `The cat sat.` (three words) or `unbelievable` (one word)?

> [!check]- Answer & Why  
> **Refute:** `The cat sat.` is 4 tokens (`The`, `␣cat`, `␣sat`, `.`). `unbelievable` is 3 tokens. Tokens per word went from about 1.3 to 3.
>
> **Repair:** count with the target model's own tokenizer. For ordinary English, about 0.75 words per token (about 4 characters per token) is a rough planning estimate. It can be badly wrong for code, random IDs and many other languages.

#### Misconception 2: "The model writes the whole answer in one step"

> [!question] Predict  
> You send `The cat` with an output limit of 3 tokens. Do you get a shorter complete sentence, or something else?

> [!check]- Answer & Why  
> **Refute:** following the trace, you get  `sat on the`, cut off mid-sentence.
>
> **Repair:** there is no finished answer waiting to be shortened. The limit stops the loop after the third pass. To get a short *complete* answer, ask for brevity in the prompt and keep the limit as a safety cap.
>
> This does not show that a model never anticipates where a sentence is heading. It shows that the loop commits to output one token at a time.

---

### Contrasting Cases

#### Case A and Case B: same prompt size, different endings

An illustrative usage log from an application:

| Request | `prompt_tokens` | `output_tokens` | `max_output_tokens` | `finish_reason` |
| --- | --- | --- | --- | --- |
| A | 1,200 | 300 | 1,000 | `stop` |
| B | 1,200 | 1,000 | 1,000 | `length` |

A ended on its own, below the limit. B hit the limit, so its answer is probably incomplete. B ran 1,000 passes against A's 300. Field names and values vary between providers.

#### Case C: same character count, different token count

| Text | Characters | Toy token count | Reason |
| --- | --- | --- | --- |
| `The cat` | 7 | 2 | Both pieces are in the vocabulary. |
| `Qx7#zK9` | 7 | 7 | Assume the toy tokenizer falls back to single characters for unfamiliar strings. |

Character count alone does not fix token count.

#### Non-example: a stored reply

```python
replies = {"hello": "Hi, how can I help you today?"}
replies["hello"]
```

| Property | Stored reply | Generation loop |
| --- | --- | --- |
| Answer exists before the request | Yes | No |
| Its own output feeds the next step | No | Yes |
| Length known before starting | Yes | No, only capped |
| Steps to produce it | One lookup | One pass per output token |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, describe how a text prompt becomes a text answer. Include why the model cannot choose the second output token before the first.

> [!check]- Answer & Why  
> The tokenizer turns text into IDs. A model pass produces one score per vocabulary entry, a selection rule picks one ID, and it is appended. This repeats until a stop condition is met, and the output IDs are turned back into text.
>
> The second choice depends on which first token was actually chosen, because that token is part of the second pass's sequence.

> [!question] 2. Discrimination  
> Label each as a prompt token or an output token, for the request currently running:
>
> - (a) a document the user pasted
> - (b) the first generated token, now being read by pass 2
> - (c) the previous turn's reply, sent again by the app
> - (d) the app's hidden instructions

> [!check]- Answer & Why
>
> - (a) **Prompt**: supplied before generation.
> - (b) **Output**: this request generated it. Being read later does not relabel it.
> - (c) **Prompt**: it was output in an earlier request, but here it is supplied.
> - (d) **Prompt**: visibility to the user is irrelevant.

> [!question] 3. Novel transfer: a spending cap  
> A workflow step may cost at most $0.02. Its prompt is 6,000 tokens. Prices are $2 per million prompt tokens and $8 per million output tokens.
>
> What output limit keeps it within budget? If a full answer would need 1,400 tokens, what happens?

> [!check]- Answer & Why  
> Prompt cost: $6{,}000 \times 2/1{,}000{,}000 = 0.012$ dollars.
>
> Money left: $0.02 - 0.012 = 0.008$ dollars.
>
> $$
> N \times \frac{8}{1{,}000{,}000} = 0.008 \quad\Rightarrow\quad N = 1{,}000
> $$
>
> Set the limit to 1,000 tokens. A 1,400-token answer would be cut off with 400 tokens missing. The cap controls spending but does not make the model write concisely. The app must detect the cut-off and decide what to do.

> [!question] 4. Spiral link: tokens and FLOPs  
> A model has 8 billion weights and generates 500 output tokens. Count two FLOPs per weight for the newest position in each pass, and leave out all other work. How many FLOPs is that?

> [!check]- Answer & Why  
> Per pass: $2 \times 8 \times 10^9 = 16 \times 10^9$ FLOPs.
>
> For 500 passes: $500 \times 16 \times 10^9 = 8 \times 10^{12}$ FLOPs, or 8 TFLOP.
>
> Output length multiplies the work because each output token needs its own pass. This is a simplified floor, since it leaves out prompt processing and other work.

---

### Retention Anchors

**Primitives**

- **Token:** a piece of text from a fixed vocabulary, identified by an integer ID.
- **Tokenizer:** converts text to token IDs and IDs back to text.
- **Autoregressive loop:** pass → scores → pick → append → check stop.
- **Prompt tokens ($P$):** supplied to the model. **Output tokens ($N$):** generated by it.

**Causal edges**

- Different tokenizer or different text → possibly a different token count.
- More output tokens → more passes → more work.
- A chosen token → joins the sequence → affects every later choice.
- Resending chat history → earlier output becomes new prompt.
- Output limit reached → loop stops, even mid-sentence.

**Refuted**

- ✗ "One token is one word." → A word may be one token or several, and punctuation can take its own.
- ✗ "The answer is written in one step." → In the basic loop it is built one token per pass.
