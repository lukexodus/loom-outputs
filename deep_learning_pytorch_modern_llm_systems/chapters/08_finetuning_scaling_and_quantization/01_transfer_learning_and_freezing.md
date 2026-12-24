## Transfer Learning and Freezing

### Advance Organizer

**Position.** You can build and train a model from random weights. This unit starts Chapter 8, where training begins from a model that **someone already trained**.

**Prerequisite refreshers**

- **ch07.it02, Mini-GPT:** token and position embeddings feed a stack of Transformer blocks and a vocabulary head, and the next-token loss sends gradients to the trainable parameters.
- **ch04.it04, Generalization:** low training loss does not establish good behavior on unseen data, so you judge a model on held-out validation data.

**Problem.** Training from scratch needs data and compute for everything the model must learn. If an earlier model already learned something useful, you can start from its weights. The risk is that adapting it damages what it could already do.

| Term | Plain meaning |
| --- | --- |
| Domain | A kind of data with its own patterns, such as weather reports or recipes |
| Source / target | The domain used for earlier training / the new domain you care about |
| **Pretrained checkpoint reuse** | Initializing a model from saved weights of earlier training |
| Fine-tuning | Continuing to train those weights on target data |
| Transfer learning | Using what was learned on the source to help on the target |
| Body / head | Earlier layers that compute features / final layer that turns features into output |
| **Parameter freezing** | Keeping chosen parameters fixed during training |
| **Catastrophic forgetting** | A severe loss of source-domain performance caused by training on new data |

**Defaults used here:** PyTorch 2.x. Hand traces use plain SGD (stochastic gradient descent: parameter minus learning rate times gradient) and squared error $L=(y-t)^2$, where $y$ is the output and $t$ the target.

> [!question] Entry Prediction  
> A model computes $y=b\,(a\,x)$. Its checkpoint has $a=2$, $b=1$, so it fits the source rule $t=2x$ exactly. The target rule is $t=3x$. You freeze $a$ and take one SGD step on target data.
>
> Commit to answers before continuing:
>
> 1. Is $a$ still used to compute $y$?
> 2. Which weight gets a stored gradient?
> 3. Does source loss stay at zero?

> [!check]- Answer & Why
>
> 1. **Yes.** Freezing changes what is updated, not what is computed.
> 2. **Only $b$.** You told autograd that $a$ needs no gradient.
> 3. **No.** $b$ changes, and the source-domain output passes through $b$. Freezing $a$ protects the value of $a$, not the behavior of the whole model.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete scenario

A Mini-GPT trained on weather reports must now continue recipes. Its checkpoint already encodes some token and word-order patterns that both domains may share. You load it, train on recipes, and check whether it still predicts weather reports well.

To see every number, shrink the model to two weights: body $a$ and head $b$.

#### Worked Example: freeze the body

Load $a=2$, $b=1$. Use one input $x=1$, source target $2$, new target $3$, learning rate $\eta=0.1$.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Measure before | $y=2$. Source loss $=0$, target loss $=1$ | Without a baseline you cannot say what adaptation changed |
| 2. Freeze $a$ | `a.requires_grad=False` | Chooses which values must not move |
| 3. Forward | $h=a x=2$, then $y=b h=2$ | $a$ still produces the feature $h$ |
| 4. Output gradient | $\partial L/\partial y=2(2-3)=-2$ | Says the output is too low |
| 5. Backward | $\partial L/\partial b=-2\cdot h=-4$. No gradient for $a$ | Local derivative of $y$ with respect to $b$ is $h$ |
| 6. Update | $b=1-0.1(-4)=1.4$, and $a=2$ | Only trainable values move |
| 7. Measure after | $y=2.8$. Source loss $=0.64$, target loss $=0.04$ | Target improved, source got worse |

```mermaid
flowchart LR
    X["input x = 1"] --> A["body a = 2<br/>FROZEN"]
    A -->|"h = 2"| B["head b = 1<br/>TRAINABLE"]
    B -->|"y = 2"| L["target loss = 1"]
    L -. "dL/dy = -2" .-> B
    B -. "dL/db = -4" .-> U["b.grad stored, b updated"]
    A -. "a.grad stays None" .-> N["a unchanged"]
```

Solid arrows are the forward pass. Dotted arrows show what backward and the update do.

#### Representational view: three choices, one step

| Trainable | New $a$ | New $b$ | Source loss | Target loss |
| --- | --- | --- | --- | --- |
| Before adapting | 2.0 | 1.0 | 0 | 1 |
| Both | 2.2 | 1.4 | 1.1664 | 0.0064 |
| Head $b$ only | 2.0 | 1.4 | 0.64 | 0.04 |
| Body $a$ only | 2.2 | 1.0 | 0.04 | 0.64 |

In the last row, $a$ gets gradient $\partial L/\partial a=-2\cdot b\cdot x=-2$. The gradient **passes through** the frozen $b$ and uses its value.

Do not conclude that "freeze the head" is best. After one step it has moved less toward the target. With 100 steps, all three choices reach target loss near $0$ and source loss near $1$, because both domains demand different outputs for the **same input through the same path**.

#### Abstract invariant

Split the parameters into a frozen set $\theta_F$ and a trainable set $\theta_T$. One SGD step is:

$$
\theta_T \leftarrow \theta_T-\eta\,\nabla_{\theta_T}L_{\text{target}}(\theta_F,\theta_T),
\qquad
\theta_F \leftarrow \theta_F
$$

- $\theta_F$ appears inside the loss, so it affects both the output and the gradient of $\theta_T$.
- $L_{\text{target}}$ contains no source data, so nothing in this update asks for source behavior to be preserved.
- If **every** parameter and stored statistic on the source task's forward path is unchanged, its outputs in evaluation mode are unchanged.

#### Faded Example 1: you supply the backward pass

> [!question] Complete the trace  
> Checkpoint: $a=1$, $b=3$ (source rule $t=3x$). Target rule: $t=2x$. Use $x=1$, $\eta=0.1$.  
> Forward is done for you: $h=1$, $y=3$, target loss $=1$, $\partial L/\partial y=2$.
>
> For **(A) freeze $a$** and, separately, **(B) freeze $b$**, find the gradient, the new weight, the target loss and the source loss.

> [!check]- Answer & Why
>
| Choice | Gradient | New weight | New $y$ | Target loss | Source loss |
| --- | --- | --- | --- | --- | --- |
| A: freeze $a$ | $\partial L/\partial b = 2h = 2$ | $b=2.8$ | 2.8 | 0.64 | 0.04 |
| B: freeze $b$ | $\partial L/\partial a = 2bx = 6$ | $a=0.4$ | 1.2 | 0.64 | 3.24 |
>
> **Why:** the two choices give the same target loss and very different source loss. B has the larger gradient because it is multiplied by $b=3$, and it overshoots the target from $3$ down to $1.2$. Target loss alone would hide the damage.

---

### First-Principles Mechanism & Misconceptions

#### What autograd does with a frozen parameter

A parameter is a **leaf tensor** (a tensor you created, not one computed from others). With `requires_grad=False`, autograd stores no `.grad` for it. The operation that uses it still runs.

- If something **earlier** is trainable, backward must still pass through the frozen layer to reach it.
- If **everything earlier** is frozen and the input needs no gradient, autograd does not record that lower part. This saves backward time and saved-activation memory.
- The forward computation still runs in full.

#### Three separate switches

| Switch | Controls | Does not control |
| --- | --- | --- |
| `p.requires_grad_(False)` | Whether backward computes a gradient for `p` | Dropout or batch-normalization mode |
| Optimizer parameter list | Which tensors `step()` may change | What backward computes |
| `model.train()` / `model.eval()` | Dropout and batch-normalization behavior | Gradients and updates |

The trailing underscore in `requires_grad_` means it changes the object in place.

To freeze reliably: set the flag, clear any old gradient (`p.grad = None`), and build a **new** optimizer from trainable parameters only.

**Why clearing matters:** PyTorch optimizers skip a parameter whose `.grad` is `None`. A gradient filled with zeros is not `None`. AdamW can still move such a parameter through its stored momentum and weight decay.

#### Reusing a checkpoint safely

A resume checkpoint restores a whole run: weights, optimizer, schedule, step and random state. Transfer normally takes the **model weights only** and starts a fresh optimizer and schedule, because this is a new run with a new objective.

A `state_dict` is a dictionary from names to saved tensors. Three things must agree:

1. **Names and shapes.** `strict=False` permits missing or extra names, so always inspect what it reports. A shape mismatch under the same name still raises an error.
2. **Model configuration**, such as the number of attention heads. Some settings change behavior without changing any shape.
3. **Tokenizer.** Embedding row 57 was learned for one particular token. A different tokenizer of the same vocabulary size loads without error and assigns the wrong meanings.

If the target task needs a different head, load only the body and state exactly what you expect to be missing. This snippet applies to the two-weight `Tiny` class below:

```python
state = torch.load("source.pt", map_location="cpu", weights_only=True)["model"]
body_only = {k: v for k, v in state.items() if not k.startswith("head.")}
model = Tiny()
result = model.load_state_dict(body_only, strict=False)
assert result.missing_keys == ["head.weight"]
assert result.unexpected_keys == []
```

#### Runnable experiment

```mermaid
flowchart TD
    C["Source checkpoint"] --> L["Load and verify weights"]
    L --> M0["Measure source and target loss: BEFORE"]
    M0 --> F["Freeze, clear gradients, new optimizer"]
    F --> T["Train on target data"]
    T --> M1["Measure source and target loss: AFTER"]
    M0 --> D["Compare"]
    M1 --> D
```

```python
import math
import torch
from torch import nn

torch.manual_seed(0)
X     = torch.tensor([[1.0]])   # shape (batch=1, features=1)
Y_OLD = torch.tensor([[2.0]])   # source: y = 2x
Y_NEW = torch.tensor([[3.0]])   # target: y = 3x
loss_fn = nn.MSELoss()

class Tiny(nn.Module):
    def __init__(self):
        super().__init__()
        self.body = nn.Linear(1, 1, bias=False)   # weight a
        self.head = nn.Linear(1, 1, bias=False)   # weight b
    def forward(self, x):                         # (B,1) -> (B,1) -> (B,1)
        return self.head(self.body(x))

# Stand-in for a finished pretraining run
source = Tiny()
with torch.no_grad():
    source.body.weight.fill_(2.0)
    source.head.weight.fill_(1.0)
torch.save({"model": source.state_dict()}, "source.pt")

def load_pretrained():
    model = Tiny()
    ckpt = torch.load("source.pt", map_location="cpu", weights_only=True)
    model.load_state_dict(ckpt["model"])          # strict=True by default
    return model

@torch.no_grad()
def losses(model):
    model.eval()
    out = model(X)
    return loss_fn(out, Y_OLD).item(), loss_fn(out, Y_NEW).item()

def adapt(frozen=(), steps=1, lr=0.1):
    model = load_pretrained()
    for name, p in model.named_parameters():
        p.requires_grad_(name not in frozen)
    opt = torch.optim.SGD([p for p in model.parameters() if p.requires_grad], lr=lr)
    model.train()
    for _ in range(steps):
        opt.zero_grad()
        loss_fn(model(X), Y_NEW).backward()
        for name, p in model.named_parameters():
            assert (p.grad is None) == (name in frozen)
        opt.step()
    return model

def check(pair, old, new):
    assert math.isclose(pair[0], old, abs_tol=1e-4), pair
    assert math.isclose(pair[1], new, abs_tol=1e-4), pair

check(losses(load_pretrained()),              0.0,    1.0)
check(losses(adapt()),                        1.1664, 0.0064)
check(losses(adapt(frozen=("body.weight",))), 0.64,   0.04)
check(losses(adapt(frozen=("head.weight",))), 0.04,   0.64)

for frozen in [(), ("body.weight",), ("head.weight",)]:
    check(losses(adapt(frozen, steps=100)),   1.0,    0.0)

# Frozen body plus a preserved source head: source output is unchanged
m = adapt(frozen=("body.weight",), steps=100)
old_head = load_pretrained().head
with torch.no_grad():
    assert torch.equal(old_head(m.body(X)), Y_OLD)
print("all checks passed")
```

The final check keeps **two heads on one frozen body**: the original head for source inputs and the adapted head for target inputs. This requires knowing which task each input belongs to.

#### Faded Example 2: predict gradients in a Mini-GPT

Take vocabulary size $V=100$, width $d=32$, context length $16$, two blocks, learned positional embeddings, and an output head **weight-tied** to the token embedding (both names refer to one tensor). Attention projections have no bias. Feed-forward layers have biases and inner width $4d$.

| Part | Parameter count |
| --- | --- |
| Token embedding, also the head weight | 3,200 |
| Position embedding | 512 |
| Block 0 | 12,576 |
| Block 1 | 12,576 |
| Final layer normalization | 64 |
| **Total** | **28,928** |

> [!question] Predict before running
>
> 
>
```python
model.requires_grad_(False)
model.blocks[1].requires_grad_(True)
model.ln_f.requires_grad_(True)
```
>
> 1. How many parameters receive gradients on the next backward call, assuming old gradients were cleared?
> 2. Is the output head trainable?
> 3. Does backward need to go through block 0?

> [!check]- Answer & Why
>
> 1. $12{,}576+64=12{,}640$, about $43.7\%$ of the total.
> 2. **No.** It is the same tensor as the frozen token embedding, and `requires_grad` belongs to the tensor. Backward still passes through the head's matrix product to reach the trainable layers.
> 3. **No.** Block 0 and both embeddings are frozen, and integer token IDs take no gradient, so nothing earlier needs one. The forward pass still runs block 0.

#### Misconception 1: "Freezing a layer removes it from the forward pass"

> [!question] Predict  
> With $a=2$, $b=1$, $x=1$ and $a$ frozen, is the output $b\cdot x=1$ or $b\cdot a\cdot x=2$?

> [!check]- Answer & Why  
> **Refute:** the output is $2$. Removing $a$ would give $1$, which is a different function.
>
> **Repair:** a frozen layer is a fixed function that still transforms its input. Gradients can also pass through it. Freezing means **no update**, not **no computation**.

#### Misconception 2: "Fine-tuning reliably inserts new facts"

> [!question] Predict  
> Two phrasings of one question enter as separate indicators: A is $(1,0)$ and B is $(0,1)$. The model is $y=w_Ax_A+w_Bx_B$. You train only on phrasing A until its loss is zero. What has the model learned about B?

> [!check]- Answer & Why  
> **Refute:** nothing. For phrasing A, $x_B=0$, so $\partial L/\partial w_B=0$ at every step.
>
> **Repair:** fine-tuning lowers loss on the supplied input-target pairs. Whether this carries to other phrasings depends on how parameters are shared and must be **tested**.
>
> This toy has no sharing at all. A Transformer shares many parameters, so learning may spread, without a guarantee. Berglund et al. (2023) reported that models trained on "A is B" statements often failed to answer in the reverse direction. Gekhman et al. (2024) found that fine-tuning on facts the model did not already know could increase hallucination (fluent but false output).

#### Boundary conditions

- **Transfer tends to help** when source and target share useful structure, especially if target data is limited. It is not guaranteed.
- **Transfer can hurt** when they differ greatly. This is called *negative transfer*. Detect it by comparing against a from-scratch model under a stated, matching training budget.
- **Common starting heuristic:** with little, similar target data, train the head first. If validation loss stays too high, unfreeze later blocks or more, usually with a small learning rate. Measure each choice.
- **Forgetting is not inevitable.** It depends on whether target training changes values that source inputs rely on, and how.

---

### Contrasting Cases

| Case | What changes | Source effect | Lesson |
| --- | --- | --- | --- |
| Full fine-tuning | Body and shared head | Can change | Most freedom to adapt, no protection from the freeze setting |
| Frozen body, shared head | Head | Can change | Partial freezing does not ensure preservation |
| Frozen body, saved source head, new target head | New head only | Unchanged in evaluation mode | The whole source path is preserved |
| Train from random weights | Everything | No prior ability to lose | **Not transfer** |
| Resume an interrupted run on the same data | Per the original run | Continuation | Checkpoint use, but **not transfer** |

#### When a frozen body is the problem

A source task needed only the sum of two inputs, so the body computes $h=x_1+x_2$. The target needs the difference: $(1,0)\to+1$ and $(0,1)\to-1$.

Both inputs give $h=1$. With head $y=wh+c$, both get output $s=w+c$, so:

$$
L=\tfrac12\left[(s-1)^2+(s+1)^2\right]=s^2+1\ \ge 1
$$

No head can fix this because the body discarded the distinction. A from-scratch linear model $y=x_1-x_2$ reaches zero loss. Unfreezing the body would let its two input weights become different.

#### Things that look like freezing

| Action | What actually happens |
| --- | --- |
| `block.eval()` | Changes dropout and batch-normalization behavior. Parameters can still update |
| `torch.no_grad()` around a **middle** block | Cuts the backward path, so earlier parameters get no gradient through it |
| `block.requires_grad_(False)` | No new gradients for that block, while the path to earlier layers stays open |

A **buffer** is a tensor stored with a module that is not a trainable parameter. Batch normalization's running mean is one, and freezing parameters does not freeze it:

```python
bn = nn.BatchNorm1d(1)
bn.requires_grad_(False)
bn.train()
bn(torch.tensor([[10.0], [10.0]]))
assert abs(bn.running_mean.item() - 1.0) < 1e-6   # moved from 0 to 1
bn.eval()
bn(torch.tensor([[50.0], [50.0]]))
assert abs(bn.running_mean.item() - 1.0) < 1e-6   # did not move
```

To hold such a layer fixed, call its `.eval()` **after** each `model.train()`, because `model.train()` switches it back. Layer normalization, common in Transformers, keeps no running statistics.

---

### Exit Check (Unassisted Production)

Answer without looking back. Write your answer before opening each key.

> [!question] 1. Mechanism recall  
> A network is body → head. You freeze only the head. Explain whether the body can learn, and what role the head's value plays.

> [!check]- Answer & Why  
> The body can learn. The loss depends on the body's output through the head, so the chain rule multiplies by the head's weights on the way back. The head gets no stored gradient and no update. Its value shapes both the forward output and the body's gradient. A head value of exactly zero in the two-weight model would give the body a zero gradient.

> [!question] 2. Discrimination  
> A model is `block1 → block2 → head`. You want `block2` unchanged while `block1` and `head` train. Choose among `block2.eval()`, wrapping `block2` in `torch.no_grad()`, and `block2.requires_grad_(False)`. Explain each.

> [!check]- Answer & Why  
> Use `block2.requires_grad_(False)`, with old gradients cleared and an optimizer built from trainable parameters.
>
> - It stops gradients for `block2` while backward still reaches `block1`.
> - `no_grad()` cuts the graph, so `block1` receives no gradient.
> - `eval()` does not stop updates. You may **also** need it if `block2` contains dropout or batch normalization that should behave as in evaluation.

> [!question] 3. Novel transfer  
> Model: $y=w_1x_1+w_2x_2+c$. Checkpoint: $w_1=1$, $w_2=0$, $c=0$. Source example: $x=(1,0)$, $t=1$. Target example: $x=(0,1)$, $t=2$. Take one SGD step with $\eta=0.25$.
>
> Compare all-trainable with freezing $c$: give gradients, source loss and target loss. Then say what happens if you keep training with $c$ frozen.

> [!check]- Answer & Why  
> Initially $y=0$ on the target, so $\partial L/\partial y=-4$. The gradients are $w_1:0$, $w_2:-4$, $c:-4$.
>
| Choice | $(w_1,w_2,c)$ | Source loss | Target loss |
| --- | --- | --- | --- |
| All trainable | $(1,1,1)$ | 1 | 0 |
| $c$ frozen | $(1,1,0)$ | 0 | 1 |
>
> With $c$ frozen, further steps move $w_2$ toward $2$. Target loss approaches $0$ and source loss stays $0$.
>
> **Why:** $w_1$ is safe even without freezing because its target input is zero. The shared bias $c$ causes the damage. Unlike the two-weight model, the target has a parameter that source inputs do not use.

> [!question] 4. Spiral link: autograd (ch02.it05) and reproducible runs (ch04.it05)  
> (a) A model trained for some steps with AdamW. You then set one parameter's `requires_grad=False` but keep the same optimizer and call `zero_grad(set_to_none=False)`. Why can it still move?  
> (b) What must you record so someone else can reproduce your before-and-after comparison?

> [!check]- Answer & Why  
> **(a)** Its `.grad` is a zero tensor, not `None`, so the optimizer still processes it. Stored momentum and weight decay can change the value. The flag controls gradient computation, not optimizer membership.
>
> **(b)** Record the source checkpoint's identity (for example a hash, a fingerprint of the file's bytes), model and tokenizer configuration, frozen and trainable names, data versions and splits, optimizer settings and schedule, step count, batch size, seed, software versions and device. Report before and after losses on both validation sets. Repeat over several seeds when randomness can affect the conclusion.

> [!question] 5. Production  
> Write `freeze_except(model, prefixes)`. It must make only parameters whose names start with one of `prefixes` trainable, clear old gradients, return the trainable list, and fail if nothing matches. Test it on `Tiny` with assertions. Then explain the risk with tied weights.

> [!check]- Answer & Why
>
> 
>
```python
def freeze_except(model, prefixes):
    trainable = []
    for name, p in model.named_parameters():
        keep = name.startswith(tuple(prefixes))
        p.requires_grad_(keep)
        p.grad = None
        if keep:
            trainable.append(p)
    assert trainable, "no parameter name matched"
    return trainable

m = Tiny()
params = freeze_except(m, ("head.",))
assert len(params) == 1 and params[0] is m.head.weight
m(torch.ones(1, 1)).sum().backward()
assert m.body.weight.grad is None
assert m.head.weight.grad is not None
```
>
> **Why:** the returned list is what you pass to a new optimizer. `named_parameters()` lists a shared tensor once by default, under the first name it finds. If the tied weight appears as `tok_emb.weight`, the prefix `head.` will not match it, and it stays frozen. The non-empty check misses this when another name matches, so also assert the exact trainable names you expect.

---

### Retention Anchors

**Primitives**

- **Checkpoint reuse:** start from learned weights with a compatible configuration and tokenizer, usually with a fresh optimizer.
- **Freezing:** selected parameters are not updated.
- **Catastrophic forgetting:** severe source-domain damage from adapting to new data.

**Causal edges**

- Frozen parameter → still shapes the output → can still carry gradient to earlier layers.
- Target-only loss → nothing asks to preserve source behavior → source loss can rise.
- Unchanged source path, including buffers, in evaluation mode → unchanged source output.
- Frozen body discards needed information → no head can recover it.
- Measure source and target, before and after → gain and damage both become visible.

**Refuted**

- ✗ "A frozen layer is skipped." It is computed as usual.
- ✗ "Freezing some layers prevents forgetting." Changes elsewhere on the source path can still cause it.
- ✗ "Fine-tuning reliably inserts facts." Fitting training pairs does not establish recall in other forms.
- ✗ "Pretrained is always better than scratch." Compare against a control.

**Next:** ch08.it02 covers how to prepare data for supervised fine-tuning and control which parts of it contribute to the loss.
