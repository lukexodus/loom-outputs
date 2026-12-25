## Two Black Boxes: Generators and Encoders

### Advance Organizer

This is the last pre-training unit of Chapter 0. You will meet the two **models** your pipeline will call. A model is a program whose behavior is set by a very large collection of numbers, called **weights**. **Training** is the earlier process that adjusted those numbers using large amounts of example data.

We treat both models as **black boxes**: you learn what goes in and what comes out, not the internal math.

| Box | Goes in | Comes out |
| --- | --- | --- |
| **Generator** (a language model) | Text | More text |
| **Encoder** | Text | A vector |

Three ideas you already have will be useful:

- **Cosine and unit normalization:** after scaling two vectors to length 1, their dot product is their cosine, a score for how closely their directions agree.
- **Tokens and posting lists:** a tokenizer cuts text into tokens, and a posting list records which document IDs contain a given term.
- **Sources and copies:** a source of truth is the original, and a derived copy built from it can be out of date for a while.

**The problem this unit solves:** knowing exactly which text can affect a model's output.

> [!question] Entry Prediction  
> A file `policy.txt` contains `The refund window is 45 days.` You run this script, where `generate` calls a language model:
>
> 
>
```python
doc = open("policy.txt").read()
question = "How many days is our refund window?"
answer = generate(question)
```
>
> Will `answer` reliably say 45? What would you change?

> [!check]- Answer & Why  
> **No.** The file was read into the variable `doc`, but `doc` was never passed to `generate`. The model received only the question. If it happens to say 45, that is a guess that matched.
>
> The change is to put the file's text into the input:
>
> 
>
```python
answer = generate(doc + "\nQuestion: " + question + "\nAnswer:")
```
>
> This makes it *possible* for the model to use your figure. It does not *guarantee* a correct answer.

---

### Concrete-to-Abstract Model

#### Box 1: A language model predicts the next token

Give a language model the text `The sky is`. It does not return a sentence straight away. It returns a **probability** for every token in its vocabulary (the fixed list of tokens it knows). A probability is a share between 0 and 1, and all the shares add up to 1.

Your code, or the library it uses, picks one token, appends it to the text, and calls the model again. The numbers below are made up to show the loop.

| Step | Input so far | Next-token probabilities | Picked |
| --- | --- | --- | --- |
| 1 | `The sky is` | blue 0.60, clear 0.25, falling 0.10, all others 0.05 | `blue` |
| 2 | `The sky is blue` | `.` 0.70, today 0.20, all others 0.10 | `.` |
| 3 | `The sky is blue.` | end marker 0.55, all others 0.45 | stop |

The **end marker** is a special token meaning "stop here." The simplest picking rule is one you know: sort by probability and take the top one, with a tie-break. Other rules pick with some randomness, so the same input can give different outputs.

That is what **next-token predictor** means. A long answer is this one step repeated many times. Chat models work the same way, with extra training that makes their continuations read like replies.

#### The prompt and the context window

The **prompt** is all the text that goes into the model for one call. This includes your instructions, your question, and any document text you paste in.

The **context window** is the largest number of tokens the model can handle at once. The prompt and the newly generated tokens share it:

$$
n_{\text{prompt}} + n_{\text{new}} \le W
$$

Here $W$ is the window size. Rearranged for the prompt, $n_{\text{prompt}} \le W - n_{\text{new}}$. With $W = 1024$ and room reserved for 200 new tokens, the prompt may use at most 824 tokens. If text does not fit, the software may reject the call or cut text off.

A plain model call also has **no memory** of earlier calls. A chat program seems to remember because its code sends the earlier messages again inside the new prompt.

So the output has only two sources of information:

| Source | When it was set | Can your code change it for this call? |
| --- | --- | --- |
| Weights | During training | No |
| Prompt | Right now | Yes |

The weights behave somewhat like a stale derived copy. If your refund window changed after the model was trained, the weights do not update themselves.

#### Box 2: An encoder is a text-to-vector function

An **encoder** takes a piece of text and returns a vector with a fixed number of entries, $d$. One word gives $d$ numbers. A full paragraph also gives $d$ numbers. The result is often called an **embedding**.

Training arranges the encoder so that texts with similar meanings *tend* to get vectors pointing in similar directions. Here are tiny made-up vectors with $d = 3$, each of length 1:

| Text | Vector |
| --- | --- |
| A: `The cat sat on the mat.` | [0.6, 0.8, 0] |
| B: `A kitten rested on the rug.` | [0.8, 0.6, 0] |
| C: `Quarterly tax filing is due.` | [0, 0, 1] |

$$
\cos(A,B) = 0.48 + 0.48 + 0 = 0.96 \qquad \cos(A,C) = 0
$$

A and B share few words but get a high score. Compare vectors only if they came from the **same encoder**. Two different encoders arrange their numbers differently, even when $d$ matches.

#### The invariant

An **invariant** is a statement that stays true every time. Here it is:

> A model call can use only its weights and the input of that call. Your files are neither, unless their text was in the training data or your code puts it into the input.

Even a file that was in the training data is not opened again during the call, and it may be recalled wrongly or be out of date.

```mermaid
flowchart LR
    F[("Your files")] -->|"only if code reads them"| C["Your code"]
    C -->|"prompt"| G["Generator"]
    W["Generator weights"] --> G
    G -->|"next token"| S{"Stop?"}
    S -->|"no: append to input"| G
    S -->|"yes"| A["Output text"]
    C -->|"a string"| E["Encoder"]
    V["Encoder weights"] --> E
    E --> N["Vector of d numbers"]
```

Notice that no arrow goes from your files straight to either model.

#### Calling both from your own code

Install the libraries with `pip install torch transformers sentence-transformers`. The first run downloads two small open models. These libraries load and run models. They do not search your files.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from sentence_transformers import SentenceTransformer

tokenizer = AutoTokenizer.from_pretrained("distilgpt2")
lm = AutoModelForCausalLM.from_pretrained("distilgpt2")
encoder = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")

def generate(prompt, max_new=20):
    inputs = tokenizer(prompt, return_tensors="pt")   # text -> token IDs
    out = lm.generate(**inputs, max_new_tokens=max_new,
                      do_sample=False,                # always take the top token
                      pad_token_id=tokenizer.eos_token_id)
    start = inputs["input_ids"].shape[1]              # skip the prompt tokens
    return tokenizer.decode(out[0][start:])           # token IDs -> text

def encode(text):
    return encoder.encode(text).tolist()

print(generate("The sky is"))
print(len(encode("The sky is")))                      # 384
```

`distilgpt2` is very small and only continues text, so expect weak answers. Its window is 1,024 tokens. The encoder returns 384 numbers and, by default, reads only about the first 256 tokens, silently cutting off the rest.

A model can also run on someone else's server. Then each call is a request with a response and a timeout. If such a product offers file upload or web search, code on their side is what places that text into the model's input.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Put a document into the input

Create `leave.txt` containing `Staff receive 18 days of annual leave.` This script needs no downloads. `spy_generate` is a stand-in that shows exactly what a model would receive.

```python
def count_tokens(text):
    return len(text.split())      # toy tokenizer: one token per spaced word

def build_prompt(doc, question):
    return f"Use this text:\n{doc}\nQuestion: {question}\nAnswer:"

def spy_generate(prompt):
    print("MODEL RECEIVED:", repr(prompt))
    return "(model output)"

doc = open("leave.txt", encoding="utf-8").read().strip()          # step 1
question = "How many annual leave days do staff receive?"
prompt = build_prompt(doc, question)                              # step 2
assert count_tokens(prompt) + 20 <= 100                           # step 3
answer = spy_generate(prompt)                                     # step 4
```

| Step | What happens | Why it is needed |
| --- | --- | --- |
| 1 | Read the file into a string | The model cannot open your disk |
| 2 | Paste that string into the prompt | A variable you never pass has no effect |
| 3 | Check 20 prompt tokens + 20 new ≤ 100 | Text that does not fit cannot be relied on to arrive |
| 4 | Call the model with `prompt` | This string is everything the call receives from you |

The printout shows that the leave policy **reached** the model. It does not show that a real model would **use** it correctly. Those are two separate checks.

#### Faded practice: You finish it

> [!question] Fill the blanks
>
> 
>
```python
def answer(question, path, window=512, max_new=112):
    doc = open(path, encoding="utf-8").read()
    prompt = ____________                        # (A)
    if count_tokens(prompt) ____________:        # (B)
        raise ValueError("prompt does not fit")
    return generate(prompt, max_new)
```
>
> (C) The instructions and question use 50 tokens. What is the most the document can use?
>
> (D) You pass a 900-token file to `encode` from the code above. A key date sits at token 600. Can the vector reflect that date?

> [!check]- Answer & Why  
> **(A)** `build_prompt(doc, question)`. The document text must be part of the string you send.
>
> **(B)** `+ max_new > window`. Output tokens need room too, so checking the prompt alone is not enough.
>
> **(C)** $512 - 112 - 50 = 350$ tokens.
>
> **(D)** No. This encoder reads only about the first 256 tokens. Token 600 never enters the computation, and no error warns you.
>
> To use these functions with the real models, count with `len(tokenizer(prompt)["input_ids"])` instead of splitting on spaces.

#### Misconception 1: "A language model looks facts up in a stored database"

Ask for `The capital of the planet Zorbax is`. There is no such planet.

| Situation | Posting list or database | Language model |
| --- | --- | --- |
| Nothing matches | Returns an empty result | Still produces next-token probabilities |
| Where an answer came from | A record or document ID | No record is attached to the output |
| Adding a new fact | Insert it | Put it in the prompt, or train further |

The model may write a confident-sounding city name, or it may write "I don't know." Both are token sequences it generated. Neither is the result of a failed lookup.

Models often do state facts correctly, because training shaped their weights. That is recall built into the next-token computation, not a row fetched from a table.

#### Misconception 2: "An embedding preserves every character of the original text"

**A toy counterexample.** Suppose an encoder only counts the words `dog`, `bites`, `man`:

| Text | Vector |
| --- | --- |
| `dog bites man` | [1, 1, 1] |
| `man bites dog` | [1, 1, 1] |

The vectors are identical, so nothing can tell you which sentence produced them. Real encoders do take word order into account, so this is an extreme case.

**The general reason.** A 384-number vector stored with 4 bytes per number takes 1,536 bytes, or 12,288 bits. So at most $2^{12288}$ different vectors exist. Texts of 10,000 lowercase letters number $26^{10000}$, which is more than $2^{40000}$. Many different texts **must** share a vector.

Truncation gives a practical case: two texts that differ only after the cutoff produce the same vector.

**Lossy does not mean private.** Short texts can often be largely reconstructed from their embeddings. One 2023 study (Morris et al., *Text Embeddings Reveal (Almost) As Much As Text*) recovered 92% of 32-token inputs exactly. Protect vectors as carefully as the text.

This also differs from your posting lists. A posting list can directly answer "which documents contain this term?" An embedding has no labeled slot for each term. Keep the original text as the source of truth, and store its document ID beside the vector so you can get the text back.

---

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A teammate writes a "company assistant":
>
> 
>
```python
vectors = {}
for doc_id, text in documents.items():
    vectors[doc_id] = encode(text)

reply = generate("What is the travel meal limit?")
```
>
> 1. Explain why neither the documents nor the vectors can affect `reply` through this code.
> 2. They try `generate("What is the travel meal limit? " + str(vectors["travel"]))`. Does this give the generator the travel policy?
> 3. The travel policy changed yesterday. They also want to delete the original files "because we have the vectors." What should they do?

> [!check]- Answer & Why  
> **1.** `generate` receives only the question string. The `documents` and `vectors` variables exist in your program, but nothing passes them into the generator's input. Running the encoder does not change the generator's weights or its prompt.
>
> **2.** No. `str(...)` turns the vector into a long string of digits and punctuation. The generator reads those characters as ordinary text. It does not turn them back into the policy. The script needs to put `documents["travel"]` itself into the prompt and check that it fits.
>
> **3.** Keep the files, because they are the source of truth. Reload the changed text, build the prompt from the current version, and encode it again. The old vector is a stale derived copy. The generator's weights have not changed either.

---

### Retention Anchors

**Core primitives**

- **Language model:** input tokens in, next-token probabilities out, repeated to produce text.
- **Prompt and context window:** what you send in one call, and the token limit it shares with the output.
- **Encoder:** text in, a vector of fixed length $d$ out.

**Causal edges**

- Your code reads a file → places its text in the prompt → the generator **can** use it.
- Your code passes text to the encoder → the vector reflects only what the encoder actually read.
- A source file changes → prompts and vectors must be rebuilt from the new text.

**Boundary conditions**

- Text in the prompt is available to the model, but correct use is not guaranteed.
- Text over a limit may cause an error or be cut off silently.
- An embedding cannot be relied on to preserve every character, yet it can reveal a great deal.
- No file reaches either model just because it is on your disk or in a variable.
