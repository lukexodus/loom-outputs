## Decoding Strategies

### Advance Organizer

**Where you are.** In ch07.it02 you trained a mini-GPT that maps token IDs of shape `(B, T)` to logits of shape `(B, T, V)`. Here `B` is the batch size, `T` the number of tokens and `V` the vocabulary size.

**What you already know.** Softmax turns logits (raw scores) into probabilities that sum to 1, and cross-entropy is the negative log of the probability given to the correct token (ch03.it02).

**The problem.** The model outputs a probability for every possible next token, but text needs **one** token. **Decoding** is the rule that picks it. Training decides the logits. Decoding decides what you do with them.

| New idea | Plain meaning |
| --- | --- |
| Autoregressive generation loop | Pick a token, append it to the input, run the model again |
| Temperature | A number that sharpens or flattens the probabilities |
| Top-k | Keep only the `k` most probable tokens |
| Nucleus (top-p) | Keep the smallest group of top tokens whose total probability reaches `p` |

Two more words: **greedy** decoding always takes the highest-scoring token (the *argmax*). **Sampling** draws a token at random according to the probabilities.

> [!question] Entry Prediction  
> The same model and prompt are run twice with **different random seeds**.
>
> - Setting A: temperature 2.0, top-k = 1, sampling.
> - Setting B: temperature 0.5, no filtering, sampling.
>
> Which setting can produce two different outputs?

> [!check]- Answer & Why  
> **Only B.** Top-k = 1 leaves one token with probability 1, so the random draw has nothing to choose between (assuming no tie for first place). The high temperature in A does not matter after that filter. B has a "sharp" distribution, but several tokens still have nonzero probability.

### Concrete-to-Abstract Model

#### A concrete case

The prompt is `sat on the`. Pretend the vocabulary allows only five next tokens (`V = 5`).

| Token | mat | floor | sofa | roof | moon |
| --- | --- | --- | --- | --- | --- |
| Logit $z$ | 2.079 | 1.792 | 1.099 | 0.693 | 0.000 |
| $e^{z}$ | 8 | 6 | 3 | 2 | 1 |
| Probability $e^z/20$ | 0.40 | 0.30 | 0.15 | 0.10 | 0.05 |

To **sample**, picture the interval from 0 to 1 cut into pieces as wide as the probabilities:

| mat | floor | sofa | roof | moon |
| --- | --- | --- | --- | --- |
| 0 to 0.40 | 0.40 to 0.70 | 0.70 to 0.85 | 0.85 to 0.95 | 0.95 to 1 |

Draw a random number $u$ in that interval. If $u = 0.73$, it lands on `sofa`. A **seed** fixes the sequence of $u$ values, so the same seed and the same probabilities give the same tokens.

#### The loop

```mermaid
flowchart TD
    A["Token IDs so far: (B, T)"] --> B["Keep the last block_size tokens"]
    B --> C["Model forward pass: logits (B, T_window, V)"]
    C --> D["Take the LAST position only: (B, V)"]
    D --> E["Decoding rule picks next ID: (B, 1)"]
    E --> F["Concatenate: IDs become (B, T+1)"]
    F --> G{"End token or length limit?"}
    G -- no --> B
    G -- yes --> H["Return IDs"]
```

Why the last position? With shifted input-target pairs, the output at position $t$ predicts token $t+1$. Only the final position predicts a token you do not have yet.

One pass through the loop, with `B = 1`:

| Step | IDs in | Logits out | Last row | Chosen | IDs after |
| --- | --- | --- | --- | --- | --- |
| 1 | `(1, 3)` | `(1, 3, 5)` | `(1, 5)` | `sofa` | `(1, 4)` |
| 2 | `(1, 4)` | `(1, 4, 5)` | `(1, 5)` | depends on `sofa` | `(1, 5)` |

This is **autoregressive** generation: each choice becomes part of the condition for the next one. It is the chain rule of probability, run one factor at a time:

$$
P(x_1,\dots,x_n \mid \text{prompt}) = \prod_{t=1}^{n} P(x_t \mid \text{prompt}, x_1,\dots,x_{t-1})
$$

(This is exact while everything fits in the context window. After that, the model sees only the most recent tokens.)

#### Temperature: divide the logits before softmax

$$
p_i(\tau) = \frac{e^{z_i/\tau}}{\sum_j e^{z_j/\tau}}, \qquad \tau > 0
$$

The reason it works is visible in the ratio of two tokens:

$$
\frac{p_i}{p_j} = e^{(z_i - z_j)/\tau}
$$

- $\tau < 1$ **stretches** the gaps between logits, so the leader takes more probability.
- $\tau > 1$ **shrinks** the gaps, so the distribution moves toward uniform.
- Dividing by a positive number never changes the **order** of the logits.
- $\tau = 0$ is not allowed in the formula. As $\tau$ approaches 0, the result approaches greedy (when there is one clear leader).

#### Filters: delete the tail, then renormalize

A real vocabulary has thousands of unlikely tokens. If 10,000 poor tokens each have probability 0.00002, together they hold 0.2, so about one draw in five is a poor token.

A filter sets the logits of rejected tokens to $-\infty$. Softmax then gives them **exactly 0** and rescales the survivors to sum to 1 (**renormalizing**).

- **Top-k** keeps a fixed *number* of tokens.
- **Top-p** keeps a variable number: walk down from the most probable token until the running total reaches $p$. Include the token that crosses the line.

**Invariant.** Decoding only *reads* logits. It never writes to the model's parameters.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one set of logits, many distributions

This unit applies **temperature, then top-k, then top-p**. Libraries can order these differently, so record the order along with the settings in your run configuration.

**Step 1: apply temperature.** Since $e^{z/\tau} = (e^z)^{1/\tau}$, use the numbers 8, 6, 3, 2, 1:

- $\tau = 0.5$ means square them: 64, 36, 9, 4, 1 (sum 114).
- $\tau = 2$ means take square roots: 2.828, 2.449, 1.732, 1.414, 1 (sum 9.424).

**Step 2: normalize** by dividing by the sum.

**Step 3: filter.** For top-p = 0.8, add probabilities from the top until you reach 0.8.

**Step 4: renormalize** the survivors.

| Setting | mat | floor | sofa | roof | moon |
| --- | --- | --- | --- | --- | --- |
| Greedy | 1 | 0 | 0 | 0 | 0 |
| $\tau=1$ | .4000 | .3000 | .1500 | .1000 | .0500 |
| $\tau=0.5$ | .5614 | .3158 | .0789 | .0351 | .0088 |
| $\tau=2$ | .3001 | .2599 | .1838 | .1501 | .1061 |
| $\tau=1$, k=3 | .4706 | .3529 | .1765 | 0 | 0 |
| $\tau=0.5$, p=0.8 | .6400 | .3600 | 0 | 0 | 0 |
| $\tau=1$, p=0.8 | .4706 | .3529 | .1765 | 0 | 0 |
| $\tau=2$, p=0.8 | .3358 | .2908 | .2056 | .1679 | 0 |

Read the last three rows. The same `p = 0.8` kept **2, 3 and 4** tokens. Temperature changed how quickly the running total reached 0.8. Top-k = 3 would have kept three tokens in all three cases.

#### The same thing in PyTorch

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

def next_token_probs(logits, temperature=1.0, top_k=None, top_p=None):
    """logits: (B, V) -> probabilities: (B, V)"""
    assert temperature > 0
    z = logits / temperature                                  # (B, V)

    if top_k is not None:
        kth = torch.topk(z, top_k, dim=-1).values[:, -1:]     # (B, 1)
        z = z.masked_fill(z < kth, float("-inf"))             # ties with k-th survive

    if top_p is not None:
        assert 0 < top_p <= 1
        sorted_z, order = torch.sort(z, dim=-1, descending=True)
        sorted_p = F.softmax(sorted_z, dim=-1)
        mass_ahead = sorted_p.cumsum(dim=-1) - sorted_p       # total BEFORE each token
        drop_sorted = mass_ahead >= top_p                     # top token has 0 ahead
        drop = torch.zeros_like(drop_sorted).scatter(-1, order, drop_sorted)
        z = z.masked_fill(drop, float("-inf"))                # back in vocabulary order

    return F.softmax(z, dim=-1)

@torch.no_grad()
def generate(model, ids, max_new_tokens, block_size, greedy=False,
             temperature=1.0, top_k=None, top_p=None, generator=None, eos_id=None):
    was_training = model.training
    model.eval()                                   # dropout off
    for _ in range(max_new_tokens):
        window = ids[:, -block_size:]              # (B, <=block_size)
        logits = model(window)[:, -1, :]           # (B, V)
        if greedy:
            next_id = logits.argmax(dim=-1, keepdim=True)     # (B, 1)
        else:
            probs = next_token_probs(logits, temperature, top_k, top_p)
            next_id = torch.multinomial(probs, 1, generator=generator)
        ids = torch.cat([ids, next_id], dim=1)     # (B, T+1)
        if eos_id is not None and (next_id == eos_id).all():
            break                                  # stops when every row ends now
    model.train(was_training)
    return ids
```

`eos_id` is the ID of the end-of-sequence special token. The stop rule above is meant for `B = 1`. A larger batch would need to remember which rows have already finished.

#### Test it: which runs can differ?

`TableModel` is a tiny stand-in for your mini-GPT. It returns the same five logits at every step, so you can check everything by hand. Run this after the code above.

```python
class TableModel(nn.Module):
    def __init__(self, table):
        super().__init__()
        self.table = nn.Parameter(table)           # (V, V)
    def forward(self, ids):                        # (B, T)
        return self.table[ids]                     # (B, T, V)

z = torch.tensor([[8., 6., 3., 2., 1.]]).log()     # (1, 5)
assert torch.allclose(next_token_probs(z, temperature=0.5),
                      torch.tensor([[.5614, .3158, .0789, .0351, .0088]]), atol=1e-4)
assert torch.allclose(next_token_probs(z, top_p=0.9),
                      torch.tensor([[.4211, .3158, .1579, .1053, 0.]]), atol=1e-4)

model = TableModel(z.repeat(5, 1))
prompt = torch.tensor([[4]])
before = model.table.detach().clone()

def run(seed, **settings):
    g = torch.Generator().manual_seed(seed)
    return generate(model, prompt, 20, block_size=8, generator=g, **settings)

assert torch.equal(run(0, temperature=2.0), run(0, temperature=2.0))   # same seed
assert torch.equal(run(0, top_k=1), run(1, top_k=1))                   # one choice
assert torch.equal(run(0, top_p=0.3), run(1, top_p=0.3))               # one choice
assert torch.equal(run(0, top_k=1), run(0, greedy=True))
assert torch.equal(model.table, before)            # decoding changed no parameters
print(run(0))
print(run(1))                                      # free to differ from seed 0
```

"Can differ" is not "must differ": two seeds may pick the same tokens by chance. Also, seeds reproduce runs only under matching conditions. A different device or library version can change results, and tiny floating-point differences can flip a near-tie even in greedy decoding (ch04.it05).

#### Faded example

New logits for tokens A to E: $e^z = [16, 9, 4, 1, 1]$. Apply $\tau = 2$, then top-p = 0.75.

| Step | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| After $\tau=2$ (square roots) | 4 | 3 | 2 | 1 | 1 |
| Probability (sum 11) | .3636 | .2727 | ? | ? | ? |
| Total ahead of token | 0 | .3636 | ? | ? | ? |
| After filter and renormalizing | ? | ? | ? | ? | ? |

> [!question] Faded Step
>
> 1. Fill in the table.
> 2. Which token does $u = 0.50$ select?
> 3. What happens with `top_k=4` and no top-p in the code above?

> [!check]- Answer & Why
>
> 1. Probabilities for C, D, E are .1818, .0909, .0909. Totals ahead are .6364, .8182, .9091. A, B and C have less than 0.75 ahead of them, so they survive. Their weights 4, 3, 2 sum to 9, giving **.4444, .3333, .2222, 0, 0**.
> 2. **B.** A covers 0 to .4444 and B covers .4444 to .7778.
> 3. **All five survive.** D and E tie for fourth place, and the code removes only logits strictly below the k-th value. So "top-k = 4" can keep more than 4 tokens.

#### Misconception repair 1: "Temperature changes what the model has learned"

It does not. Temperature is applied to the output **after** the forward pass. The weights are the same, the logits are the same and the ranking of tokens is the same. The `before` assert above confirms that the parameters are untouched. A "more creative" setting only gives lower-ranked tokens a larger chance of being drawn.

#### Misconception repair 2: "Greedy finds the most probable full sequence"

Greedy picks the best token **now**. Follow this two-step tree after the prompt `I like`:

```mermaid
flowchart LR
    S["I like"] -->|0.6| G["green"]
    S -->|0.4| N["New"]
    G -->|0.55| T["tea: total 0.33"]
    G -->|0.45| A["apples: total 0.27"]
    N -->|0.90| Y["York: total 0.36"]
    N -->|0.10| C["cars: total 0.04"]
```

Greedy takes `green` (0.6), then `tea`, for a total of $0.6 \times 0.55 = 0.33$. But `New York` has $0.4 \times 0.90 = 0.36$. Greedy gave up the better sequence at step 1 because it never looked ahead.

#### Boundary: decoding cannot add knowledge

Suppose a model completes `The capital of Australia is` with these values:

| Token | Sydney | Canberra | Melbourne | Perth | a |
| --- | --- | --- | --- | --- | --- |
| $e^z$ | 12 | 4 | 2 | 1 | 1 |
| Probability | .60 | .20 | .10 | .05 | .05 |

The correct answer is Canberra, but the model ranks Sydney first. Greedy is consistently wrong. At $\tau = 2$, Canberra rises to about .23 and Sydney falls to about .39. You may sometimes draw the right city, but nothing in the sampling rule identifies it as right. Fixing the ranking requires different logits: different training, or information added to the input.

### Exit Check (Production & Transfer)

Answer from memory before opening each key.

> [!question] Exit 1: Causal explanation  
> Why can changing temperature never change the greedy token, yet change which tokens are inside a top-p nucleus?

> [!check]- Answer & Why  
> Dividing all logits by the same positive $\tau$ keeps their order, so the argmax stays the same. It does change the *sizes* of the probabilities. A flatter distribution needs more tokens to add up to $p$, and a sharper one needs fewer.

> [!question] Exit 2: Transfer  
> Use the Australia logits. For the **first** generated token, which of these can differ between runs?
>
> 1. Greedy, seeds 1 and 2.
> 2. Sampling, $\tau = 2$, top-p = 0.35, seeds 1 and 2.
> 3. Sampling, $\tau = 2$, top-p = 0.50, seeds 1 and 2.
> 4. A hand-written greedy loop on a network with dropout, left in train mode.

> [!check]- Answer & Why  
> At $\tau = 2$ the probabilities are about .390, .225, .159, .113, .113.
>
> 1. **Cannot differ** under matching hardware and software: no random draw is used.
> 2. **Cannot differ:** Sydney alone (.390) reaches 0.35.
> 3. **Can differ:** Sydney (.390) is short of 0.50, so Canberra is also kept.
> 4. **Can differ:** dropout randomly changes the logits themselves, so the argmax may change. Greedy removes randomness from the *choice*, not from the *model*.

> [!question] Exit 3: Unassisted production  
> In a blank cell, write `probs_topk(logits, temperature, k)` for logits of shape `(B, V)` using `topk`, `scatter` or `masked_fill`, and `softmax`. Then assert the result for the Australia logits with $\tau = 1$, `k = 2`. Work out the expected values yourself first.

> [!check]- Answer & Why
>
> 
>
```python
def probs_topk(logits, temperature, k):
    z = logits / temperature                          # (B, V)
    values, index = torch.topk(z, k, dim=-1)          # both (B, k)
    kept = torch.full_like(z, float("-inf")).scatter(-1, index, values)
    return F.softmax(kept, dim=-1)                    # (B, V)

aus = torch.tensor([[12., 4., 2., 1., 1.]]).log()
assert torch.allclose(probs_topk(aus, 1.0, 2),
                      torch.tensor([[.75, .25, 0., 0., 0.]]))
```
>
> The survivors have weights 12 and 4, so they renormalize to 12/16 and 4/16. This version keeps **exactly** `k` tokens even with ties, unlike the threshold version above. Both are valid conventions, but they can give different results, so know which one you are running.

### Retention Anchors

**Core primitives**

- The loop: crop, forward, take the last row `(B, V)`, choose `(B, 1)`, concatenate, repeat.
- Temperature: `softmax(z / τ)`.
- Top-k: a fixed number of survivors (ties aside).
- Top-p: the smallest top group whose total reaches `p`.

**Causal edges**

- Lower τ → wider logit gaps → more probability on the leader.
- Flatter distribution → larger nucleus for the same `p`.
- Each chosen token → new input → new distribution at the next step.

**Boundaries**

- Temperature changes no parameters and no ranking.
- Greedy is best one step at a time, not necessarily over the whole sequence.
- One surviving token means sampling behaves like greedy at that step.
- Reproducibility needs the same seed, model, settings and compute environment.
- No decoding setting supplies knowledge the model lacks.
