## Supervised Fine-Tuning Data and Loss Masking

### Advance Organizer

**Goal.** Turn two (prompt, response) pairs into three tensors (input IDs, labels, mask) so that only response tokens are scored, then train on them.

**When this applies.** You have a pretrained checkpoint and examples that show the desired answer for each prompt. Continuing to train on such pairs is **supervised fine-tuning**.

**What you already have**

- **Transfer learning and freezing:** you reuse pretrained weights and choose which parameters may change.
- **Tokenization and BPE:** text becomes a list of integer token IDs, including special tokens.
- **Causal self-attention:** each position may use itself and earlier positions, never later ones.

**What is new**

- **Instruction template:** the fixed token pattern that wraps a prompt and response.
- **Ignored label positions:** positions that contribute no loss.
- **Padding and attention mask:** filler tokens that make rows equally long, plus a 1/0 tensor marking which tokens are real.

The objective is still next-token prediction, as in the bigram baseline, and the training loop is still mini-batch SGD's canonical loop. What changes is **which predictions count**.

> [!question] Entry Prediction  
> You have two examples of different lengths. You pad the shorter one with ID 0 and set `labels = input_ids.clone()` (a copy). The code runs and the loss falls. What, if anything, is wrong?

> [!check]- Answer & Why  
> Every next token is scored, including prompt words, template markers and padding. No error appears, because ID 0 is a valid vocabulary entry and predicting it is a valid task. The model spends part of its training learning to write your prompts and to emit filler. A falling loss cannot tell you this.

### Conceptual Why + Worked Example

#### Step 1: Fix the template

Our two examples are `"add two three" → "five"` and `"sky" → "blue"`. To keep tracing easy, each word is one token.

| ID | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| token | `<pad>` | `<user>` | `<asst>` | `<eos>` | `add` | `two` | `three` | `five` | `sky` | `blue` |

The template is:

`<user>` prompt `<asst>` response `<eos>`

- `<user>` says "a request starts here".
- `<asst>` (assistant) says "now answer".
- `<eos>` (end of sequence) says "the answer is finished".

A pretrained model continues text. The template is how your data tells it where the request ends and its answer begins.

#### Step 2: Encode one example

Build two lists of equal length. `input_ids` is what the model reads. `labels` holds the token itself where it belongs to the response, and **−100** everywhere else.

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| token | `<user>` | `add` | `two` | `three` | `<asst>` | `five` | `<eos>` |
| `input_ids` | 1 | 4 | 5 | 6 | 2 | 7 | 3 |
| `labels` | −100 | −100 | −100 | −100 | −100 | 7 | 3 |

−100 is not a token. It is a flag meaning "do not score this", and it is the default value of `ignore_index` in PyTorch's cross-entropy.

`<eos>` **is scored**. It is part of the response, and scoring it is how the model learns to stop.

#### Step 3: Pad the batch

A tensor must be rectangular. The second example has length 5, so it needs two filler tokens.

| tensor | row A (`add`) | row B (`sky`) |
| --- | --- | --- |
| `input_ids` | `[1, 4, 5, 6, 2, 7, 3]` | `[1, 8, 2, 9, 3, 0, 0]` |
| `labels` | `[-100, -100, -100, -100, -100, 7, 3]` | `[-100, -100, -100, 9, 3, -100, -100]` |
| `attention_mask` | `[1, 1, 1, 1, 1, 1, 1]` | `[1, 1, 1, 1, 1, 0, 0]` |

All three have shape `[B, T] = [2, 7]`.

The two kinds of masking answer different questions:

|  | question | where it acts |
| --- | --- | --- |
| `attention_mask = 0` | May other tokens **look at** this one? | inside attention |
| `labels = -100` | Is a prediction **graded** here? | inside the loss |

A prompt token has mask 1 and label −100: it is read, but not graded. A padding token has mask 0 and label −100.

`input_ids` must never contain −100, because the embedding table has no row −100.

#### Step 4: Shift, then score

The logits at position `t` predict the token at `t+1`. So drop the last logit and the first label:

- `logits[:, :-1]` has shape `[2, 6, 10]`
- `labels[:, 1:]` has shape `[2, 6]`

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 270" role="img" font-family="monospace" font-size="13" text-anchor="middle">  
<title>(svg_diagram) What each position is asked to predict</title>  
<rect x="0" y="0" width="680" height="270" fill="`#ffffff`" />  
<text x="340" y="20" fill="`#111111`" font-weight="bold">(svg_diagram) input above, target (the next token) below</text>  
<g fill="`#111111`">  
<text x="55" y="58">A input</text><text x="55" y="103">A target</text><text x="55" y="178">B input</text><text x="55" y="223">B target</text>  
</g>  
<g fill="`#e3f2fd`" stroke="`#1565c0`">  
<rect x="112" y="40" width="72" height="28" /><rect x="192" y="40" width="72" height="28" /><rect x="272" y="40" width="72" height="28" /><rect x="352" y="40" width="72" height="28" /><rect x="432" y="40" width="72" height="28" /><rect x="512" y="40" width="72" height="28" /><rect x="592" y="40" width="72" height="28" />  
<rect x="112" y="160" width="72" height="28" /><rect x="192" y="160" width="72" height="28" /><rect x="272" y="160" width="72" height="28" /><rect x="352" y="160" width="72" height="28" /><rect x="432" y="160" width="72" height="28" />  
</g>  
<g fill="`#ffe0b2`" stroke="`#e65100`"><rect x="512" y="160" width="72" height="28" /><rect x="592" y="160" width="72" height="28" /></g>  
<g fill="`#eeeeee`" stroke="`#9e9e9e`">  
<rect x="112" y="85" width="72" height="28" /><rect x="192" y="85" width="72" height="28" /><rect x="272" y="85" width="72" height="28" /><rect x="352" y="85" width="72" height="28" />  
<rect x="112" y="205" width="72" height="28" /><rect x="192" y="205" width="72" height="28" /><rect x="432" y="205" width="72" height="28" /><rect x="512" y="205" width="72" height="28" />  
</g>  
<g fill="`#c8e6c9`" stroke="`#2e7d32`" stroke-width="2"><rect x="432" y="85" width="72" height="28" /><rect x="512" y="85" width="72" height="28" /><rect x="272" y="205" width="72" height="28" /><rect x="352" y="205" width="72" height="28" /></g>  
<g stroke="`#555555`"><path d="M148 68V85M228 68V85M308 68V85M388 68V85M468 68V85M548 68V85M148 188V205M228 188V205M308 188V205M388 188V205M468 188V205M548 188V205" /></g>  
<g fill="`#111111`">  
<text x="148" y="59">&lt;user&gt;</text><text x="228" y="59">add</text><text x="308" y="59">two</text><text x="388" y="59">three</text><text x="468" y="59">&lt;asst&gt;</text><text x="548" y="59">five</text><text x="628" y="59">&lt;eos&gt;</text>  
<text x="148" y="104">−100</text><text x="228" y="104">−100</text><text x="308" y="104">−100</text><text x="388" y="104">−100</text><text x="468" y="104">five</text><text x="548" y="104">&lt;eos&gt;</text>  
<text x="148" y="179">&lt;user&gt;</text><text x="228" y="179">sky</text><text x="308" y="179">&lt;asst&gt;</text><text x="388" y="179">blue</text><text x="468" y="179">&lt;eos&gt;</text><text x="548" y="179">&lt;pad&gt;</text><text x="628" y="179">&lt;pad&gt;</text>  
<text x="148" y="224">−100</text><text x="228" y="224">−100</text><text x="308" y="224">blue</text><text x="388" y="224">&lt;eos&gt;</text><text x="468" y="224">−100</text><text x="548" y="224">−100</text>  
<text x="340" y="258">green = scored (4 positions), grey = ignored (8 positions)</text>  
</g>  
</svg>

Notice that the position **holding `<asst>`** predicts the first response word.

#### Why ignoring works

Let $s_{b,t}$ be 1 if position $t$ of row $b$ is scored and 0 otherwise. Let $\ell_{b,t}$ be the negative log of the probability given to the correct next token.

$$
L=\frac{\sum_b\sum_t s_{b,t}\,\ell_{b,t}}{\sum_b\sum_t s_{b,t}}
$$

- An ignored position is multiplied by 0, so no gradient starts at its logits.
- The denominator counts **scored tokens**, not rows or positions. Here it is 4.
- Prompt tokens still receive gradient. The prediction of `five` attends to `add`, `two` and `three`, so the gradient flows back through attention into them.

"Ignored" means **not graded**, not unseen.

#### Step 5: The complete program

The tiny model below starts from random weights and stands in for a pretrained checkpoint. A real run would load weights at that point.

**Data: template, encoding, padding**

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import DataLoader

VOCAB = ["<pad>", "<user>", "<asst>", "<eos>", "add", "two", "three", "five", "sky", "blue"]
ID = {word: i for i, word in enumerate(VOCAB)}
PAD, EOS, IGNORE = ID["<pad>"], ID["<eos>"], -100

def render_prompt(prompt):          # the ONE place the template lives
    return [ID["<user>"]] + [ID[w] for w in prompt.split()] + [ID["<asst>"]]

def encode(prompt, response):
    p = render_prompt(prompt)
    r = [ID[w] for w in response.split()] + [EOS]
    return p + r, [IGNORE] * len(p) + r      # grade the response only

def collate(examples):              # turns a list of examples into one batch
    rows = [encode(p, r) for p, r in examples]
    B, T = len(rows), max(len(ids) for ids, _ in rows)
    input_ids = torch.full((B, T), PAD, dtype=torch.long)      # start as all filler
    labels = torch.full((B, T), IGNORE, dtype=torch.long)      # start as all ignored
    mask = torch.zeros((B, T), dtype=torch.long)               # start as all fake
    for b, (ids, labs) in enumerate(rows):
        n = len(ids)
        input_ids[b, :n] = torch.tensor(ids)    # overwrite the real part
        labels[b, :n] = torch.tensor(labs)
        mask[b, :n] = 1
    return input_ids, labels, mask
```

**Model: where the attention mask is used**

```python
class TinyLM(nn.Module):
    def __init__(self, V=len(VOCAB), d=32, max_len=16):
        super().__init__()
        self.tok = nn.Embedding(V, d)
        self.pos = nn.Embedding(max_len, d)
        self.q, self.k, self.v = nn.Linear(d, d), nn.Linear(d, d), nn.Linear(d, d)
        self.ffn = nn.Sequential(nn.LayerNorm(d), nn.Linear(d, 4 * d),
                                 nn.GELU(), nn.Linear(4 * d, d))
        self.head = nn.Linear(d, V)

    def forward(self, input_ids, mask):                       # both [B, T]
        T = input_ids.size(1)
        # cumsum is a running total: positions count real tokens only
        positions = (mask.cumsum(dim=1) - 1).clamp(min=0)     # clamp: no negatives
        x = self.tok(input_ids) + self.pos(positions)         # [B, T, d]
        scores = self.q(x) @ self.k(x).transpose(-2, -1) / x.size(-1) ** 0.5  # [B, T, T]
        causal = torch.ones(T, T, dtype=torch.bool, device=x.device).tril()
        allowed = causal & mask[:, None, :].bool()            # no looking at padding
        # each position may see itself, so no row is all -inf (softmax would give NaN)
        allowed = allowed | torch.eye(T, dtype=torch.bool, device=x.device)
        weights = scores.masked_fill(~allowed, float("-inf")).softmax(dim=-1)
        x = x + weights @ self.v(x)
        x = x + self.ffn(x)
        return self.head(x)                                   # [B, T, V]
```

NaN means "not a number", the result of an undefined calculation.

**Loss and loop**

```python
def sft_loss(logits, labels):
    pred = logits[:, :-1]            # predictions made at t = 0 .. T-2
    target = labels[:, 1:]           # tokens at t = 1 .. T-1
    return F.cross_entropy(pred.reshape(-1, pred.size(-1)), target.reshape(-1),
                           ignore_index=IGNORE)      # mean over scored tokens only

train_data = [("add two three", "five"), ("sky", "blue")]

def train(data, steps=100, seed=0):
    torch.manual_seed(seed)
    model = TinyLM()
    opt = torch.optim.AdamW(model.parameters(), lr=1e-2)
    loader = DataLoader(data, batch_size=2, shuffle=True, collate_fn=collate)
    model.train()
    for epoch in range(steps):
        for input_ids, labels, mask in loader:
            opt.zero_grad()
            loss = sft_loss(model(input_ids, mask), labels)
            loss.backward()
            nn.utils.clip_grad_norm_(model.parameters(), 1.0)
            opt.step()
    return model, loss.item()

@torch.no_grad()
def reply(model, prompt_ids, max_new=6):
    model.eval()
    ids = list(prompt_ids)
    for _ in range(max_new):
        x = torch.tensor([ids])
        next_id = model(x, torch.ones_like(x))[0, -1].argmax().item()  # most likely token
        ids.append(next_id)
        if next_id == EOS:
            break
    return " ".join(VOCAB[i] for i in ids[len(prompt_ids):])
```

With frozen layers, the loop is unchanged; you give the optimizer only the trainable parameters. On a real model, also track validation loss on held-out pairs, and check older skills for catastrophic forgetting.

#### Step 6: Test the masking before training

A wrong mask raises no error, so assert it.

```python
input_ids, labels, mask = collate(train_data)
torch.manual_seed(0)
model = TinyLM()
logits = model(input_ids, mask)
logits.retain_grad()                 # keep .grad on this non-leaf tensor
loss = sft_loss(logits, labels)
loss.backward()

scored = labels[:, 1:] != IGNORE
assert scored.sum() == 4
has_grad = logits.grad[:, :-1].abs().sum(-1) > 0
assert torch.equal(has_grad, scored)         # gradient starts only at scored positions

total, count = 0, 0                          # each example alone, with no padding
for example in train_data:
    i, l, m = collate([example])
    n = (l[:, 1:] != IGNORE).sum()
    total, count = total + sft_loss(model(i, m), l) * n, count + n
assert torch.allclose(loss, total / count)   # padding changed nothing
```

The familiar $\ln V$ check still works: all-zero logits give $\ln 10 \approx 2.303$. It **cannot detect a masking bug**, since every set of positions averages to the same value.

#### Step 7: Is the template cosmetic?

After `model, final_loss = train(train_data)`, the loss is below 0.001.

> [!question] Predict before reading on  
> At inference you send `<user> add two three` and leave out `<asst>`. Will the model still answer `five`?

> [!check]- Answer & Why  
> There is no reason it should. In training, the position holding `three` had target `<asst>`, which was labeled −100. Nothing ever graded what follows `three`. The model learned to answer at the position holding `<asst>`, so removing it asks for output from an untrained position.

Results from running this code on CPU with PyTorch 2.16 (exact wrong outputs may differ on your setup):

| prompt sent | `add two three` | `sky` |
| --- | --- | --- |
| training template | `five <eos>` | `blue <eos>` |
| `<asst>` left out | `<eos>` | `five blue <eos>` |
| `<user>` left out | `<eos>` | `blue blue <eos>` |

The first row was also correct for every seed from 0 to 9. The template is **part of the input**, so changing it changes the function's argument. On large pretrained models the damage is often quieter, showing up as worse answers rather than obvious nonsense `[Inference]`.

In Hugging Face libraries, the tokenizer can store this pattern as a "chat template", applied with `apply_chat_template`. For inference, set `add_generation_prompt=True` so the text ends where the answer should begin.

### Faded Example

The new batch is `("sky", "blue sky")` and `("add three two", "five")`.

> [!question] Fill in every blank  
> **1. Tensors.** Row 2 is given.
>
| tensor | row 1 | row 2 |
| --- | --- | --- |
| `input_ids` | ______ | `[1, 4, 6, 5, 2, 7, 3]` |
| `labels` | ______ | `[-100, -100, -100, -100, -100, 7, 3]` |
| `attention_mask` | ______ | `[1, 1, 1, 1, 1, 1, 1]` |
>
> **2. Shifted targets.** Write `labels[:, 1:]` for both rows. How many positions are scored?
>
> **3. Loss.** The per-token losses at scored positions are 0.9, 1.5, 0.3 (row 1) and 1.2, 0.1 (row 2). What is the batch loss?
>
> **4. Code.**
>
> 
>
```python
pred = logits[:, ______]
target = labels[:, ______]
loss = F.cross_entropy(pred.reshape(-1, pred.size(-1)), target.reshape(-1),
                       ______=IGNORE)
```

> [!check]- Answer & Why  
> **1.** Row 1 is `<user> sky <asst> blue sky <eos>` plus one pad.
>
> - `input_ids`: `[1, 8, 2, 9, 8, 3, 0]`
> - `labels`: `[-100, -100, -100, 9, 8, 3, -100]`
> - `attention_mask`: `[1, 1, 1, 1, 1, 1, 0]`
>
> The first `sky` is prompt, so it is ignored. The second `sky` is response, so it is scored. **Role decides, not the word.**
>
> **2.** `[-100, -100, 9, 8, 3, -100]` and `[-100, -100, -100, -100, 7, 3]`, so 5 positions.
>
> **3.** $(0.9+1.5+0.3+1.2+0.1)/5 = 4.0/5 = 0.8$. Averaging the two row means would give $(0.9+0.65)/2 = 0.775$, a different objective. The mean over tokens gives longer responses more weight.
>
> **4.** `:-1`, `1:`, `ignore_index`. The prediction at `t` pairs with the token at `t+1`.

### Boundary Conditions & Failure Modes

#### Padding is not automatically harmless

**Unmasked labels.** Take two rows of lengths 20 and 200 with `labels = input_ids.clone()`. After the shift there are $2 \times 199 = 398$ targets, and 180 of them are padding: about 45% of the loss grades filler.

**Unmasked attention.** With **right padding** (filler at the end), causal attention already stops real tokens from seeing pads. With **left padding** (filler at the start, common when generating for a batch), pads are in every real token's past. On the untrained `sky` example with two left pads:

- With the mask and mask-based positions, logits match the unpadded run up to rounding.
- With an all-ones mask, some logits differ by about 2.9.

Pass the mask either way. Correctness should not depend on which side someone padded.

#### Silent and loud failures

| failure | symptom | fix |
| --- | --- | --- |
| `<eos>` labeled −100 | Replies run to the length limit. This happened for seeds 0 to 4. | Score the response's `<eos>` |
| Pad ID set equal to EOS ID, then `labels[input_ids == PAD] = -100` | The real `<eos>` is erased too | Build labels from row lengths, as `collate` does |
| Shifting in the data **and** in the loss | Model is trained to predict two tokens ahead | Shift in exactly one place |
| Length limit cuts off the whole response | A fully ignored batch gives a `nan` loss | Count scored tokens and drop empty rows |
| Cut removes only the end of a response | No `<eos>` to learn from | Drop or re-cut the example |
| With BPE, prompt plus response is tokenized as one string | A merge may cross the boundary, so `len(prompt_ids)` points to the wrong place | Check that the prompt IDs are an exact prefix |

#### The model imitates its data, mistakes included

Change the first example's answer to the wrong word: `("add two three", "two")`. Training again drives the loss below 0.001, and the model replies `two <eos>`.

The loss measures **agreement with your labels, not truth**. A low training loss on bad data means the errors were learned well. Read samples of your data, and evaluate on separately checked examples.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: build the batch and the step  
> Without looking above, use the vocabulary table and template for `("add five two three", "sky")` and `("five", "two three")`. The answers are arbitrary; treat them as data.
>
> Write `input_ids`, `labels` and `attention_mask` with right padding, list the shifted targets, and count the scored positions. Then write the loss function and one training step.

> [!check]- Answer & Why
>
| tensor | row 1 | row 2 |
| --- | --- | --- |
| `input_ids` | `[1,4,7,5,6,2,8,3]` | `[1,7,2,5,6,3,0,0]` |
| `labels` | `[-100,-100,-100,-100,-100,-100,8,3]` | `[-100,-100,-100,5,6,3,-100,-100]` |
| `attention_mask` | `[1,1,1,1,1,1,1,1]` | `[1,1,1,1,1,1,0,0]` |
| shifted targets | `[-100,-100,-100,-100,-100,8,3]` | `[-100,-100,5,6,3,-100,-100]` |
>
> There are 5 scored positions.
>
> 
>
```python
def sft_loss(logits, labels):
    V = logits.size(-1)
    return F.cross_entropy(logits[:, :-1].reshape(-1, V),
                           labels[:, 1:].reshape(-1), ignore_index=-100)

opt.zero_grad()
loss = sft_loss(model(input_ids, mask), labels)
loss.backward()
opt.step()
```
>
> `reshape` is needed because the slices are not contiguous in memory, so `view` would fail.

> [!question] 2. Transfer: a two-turn conversation  
> A **turn** is one message. This example has two requests and two answers:  
> `<user> sky <asst> blue <eos> <user> add two three <asst> five <eos>`
>
> The model should learn to write both answers. Give the aligned `labels`.

> [!check]- Answer & Why  
> `[-100,-100,-100,9,3,-100,-100,-100,-100,-100,7,3]`
>
> Both answers and both `<eos>` tokens are scored. The second `<user>` message is ignored even though it comes after a response. A rule such as "ignore everything before the first `<asst>`" would wrongly grade the second request. Mask by **who wrote each token**.

> [!question] 3. Transfer: diagnose the run  
> A colleague's loss falls smoothly, and replies begin with correct answers but never stop. Their code has `tok_pad = tok_eos` and `labels[input_ids == tok_pad] = -100`. Explain the cause and the fix.

> [!check]- Answer & Why  
> The comparison matches by ID, so it cannot tell a filler token from the real end marker. Every `<eos>` became −100, and stopping was never graded. Build `labels` filled with −100 and copy in each row's real labels by length. The pad ID may then safely equal the EOS ID in `input_ids`, provided the attention mask is also built from lengths.

### Retention Anchors

**Decision triggers**

- You have (prompt, response) pairs: template, encode, pad, mask, shift, score.
- Replies never stop: check that `<eos>` is scored.
- Good training loss but poor replies: compare the inference token IDs with the training IDs, one by one.

**Invariants**

- `input_ids`, `labels` and `attention_mask` share shape `[B, T]`.
- −100 goes in `labels` only, never in `input_ids`.
- `attention_mask` controls what is **seen**; −100 controls what is **graded**.
- Response tokens and their `<eos>` are graded.
- The shift happens exactly once.
- The inference prompt ends exactly where the graded response began.

**Error traps**

- "It runs and the loss falls" does not show the mask is right. Print the decoded tokens at the scored positions of one batch.
- "The template is just formatting" is false: it is input to the model.
- "Low loss means correct answers" is false: it means the model matches the data.
