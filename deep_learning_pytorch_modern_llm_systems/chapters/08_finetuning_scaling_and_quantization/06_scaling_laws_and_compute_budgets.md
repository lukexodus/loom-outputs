## Scaling Laws and Compute Budgets

### Advance Organizer

In the last chapter you counted what it costs to **run** a model. Here you ask what it costs to **train** one, and how to spend that budget. The problem is that you can afford only one large training run, so you want to choose its size before you pay for it. The usual method is to train several small models cheaply, find the pattern in their losses, and project it forward.

```mermaid
flowchart LR
    A["Several cheap small runs"] --> B["Plot loss on log-log axes"]
    B --> C["Fit a straight line"]
    C --> D["Project to a larger size"]
    D --> E{"Is the projection justified?"}
    E -->|"Check range, floor, data, architecture"| F["Choose size and data for the big run"]
```

**Terms used in this unit**

| Term | Plain meaning |
| --- | --- |
| $N$ | Number of trainable parameters in the model |
| $D$ | Number of tokens processed during training |
| $L$ | Cross-entropy loss on held-out validation data (lower is better) |
| FLOP | One floating-point operation, such as one multiply or one add |
| Compute $C$ | Total FLOPs spent on a training run |
| Sweep | A set of runs where you deliberately vary one setting |
| Scaling law | A fitted formula that predicts $L$ from $N$, $D$, or $C$ |
| Extrapolation | Predicting outside the range you measured |

**Two refreshers.** Inference cost accounting (ch07.it05) counts work and memory from tensor shapes. Logarithms (ch00.it04) turn products into sums and exponents into multipliers, so $\log(aN^{-b}) = \log a - b\log N$.

> [!question] Entry Prediction  
> Write down an answer to each before reading on.
>
> 1. Two teams spend the **same** training compute. Team X trains a 320M-parameter model on 20M tokens. Team Y trains a 20M-parameter model on 320M tokens. Which gets lower validation loss?
> 2. Three small runs fall almost exactly on a straight line on log-log axes. How far would you trust that line at 256 times your largest run?

> [!check]- Answer & Why
>
> 1. Model size alone cannot tell you. In the worked budget below, Team Y wins clearly, because Team X's large model is starved of data.
> 2. Not far without more evidence. Two very different curves can pass close to the same three small points and then differ by more than a factor of two. You will build both.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete sweep

You train three models on the same data with the same recipe. Only the size changes. These are idealized numbers, chosen so you can work them by hand.

| Run | $N$ (millions) | Validation loss $L$ |
| --- | --- | --- |
| 1 | 1 | 4.0 |
| 2 | 16 | 2.0 |
| 3 | 256 | 1.0 |

Each time the model gets **16 times** bigger, the loss is **halved**. The pattern is about ratios, not differences, and logarithms turn ratios into differences.

#### Worked Example 1: Fit the line

**Step 1. Take $\log_2$ of both columns.** Why: equal multiplications become equal steps. Base 2 is chosen only because these numbers are powers of 2.

| $x = \log_2 N$ | $y = \log_2 L$ |
| --- | --- |
| 0 | 2 |
| 4 | 1 |
| 8 | 0 |

**Step 2. Find the slope.** Why: it says how fast loss falls as size grows.

$$
m = \frac{0 - 2}{8 - 0} = -\tfrac14
$$

**Step 3. Read the intercept.** At $x = 0$, $y = 2$. Why: this fixes the height of the line.

**Step 4. Undo the logarithm.** The line is $y = 2 - \tfrac14 x$. Raising 2 to both sides gives

$$
L = 4 \cdot N^{-1/4}
$$

**Step 5. Check a measured point.** $4 \cdot 16^{-1/4} = 4/2 = 2$. ✓

**Step 6. Project.** At $N = 4096$ (4.1 billion parameters), $L = 4/8 = 0.5$. This is a **prediction**, not a measurement.

#### Step 2: The abstract rule

A **power law** is a relationship of the form

$$
L = a N^{-b} \quad\Longleftrightarrow\quad \log L = \log a - b \log N
$$

On **log-log axes** (both axes logarithmic) it is a straight line with slope $-b$. Multiplying $N$ by $k$ multiplies $L$ by $k^{-b}$. With $b = 0.25$, every halving of loss costs 16 times more parameters, which is a steep case of diminishing returns.

> [!question] Faded Example 1  
> Runs at $N = 1, 8, 64$ (millions) give $L = 6, 3, 1.5$.
>
> - $\log_2 N$ is $0, 3, 6$.
> - The slope on log-log axes is **___**.
> - The formula is $L = $ **___**.
> - The predicted loss at $N = 512$ is **___**.

> [!check]- Answer & Why
>
> - Each step of 3 in $x$ lowers $y = \log_2 L$ by exactly 1, so the slope is $-1/3$.
> - $L = 6N^{-1/3}$, because $L = 6$ at $N = 1$.
> - $6 \cdot 512^{-1/3} = 6/8 = 0.75$.
>
> The slope is the exponent. The intercept, after undoing the log, is the front constant.

#### Step 3: Compute links size to data

Why can't you make both $N$ and $D$ large? Count the FLOPs for one token in a dense layer:

- **Forward:** each weight does one multiply and one add, about $2N$ FLOPs.
- **Backward:** there are two matrix products of the same size, one for the weight gradient and one for the input gradient, about $4N$ FLOPs.

Over $D$ tokens this gives the standard estimate

$$
C \approx 6ND
$$

It is an approximation. It ignores activations, normalization, and the part of attention that grows with sequence length.

#### Worked Example 2: Spend one budget four ways

Take $C = 3.84\times10^{16}$ FLOPs. Then $N \cdot D = C/6 = 6.4\times10^{15}$. At an assumed sustained rate of $10^{14}$ FLOPs per second, that is about 6.4 minutes.

Now you need a loss formula that depends on both. For this **toy world**, with $N$ and $D$ in millions:

$$
L(N, D) = \underbrace{1}_{\text{floor}} + \underbrace{\frac{4}{\sqrt N}}_{\text{model too small}} + \underbrace{\frac{16}{\sqrt D}}_{\text{too little data}}
$$

With $N$ and $D$ in millions, the budget says $N \cdot D = 6400$.

| $N$ (M) | $D$ (M) | Model term | Data term | $L$ |
| --- | --- | --- | --- | --- |
| 5 | 1280 | 1.79 | 0.45 | 3.24 |
| **20** | **320** | **0.89** | **0.89** | **2.79** |
| 80 | 80 | 0.45 | 1.79 | 3.24 |
| 320 | 20 | 0.22 | 3.58 | 4.80 |

The largest model is the **worst** of the four. This is the **model size versus data trade-off**.

```mermaid
flowchart TD
    C["Compute C is fixed"] --> N["Raise model size N"]
    N --> M["Model-size penalty falls"]
    N --> D["Affordable tokens D = C / 6N fall"]
    D --> P["Data penalty rises"]
    M --> T["Total loss is lowest where the two effects balance"]
    P --> T
```

**Finding the balance exactly.** Let $K = ND = C/6$ and substitute $D = K/N$:

$$
L(N) = 1 + A N^{-1/2} + \frac{B}{\sqrt K} N^{1/2}
$$

Set the derivative to zero:

$$
-\frac{A}{2}N^{-3/2} + \frac{B}{2\sqrt K}N^{-1/2} = 0 \;\Rightarrow\; N^* = \frac{A\sqrt K}{B}, \quad D^* = \frac{B\sqrt K}{A}
$$

With $A = 4$, $B = 16$, $K = 6400$: $N^* = 20$ and $D^* = 320$, matching the table. In this world, 4 times more compute should **double both** size and data.

The general form is $L = E + A/N^{\alpha} + B/D^{\beta}$, where $E$ is the floor. The constants must be measured. The neat square-root answer comes from choosing $\alpha = \beta = \tfrac12$.

> [!question] Faded Example 2: two real runs  
> DeepMind reported these two models (Hoffmann et al., 2022):
>
> - **Gopher:** 280 billion parameters, 300 billion tokens.
> - **Chinchilla:** 70 billion parameters, 1.4 trillion tokens.
>
> Compute $C \approx 6ND$ and tokens per parameter for each. What do you notice?

> [!check]- Answer & Why
>
> - Gopher: $6 \times 280\times10^9 \times 300\times10^9 \approx 5.0\times10^{23}$ FLOPs, about 1 token per parameter.
> - Chinchilla: $6 \times 70\times10^9 \times 1.4\times10^{12} \approx 5.9\times10^{23}$ FLOPs, 20 tokens per parameter.
>
> The budgets are similar, yet the model four times smaller performed better across the paper's broad evaluations. Gopher was large for the amount of data it saw.

### First-Principles Mechanism & Misconceptions

#### Why is there a fit, and why is there a floor?

The power-law shape is an **empirical regularity**: people observed it across many runs. Nothing you have derived guarantees it will continue.

A floor has a clearer cause. After "I flipped a fair coin and got", the next word is heads or tails with probability 0.5 each. Even a perfect model pays $-\ln 0.5 \approx 0.69$ on that token. More parameters cannot remove uncertainty that is in the data itself.

#### Two worlds that look alike when small

| $N$ (M) | World A: $4N^{-1/4}$ (no floor) | World B: has a floor at 1.0 |
| --- | --- | --- |
| 1 | 4.00 | 4.00 |
| 4 | 2.83 | 2.73 |
| 16 | 2.00 | 2.00 |
| 256 | 1.00 | 1.33 |
| 4096 | 0.50 | 1.11 |

World B is $L = 1 + 3N^{-c}$ with $c = \log 3 / \log 16 \approx 0.396$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" aria-label="Log-log plot of two loss curves that agree on small runs and diverge on large ones (svg_diagram)">  
<title>Small runs agree, large runs diverge (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="370" fill="`#ffffff`" />  
<rect x="70" y="40" width="173" height="270" fill="`#eef2f7`" />  
<text x="156" y="300" font-size="12" text-anchor="middle" fill="`#334155`">measured range</text>  
<line x1="70" y1="310" x2="590" y2="310" stroke="`#111827`" />  
<line x1="70" y1="40" x2="70" y2="310" stroke="`#111827`" />  
<line x1="70" y1="220" x2="590" y2="220" stroke="`#6b7280`" stroke-dasharray="3 4" />  
<text x="585" y="235" font-size="12" text-anchor="end" fill="`#4b5563`">World B floor, L = 1</text>  
<polyline points="70,40 156.7,85 243.3,130 416.7,220 590,310" fill="none" stroke="`#1d4ed8`" stroke-width="2.5" stroke-dasharray="8 5" />  
<polyline points="70,40 156.7,89.5 243.3,130 330,160.8 416.7,182.6 503.3,197.1 590,206.3" fill="none" stroke="`#c2410c`" stroke-width="2.5" />  
<g font-size="12" fill="`#111827`" text-anchor="end">  
<text x="62" y="44">4</text><text x="62" y="134">2</text><text x="62" y="224">1</text><text x="62" y="314">0.5</text>  
</g>  
<g font-size="12" fill="`#111827`" text-anchor="middle">  
<text x="70" y="328">1</text><text x="156.7" y="328">4</text><text x="243.3" y="328">16</text><text x="330" y="328">64</text><text x="416.7" y="328">256</text><text x="503.3" y="328">1024</text><text x="590" y="328">4096</text>  
<text x="330" y="352">Parameters N in millions (log scale)</text>  
</g>  
<text x="20" y="175" font-size="12" text-anchor="middle" fill="`#111827`" transform="rotate(-90 20 175)">Loss L (log scale)</text>  
<text x="430" y="70" font-size="13" fill="`#1d4ed8`">- - World A: pure power law</text>  
<text x="430" y="90" font-size="13" fill="`#c2410c`">— World B: floor</text>  
</svg>

#### Run it yourself

The fit below picks the line with the smallest sum of squared vertical gaps on log-log axes. It is a two-parameter model with a squared-error loss, and for a straight line the best values have a direct formula.

```python
import torch

def fit_power_law(N, L):
    """N, L: shape (runs,). Returns a, b for L = a * N**(-b)."""
    x, y = torch.log(N), torch.log(L)        # (runs,), (runs,)
    dx, dy = x - x.mean(), y - y.mean()
    slope = (dx * dy).sum() / (dx * dx).sum()
    intercept = y.mean() - slope * x.mean()
    return torch.exp(intercept).item(), -slope.item()

# Small runs taken from World B
N = torch.tensor([1., 4., 16.], dtype=torch.float64)
L = torch.tensor([4.00, 2.73, 2.00], dtype=torch.float64)
a, b = fit_power_law(N, L)

worst_gap = (a * N ** (-b) / L - 1).abs().max().item()
pred = a * 4096 ** (-b)
print(f"a={a:.3f} b={b:.3f} worst gap={worst_gap:.1%} pred@4096={pred:.3f}")

assert abs(b - 0.25) < 1e-6
assert worst_gap < 0.025          # looks like an excellent fit
assert 1.111 / pred > 2.2         # yet the truth is over 2.2x higher
```

The line misses each small run by less than 2.5%. At 4096M the true World B loss is about **2.25 times** the prediction. A good fit inside the measured range says little about behavior far outside it.

> [!question] Misconception 1: Predict  
> A colleague says: "We have a fixed budget, so train the biggest model we can fit in memory. Bigger is always better." Which row of Worked Example 2 tests this, and what causal step is missing?

> [!check]- Answer & Why  
> **Refute:** the 320M row has the highest loss (4.80), while 20M reaches 2.79.
>
> **Repair:** at fixed $C$, raising $N$ forces $D = C/6N$ down. "Bigger is better" is usually measured with data held fixed or growing, which also means spending more compute. The right claim is that each budget has a balance point between size and data.
>
> That point minimizes loss per **training** FLOP only. A smaller model trained longer than that balance point can be the better choice if it will serve many requests, since it is cheaper at inference.

> [!question] Misconception 2: Predict  
> "Scaling laws are laws. Once fitted, the formula holds at any size." Kaplan et al. (2020) concluded that model size should grow much faster than data. Hoffmann et al. (2022) concluded they should grow about equally. How can two careful studies disagree?

> [!check]- Answer & Why  
> **Refute:** a physical constant should not change with your learning-rate schedule. These fitted conclusions did. Hoffmann et al. argued that a major cause was that the earlier study did not adapt the schedule to the length of each training run, which made longer runs look worse than they could be. The model sizes studied also differed.
>
> **Repair:** a scaling fit summarizes **particular runs** under a particular recipe. A 2024 replication attempt (Besiroglu et al.) also reported problems with the constants in one of the 2022 paper's fitting methods. Treat published constants as estimates to check, not values to copy.

#### Extrapolation limits (boundary conditions)

| What changes | Why the fit can break |
| --- | --- |
| Loss approaches a floor | The curve flattens and leaves the line |
| Data source or mix | Predictability of the text changes, so the floor and constants change |
| Tokenizer | Loss is per token, and the tokens themselves are now different |
| Architecture | The measured constants belonged to the old design |
| Training recipe or tuning quality | Undertrained runs distort the slope |
| Data repeated over more epochs | A repeated token may teach less than a new one |
| Target far beyond the sweep | Small curvature, invisible nearby, grows large |

### Contrasting Cases

All cases use runs at 1, 4 and 16M.

| Case | What is done | Verdict |
| --- | --- | --- |
| **Interpolation** (predicting inside the range) | Predict at 8M: A gives 2.38, B gives 2.32 | Reasonably safe here, the two differ by under 3% |
| **Short extrapolation** | Predict at 64M: A gives 1.41, B gives 1.58 | Risky, state it as a hypothesis and test it |
| **Long extrapolation** | Predict at 4096M: A gives 0.50, B gives 1.11 | Unjustified from these runs alone |
| **Non-example** | Fit one line through runs that used different datasets | Not a size scaling law, since size and data changed together |

**How to look for bending.** Compute the slope between each neighboring pair:

- World A: $-0.25$, then $-0.25$.
- World B: $-0.275$, then $-0.225$. The slope is getting shallower, which hints at a floor.

This difference is small. A 3% wobble from seed-to-seed variation at the middle point could hide it or fake it.

**A more trustworthy sweep:**

1. Change only the variable under study, and keep a run configuration record for each run.
2. Run several seeds per size.
3. Use at least four sizes spanning a wide range.
4. Leave the largest run **out** of the fit, then see whether the line predicts it.

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Why is a power law a straight line on log-log axes? Why can a bigger model give higher loss at the same compute?

> [!check]- Answer & Why  
> Taking logs of $L = aN^{-b}$ gives $\log L = \log a - b\log N$, which has the form $y = c + mx$. At fixed compute, $D \approx C/6N$, so a bigger model sees fewer tokens. If the data penalty rises more than the model penalty falls, total loss goes up.

> [!question] 2. Discrimination  
> At $N = 1, 4, 16$, sweep P gives $L = 8, 4, 2$ and sweep Q gives $L = 5, 3, 2.2$. Which one bends? Does that prove a floor?

> [!check]- Answer & Why  
> P has local slopes $-0.5$ and $-0.5$, so it is straight. Q has about $-0.37$ and $-0.22$, so it bends.
>
> It does **not** prove a floor. A floor of about 1.67 fits Q exactly, but a three-constant formula fitted to three points has no points left over to test it. You need more sizes and repeated seeds.

> [!question] 3. Production: code  
> Write `local_slopes(N, L)` for 1-D tensors sorted by $N$. It should return the log-log slope between each neighboring pair. Add an assert using an exact power law.

> [!check]- Answer & Why
>
> 
>
```python
import torch

def local_slopes(N, L):
    x, y = torch.log(N), torch.log(L)
    return (y[1:] - y[:-1]) / (x[1:] - x[:-1])   # (runs - 1,)

N = torch.tensor([1., 4., 16., 64.], dtype=torch.float64)
s = local_slopes(N, 3 * N ** -0.5)
assert s.shape == (3,)
assert torch.allclose(s, torch.full_like(s, -0.5))
```
>
> Slicing with `[1:]` and `[:-1]` lines up each run with its neighbor. An exact power law must give the same slope everywhere, so it is a clean test.

> [!question] 4. Novel transfer: budget  
> In a new toy world, $L = 1 + 8/\sqrt N + 32/\sqrt D$ with $N, D$ in millions. You have $C = 2.4576\times10^{16}$ FLOPs. Find the best $N$, $D$ and $L$. Then give the best $N$ and $D$ for 4 times the compute.

> [!check]- Answer & Why  
> $ND = C/6 = 4.096\times10^{15}$, which is 4096 in million-by-million units, so $\sqrt K = 64$.
>
> $N^* = 8 \cdot 64/32 = 16$M and $D^* = 4096/16 = 256$M. The loss is $1 + 8/4 + 32/16 = 5$.
>
> With 4 times the compute, $\sqrt K$ doubles, so $N^* = 32$M and $D^* = 512$M. Both double because the two exponents in this world are equal. With unequal exponents the split would differ.

> [!question] 5. Novel transfer: judgment  
> Your line was fitted on 1–16M models trained on English news. Your manager wants to use it to promise the loss of a 4B model trained on mixed source code, with a new tokenizer. What do you say?

> [!check]- Answer & Why  
> The fit does not support that promise. The target is 250 times beyond the largest run, and both the data and the tokenizer changed, which changes what is being predicted and measured in the loss. Propose a new sweep on code with the new tokenizer, check for bending, and test the line on a held-out larger run before committing the budget.

> [!question] 6. Spiral link  
> You ran one seed per size, and a 3% gap decides whether your curve bends (ch04.it05). Also, how is leaving out the largest run related to the learning problem of generalization (ch00.it13)?

> [!check]- Answer & Why  
> Repeat each size with several seeds, keeping the configuration otherwise identical, and report the spread. Without that, you cannot separate curvature from run-to-run variation.
>
> The scaling formula is itself a fitted model. Its error on the points used to fit it says little about new inputs. The held-out largest run is its test point, and it is a demanding one because it lies outside the fitted range.

### Retention Anchors

**Primitives**

- Power law: $L = aN^{-b}$, a line of slope $-b$ on log-log axes.
- Training compute: $C \approx 6ND$.
- Two-penalty form: $L = E + A/N^{\alpha} + B/D^{\beta}$.

**Causal edges**

- Fixed $C$ and larger $N$ → fewer tokens $D$ → larger data penalty.
- Irreducible uncertainty in text → loss floor → the log-log curve bends.
- Changed data, tokenizer, architecture or recipe → old constants may not apply.
- Longer extrapolation → less support from the measurements.

**Refuted**

- ✗ "At fixed compute, biggest is best." Size and data must be balanced.
- ✗ "A scaling fit is a law of nature." It summarizes particular runs and must be tested.
