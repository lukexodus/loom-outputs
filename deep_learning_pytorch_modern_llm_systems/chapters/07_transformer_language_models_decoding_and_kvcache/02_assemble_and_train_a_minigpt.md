## Assemble and Train a Mini-GPT

### Advance Organizer

**Goal.** Join parts you already know into a small **GPT**, meaning a stack of causally masked Transformer blocks trained to predict the next token. You will predict two numbers before running it, test it on one batch, then train and checkpoint it.

**When this applies.** Use this procedure whenever you build or change a next-token model, before you spend real compute on it.

**Refreshers**

- **Transformer block:** `x = x + attention(norm(x))`, then `x = x + feed_forward(norm(x))`, and the shape stays the same.
- **Next-token prediction:** the target at position $t$ is the token at position $t+1$, and the bigram (previous-token-only) model is the baseline to beat.
- **Training debugging:** warm up then decay the learning rate, clip the gradient norm, and check that the model can overfit one batch.
- **Reproducible runs:** record the seed and configuration, and checkpoint everything needed to resume.

**Symbols used throughout**

| Symbol | Meaning | Worked-example value |
| --- | --- | --- |
| $B$ | sequences in a batch | 4 or 32 |
| $T$ | tokens per sequence | 32 |
| $V$ | vocabulary size (number of distinct tokens) | 65 |
| $d$ | numbers in each token's vector | 64 |
| $h$ | attention heads | 4 |
| $N$ | Transformer blocks | 2 |

Here one token is one character.

> [!question] Entry Prediction  
> Your model has $V=65$ and has never been trained.
>
> 1. What cross-entropy loss do you expect on its first batch?
> 2. One training window holds 32 input characters and 32 targets. How many forward passes are needed to get a loss for all 32 targets?

> [!check]- Answer & Why
>
> 1. About $\ln 65 \approx 4.17$, **if** the initial predictions are close to uniform. Giving each token probability $1/65$ costs $-\ln(1/65)=\ln 65$. The initial loss is therefore a free test of your setup.
> 2. **One.** The model outputs a score vector at every position, and the causal mask stops each position from seeing later tokens. All 32 predictions are computed side by side.

### Conceptual Why + Worked Example

#### The whole model in one picture

```mermaid
flowchart TD
    I["token IDs (B, T)"] --> TE["token lookup in E (V, d) gives (B, T, d)"]
    P["position lookup in P (T, d) gives (T, d)"] --> A
    TE --> A["add, with broadcasting: (B, T, d)"]
    A --> BL["N pre-norm blocks with causal mask: (B, T, d)"]
    BL --> LN["final layer normalization: (B, T, d)"]
    LN --> H["vocabulary output head: logits (B, T, V)"]
    H --> L["cross-entropy, mean over B x T positions"]
    Y["targets (B, T): inputs shifted by one"] --> L
    TE -. "same matrix E (weight tying)" .- H
```

#### One forward pass, many training examples

Take the text `hello` with $T=4$. The inputs are `hell` and the targets are `ello`.

| Position | What the causal mask lets it see | Target |
| --- | --- | --- |
| 0 | `h` | `e` |
| 1 | `he` | `l` |
| 2 | `hel` | `l` |
| 3 | `hell` | `o` |

A common mistake is to think each row needs its own forward pass. It does not. One pass returns logits of shape `(1, 4, V)`, one row of scores per table row. With a batch, one pass scores $B \times T$ targets, and the loss is their mean.

#### The vocabulary output head

After the last block, each position holds a vector of $d$ numbers. You need $V$ scores, one per possible next token. The **vocabulary output head** is a linear layer from $d$ to $V$ that produces these logits. (It is unrelated to an *attention* head.)

#### Weight tying

The embedding table $E$ has shape $(V, d)$: one row per token. The head's weight matrix in PyTorch also has shape $(V, d)$. **Weight tying** means using one matrix for both jobs:

- **Input:** token ID $i$ reads row $i$ of $E$.
- **Output:** the score for token $j$ is the dot product of row $j$ of $E$ with the hidden vector.

Tying is a design choice that saves $V \times d$ numbers. A GPT also works without it.

**Concrete trace** with $V=3$, $d=2$, hidden vector $u=(2,1)$ and target token 2 (counting from 0):

$$
E=\begin{bmatrix}1&0\\0&1\\1&1\end{bmatrix},\quad \text{logits}=Eu=(2,1,3),\quad p\approx(0.245,\ 0.090,\ 0.665)
$$

The loss is $-\ln 0.665 \approx 0.41$. The output use of $E$ receives the gradient $(p-y)\,u^\top$:

$$
\begin{bmatrix}0.49&0.24\\0.18&0.09\\-0.67&-0.33\end{bmatrix}
$$

The input use of $E$ adds a second gradient to the rows of the tokens that were read. Autograd **sums both paths** into the one `E.grad`.

#### The parameter budget

A **parameter budget** is a by-hand count of every learned number, made before you run the code. If the code disagrees, you have built something other than what you intended.

Our linear layers have no bias terms. Each layer normalization has a scale and a shift per feature, so $2d$ numbers.

| Component | Formula | Count |
| --- | --- | --- |
| Token table $E$ | $Vd$ | 4,160 |
| Position table $P$ | $Td$ | 2,048 |
| Per block: query, key, value maps | $3d^2$ | 12,288 |
| Per block: attention output projection | $d^2$ | 4,096 |
| Per block: feed-forward, $d \to 4d \to d$ | $8d^2$ | 32,768 |
| Per block: two layer norms | $4d$ | 256 |
| **One block** | $12d^2+4d$ | **49,408** |
| Final layer norm | $2d$ | 128 |
| Output head (tied) | 0 | 0 |

$$
\text{total}=Vd+Td+N(12d^2+4d)+2d = 105{,}152
$$

At 4 bytes per `float32`, the weights take 420,608 bytes, about 0.42 MB. The head count $h$ does not appear, because the heads split the width $d$ between them.

#### Step 1: build the model

Save the code from Steps 1 to 4, in order, as `mini_gpt.py`.

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F

class Block(nn.Module):
    def __init__(self, d, n_heads):
        super().__init__()
        assert d % n_heads == 0                 # heads must split d evenly
        self.h = n_heads
        self.ln1 = nn.LayerNorm(d)
        self.qkv = nn.Linear(d, 3 * d, bias=False)
        self.out = nn.Linear(d, d, bias=False)
        self.ln2 = nn.LayerNorm(d)
        self.ffn = nn.Sequential(
            nn.Linear(d, 4 * d, bias=False),
            nn.GELU(),                          # a smooth activation function
            nn.Linear(4 * d, d, bias=False))

    def forward(self, x):                       # (B, T, d)
        B, T, d = x.shape
        q, k, v = self.qkv(self.ln1(x)).chunk(3, dim=-1)   # three (B,T,d)
        q, k, v = [z.view(B, T, self.h, d // self.h).transpose(1, 2)
                   for z in (q, k, v)]          # each (B, h, T, d/h)
        scores = q @ k.transpose(-2, -1) / math.sqrt(d // self.h)
        future = torch.ones(T, T, dtype=torch.bool, device=x.device).triu(1)
        weights = scores.masked_fill(future, float("-inf")).softmax(-1)
        z = (weights @ v).transpose(1, 2).reshape(B, T, d)  # merge heads
        x = x + self.out(z)                     # tokens exchange information
        return x + self.ffn(self.ln2(x))        # each token processed alone

class MiniGPT(nn.Module):
    def __init__(self, V, T_max, d=64, n_heads=4, n_layers=2):
        super().__init__()
        self.tok = nn.Embedding(V, d)
        self.pos = nn.Embedding(T_max, d)       # learned positions
        self.blocks = nn.ModuleList(
            [Block(d, n_heads) for _ in range(n_layers)])
        self.ln_f = nn.LayerNorm(d)             # pre-norm needs a final norm
        self.head = nn.Linear(d, V, bias=False) # vocabulary output head
        self.head.weight = self.tok.weight      # weight tying
        self.apply(self._init)                  # run _init on every submodule

    @staticmethod                               # a plain function kept in the class
    def _init(m):
        if isinstance(m, (nn.Linear, nn.Embedding)):
            nn.init.normal_(m.weight, mean=0.0, std=0.02)

    def forward(self, idx, targets=None):
        B, T = idx.shape
        positions = torch.arange(T, device=idx.device)
        x = self.tok(idx) + self.pos(positions) # (B, T, d)
        for block in self.blocks:
            x = block(x)
        logits = self.head(self.ln_f(x))        # (B, T, V)
        loss = None
        if targets is not None:
            loss = F.cross_entropy(logits.reshape(B * T, -1),
                                   targets.reshape(B * T))
        return logits, loss
```

**Why the small initialization?** With standard deviation 0.02, the starting logits are small, so the softmax is nearly uniform. That is what makes the next check meaningful.

#### Step 2: load data, then check the count and initial loss

Put any plain-text file of at least about 100 KB in `input.txt`. The value $V=65$ matches the widely used tiny-Shakespeare file. Your file may give another $V$, and the code adapts.

```python
text = open("input.txt", encoding="utf-8").read()
chars = sorted(set(text))
stoi = {c: i for i, c in enumerate(chars)}      # character -> token ID
data = torch.tensor([stoi[c] for c in text], dtype=torch.long)
split = int(0.9 * len(data))
train_data, val_data = data[:split], data[split:]

def get_batch(source, B, T, gen):               # random windows
    starts = torch.randint(len(source) - T - 1, (B,), generator=gen).tolist()
    x = torch.stack([source[s:s + T] for s in starts])
    y = torch.stack([source[s + 1:s + T + 1] for s in starts])  # shifted by 1
    return x, y

V, T, d, N = len(chars), 32, 64, 2
torch.manual_seed(0)
model = MiniGPT(V, T)

count = sum(p.numel() for p in model.parameters())  # shared E counted once
assert count == V*d + T*d + N*(12*d*d + 4*d) + 2*d
assert model.head.weight is model.tok.weight

x, y = get_batch(train_data, 4, T, torch.Generator().manual_seed(1))
model.eval()
with torch.no_grad():
    _, loss0 = model(x, y)
print("initial", loss0.item(), "ln V", math.log(V))
assert abs(loss0.item() - math.log(V)) < 0.3
```

The **$\ln V$ initial-loss check** compares the first loss with $\ln V$. The belief that the starting loss carries no information is wrong: it tells you how confident the untrained model is.

**Try it:** comment out `self.apply(self._init)` and run again. PyTorch's default embedding values have standard deviation 1, and with tying, the current token tends to get a very large score. Expect a loss in the tens instead of about 4.17. The model is confidently wrong. `[Inference: estimated from the scale of the values, not from a logged run]` Restore the line afterward.

#### Step 3: overfit one batch

A working model with about 105,000 parameters should be able to memorize 128 targets. Use a throwaway model, with weight decay off.

```python
torch.manual_seed(0)
probe = MiniGPT(V, T)
opt = torch.optim.AdamW(probe.parameters(), lr=3e-3, weight_decay=0.0)
for step in range(500):
    _, loss = probe(x, y)                       # the SAME batch every time
    opt.zero_grad()
    loss.backward()
    opt.step()
print("one-batch loss", loss.item())
assert loss.item() < 0.1
```

`AdamW` is the optimizer with momentum, per-parameter scaling and decoupled weight decay. Passing shows that gradients flow and that inputs and targets can be fitted. It says nothing about performance on new text.

The loss may not reach exactly 0. If two windows start with the same character but continue differently, no causal model can be certain of both.

#### Step 4: train and checkpoint

```python
cfg = dict(V=V, T=T, d=d, n_heads=4, n_layers=N, B=32, steps=2000,
           lr=3e-3, warmup=100, clip=1.0, weight_decay=0.1, seed=0)
torch.manual_seed(cfg["seed"])
model = MiniGPT(V, T)
opt = torch.optim.AdamW(model.parameters(), lr=cfg["lr"],
                        weight_decay=cfg["weight_decay"])
gen = torch.Generator().manual_seed(cfg["seed"])
eval_gen = torch.Generator().manual_seed(123)
val_batches = [get_batch(val_data, cfg["B"], T, eval_gen) for _ in range(20)]

def lr_at(step):                                # warmup, then cosine decay
    if step < cfg["warmup"]:
        return cfg["lr"] * (step + 1) / cfg["warmup"]
    frac = (step - cfg["warmup"]) / (cfg["steps"] - cfg["warmup"])
    return cfg["lr"] * 0.5 * (1 + math.cos(math.pi * frac))

for step in range(cfg["steps"]):
    for group in opt.param_groups:
        group["lr"] = lr_at(step)
    xb, yb = get_batch(train_data, cfg["B"], T, gen)
    model.train()
    _, loss = model(xb, yb)                     # forward
    opt.zero_grad()                             # zero
    loss.backward()                             # backward
    torch.nn.utils.clip_grad_norm_(model.parameters(), cfg["clip"])
    opt.step()                                  # step

    if step % 200 == 0 or step == cfg["steps"] - 1:
        model.eval()
        with torch.no_grad():
            val = sum(model(a, b)[1].item() for a, b in val_batches) / 20
        print(step, "train", loss.item(), "val", val)
        torch.save({"model": model.state_dict(), "opt": opt.state_dict(),
                    "step": step + 1, "cfg": cfg, "chars": chars,
                    "data_rng": gen.get_state(),
                    "torch_rng": torch.get_rng_state()}, "ckpt.pt")

checkpoint = torch.load("ckpt.pt")
clone = MiniGPT(V, T)
clone.load_state_dict(checkpoint["model"])
model.eval(); clone.eval()
with torch.no_grad():
    a, b = val_batches[0]
    assert torch.allclose(model(a, b)[0], clone(a, b)[0])
assert clone.head.weight is clone.tok.weight    # tie survives loading
```

To resume an interrupted run, rebuild the model and optimizer, restore their states and both random-number states, and start the loop at `checkpoint["step"]`.

**What to expect.** Compare the validation loss with your bigram baseline on the same split. On tiny Shakespeare, a bigram model sits near 2.5, and this model should finish clearly below that, roughly around 2. `[Inference: not from a logged run of this script]`

### Faded Example

New setup: $V=27$, $T=16$, $d=32$, $h=4$, $N=3$, $B=8$, no linear biases, tied head.

> [!question] Fill the blanks before opening the key  
> **A.** Expected initial loss: $\ln(\_\_) \approx \_\_$
>
> **B.** Parameter budget:
>
> - Tables: $Vd + Td$ = __ + __
> - One block: $12d^2+4d$ = __
> - All blocks: __
> - Final norm: __
> - Total: __
>
> **C.** Complete the code:
>
> 
>
```python
model.head.weight = ________
logits, _ = model(x)                    # shape (__, __, __)
flat_logits = logits.reshape(__, __)
flat_targets = y.reshape(__)
loss = F.cross_entropy(flat_logits, flat_targets)
```

> [!check]- Answer & Why  
> **A.** $\ln 27 \approx 3.30$. A uniform guess spreads probability over 27 tokens.
>
> **B.** Tables: $864 + 512$. One block: $12(1024)+128 = 12{,}416$. Three blocks: 37,248. Final norm: 64. **Total: 38,688.** The tied head adds nothing, and 4 heads do not change the count.
>
> **C.**
>
> 
>
```python
model.head.weight = model.tok.weight
logits, _ = model(x)                    # shape (8, 16, 27)
flat_logits = logits.reshape(128, 27)
flat_targets = y.reshape(128)
loss = F.cross_entropy(flat_logits, flat_targets)
```
>
> Cross-entropy here takes one row of scores per prediction. There are $8 \times 16 = 128$ predictions from this single forward pass.

### Boundary Conditions & Failure Modes

#### When $\ln V$ is the wrong expectation

The check applies **only when initial predictions are near uniform**. Do not expect it if:

- the run resumes from a trained checkpoint;
- the output layer has a bias deliberately set to match how often each token occurs;
- the initialization produces large logits.

Passing is also **not proof of correctness**. A model with a missing causal mask or misaligned targets can still start near $\ln V$, because it has not yet learned to exploit anything.

#### Symptom table

| Symptom | Likely cause | What to inspect |
| --- | --- | --- |
| Initial loss far above $\ln V$ | confident random predictions | initialization scale, tying |
| Initial loss near $B \cdot T \cdot \ln V$ | losses summed, not averaged | the `reduction` setting |
| One-batch loss stays near $\ln V$ | no learning is happening | optimizer step, learning rate, detached tensors |
| One-batch loss stalls well above 0 | mismatched or impossible targets | print decoded `x` and `y` side by side |
| Training **and** validation loss implausibly low | the model can see its answers | causal mask, target shift |
| Count too high by exactly $Vd$ | head not tied | `head.weight is tok.weight` |
| Index error in the position lookup | sequence longer than the position table | $T$ must not exceed `T_max` |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Close the worked example. Configuration: $V=100$, $T=64$, $d=128$, $h=8$, $N=4$, $B=16$, no linear biases, tied head.
>
> 1. Predict the initial loss.
> 2. Compute the parameter count and the `float32` size of the weights.
> 3. How many targets does one forward pass score?
> 4. From a blank file, write the model, then pass in order: count assert, initial-loss check, one-batch overfit, train and reload.

> [!check]- Answer & Why
>
> 1. $\ln 100 \approx 4.61$, assuming near-uniform starting predictions.
> 2. Tables: $12{,}800 + 8{,}192$. One block: $12(128^2)+4(128)=197{,}120$. Four blocks: 788,480. Final norm: 256. **Total: 809,728**, which is $\times 4 = 3{,}238{,}912$ bytes, about 3.24 MB.
> 3. $16 \times 64 = 1{,}024$, because every position predicts its own next token.
> 4. You pass when all four gates succeed without copying. The order matters: each gate is cheaper than the next and rules out a class of bugs.

> [!question] Transfer 1: a larger model with biases  
> $V=50{,}257$, $T=1{,}024$, $d=768$, $N=12$, tied head. Now **every attention and feed-forward linear layer has a bias**. The head still has none. Predict the initial loss and the parameter count.

> [!check]- Answer & Why  
> Initial loss: $\ln 50{,}257 \approx 10.82$, if predictions start near uniform.
>
> Without biases, the formula gives 124,356,864. A bias adds one number per output of a linear layer. Per block: query, key, value and output give $4d$; the two feed-forward layers give $4d + d$. That is $9d = 6{,}912$, or 82,944 over 12 blocks.
>
> **Total: 124,439,808**, the size of GPT-2 small. Without tying it would be $Vd = 38{,}597{,}376$ larger.

> [!question] Transfer 2: a suspicious success  
> A colleague's run has $V=65$ and $T=32$. The initial loss is 4.18. By step 500, training and validation loss are both about 0.08. Should they celebrate?

> [!check]- Answer & Why  
> No. The likely bug is a **missing causal mask**. Positions 0 to 30 can then look one step ahead and copy their target. The last position cannot, because its target is not in the input. If that position has a loss near 2.5 and the others near 0, the mean is about $2.5/32 \approx 0.08$.
>
> Validation does not expose it, because validation windows leak in the same way. The normal initial loss did not expose it either.

### Retention Anchors

**Decision triggers**

- New or changed model: count parameters, check the initial loss, overfit one batch, then train.
- Count mismatch: stop and find the component before training.
- Loss that looks too good: suspect leaked answers first.

**Invariants**

- Logits have shape $(B, T, V)$, and one forward pass scores $B \times T$ targets.
- Near-uniform start means initial loss $\approx \ln V$.
- Tied model: $Vd+Td+N(12d^2+4d)+2d$, for this architecture with no linear biases.
- A tied matrix is counted once and receives the sum of both gradients.

**Error traps**

- "Each target position needs its own forward pass." The causal mask lets one pass handle them all.
- "The first loss is just noise." It is a test of your initialization and loss averaging.
- "Overfitting one batch means the model is good." It only means the model can learn that batch.
