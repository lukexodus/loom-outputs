## Next-Token Prediction and the Bigram Baseline

### Advance Organizer

The previous unit turned text into token IDs. This unit answers three questions:

1. What do we ask a language model to do with those IDs?
2. How do we score how well it does it?
3. What is the simplest model that any fancier one must beat? (Such a yardstick is called a **baseline**.)

```mermaid
flowchart LR
    T["Text"] --> I["Token IDs"]
    I --> S["Shifted input-target pairs"]
    S --> M["Model: probabilities for the next token"]
    M --> L["Mean negative log-likelihood"]
    L --> P["Perplexity"]
```

Three refreshers:

- **Tokenization** splits text into pieces from a fixed list, the vocabulary, and gives each piece an integer ID.
- **Conditional probability** $P(B \mid A)$ is the probability of $B$ once you know $A$ happened.
- **Cross-entropy** for one prediction is $-\ln(\text{probability the model gave the correct answer})$.

To keep the hand calculations small, this unit treats **each character as one token** and uses natural logarithms.

> [!question] Entry Prediction  
> The text `banana.` has 7 tokens. A model learns to guess the next token. How many separate guessing exercises does this one string provide: 1, 6, or 7? Also, if the model can see only the **single previous letter**, can it know when to stop after an `a`?

> [!check]- Answer & Why  
> **6 exercises**, one for every token that has a predecessor: `b→a`, `a→n`, `n→a`, `a→n`, `n→a`, `a→.`
>
> The first `b` has nothing before it, so here we treat it as given.
>
> **It cannot know when to stop.** The final `a` and the earlier `a`s look identical to a model that sees one letter. It can only say how often `a` was followed by each token.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Make the exercises

Line up the text against a copy of itself shifted left by one position.

| Position | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **Input** (what we have now) | b | a | n | a | n | a |
| **Target** (what comes next) | a | n | a | n | a | . |

Each column is one exercise. These are **shifted input-target pairs**: the target at position $t$ is the token at position $t+1$. No human labeling is needed, because the text supplies its own answers.

With the vocabulary `.`=0, `a`=1, `b`=2, `n`=3:

```python
ids     = [2, 1, 3, 1, 3, 1, 0]
inputs  = ids[:-1]   # [2, 1, 3, 1, 3, 1]   drop the last
targets = ids[1:]    # [1, 3, 1, 3, 1, 0]   drop the first
```

#### Step 2: Worked example. Build the model by counting

A **bigram** is a pair of neighboring tokens. A **bigram model** predicts the next token using only the current one.

**(a) Count each pair.** Rows are inputs and columns are targets.

| input ↓ / target → | . | a | b | n | row total |
| --- | --- | --- | --- | --- | --- |
| **.** | 0 | 0 | 0 | 0 | 0 |
| **a** | 1 | 0 | 0 | 2 | 3 |
| **b** | 0 | 1 | 0 | 0 | 1 |
| **n** | 0 | 2 | 0 | 0 | 2 |

*Why:* these counts are everything this model remembers about the text.

**(b) Divide each row by its row total.**

$$
P(n \mid a)=\tfrac{2}{3},\quad P(. \mid a)=\tfrac13,\quad P(a \mid b)=1,\quad P(a \mid n)=1
$$

*Why rows:* we want "given this input, what comes next?", so the choices for one input must sum to 1. The `.` row has no data, since `.` was never an input. We return to that problem below.

```mermaid
flowchart LR
    b(["b"]) -->|"1"| a(["a"])
    a -->|"2/3"| n(["n"])
    n -->|"1"| a
    a -->|"1/3"| dot(["."])
```

**(c) Score the whole string.** Multiply the probability given to each correct target:

$$
1\cdot\tfrac23\cdot 1\cdot\tfrac23\cdot 1\cdot\tfrac13=\tfrac{4}{27}
$$

*Why multiply:* the chain rule of probability builds the probability of a sequence from one conditional step at a time.

**(d) Turn the product into an average.** Take $-\ln$ and divide by the 6 predictions:

$$
L=\frac{-\ln(4/27)}{6}=\frac{1.9095}{6}=0.3183
$$

*Why:* longer texts have smaller products, so we need a per-prediction number. Logs also turn products into sums, which avoids floating-point underflow.

**(e) Undo the log.**

$$
\text{perplexity}=e^{L}=e^{0.3183}\approx 1.375
$$

*Why:* $e^L$ is easier to read. A model guessing uniformly among $k$ tokens gives each target $1/k$, so its perplexity is exactly $k$. A score of 1.375 means the model is, on average, less uncertain than a fair choice between 2 options.

#### Step 3: Faded example

> [!question] Your turn: train and score on `abab.`  
> Vocabulary: `.`, `a`, `b`.
>
> 1. Inputs are `a b a b`. Targets are `__ __ __ __`.
> 2. Counts: `a→b` = __, `b→a` = __, `b→.` = __
> 3. $P(b\mid a)$ = __, $P(a\mid b)$ = __, $P(.\mid b)$ = __
> 4. Perplexity on `abab.` = __

> [!check]- Answer & Why
>
> 1. Targets are `b a b .`, the text shifted by one.
> 2. Counts are 2, 1, 1. They total 4, matching the 4 pairs.
> 3. $1,\ \tfrac12,\ \tfrac12$. Row `a` has total 2 and row `b` has total 2.
> 4. The product is $1\cdot\tfrac12\cdot1\cdot\tfrac12=\tfrac14$. Perplexity is $4^{1/4}=\sqrt2\approx1.414$. You take the 4th root because there are **4 predictions**, although the string has 5 tokens.

#### Step 4: Abstract rule

For tokens $x_1,\dots,x_T$, the chain rule of probability gives an **exact** identity:

$$
P(x_1,\dots,x_T)=P(x_1)\prod_{t=1}^{T-1}P(x_{t+1}\mid x_1,\dots,x_t)
$$

The symbol $\prod$ means "multiply all these terms", just as $\sum$ means "add them".

This is the **autoregressive factorization**. "Auto" means self and "regressive" means predicting from what came before: the sequence is predicted from its own past. To generate text, you pick a next token, append it, and repeat.

The bigram model then adds an **assumption** that is usually false:

$$
P(x_{t+1}\mid x_1,\dots,x_t)\approx P(x_{t+1}\mid x_t)
$$

With $N$ scored predictions:

$$
L=-\frac1N\sum \ln P(\text{correct target}),\qquad \text{perplexity}=e^{L}
$$

Perplexity is also the inverse of the **geometric mean** of the correct-token probabilities (multiply the $N$ values, then take the $N$-th root). Lower is better, and 1 is the minimum.

---

### First-Principles Mechanism & Misconceptions

#### Zero counts break the score

Score the new text `nab.` with the model trained on `banana.`. The pair `a→b` never appeared, so it gets probability 0. Then $-\ln 0=\infty$, and the perplexity is infinite.

A simple repair is **add-one smoothing**: add 1 to every cell before dividing each row. It reserves some probability for unseen pairs. Row `a` changes from counts $[1,0,0,2]$ to probabilities $[\tfrac27,\tfrac17,\tfrac17,\tfrac37]$. The empty `.` row becomes uniform.

#### Run it

```python
import math
import torch
import torch.nn.functional as F

stoi = {".": 0, "a": 1, "b": 2, "n": 3}   # string-to-ID
V = len(stoi)                             # vocabulary size

def encode(text):
    return torch.tensor([stoi[ch] for ch in text], dtype=torch.long)

ids = encode("banana.")
counts = torch.zeros(V, V)                # (V, V)
for i, j in zip(ids[:-1].tolist(), ids[1:].tolist()):
    counts[i, j] += 1

def to_probs(counts, alpha):
    c = counts + alpha
    return c / c.sum(dim=1, keepdim=True) # each row divided by its total

def perplexity(P, text):
    t = encode(text)
    x, y = t[:-1], t[1:]                  # shifted pairs, shape (N,)
    nll = -torch.log(P[x, y]).mean()      # P[x, y] has shape (N,)
    return torch.exp(nll).item()

P0 = to_probs(counts, 0.0)   # row "." is 0/0 = nan; these tests never read it
assert math.isclose(perplexity(P0, "banana."), 6.75 ** (1/6), rel_tol=1e-5)
assert math.isinf(perplexity(P0, "nab."))

P1 = to_probs(counts, 1.0)
assert math.isclose(perplexity(P1, "banana."), (1715/9) ** (1/6), rel_tol=1e-5)
assert math.isclose(perplexity(P1, "nab."), 70 ** (1/3), rel_tol=1e-5)

# The same score through cross-entropy
x, y = ids[:-1], ids[1:]
ce = F.cross_entropy(torch.log(P1[x]), y) # logits (6, 4), targets (6,)
assert math.isclose(torch.exp(ce).item(), perplexity(P1, "banana."), rel_tol=1e-5)
```

`cross_entropy` applies softmax to its input. Softmax of $\ln p$ returns $p$ when $p$ sums to 1, so **perplexity = exp(mean cross-entropy)**.

Smoothing raises the training perplexity from about 1.37 to 2.40. It lowers the score on seen data in exchange for never declaring an unseen pair impossible. On `nab.` the result is about 4.12, which is **worse than uniform guessing** (4.0). Perplexity can exceed the vocabulary size.

#### Misconception 1: "Training predicts only the final token"

> [!question] Predict  
> A batch holds 2 chunks (short slices of text), each with 4 input tokens. How many predictions contribute to the loss: 2 or 8?

> [!check]- Answer & Why  
> **8.** Every position has its own target, so a batch of $B$ chunks of length $T$ gives $B\times T$ predictions.

**Refute it with shapes:**

```python
x = torch.stack([ids[0:4], ids[2:6]])   # (B=2, T=4)
y = torch.stack([ids[1:5], ids[3:7]])   # (B=2, T=4), shifted by one
logits = torch.log(P1[x])               # (2, 4, V=4)

loss_all  = F.cross_entropy(logits.reshape(-1, V), y.reshape(-1))  # 8 predictions
loss_last = F.cross_entropy(logits[:, -1, :], y[:, -1])            # only 2
```

Both lines run without error, but `loss_last` discards 6 of the 8 examples.

**Repair:** the factorization has one factor per position. The log of that product is a sum over **all** of them. When generating, you use only the last position's output, because the earlier tokens are already known. That is probably where the confusion comes from.

One rule will still hold for models with longer memory: the prediction at position $t$ may use inputs up to $t$, never its target or anything later.

#### Misconception 2: "Lower perplexity wins, whatever the tokenizer"

> [!question] Predict  
> Two models each give the string `banana.` a total probability of $1/64$. A start marker (a special token) comes first, so every piece of the string is predicted.
>
> - Model A uses characters: `b a n a n a .`
> - Model B uses larger tokens: `ba na na .`
>
> Do they have the same perplexity?

> [!check]- Answer & Why  
> **No**, even though they are equally good on this text.
>
> - A makes 7 predictions: $64^{1/7}\approx1.81$
> - B makes 4 predictions: $64^{1/4}\approx2.83$
>
> The total surprise, $\ln 64$, is the same. It is divided by a different number of tokens.

**Repair:** a token is not a fixed unit of text. To compare across tokenizers, score the **same text** and divide the total negative log-likelihood by a unit that does not depend on the tokenizer, such as characters or bytes:

$$
\text{per-character perplexity}=\exp\!\left(\frac{\text{total NLL}}{\text{number of characters}}\right)
$$

Here both give $64^{1/7}$.

#### Boundary: one token of memory

Starting from `b`, the model assigns these probabilities:

| Complete output | Calculation | Probability |
| --- | --- | --- |
| `ba.` | $1\cdot\frac13$ | $\frac13$ |
| `bana.` | $1\cdot\frac23\cdot1\cdot\frac13$ | $\frac29$ |
| `banana.` | from the worked example | $\frac4{27}$ |

The model trained only on `banana.` rates `ba.` **more likely than its own training text**. It cannot tell the first `a` from the third. More training data would not fix this, because the information is missing from its input.

Counting with longer memory also scales badly. With $V=50{,}000$, a bigram table has $V^2=2.5$ billion cells, about 10 GB in `float32`. Remembering two tokens needs $V^3$ cells, about 500 TB, and most would never be observed.

---

### Contrasting Cases

All four predictors below are scored on the same 6 targets of `banana.`:

| Predictor | What it uses | Perplexity | Verdict |
| --- | --- | --- | --- |
| Uniform guess | nothing | 4.00 | Floor to beat |
| Frequency only (a "unigram" model) | how common each target is | 2.75 | Ignores context |
| Bigram, unsmoothed | the current token | 1.37 | One token of memory helps a lot |
| **Non-example:** sees the answer | the target itself | 1.00 | Cheating, and useless for generation |

Now compare when one token of context is enough:

| Situation | Is the previous token enough? |
| --- | --- |
| Next letter after `q` in typical English | Usually yes, it is very often `u` |
| "The keys on the table ___" (word tokens) | No. "are" depends on "keys", but the model sees only "table" |

**Non-example of next-token training:** labeling a whole review as positive or negative gives one target per sequence. Next-token prediction gives one target per position.

---

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> Write the probability of the sequence $x_1x_2x_3x_4$ in its exact factorized form, then under the bigram assumption. Which of the two involves an approximation?

> [!check]- Answer & Why  
> Exact: $P(x_1)\,P(x_2\mid x_1)\,P(x_3\mid x_1,x_2)\,P(x_4\mid x_1,x_2,x_3)$
>
> Bigram: $P(x_1)\,P(x_2\mid x_1)\,P(x_3\mid x_2)\,P(x_4\mid x_3)$
>
> Only the bigram form approximates. The first is the chain rule of probability and holds for any distribution. The bigram model drops older tokens from each condition.

> [!question] 2. Discrimination: find the bug  
> A script uses `x = ids[:-1]` and `y = ids[:-1]`, builds a bigram count table, and reports perplexity 1.0. What happened?

> [!check]- Answer & Why  
> The targets were not shifted. Each token is being "predicted" from itself, so every count lands on the diagonal of the table and every correct probability is 1. The fix is `y = ids[1:]`. The shapes match either way, so a shape check will not catch this.

> [!question] 3. Discrimination: which comparison is fair?
>
> - (A) Two character models, same vocabulary, same test text, same scoring rule: 2.1 vs 2.6.
> - (B) A model with 50,000 tokens scores 20, and one with 1,000 tokens scores 12, on the same article.
> - (C) Model X scores 3 on news and model Y scores 4 on poetry.

> [!check]- Answer & Why  
> **Only (A).** In (B), the tokenizers split the article into different numbers of predictions, so the per-token averages use different units. In (C), the texts differ, and one may simply be harder to predict.

> [!question] 4. Novel transfer: weather  
> Daily weather, sunny (S) or rainy (R), was recorded as `S S R R S S S R`. Build an unsmoothed bigram model. Then compute its perplexity on the new sequence `R S R`, and compare it with a coin flip.

> [!check]- Answer & Why  
> The 7 pairs give `S→S` 3, `S→R` 2, `R→R` 1, `R→S` 1.
>
> So $P(S\mid S)=0.6$, $P(R\mid S)=0.4$, $P(S\mid R)=P(R\mid R)=0.5$.
>
> `R S R` has 2 predictions: $0.5\times0.4=0.2$. Perplexity is $0.2^{-1/2}=\sqrt5\approx2.24$.
>
> A coin flip scores 2, so this model does **worse** here. It learned that sunny days tend to persist, and the one sunny day in the new data was followed by rain. Two predictions are far too few to judge a model reliably.

> [!question] 5. Production: write the batch maker  
> Write `make_batch(ids, starts, T)` that returns inputs and targets, each of shape `(len(starts), T)`. Add assert tests.

> [!check]- Answer & Why
>
> 
>
```python
def make_batch(ids, starts, T):
    x = torch.stack([ids[s : s + T] for s in starts])
    y = torch.stack([ids[s + 1 : s + T + 1] for s in starts])
    return x, y

x, y = make_batch(torch.arange(10), [0, 5], 4)
assert x.shape == y.shape == (2, 4)
assert torch.equal(x[:, 1:], y[:, :-1])            # targets are shifted inputs
assert torch.equal(y[1], torch.tensor([6, 7, 8, 9]))
```
>
> Each example consumes $T+1$ tokens, so the last valid start is `len(ids) - T - 1`.

> [!question] 6. Spiral link: why are counts the right answer?  
> In `banana.`, the input `a` occurs 3 times with targets `n`, `n`, `.`. Suppose one trainable list of 4 logits (order `.`, `a`, `b`, `n`) is used all 3 times. Using the softmax cross-entropy gradient $p-y$, find the probabilities $p$ at which the summed gradient is zero.

> [!check]- Answer & Why  
> Here $y$ has a 1 at the correct target and 0 elsewhere. The same logits are used three times, so the gradients add:
>
> $$
> \sum(p-y)=3p-[1,0,0,2]=0\ \Rightarrow\ p=\left[\tfrac13,0,0,\tfrac23\right]
> $$
>
> This is exactly row `a` divided by its total. Counting finds directly the probabilities that minimize training cross-entropy. Gradient descent would approach the same values. It only approaches them, because softmax gives exactly 0 only in the limit of a logit going to $-\infty$. Averaging instead of summing divides the gradient by 3 and leaves the zero point unchanged.

---

### Retention Anchors

**Primitives**

- **Autoregressive factorization:** sequence probability is the product of next-token probabilities, each conditioned on the past.
- **Shifted pairs:** `x = ids[:-1]`, `y = ids[1:]`.
- **Bigram model:** count neighboring pairs, then normalize each row.
- **Perplexity:** $\exp(\text{mean negative log-likelihood per token})$.

**Cause → effect**

- Every position has a target → $B\times T$ predictions per batch.
- Unseen pair with no smoothing → probability 0 → infinite perplexity.
- One token of memory → identical current tokens get identical predictions → longer dependencies are lost.
- Different tokenizer → different number of predictions → per-token perplexities are not comparable.

**Refuted**

- ~~Training predicts only the final token.~~ It scores every position.
- ~~Perplexity is comparable across tokenizers.~~ Use the same text and a shared unit such as bytes or characters.
