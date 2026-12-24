## Attention as Soft Lookup

### Advance Organizer

In ch06.it03 you built a **fixed-window language model**. It looks up an embedding (a learned vector) for each of the last few tokens (text pieces), glues the vectors end to end, and feeds the result to an MLP.

That design has a limitation: each window position gets its own fixed set of input weights. The wiring cannot say "for this sentence, pull mostly from whichever token is about water."

**Attention** lets the content of the tokens decide, on every input, how much each one contributes.

| Step on the map | What it gives you |
| --- | --- |
| Tokens and embeddings | One vector per token |
| Fixed-window LM | Mixing wired to positions |
| **Attention (this unit)** | **Mixing computed from content** |

**Refresher.** A matrix-vector product takes one dot product per row. Softmax exponentiates each score and divides by the total, giving positive numbers that sum to 1.

> [!question] Entry Prediction  
> A mechanism returns a **weighted average** of three points: $(0,0)$, $(4,0)$ and $(0,4)$. The weights are positive and sum to 1. Which outputs can it produce: $(2,1)$, $(5,0)$, $(3,3)$? Commit before reading on.

> [!check]- Answer & Why  
> Only $(2,1)$. A weighted average with positive weights lands inside the triangle formed by the three points. $(5,0)$ overshoots the largest first coordinate. $(3,3)$ has each coordinate between 0 and 4, but $3+3>4$ puts it outside the triangle.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: from hard lookup to soft lookup

A Python dictionary does a **hard lookup**: your request matches one stored key exactly, and you get that one value.

```python
shelf = {"river": "water facts", "money": "finance facts"}
shelf["river"]   # exactly one entry; every other entry is ignored
```

A **soft lookup** compares your request with every key, scores each match, and returns a blend of all the values. It needs three kinds of vector:

- **Query** $q$: what the current token is looking for.
- **Key** $k_i$: what token $i$ offers for matching.
- **Value** $v_i$: what token $i$ hands over to the blend.

Take the three tokens `the`, `river`, `bank`. The token `bank` asks the question, so it supplies $q=(1,1)$. All numbers are hand-picked for this toy.

| Token | Key $k_i$ | Value $v_i$ |
| --- | --- | --- |
| the | $(1,-1)$ | $(0,0)$ |
| river | $(1,1)$ | $(4,0)$ |
| bank | $(0,1)$ | $(0,4)$ |

#### Worked Example: three steps

**Step 1: score each key with a dot product.** Multiply matching components and add. The score is high when the components of $q$ and $k_i$ tend to agree in size and sign.

$$
s_{\text{the}} = 1(1)+1(-1)=0,\quad s_{\text{river}} = 1(1)+1(1)=2,\quad s_{\text{bank}}=1(0)+1(1)=1
$$

**Step 2: apply softmax.** Scores can be any real number, but blending needs positive shares that total 1.

| Token | $s_i$ | $e^{s_i}$ | weight $\alpha_i = e^{s_i}/11.107$ |
| --- | --- | --- | --- |
| the | 0 | 1.000 | 0.090 |
| river | 2 | 7.389 | 0.665 |
| bank | 1 | 2.718 | 0.245 |

**Step 3: take the attention-weighted average of the values.** Each token contributes in proportion to its weight.

$$
o = 0.090\,(0,0) + 0.665\,(4,0) + 0.245\,(0,4) \approx (2.66,\ 0.98)
$$

The keys decided **how much**. The values decided **what**.

#### Worked Example: a key turns toward the query

Change one thing: the key of `the` moves from $(1,-1)$ to $(1,1)$. Its length stays $\sqrt2$, but it now points the same way as $q$.

| Quantity | Before | After | Why |
| --- | --- | --- | --- |
| $s_{\text{the}}$ | 0 | 2 | Key now aligns with $q$ |
| $\alpha_{\text{the}}$ | 0.090 | 0.422 | Higher score, larger share |
| $\alpha_{\text{river}}$ | 0.665 | 0.422 | Shares must still total 1 |
| $\alpha_{\text{bank}}$ | 0.245 | 0.155 | Same reason |
| $o$ | $(2.66, 0.98)$ | $(1.69, 0.62)$ | Pulled toward $v_{\text{the}}=(0,0)$ |

The output moves toward the **value** of `the`, not toward its key. The other two weights shrink by the same factor, so their ratio to each other is unchanged.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 310" role="img">  
<title>(svg_diagram) Attention outputs stay inside the triangle of value vectors</title>  
<rect x="0" y="0" width="430" height="310" fill="`#ffffff`" />  
<text x="10" y="18" font-size="13" fill="`#111111`">(svg_diagram) Value space: where the output can land</text>  
<polygon points="60,260 280,260 60,40" fill="`#e8f0fe`" stroke="`#3367d6`" stroke-width="2" />  
<line x1="206" y1="206" x2="60" y2="260" stroke="`#888888`" stroke-dasharray="5 4" />  
<circle cx="60" cy="260" r="5" fill="`#111111`" />  
<text x="20" y="280" font-size="12" fill="`#111111`">v_the (0,0)</text>  
<circle cx="280" cy="260" r="5" fill="`#111111`" />  
<text x="250" y="280" font-size="12" fill="`#111111`">v_river (4,0)</text>  
<circle cx="60" cy="40" r="5" fill="`#111111`" />  
<text x="68" y="40" font-size="12" fill="`#111111`">v_bank (0,4)</text>  
<circle cx="206" cy="206" r="6" fill="`#d93025`" />  
<text x="214" y="202" font-size="12" fill="`#111111`">before (2.66, 0.98)</text>  
<circle cx="153" cy="226" r="6" fill="`#188038`" />  
<text x="75" y="212" font-size="12" fill="`#111111`">after (1.69, 0.62)</text>  
<text x="220" y="99" font-size="16" fill="`#d93025`">×</text>  
<text x="234" y="98" font-size="12" fill="`#111111`">(3,3) unreachable</text>  
</svg>

#### Representational: the data flow

In a real model, $q$, $k_i$ and $v_i$ are not typed in by hand. Three learned linear layers (affine layers, here without bias) compute them from the embeddings $x_i$.

```mermaid
flowchart LR
    xc["current token embedding"] --> WQ["W_Q (learned)"] --> q["query q"]
    xi["each token embedding x_i"] --> WK["W_K (learned)"] --> k["keys K"]
    xi --> WV["W_V (learned)"] --> v["values V"]
    q --> s["scores s = K q"]
    k --> s
    s --> a["weights = softmax(s)"]
    a --> o["output o = weighted average"]
    v --> o
```

#### Abstract: the invariant rule

For one query over $T$ tokens:

$$
s_i = q\cdot k_i,\qquad \alpha_i=\frac{e^{s_i}}{\sum_{m=1}^{T} e^{s_m}},\qquad o=\sum_{i=1}^{T}\alpha_i v_i
$$

| Object | Shape | Toy shape |
| --- | --- | --- |
| $q$ | $(d_k,)$ | $(2,)$ |
| $K$ (one key per row) | $(T, d_k)$ | $(3,2)$ |
| $V$ (one value per row) | $(T, d_v)$ | $(3,2)$ |
| $s = Kq$ and $\alpha$ | $(T,)$ | $(3,)$ |
| $o = \alpha V$ | $(d_v,)$ | $(2,)$ |

Queries and keys must have the same length $d_k$, because they are dotted together. The value length $d_v$ may differ.

#### Faded Example

> [!question] Fill in the missing steps  
> $q=(1,-1)$. Keys: $k_A=(1,1)$, $k_B=(1,-1)$, $k_C=(0,-2)$. Values: $v_A=(10,10)$, $v_B=(2,0)$, $v_C=(0,2)$.  
> Given: $s_A = 1(1)+(-1)(1)=0$.
>
> 1. Find $s_B$ and $s_C$.
> 2. Find the three weights ($e^2\approx7.389$).
> 3. Find $o$.

> [!check]- Answer & Why
>
> 1. $s_B=2$ and $s_C=2$. The keys differ, but their dot products with $q$ tie.
> 2. The total is $1+7.389+7.389=15.778$, so $\alpha\approx(0.063,\ 0.468,\ 0.468)$. Equal scores always give equal weights.
> 3. $o\approx 0.063(10,10)+0.468(2,0)+0.468(0,2)=(1.57,\ 1.57)$. Token A has a large value but a small weight, so its size still matters: it supplies 0.63 of each coordinate.

---

### First-Principles Mechanism & Misconceptions

#### Run it in PyTorch

```python
import torch

def attend(q, K, V):
    """q: (d_k,)  K: (T, d_k)  V: (T, d_v)  ->  o: (d_v,), alpha: (T,)"""
    s = K @ q                        # (T,)
    alpha = torch.softmax(s, dim=0)  # (T,)
    o = alpha @ V                    # (d_v,)
    return o, alpha

q = torch.tensor([1., 1.])
K = torch.tensor([[1., -1.], [1., 1.], [0., 1.]])
V = torch.tensor([[0., 0.], [4., 0.], [0., 4.]])

o, alpha = attend(q, K, V)
assert torch.allclose(alpha, torch.tensor([0.0900, 0.6652, 0.2447]), atol=1e-4)
assert torch.allclose(o, torch.tensor([2.6610, 0.9789]), atol=1e-4)

K2 = K.clone()
K2[0] = torch.tensor([1., 1.])       # turn the first key toward q
o2, _ = attend(q, K2, V)
assert torch.allclose(o2, torch.tensor([1.6893, 0.6214]), atol=1e-4)
```

#### Why the output moves toward that token's value

Take logs: $\ln\alpha_i = s_i-\ln\sum_m e^{s_m}$. Differentiate with respect to one score $s_j$ using the chain rule:

$$
\frac{\partial \alpha_i}{\partial s_j}=\alpha_i(\delta_{ij}-\alpha_j)
$$

Here $\delta_{ij}$ is 1 when $i=j$ and 0 otherwise. Multiply by $v_i$ and sum over $i$:

$$
\frac{\partial o}{\partial s_j}=\alpha_j\,(v_j-o)
$$

Read it causally: raising token $j$'s score pushes $o$ along the arrow from $o$ to $v_j$. The push is small if $\alpha_j$ is near 0, or if $o$ is already near $v_j$.

Autograd agrees:

```python
s = (K @ q).requires_grad_()         # make the scores a leaf we can inspect
a = torch.softmax(s, dim=0)
out = a @ V
out[0].backward()                    # gradient of the first output coordinate
manual = a.detach() * (V[:, 0] - out[0].detach())
assert torch.allclose(s.grad, manual, atol=1e-6)
```

#### Boundary conditions

| Condition | What happens |
| --- | --- |
| One plain weighted average | $o$ cannot leave the triangle (in general, the region spanned by the value points). In every coordinate, $\min_i v_i \le o \le \max_i v_i$. |
| Layers applied after attention | They can map $o$ anywhere. The limit covers only the average itself. |
| Dropout applied to the weights in training | Surviving weights are rescaled and need not sum to 1, so the limit can break. |
| Very large score gaps | Softmax becomes nearly a hard lookup. |
| A longer key, same direction | If its score is positive, the score grows. Direction is not the only thing a dot product measures. |

#### Misconception 1: "Attention weights are fixed learned parameters"

> [!question] Predict  
> Training is finished and no parameter changes. The sentence `the river bank` becomes `the money bank`. Do the three weights stay the same?

> [!check]- Answer & Why  
> **Refute.** No. Suppose the new second token has key $(-1,1)$. Its score is $1(-1)+1(1)=0$, so the scores are $(0,0,1)$ and the weights are about $(0.212,\ 0.212,\ 0.576)$. Before, they were $(0.090,\ 0.665,\ 0.245)$.
>
> **Repair.** The learned parameters are $W_Q$, $W_K$ and $W_V$. The weights $\alpha$ are **intermediate results**, recomputed from the current input on every forward pass, like hidden activations in an MLP.

This check shows the same thing in code:

```python
import torch.nn as nn

torch.manual_seed(0)
W_q, W_k, W_v = (nn.Linear(4, 2, bias=False) for _ in range(3))

def run(x):                          # x: (T, 4) embeddings
    return attend(W_q(x[-1]), W_k(x), W_v(x))  # last token asks

x1 = torch.randn(3, 4)
x2 = x1.clone()
x2[1] = torch.randn(4)               # swap the middle token
_, a1 = run(x1)
_, a2 = run(x2)
assert not torch.allclose(a1, a2)    # same parameters, new weights
assert not a1.is_leaf                # computed, not a stored parameter
```

#### Misconception 2: "Attention weights faithfully explain the model's decision"

> [!question] Predict  
> In the worked example, a classifier after attention reads **only the second coordinate** of $o$. `river` has the largest weight (0.665). Did `river` supply most of the evidence?

> [!check]- Answer & Why  
> **Refute.** No. $v_{\text{river}}=(4,0)$ adds nothing to the second coordinate. All of the 0.98 comes from `bank`, whose weight is only 0.245. `river` still has an indirect effect, because its large share dilutes `bank`.
>
> **Repair.** A weight is a mixing share inside one operation. The effect on a decision also depends on the values and on everything computed afterwards. To test whether a token matters, change or remove it and measure how the output changes.

A second failure: different weights can give identical outputs. Let the values be $(2,2)$, $(4,0)$ and $(0,4)$. Weights $(1,0,0)$ and $(0,\,0.5,\,0.5)$ both average to $(2,2)$. (Softmax reaches these only approximately, since its weights are positive in exact arithmetic.) Two very different weight pictures then look the same to every later layer.

Researchers have debated how far attention can serve as explanation: see Jain and Wallace, "Attention is not Explanation" (2019), and Wiegreffe and Pinter, "Attention is not not Explanation" (2019). The answer depends on what "explanation" is required to mean.

---

### Contrasting Cases

All cases use the keys and values from the first table.

| Case | Query | Scores | Weights | Output | Behavior |
| --- | --- | --- | --- | --- | --- |
| Moderate match | $(1,1)$ | $(0,2,1)$ | $(0.090, 0.665, 0.245)$ | $(2.66, 0.98)$ | Soft blend |
| Strong match | $(10,10)$ | $(0,20,10)$ | $(\approx0, 0.99995, 0.00005)$ | $\approx(4,0)$ | Nearly hard lookup |
| No preference | $(0,0)$ | $(0,0,0)$ | $(⅓,⅓,⅓)$ | $(1.33, 1.33)$ | Plain mean |

**Non-examples** (similar look, different mechanism):

| Mechanism | Why it is not soft attention |
| --- | --- |
| `shelf["river"]` | Exact match, one value, fails if the key is missing |
| Always mix with stored weights $(0.1, 0.6, 0.3)$ | The weights ignore the input |
| Return the value with the highest score | No blend. A small score change either does nothing or causes a jump |

---

### Exit Check (Unassisted Production)

Close the material above. Answer on paper or in a blank file before opening any key.

> [!question] 1. Mechanism recall: build it  
> From a blank cell, write `attend(q, K, V)`. State the shape of every intermediate, and test it with two assertions you work out yourself. Then say which quantities in a real model are learned and which are recomputed.

> [!check]- Answer & Why
>
> 
>
```python
def attend(q, K, V):
    s = K @ q                        # (T,)
    alpha = torch.softmax(s, dim=0)  # (T,)
    return alpha @ V, alpha          # (d_v,), (T,)

K = torch.randn(5, 3)
V = torch.randn(5, 4)
o, a = attend(torch.zeros(3), K, V)
assert torch.allclose(a, torch.full((5,), 0.2))
assert torch.allclose(o, V.mean(dim=0))
```
>
> A zero query is a good test because every score is 0, so the answer must be the plain mean. Using $d_v \ne d_k$ catches code that confuses the two. $W_Q$, $W_K$, $W_V$ are learned. $q$, $K$, $V$, $s$, $\alpha$, $o$ are recomputed for each input.

> [!question] 2. Discrimination  
> Which are attention? Justify each.  
> (a) $\text{softmax}(Kq)\,V$  
> (b) `torch.tensor([0.2, 0.3, 0.5]) @ V`, used for every input  
> (c) `V[torch.argmax(K @ q)]`

> [!check]- Answer & Why  
> Only (a). Its weights come from comparing this query with these keys. (b) is a weighted average, but content never affects the weights. (c) uses content, but picks one value instead of blending, so tiny score changes usually have no effect on the output at all.

> [!question] 3. Novel transfer  
> $q=(1,2)$. Keys: $k_A=(2,0)$, $k_B=(0,1)$, $k_C=(-1,-1)$. Values: $v_A=(1,0)$, $v_B=(0,1)$, $v_C=(5,5)$.  
> (a) Compute $o$.  
> (b) $k_C$ moves to $(1,1)$. **Predict the direction** of the shift first, then compute.  
> (c) Can any query or keys make $o=(6,6)$ with these values?  
> Use $e^2\approx7.389$, $e^3\approx20.086$, $e^{-3}\approx0.050$.

> [!check]- Answer & Why  
> (a) The scores are $(2,2,-3)$ and the weights about $(0.498, 0.498, 0.003)$, so $o\approx(0.52, 0.52)$.
>
> (b) Prediction: toward $v_C=(5,5)$. The new scores are $(2,2,3)$ and the weights about $(0.212, 0.212, 0.576)$, so $o\approx(3.09, 3.09)$. The key kept its length and turned from opposing $q$ to agreeing with it.
>
> (c) No. Each coordinate of the average is at most the largest value coordinate, which is 5.

> [!question] 4. Spiral link: matrix shapes and softmax  
> (a) With $T=5$, $d_k=8$, $d_v=16$, give the shapes of $K$, $q$, $s$, $V$, $o$.  
> (b) You add 100 to all scores. What happens to the weights, and what must $\sum_j \partial o/\partial s_j$ equal?  
> (c) How does this use of softmax differ from its use in a classifier?

> [!check]- Answer & Why  
> (a) $K$: $(5,8)$. $q$: $(8,)$. $s=Kq$: $(5,)$. $V$: $(5,16)$. $o$: $(16,)$. The inner dimension 8 must match in $Kq$, and 5 must match in $\alpha V$.
>
> (b) Nothing changes: $e^{100}$ factors out of the numerator and denominator. So the sum of the derivatives is zero. Check: $\sum_j\alpha_j(v_j-o)=o-o=0$. The log-sum-exp shift from ch03.it02 uses the same fact to avoid overflow.
>
> (c) A classifier's softmax gives probabilities over **classes**, usually scored by cross-entropy against a label. Here it gives mixing shares over **tokens**. No label exists for the weights; they are trained only through gradients from the loss further downstream.

---

### Retention Anchors

**Primitives**

- **Query:** what the current token is looking for.
- **Key:** what each token is matched on.
- **Value:** what each token contributes.
- **Score:** $q\cdot k_i$. **Weight:** softmax of the scores. **Output:** weighted average of the values.

**Causal edges**

- Key aligns more with query (same length) → score rises → its weight rises and the others fall → output moves toward its **value**.
- $\partial o/\partial s_j=\alpha_j(v_j-o)$.
- Large score gaps → nearly hard lookup. Equal scores → plain mean.

**Boundary**

- One weighted average cannot leave the spread of its value vectors.

**Refuted**

- "The weights are learned parameters." The projections are learned; the weights are computed per input.
- "A large weight explains the decision." It is a mixing share; test influence by intervening.
