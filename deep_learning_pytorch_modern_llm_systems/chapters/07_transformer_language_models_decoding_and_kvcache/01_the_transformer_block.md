## The Transformer Block

### Advance Organizer

**Goal.** Write a Transformer block from scratch, trace its tensor shapes and numbers, and predict which part can move information between token positions.

**When this applies.** You use this block when you have a sequence of token vectors and want to refine every vector without changing the shape. A language model stacks many such blocks.

**Shape convention** used throughout: $(B, T, C)$.

- $B$ = batch size (how many sequences).
- $T$ = number of token positions in each sequence.
- $C$ = number of features (numbers) describing one token.

**Prerequisite refreshers**

- **Multi-head attention (ch06.it06):** the features are split into heads, each head takes its own attention-weighted average over positions, and the merged result goes through an output projection.
- **Order (ch06.it07):** attention alone has no built-in sense of order, so order comes from learned positional embeddings added to the input, or from rotary embedding applied inside attention.
- **Normalization and residuals (ch05.it04):** LayerNorm rescales a feature vector to mean 0 and variance 1, then applies a learned scale and shift, and a residual connection adds a layer's input to its output.

**Three new ideas**

A **sublayer** is one of the two computational parts inside the block.

| New term | Plain meaning |
| --- | --- |
| **Position-wise feed-forward network (FFN)** | A small two-layer network applied to each token vector separately, with the same weights at every position |
| **Token mixing vs. feature mixing** | *Token mixing* combines numbers from different positions. *Feature mixing* combines different numbers within one token's vector |
| **Pre-norm residual block** | Each sublayer receives a LayerNormed copy of the input, and its result is added to the *un-normalized* input |

---

> [!question] Entry Prediction  
> A block receives 4 tokens: `the`, `cat`, `sat`, `down`. You change **one** feature of `cat` (position 1). The weights are random and the attention is causal.
>
> 1. If you run only LayerNorm → FFN, which output rows change?
> 2. If you run only LayerNorm → attention, which output rows change?
>
> The FFN is built from "fully connected" layers. Does that affect your answer to 1? Commit before opening.

> [!check]- Answer & Why
>
> 1. **Only row 1.** "Fully connected" means every input *feature* connects to every output feature. `nn.Linear` acts on the last axis, $C$. It never combines two rows of the $T$ axis.
> 2. **Rows 1, 2 and 3.** Position 1 recomputes its own output, and later positions read from it. Row 0 cannot change because the causal mask stops it from reading position 1.

---

### Conceptual Why + Worked Example

#### The picture: a grid with two directions

Lay one sequence out as a grid with one row per token:

|  | feature 0 | feature 1 | feature 2 | feature 3 |
| --- | --- | --- | --- | --- |
| token 0 | ● | ● | ● | ● |
| token 1 | ● | ● | ● | ● |
| token 2 | ● | ● | ● | ● |

- **Attention** works *down the rows*: a token gathers information from other tokens. (It also transforms features through its projections.)
- **The FFN** works *across one row*: it recombines the information that token already holds.

#### The wiring

```mermaid
flowchart TD
    X["x : (B,T,C)"] --> N1["LayerNorm 1, per token"]
    N1 --> A["Causal multi-head attention: mixes tokens"]
    A --> P1(("+"))
    X -->|"residual"| P1
    P1 --> Y["y : (B,T,C)"]
    Y --> N2["LayerNorm 2, per token"]
    N2 --> F["FFN, C to 4C to C: mixes features"]
    F --> P2(("+"))
    Y -->|"residual"| P2
    P2 --> Z["z : (B,T,C)"]
```

In symbols:

$$
y = x + \text{Attn}(\text{LN}_1(x))
$$

$$
z = y + \text{FFN}(\text{LN}_2(y))
$$

#### Why each piece is there

| Piece | Causal reason |
| --- | --- |
| Residual `x + ...` | The local derivative of $x + F(x)$ is $I + J_F$, where $I$ is the identity matrix and $J_F$ is the Jacobian of $F$. The $I$ term passes the upstream gradient through unchanged |
| LayerNorm before the sublayer | The sublayer sees inputs at a controlled scale, while the residual path stays untouched |
| Attention | Lets a token use context from other positions |
| FFN: `Linear → ReLU → Linear` | Processes each token's gathered information. Without the ReLU, the two linear layers would collapse into one (ch03.it01) |
| Hidden width $4C$ | Gives the FFN room to compute many intermediate features. The 4 is a common convention, not a law |

#### Worked trace: one block, by hand

We use $B=1$, $T=3$, $C=4$, one head, and hand-picked weights:

- **Attention:** query and key weights are zero, so all allowed scores are equal. Value and output projections are the identity. Causal attention therefore becomes a **running average**.
- **FFN:** four hidden units (narrower than usual, to keep it small) compute $v_0-v_1$, $v_2+v_3$, $v_0+v_2$ and $v_1+v_3$. Then ReLU, then the identity.
- **LayerNorm:** fresh, with scale 1 and shift 0.

**Input**

| token | $x$ |
| --- | --- |
| 0 | [3, 1, 3, 1] |
| 1 | [6, 6, 2, 2] |
| 2 | [0, 4, 4, 0] |

**Step 1: LayerNorm 1.** Each row uses its *own* mean and standard deviation. For token 1, the mean is 4, the differences are [2, 2, −2, −2], and the standard deviation is 2.

| token | mean | std | $n = \text{LN}_1(x)$ |
| --- | --- | --- | --- |
| 0 | 2 | 1 | [1, −1, 1, −1] |
| 1 | 4 | 2 | [1, 1, −1, −1] |
| 2 | 2 | 2 | [−1, 1, 1, −1] |

**Step 2: causal attention (tokens mix here).**

| token | average of | $a$ |
| --- | --- | --- |
| 0 | $n_0$ | [1, −1, 1, −1] |
| 1 | $n_0, n_1$ | [1, 0, 0, −1] |
| 2 | $n_0, n_1, n_2$ | [⅓, ⅓, ⅓, −1] |

**Step 3: first residual,** $y = x + a$. We add to the original $x$, not to $n$.

| token | $y$ |
| --- | --- |
| 0 | [4, 0, 4, 0] |
| 1 | [7, 6, 2, 1] |
| 2 | [0.333, 4.333, 4.333, −1] |

**Step 4: LayerNorm 2,** again row by row.

| token | $v = \text{LN}_2(y)$ |
| --- | --- |
| 0 | [1, −1, 1, −1] |
| 1 | [1.177, 0.784, −0.784, −1.177] |
| 2 | [−0.700, 0.980, 0.980, −1.260] |

**Step 5: FFN (features mix here).** Each row uses only itself. For token 0, the four hidden values are [2, 0, 2, −2], and ReLU turns the −2 into 0.

| token | $f = \text{FFN}(v)$ |
| --- | --- |
| 0 | [2, 0, 2, 0] |
| 1 | [0.392, 0, 0.392, 0] |
| 2 | [0, 0, 0.280, 0] |

**Step 6: second residual,** $z = y + f$.

| token | $z$ |
| --- | --- |
| 0 | [6, 0, 6, 0] |
| 1 | [7.392, 6, 2.392, 1] |
| 2 | [0.333, 4.333, 4.613, −1] |

The shape went in as $(1,3,4)$ and came out as $(1,3,4)$. That is why blocks can be stacked.

> [!warning] Misconception: "LayerNorm averages across the batch"  
> In Step 1, token 1 was normalized using only the numbers 6, 6, 2, 2. The column 3, 6, 0 was never averaged. LayerNorm here computes one mean and variance **for each (batch, position) pair, over $C$**. Changing another sequence or token leaves that result alone. BatchNorm is the layer whose training-time statistics are shared across examples.

#### The same block in PyTorch

```python
import torch
import torch.nn as nn

class CausalSelfAttention(nn.Module):
    def __init__(self, C, n_head):
        super().__init__()
        assert C % n_head == 0
        self.n_head = n_head
        self.qkv = nn.Linear(C, 3 * C)     # makes q, k, v together
        self.proj = nn.Linear(C, C)        # output projection

    def forward(self, x):
        B, T, C = x.shape
        H, D = self.n_head, C // self.n_head
        q, k, v = self.qkv(x).split(C, dim=-1)        # each (B,T,C)
        q = q.view(B, T, H, D).transpose(1, 2)        # (B,H,T,D)
        k = k.view(B, T, H, D).transpose(1, 2)
        v = v.view(B, T, H, D).transpose(1, 2)
        scores = q @ k.transpose(-2, -1) / D**0.5     # (B,H,T,T)
        allowed = torch.ones(T, T, dtype=torch.bool, device=x.device).tril()
        scores = scores.masked_fill(~allowed, float("-inf"))
        out = scores.softmax(dim=-1) @ v              # (B,H,T,D)
        out = out.transpose(1, 2).contiguous().view(B, T, C)
        return self.proj(out)

class FeedForward(nn.Module):
    def __init__(self, C):
        super().__init__()
        self.up = nn.Linear(C, 4 * C)
        self.act = nn.ReLU()
        self.down = nn.Linear(4 * C, C)

    def forward(self, x):                  # (B,T,C) -> (B,T,4C) -> (B,T,C)
        return self.down(self.act(self.up(x)))

class Block(nn.Module):
    def __init__(self, C, n_head):
        super().__init__()
        self.ln1 = nn.LayerNorm(C)         # normalizes over C only
        self.attn = CausalSelfAttention(C, n_head)
        self.ln2 = nn.LayerNorm(C)         # separate learned scale and shift
        self.ffn = FeedForward(C)

    def forward(self, x):
        x = x + self.attn(self.ln1(x))     # tokens mix
        x = x + self.ffn(self.ln2(x))      # features mix
        return x
```

Many models replace ReLU with a smoother activation such as GELU. The wiring stays the same.

#### Check the hand trace in code

Run this after the classes above.

```python
block = Block(C=4, n_head=1)
I = torch.eye(4)
with torch.no_grad():
    for p in list(block.attn.parameters()) + list(block.ffn.parameters()):
        p.zero_()
    block.attn.qkv.weight[8:12] = I        # rows 8-11 produce v
    block.attn.proj.weight.copy_(I)
    block.ffn.up.weight[:4] = torch.tensor(
        [[1., -1, 0, 0], [0, 0, 1, 1], [1, 0, 1, 0], [0, 1, 0, 1]])
    block.ffn.down.weight[:4, :4] = I      # the other 12 hidden units stay unused

x = torch.tensor([[[3., 1, 3, 1], [6, 6, 2, 2], [0, 4, 4, 0]]])
expected = torch.tensor([[[6., 0, 6, 0],
                          [7.3922, 6, 2.3922, 1],
                          [0.3333, 4.3333, 4.6134, -1]]])
with torch.no_grad():
    assert torch.allclose(block(x), expected, atol=1e-3)
```

#### Test the mixing claim directly

```python
torch.manual_seed(0)
block = Block(C=8, n_head=2).eval()
x = torch.randn(1, 5, 8)

def changed_positions(fn, x, j):
    x2 = x.clone()
    x2[0, j, 0] += 1.0                     # change ONE feature of token j
    with torch.no_grad():
        diff = (fn(x2) - fn(x)).abs().amax(dim=-1)[0]   # (T,)
    return (diff > 1e-6).nonzero().flatten().tolist()

attn_path = lambda t: block.attn(block.ln1(t))
ffn_path  = lambda t: block.ffn(block.ln2(t))

assert changed_positions(ffn_path, x, 2) == [2]
assert changed_positions(attn_path, x, 2) == [2, 3, 4]
assert changed_positions(block, x, 2) == [2, 3, 4]
```

> [!warning] Misconception: "The FFN lets tokens exchange information"  
> It cannot, within its own application. In the full block, the FFN at position 4 may still *reflect* token 2, but only because attention already copied that information into row 4. Attention moves it, and the FFN processes it.

---

### Faded Example

Use the **same hand-picked weights**, now with two tokens: $x_0 = [2,4,2,4]$ and $x_1 = [5,5,9,9]$.

> [!question] Fill the missing steps  
> **Given:** $n_0 = \text{LN}_1(x_0) = [-1, 1, -1, 1]$.
>
> 1. $n_1 = \text{LN}_1(x_1) = $ ____
> 2. $a_0 = $ ____ and $a_1 = $ ____
> 3. $y_0 = $ ____ and $y_1 = $ ____
> 4. $\text{LN}_2(y_0) = $ ____ (for row 1, you may use $\sqrt{6.5} \approx 2.55$)
> 5. $z_0 = $ ____ and $z_1 = $ ____
>
> **Shapes:** for `Block(C=64, n_head=4)` and input $(2, 5, 64)$, give the shapes of `self.qkv(x)`, `q` after the transpose, `scores`, and the FFN hidden tensor.

> [!check]- Answer & Why
>
> 1. $n_1 = [-1,-1,1,1]$. The mean is 7 and the standard deviation is 2, taken from this row only.
> 2. $a_0 = n_0 = [-1,1,-1,1]$ and $a_1 = (n_0+n_1)/2 = [-1,0,0,1]$. Token 0 cannot see token 1.
> 3. $y_0 = [1,5,1,5]$ and $y_1 = [4,5,9,10]$. The residual adds to $x$, so the original scale survives.
> 4. $\text{LN}_2(y_0) = [-1,1,-1,1]$. For row 1: $[-1.177, -0.784, 0.784, 1.177]$.
> 5. FFN outputs are $[0,0,0,2]$ and $[0, 1.961, 0, 0.392]$, so $z_0 = [1,5,1,7]$ and $z_1 = [4, 6.961, 9, 10.392]$.
>
> **Shapes:** `qkv` is $(2,5,192)$ because it holds $3C$ features. `q` is $(2,4,5,16)$, since $64/4=16$. `scores` is $(2,4,5,5)$, one $T \times T$ table per head. The FFN hidden tensor is $(2,5,256)$. No FFN shape contains a $T \times T$ pair, so it has no place to relate two positions.

---

### Boundary Conditions & Failure Modes

#### 1. Pre-norm and post-norm are not interchangeable

**Post-norm**, used in the original 2017 Transformer, normalizes *after* adding:

$$
y = \text{LN}(x + \text{Attn}(x))
$$

Suppose a sublayer outputs all zeros, and $x = [3,1,3,1]$ with a fresh LayerNorm:

| Variant | Computation | Result |
| --- | --- | --- |
| Pre-norm | $x + 0$ | [3, 1, 3, 1] |
| Post-norm | $\text{LN}(x + 0)$ | [1, −1, 1, −1] |

- **Training:** pre-norm keeps an unbroken identity path through the stack. Post-norm puts a LayerNorm on that path at every sublayer. Deep post-norm stacks tend to depend more on careful learning-rate warmup (Xiong et al., 2020).
- **Weights:** both variants can have identical parameter names and shapes. A checkpoint may therefore **load without any error** and still compute a different function.
- **Stacks:** since pre-norm never normalizes the residual path itself, pre-norm models usually add one final LayerNorm after the last block.

#### 2. A probe that lies

LayerNorm ignores a constant added to *every* feature, because the mean shifts by the same amount and cancels.

If you probe with `x2[0, j] += 1.0`, both sublayers receive an unchanged normalized input, apart from rounding. Only the residual carries the change, in row $j$. You might wrongly conclude that attention does not mix tokens. Change one feature instead, as the probe above does.

#### 3. Other conditions that change the answer

| Condition | What happens | Response |
| --- | --- | --- |
| Causal mask removed | Attention moves information both forward and backward. A next-token model can then see its target | Test that changing token $j$ leaves earlier rows unchanged |
| Dropout active in training mode | Two forward passes differ even with equal inputs | Run probes in `.eval()` mode |
| Input reshaped to $(B, T \cdot C)$ before a linear layer | That layer mixes positions and is tied to a fixed $T$ | It is no longer a position-wise FFN |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Close the code above.
>
> 1. From a blank file, write `FeedForward` and a pre-norm `Block` (you may import your multi-head attention from ch06).
> 2. Before running anything, predict the changed rows for $T=6$ when one feature of token 4 is changed, for: the attention path, the FFN path, one block, and two stacked blocks.
> 3. Verify with assertions.
> 4. Find every departure from the pre-norm design:
>
> 
>
```python
def forward(self, x):
    x = self.ln1(x + self.attn(x))
    x = self.ffn(self.ln2(x))
    return x
```

> [!check]- Answer & Why  
> **Predictions** (rows are numbered 0 to 5):
>
| Path | Changed rows | Why |
| --- | --- | --- |
| Attention | [4, 5] | Position 4 and later positions can read token 4 |
| FFN | [4] | Each row is processed alone |
| One block | [4, 5] | The union of residual, attention and FFN effects |
| Two blocks | [4, 5] | Causality holds through any depth, so nothing travels backward |
>
> **Faults:**
>
> - Line 1 is post-norm: attention receives un-normalized $x$, and LayerNorm is applied to the sum, so it sits on the residual path.
> - Line 2 normalizes in the right place but **drops the residual**. The output is only the FFN result, and the identity path is gone.
>
> **Correct form:** `x = x + self.attn(self.ln1(x))`, then `x = x + self.ffn(self.ln2(x))`.
>
> Your code passes if the output shape equals the input shape and your probe results match the table.

> [!question] Transfer: a new token mixer  
> Replace attention in the pre-norm block with a **causal convolution of kernel size 3** along the $T$ axis. Output position $t$ reads positions $t-2$, $t-1$ and $t$ (with zero padding on the left). The LayerNorms, FFN and residuals stay.
>
> For $T=10$, you change one feature of token 3. Which rows can change after one block? After two blocks? Which part of the design sets that limit?

> [!check]- Answer & Why  
> **One block:** rows 3, 4 and 5. **Two blocks:** rows 3 through 7.
>
> The token mixer alone sets how far information travels. This is the receptive field idea from CNNs: each stacked block extends the reach by 2 positions. LayerNorm, the FFN and the residuals act at one position and add no reach.
>
> Causal attention differs because one block can already reach every later position. The general lesson is that a block is a **token mixer followed by a feature mixer**, each wrapped in a pre-norm residual.
>
> "Can change" matters here: particular weights, such as zeros, could leave some reachable rows unchanged.

---

### Retention Anchors

**The two lines**

```python
x = x + self.attn(self.ln1(x))
x = x + self.ffn(self.ln2(x))
```

**Decision triggers**

- "Can information cross positions here?" → Look for an operation that combines entries along $T$.
- "Which numbers does this LayerNorm average?" → The $C$ features of one token.
- "Is this pre-norm?" → LayerNorm is inside the branch, and the residual is added outside it.

**Invariants**

- Block input and output are both $(B,T,C)$.
- The FFN uses the same weights at every position and never mixes positions.
- With a causal mask, changing token $j$ cannot affect positions before $j$.

**Error traps**

- Writing `x = self.ln1(x)` first and then adding to that, which loses the un-normalized residual.
- Forgetting the residual on the second sublayer.
- Treating pre-norm and post-norm checkpoints as equivalent because they load cleanly.
- Probing LayerNorm paths with a same-amount shift to every feature.
