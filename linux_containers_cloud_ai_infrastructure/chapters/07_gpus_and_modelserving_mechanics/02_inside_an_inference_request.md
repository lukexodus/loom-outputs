## Inside an Inference Request

### Advance Organizer

In the last unit you saw what a GPU is good at. This unit follows **one request** through that GPU, from text in to text out. That tells you where the time goes, which you need before you can set or meet a latency objective for a model service. The next unit asks whether the model fits in GPU memory at all.

Two refreshers:

- **What a GPU Is Good At:** a GPU does huge amounts of arithmetic in parallel, and a job is *compute-bound* if the arithmetic sets its pace, or *bandwidth-bound* if moving data out of GPU memory sets it.
- **Minimal Python:** you can write a dictionary, a function and a loop in a blank file and run it.

One term first. **Inference** means using an already-built model to produce an output. Building or adjusting the model is a different job, called **training**.

> [!question] Entry Prediction  
> A language model service gets two separate requests.
>
> - **A:** you paste a long report (about 8,000 word-pieces) and ask for a short verdict (20 word-pieces).
> - **B:** you type a short instruction (50 word-pieces) and get a long story (500 word-pieces).
>
> Which request takes longer? How many times does the model's calculation run for B? Write down both guesses.

> [!check]- Answer & Why  
> On the example GPU used below, **B takes about 7 seconds and A about 1.4 seconds**, although A handles far more text in total. For B, the calculation runs **500 times**, once per word-piece of output. Reading input can be done in parallel. Writing output cannot.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A model you can run

Save this as `toy.py` and run it with `python3 toy.py`.

```python
# Stored numbers: scores for what may come after two words
WEIGHTS = {
    ("the", "cat"): {"sat": 9, "ran": 4},
    ("cat", "sat"): {"on": 8, "up": 3},
    ("sat", "on"):  {"the": 9, "a": 5},
    ("on", "the"):  {"mat": 7, "roof": 6},
    ("the", "mat"): {"<end>": 8, "and": 2},
}

def model_pass(tokens):
    scores = WEIGHTS[(tokens[-2], tokens[-1])]   # last two items
    return max(scores, key=scores.get)           # highest-scoring word

def generate(prompt, limit):
    tokens = list(prompt)                        # a copy of the prompt
    for number in range(1, limit + 1):
        new = model_pass(tokens)
        print("pass", number, "sequence", tokens, "-> picked", new)
        if new == "<end>":
            break
        tokens.append(new)                       # output becomes input
    return tokens

before = str(WEIGHTS)
print(generate(["the", "cat"], 10))
print("weights unchanged:", str(WEIGHTS) == before)
```

You should see five passes pick `sat`, `on`, `the`, `mat`, `<end>`, then `weights unchanged: True`.

This toy shows the first new idea, **a model is weights plus computation**:

- **Weights** are stored numbers, fixed by earlier training. Here they are the `WEIGHTS` dictionary.
- **Computation** is the code that combines those numbers with the input to score possible next pieces. Here it is `model_pass`.

The toy is heavily simplified. A real language model holds billions of weights, does arithmetic with them instead of looking up a row, and uses the whole sequence so far, not just the last two words. The outer loop has the same shape.

#### Step 2: Tokens

The second new idea is the **token**: the unit of text a model reads and writes. A token may be a whole word, part of a word, a punctuation mark or a word with its leading space. Each has an ID number, because the model calculates with numbers.

A program called a **tokenizer** splits text into tokens before the model runs, and turns output tokens back into text. A rough guide for English is that one token is about three quarters of a word, but this varies with the tokenizer and the language.

#### Step 3: Trace one request, token by token

Prompt: `Name a primary colour.` The split and the reply below are illustrative.

Prompt tokens: `Name` · `␠a` · `␠primary` · `␠colour` · `.` (5 tokens; `␠` marks a space)

| Pass | Phase | Tokens newly processed | Earlier tokens already processed | Token picked |
| --- | --- | --- | --- | --- |
| 1 | Prefill | all 5 prompt tokens, together | 0 | `␠Red` |
| 2 | Decode | `␠Red` | 5 | `.` |
| 3 | Decode | `.` | 6 | `<end>`, so stop |

This is the third new idea, the two phases:

- **Prefill** processes the whole prompt and produces the first output token.
- **Decode** then repeats: take the token just picked, run the model, pick one more.

In decode, the model does not redo the arithmetic for earlier tokens. It saved intermediate results for each one and reads them back, so only the newest token needs fresh processing.

```mermaid
flowchart TD
    T["Prompt text"] --> K["Tokenizer: text to token IDs"]
    K --> P["PREFILL: one pass over all prompt tokens"]
    W[("Weights in GPU memory: read, never changed")] --> P
    W --> D
    P --> C{"Picked token is end, or limit reached?"}
    P -. "saves intermediate results" .-> D
    C -- "no" --> D["DECODE: one pass for the newest token"]
    D --> C
    C -- "yes" --> O["Tokenizer: token IDs to text"]
```

#### Step 4: Why the two phases run at different speeds

Take an example GPU and model. These are **round numbers chosen for teaching**, not measurements.

- The weights occupy 14 GB of GPU memory.
- The GPU reads its memory at 1 TB/s (1,000 GB per second).
- Each token needs 14 billion arithmetic operations.
- The GPU does 100 trillion operations per second.

A pass has to read the weights and do the arithmetic. The two overlap, so as an approximation the slower one sets the time.

|  | Read the weights | Do the arithmetic | Pass time | What limits it |
| --- | --- | --- | --- | --- |
| Decode pass (1 token) | 14 ms | 0.14 ms | 14 ms | memory bandwidth |
| Prefill pass (8,000 tokens) | 14 ms | 1,120 ms | 1,120 ms | compute |

In prefill, 8,000 tokens **share one read** of the weights, so the arithmetic units stay busy. In decode, the whole set of weights is read again to advance by just one token.

So each extra prompt token costs about 0.14 ms, while each extra decode pass costs 14 ms, which is **100 times more**.

#### Step 5: The invariant rule

Let $P$ be the number of prompt tokens and $N$ the number of output tokens, counting the end token.

- The number of passes is $N$: one prefill pass and $N-1$ decode passes.
- Prefill runs once, and its work grows with $P$.
- Decode runs one pass after another, and its work grows with $N$.

For the example GPU:

$$
t_{\text{total}} \approx \underbrace{\max(14,\ 0.14P)}_{\text{prefill, in ms}} + \underbrace{14\,(N-1)}_{\text{decode, in ms}}
$$

The $\max$ is there because even a tiny prompt needs one full read of the weights. The **dominant phase** is whichever term is larger.

#### Worked example: requests A and B

**A** ($P = 8000$, $N = 20$):

1. Prefill: $\max(14,\ 0.14 \times 8000) = 1120$ ms, because the arithmetic far exceeds one weight read.
2. Decode: $14 \times 19 = 266$ ms. It is 19 passes, not 20, since prefill already produced the first token.
3. Total: $1386$ ms. Prefill is $1120 / 1386 \approx 81\%$, so **prefill dominates**.

**B** ($P = 50$, $N = 500$):

1. Prefill: $\max(14,\ 7) = 14$ ms, because here the weight read is the slower part.
2. Decode: $14 \times 499 = 6986$ ms.
3. Total: $7000$ ms. **Decode dominates**, at more than 99%.

#### Faded example: your turn

> [!question] Request C: $P = 3000$, $N = 101$  
> The prompt is about 30 times longer than the answer. Fill in the blanks.
>
> 1. Prefill time: ____ ms
> 2. Number of decode passes: ____
> 3. Decode time: ____ ms
> 4. Dominant phase, and why the longer text did not win: ____

> [!check]- Answer & Why
>
> 1. $\max(14,\ 0.14 \times 3000) = 420$ ms.
> 2. $101 - 1 = 100$ passes.
> 3. $100 \times 14 = 1400$ ms.
> 4. **Decode dominates** (1,400 of 1,820 ms, about 77%). Each decode pass costs as much as 100 prompt tokens, so you cannot judge by comparing $P$ with $N$ directly. On this GPU, the phases balance when $P = 100\,(N-1)$, here 10,000 prompt tokens.

### First-Principles Mechanism & Misconceptions

#### Why prefill can be parallel and decode cannot

The causal difference is **what is already known**. All prompt tokens exist when the request arrives, so the GPU can work on them side by side. Output token 3 depends on which token was picked as number 2, and that is unknown until pass 2 has finished. More arithmetic units cannot remove this wait within one answer.

#### Misconception 1: "The model produces the whole answer in one pass"

> [!question] Predict  
> In `toy.py`, change the call to `generate(["the", "cat"], 2)`. What is printed as the final list?

> [!check]- Answer & Why  
> `['the', 'cat', 'sat', 'on']`. Two passes give two words, and the answer is cut off mid-sentence.

**Refute:** if the whole answer came from one pass, a limit on the number of passes could not cut a sentence in half. Each pass picks only **one** token.

**Repair:** an answer is a loop. The output of each pass becomes input to the next, until the model picks an end token or a set limit is reached. This is also why a chat window can show text appearing piece by piece.

#### Misconception 2: "Each request retrains the model"

> [!question] Predict  
> You send the same prompt twice to a chat service and get two differently worded answers. Did the first request change the weights?

> [!check]- Answer & Why  
> No. Many services do not always take the highest-scoring token. They pick with some randomness, favouring higher scores. One different pick changes the input to every later pass, so the answers drift apart.

**Refute:** `toy.py` printed `weights unchanged: True`. Inference only reads the weights.

**Repair:** training changes weights and is a separate job. When a chat seems to remember your earlier message, the application has typically sent the earlier conversation again as part of the new prompt. A longer conversation therefore means a larger $P$ and a longer prefill.

#### Boundary conditions: where this model breaks

- **One request, alone on the GPU.** When requests share a GPU, these times no longer hold.
- **Constant speeds are a first approximation.** In many models each token is related to every earlier token, so very long prompts cost more than proportionally, and late decode passes can slow down.
- **Real hardware rarely reaches its peak rates.** Measure your own prefill speed and decode pass time.
- **Some services reuse saved work** when a new prompt begins exactly like an earlier one, which shortens prefill.
- **Some model designs use only part of their weights for each token**, so a decode pass reads less than the full set.
- **Time outside the model**, such as network travel and tokenizing, is left out.

### Contrasting Cases

| Case | $P$ | $N$ | Prefill | Decode | Verdict |
| --- | --- | --- | --- | --- | --- |
| Paste a contract, ask "Is there a cancellation clause?" | 10,000 | 5 | 1,400 ms | 56 ms | Prefill dominates. Shorten the prompt. |
| "Write a short story about a lighthouse." | 12 | 801 | 14 ms | 11,200 ms | Decode dominates. Limit the answer length. |
| Rewrite a long email | 2,000 | 401 | 280 ms | 5,600 ms | Decode dominates, although the prompt is longer than the answer. |

Two **non-examples** mark the edges:

| Non-example | Why the prefill and decode picture does not apply |
| --- | --- |
| A model that looks at a photo and outputs one label, such as "cat" | It is weights plus computation, but it runs once. There is no token-by-token loop. |
| A training run on thousands of documents | The computation **changes** the weights. It is not serving a request. |

### Exit Check (Unassisted Production)

Close the sections above and answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> A request has a 6-token prompt and a 4-token answer (the end token is the fourth). List every pass, its phase, what it newly processes and what it picks. Why can passes 2 to 4 not run at the same time?

> [!check]- Answer & Why
>
> - Pass 1, prefill: processes all 6 prompt tokens and picks output token 1.
> - Pass 2, decode: processes output token 1 and picks token 2.
> - Pass 3, decode: processes token 2 and picks token 3.
> - Pass 4, decode: processes token 3 and picks the end token, so the loop stops.
>
> Each decode pass needs the token picked by the pass before it. That input does not exist until the earlier pass finishes.

> [!question] 2. Discrimination  
> On the example GPU, which phase dominates request D ($P = 20{,}000$, $N = 50$) and request E ($P = 400$, $N = 300$)? For each, would you rather halve the prompt or halve the answer?

> [!check]- Answer & Why  
> **D:** prefill is 2,800 ms and decode is 686 ms, so prefill dominates. Halving the prompt saves 1,400 ms. Halving the answer saves only about 350 ms.
>
> **E:** prefill is 56 ms and decode is 4,186 ms, so decode dominates. Halving the answer saves about 2,100 ms. Halving the prompt saves only 28 ms.
>
> Work on the dominant term, because improving the other one can save no more than its small total.

> [!question] 3. Novel transfer  
> A summarising service has $P = 12{,}000$ and $N = 201$. You may upgrade to **GPU X**, with double the memory bandwidth and the same arithmetic rate, or **GPU Y**, with double the arithmetic rate and the same bandwidth. Which gives the lower total time? Assume the two-limit model above.

> [!check]- Answer & Why  
> Today: prefill 1,680 ms and decode 2,800 ms, for 4,480 ms in total.
>
> - **X:** a decode pass falls to 7 ms, so decode is 1,400 ms. Prefill is compute-bound and stays at 1,680 ms. Total **3,080 ms**.
> - **Y:** prefill falls to 840 ms. A decode pass is bandwidth-bound and stays at 14 ms, so decode stays at 2,800 ms. Total **3,640 ms**.
>
> **X wins**, because the larger term is decode and only bandwidth speeds it up. Note that the prompt is about 60 times longer than the answer, which might have tempted you towards Y.

> [!question] 4. Spiral link: What a GPU Is Good At  
> During one decode pass on the example GPU, for roughly what share of the time are the arithmetic units needed? Explain why prefill on a long prompt is different.

> [!check]- Answer & Why  
> About $0.14 / 14 = 1\%$. The rest of the pass is spent waiting for weights to arrive from GPU memory, so decode is **bandwidth-bound**. In a long prefill, one read of the weights serves thousands of tokens at once. That supplies enough parallel arithmetic to keep the units busy, so it is **compute-bound**.

> [!question] 5. Refute a claim  
> A teammate says: "By the tenth message the model answered in my preferred style, so our requests are training it. We never need to send the history." What is wrong, and what would happen if they stopped sending it?

> [!check]- Answer & Why  
> The requests only read the weights. The style followed because earlier messages were **inside the prompt**, so they affected the scores of later tokens. Without the history, the model has nothing from the earlier messages to work with, and the preference disappears. Prefill would get shorter, because $P$ would be smaller.

### Retention Anchors

**Primitives**

- Model = weights (stored numbers) + computation (the arithmetic that uses them).
- Token = the unit a model reads and writes.
- Prefill = process the whole prompt and produce the first output token.
- Decode = produce each further token, one pass at a time.

**Causal edges**

- Prompt tokens are all known → prefill works on them in parallel → long prefills tend to be compute-bound.
- Each output token depends on the one before → decode is sequential → one request's decode tends to be bandwidth-bound.
- Long prompt with a tiny answer → prefill dominates. Long answer → decode dominates.
- To judge a mixed case, estimate both times. Do not just compare token counts.

**Refuted**

- ~~The whole answer comes from one pass.~~ There is one pass per output token.
- ~~Each request retrains the model.~~ Inference reads the weights and leaves them unchanged.
