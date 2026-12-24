## Training Across Multiple Devices

> **Refresher (ch08.it04):** Mixed precision runs suitable operations in 16-bit floats, and gradient accumulation adds up gradients from several small batches before one optimizer step.

### Advance Organizer

You have made training cheaper with low-rank updates, mixed precision and accumulation. Two problems can remain: a step takes **too long**, or the training job **does not fit** in one device's memory. This unit adds more devices.

Some terms first:

- **GPU:** a processor with its own memory, built to do many matrix operations at once.
- **Worker:** one running copy of your program that controls one device.
- **Worker ID:** the number 0, 1, 2 and so on. PyTorch calls it `rank`, which has nothing to do with the rank of a tensor.
- **$K$:** the number of workers.

| Method | What gets split | Main reason to use it |
| --- | --- | --- |
| Data parallelism | The training examples | Speed |
| Tensor parallelism | The arithmetic inside one layer | A layer is too large or slow |
| Pipeline parallelism | The sequence of layers | The model is too large |
| Sharded training state | The stored weights and optimizer numbers | Memory |

> [!question] Entry Prediction  
> One GPU takes 400 ms per training step. You add a second identical GPU and give each one half of every batch. Write down answers to both:
>
> 1. Is the new step time exactly 200 ms, more, or less?
> 2. Does each GPU now hold half of the model?

> [!check]- Answer & Why
>
> 1. **Usually more than 200 ms.** The arithmetic may be halved, but the two workers must now exchange gradients, and that takes time.
> 2. **No.** In plain data parallelism each GPU holds the whole model. Only the examples are divided.

### Intuition to Formalism

#### A. Data parallelism: a concrete trace

The model is $\hat y = wx$ with $w = 1$. Each example has loss $\tfrac12(\hat y - y)^2$, and the batch loss is the **mean**. The gradient from one example is $g_i = (wx_i - y_i)\,x_i$.

| Example $i$ | $x_i$ | $y_i$ | $g_i$ | Goes to |
| --- | --- | --- | --- | --- |
| 1 | 1 | 2 | −1 | worker 0 |
| 2 | 2 | 1 | 2 | worker 0 |
| 3 | 3 | 5 | −6 | worker 1 |
| 4 | 4 | 2 | 8 | worker 1 |

1. **One worker, all four examples:** $(-1+2-6+8)/4 = 0.75$. This is the reference answer.
2. **Worker 0 alone:** $(-1+2)/2 = 0.5$.
3. **Worker 1 alone:** $(-6+8)/2 = 1.0$.
4. **Combine:** $(0.5+1.0)/2 = 0.75$. It matches the reference.
5. **Both workers update:** with learning rate 0.1, $w = 1 - 0.1 \times 0.75 = 0.925$.

Step 4 needs communication. An **all-reduce** is an operation where every worker contributes a tensor, the tensors are combined element by element (here by summing), and **every** worker receives the result. To get an average, divide that sum by $K$.

**Data parallelism** means each worker has a full copy of the model (a **replica**), processes different examples, and all-reduces the gradients before the optimizer step.

```mermaid
flowchart TB
    B["Global batch: 4 examples"] --> D0["Worker 0: examples 1, 2"]
    B --> D1["Worker 1: examples 3, 4"]
    D0 --> G0["Full model, w = 1<br/>local gradient 0.5"]
    D1 --> G1["Full model, w = 1<br/>local gradient 1.0"]
    G0 --> R["All-reduce: sum 1.5, divide by 2 = 0.75"]
    G1 --> R
    R --> U0["Worker 0 steps: w = 0.925"]
    R --> U1["Worker 1 steps: w = 0.925"]
```

#### The invariant rule

With $K$ workers, each holding a set $\mathcal{S}_k$ of $n$ examples:

$$
\frac{1}{Kn}\sum_{k=1}^{K}\sum_{i\in\mathcal{S}_k} g_i \;=\; \frac{1}{K}\sum_{k=1}^{K}\underbrace{\Big(\frac1n\sum_{i\in\mathcal{S}_k} g_i\Big)}_{\text{worker }k\text{'s mean gradient}}
$$

This is only regrouping a sum and moving $\tfrac1n$ inside. It gives the full-batch gradient when:

1. Every worker starts the step with the **same weights**.
2. Each local loss is a **mean**.
3. Every worker has the **same number of scored items**.
4. Each example's gradient **does not depend on the other examples** in its batch.

> [!question] Faded Example 1  
> Now $w = 2$ and the learning rate is 0.2. Worker 0 has $(x,y) = (1,1), (1,4)$. Worker 1 has $(2,3), (3,8)$. Find both local gradients, the combined gradient and the new $w$.

> [!check]- Answer & Why
>
> - Per-example gradients: $1, -2$ on worker 0 and $2, -6$ on worker 1.
> - Local means: $-0.5$ and $-2$.
> - Combined: $(-0.5 + -2)/2 = -1.25$, the same as $(1-2+2-6)/4$.
> - New weight: $2 - 0.2(-1.25) = 2.25$.
>
> Equal shard sizes let the plain average give every example the same weight, $\tfrac14$.

#### Run it: two simulated workers on one machine

A **shard** is one piece of something that has been split. Here the batch is split into shards. This simulation runs the workers one after another, so it tests the arithmetic and not the speed. I ran it with PyTorch 2.16.

```python
import copy
import torch
from torch import nn

torch.manual_seed(0)
model = nn.Sequential(nn.Linear(3, 5), nn.Tanh(), nn.Linear(5, 1)).double()
x = torch.randn(8, 3, dtype=torch.float64)   # (batch=8, features=3)
y = torch.randn(8, 1, dtype=torch.float64)   # (batch=8, outputs=1)
loss_fn = nn.MSELoss()                       # mean over the examples it is given

def grads(m, xb, yb):
    m.zero_grad()
    loss_fn(m(xb), yb).backward()
    return [p.grad.clone() for p in m.parameters()]

def gap(a, b):                               # largest absolute disagreement
    return max((u - v).abs().max().item() for u, v in zip(a, b))

full = grads(model, x, y)                    # reference: all 8 examples

def simulate(sizes):
    workers = [copy.deepcopy(model) for _ in sizes]          # full model each
    local = [grads(w, xs, ys) for w, xs, ys in
             zip(workers, x.split(sizes), y.split(sizes))]   # different data
    plain = [sum(g) / len(sizes) for g in zip(*local)]
    weighted = [sum(n * gi for n, gi in zip(sizes, g)) / sum(sizes)
                for g in zip(*local)]
    return workers, plain, weighted

workers, plain, weighted = simulate([4, 4])
assert gap(plain, full) < 1e-12
print("equal shards,   plain average matches:", gap(plain, full) < 1e-12)

# same reduced gradient -> same step -> replicas stay identical
for w in workers:
    for p, g in zip(w.parameters(), plain):
        p.grad = g.clone()
    torch.optim.SGD(w.parameters(), lr=0.1).step()
assert gap(list(workers[0].parameters()), list(workers[1].parameters())) == 0.0
print("replicas identical after step: True")

_, plain, weighted = simulate([2, 6])
assert gap(plain, full) > 1e-6
assert gap(weighted, full) < 1e-12
print("unequal shards, plain average matches:", gap(plain, full) < 1e-12)
print("unequal shards, weighted average matches:", gap(weighted, full) < 1e-12)
```

```text
equal shards,   plain average matches: True
replicas identical after step: True
unequal shards, plain average matches: False
unequal shards, weighted average matches: True
```

#### Run it: a real all-reduce between two processes

A **process** is a running program with its own private memory. The script below starts two of them on one machine. `gloo` is a PyTorch communication library that works on ordinary processors, so no GPU is needed. Save it as a `.py` file and run it as a script.

```python
import torch
import torch.distributed as dist
import torch.multiprocessing as mp

def worker(worker_id, world_size):           # world_size means K
    dist.init_process_group("gloo", init_method="tcp://127.0.0.1:29533",
                            rank=worker_id, world_size=world_size)
    w = torch.tensor(1.0, requires_grad=True)
    x = torch.tensor([[1., 2.], [3., 4.]])[worker_id]   # this worker's shard
    y = torch.tensor([[2., 1.], [5., 2.]])[worker_id]
    (0.5 * (w * x - y) ** 2).mean().backward()
    local = w.grad.item()
    dist.all_reduce(w.grad, op=dist.ReduceOp.SUM)
    w.grad /= world_size
    print(f"worker {worker_id}: local={local} reduced={w.grad.item()}", flush=True)
    dist.destroy_process_group()

if __name__ == "__main__":
    mp.spawn(worker, args=(2,), nprocs=2)    # spawn passes worker_id first
```

```text
worker 0: local=0.5 reduced=0.75
worker 1: local=1.0 reduced=0.75
```

These are the numbers from the hand trace. The two lines may print in either order, and network warnings may also appear.

In real projects, PyTorch's `DistributedDataParallel` (DDP) wraps your model. It copies worker 0's starting state to all workers and averages gradients during `backward()`. You must still give each worker a different part of the data, usually with `DistributedSampler`.

#### B. Splitting the model: tensor parallelism

**Tensor parallelism** splits the arithmetic of **one layer** across workers. Take

$$
W=\begin{bmatrix}1&2\\3&4\end{bmatrix},\quad x=\begin{bmatrix}1\\1\end{bmatrix},\quad Wx=\begin{bmatrix}3\\7\end{bmatrix}
$$

| Split | Worker 0 computes | Worker 1 computes | Combine by |
| --- | --- | --- | --- |
| By rows of $W$ (output entries) | $[1,2]\cdot x = 3$ | $[3,4]\cdot x = 7$ | **Concatenate** (place side by side): $[3,7]$ |
| By columns of $W$ (input entries) | column $[1,3] \times 1 = [1,3]$ | column $[2,4] \times 1 = [2,4]$ | **All-reduce with sum**: $[3,7]$ |

The rule is that the combining step must undo the split. Separate output entries are concatenated. Partial sums are **added**, not averaged.

Multi-head attention has a natural split: give different heads to different workers, then bring their outputs together for the output projection.

> [!question] Faded Example 2  
> $W=\begin{bmatrix}2&0\quad 1&3\end{bmatrix}$ and $x = [4, 5]$, used as a column. Split by **columns**. What does each worker hold after computing, and what is the final output?

> [!check]- Answer & Why  
> Worker 0: $[2,1]\times 4 = [8,4]$. Worker 1: $[0,3]\times 5 = [0,15]$. Sum: $[8,19]$.
>
> Each worker has only some terms of every dot product, so neither has a correct output entry until the sum.

#### C. Splitting the model: pipeline parallelism

**Pipeline parallelism** gives different **layers** to different workers. Each group of layers is a **stage**. Outputs travel forward to the next stage, and gradients travel backward.

The batch is cut into **micro-batches** (small pieces of one batch) so stages can work at the same time. With 2 stages, 4 micro-batches and 1 time unit per stage, forward pass only:

| Time unit | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Stage 0 (worker 0) | m1 | m2 | m3 | m4 | idle |
| Stage 1 (worker 1) | idle | m1 | m2 | m3 | m4 |

One worker doing everything needs 8 units. The pipeline needs 5, so the speedup is $8/5 = 1.6$, not 2. The idle slots are called the **bubble**.

For $P$ equal stages and $J$ micro-batches, ignoring transfer time:

$$
\text{speedup}=\frac{PJ}{P+J-1}
$$

If one stage is slower than the rest, it sets the pace for the whole pipeline.

> [!question] Faded Example 3  
> There are 4 equal stages and 5 micro-batches. How long does one worker take, how long does the pipeline take, and what is the speedup?

> [!check]- Answer & Why  
> One worker: $4 \times 5 = 20$ units. Pipeline: $4+5-1 = 8$ units. Speedup: $2.5$.
>
> The first micro-batch needs 4 units to get through, then one more finishes each unit. More micro-batches make the start-up idle time a smaller share.

#### D. Sharded training state

**Training state** is everything needed to continue training. Its large parts are weights, gradients and optimizer numbers. **Sharded training state** means each worker stores only a slice of these.

Consider 100 million float32 parameters (4 bytes each) and an AdamW-style optimizer that keeps 2 extra numbers per parameter. Here 1 MB is 1 million bytes.

| Stored per worker | Full replica on each | Sharded over 4 workers |
| --- | --- | --- |
| Weights | 400 MB | 100 MB |
| Gradients | 400 MB | 100 MB |
| Optimizer numbers | 800 MB | 200 MB |
| **Total at rest** | **1600 MB** | **400 MB** |

PyTorch's **Fully Sharded Data Parallel** (FSDP) does this while each worker still processes different examples. Before a layer runs, the workers gather its full weights from one another, use them, and can then free them. So peak memory is higher than 400 MB: activations and the gathered layer also need room. The saving in storage is paid for with extra communication.

> [!question] Faded Example 4  
> A model has 500 million float32 parameters and the same kind of optimizer. It is sharded over 8 workers. How much weight, gradient and optimizer data does each store at rest?

> [!check]- Answer & Why  
> Weights 2 GB, gradients 2 GB and optimizer numbers 4 GB make 8 GB. Divided by 8, that is **1 GB per worker**. This excludes activations and temporarily gathered layers.

#### Saving and resuming sharded state

In this toy, two workers each own 3 parameters **and the matching momentum values**. I ran this too.

```python
import torch

def step(p, v, g, lr=0.1, beta=0.9):        # SGD with momentum
    v = beta * v + g
    return p - lr * v, v

torch.manual_seed(0)
p0 = torch.randn(6, dtype=torch.float64)
g1, g2 = torch.randn(2, 6, dtype=torch.float64)

# reference: nothing sharded, two steps
p, v = step(p0, torch.zeros_like(p0), g1)
ref, _ = step(p, v, g2)

# step 1 sharded, then each worker saves its own file
for k, (ps, gs) in enumerate(zip(p0.chunk(2), g1.chunk(2))):
    ps, vs = step(ps, torch.zeros_like(ps), gs)
    torch.save({"param": ps, "momentum": vs}, f"shard_{k}.pt")

def resume(keep_momentum):
    out = []
    for k, gs in enumerate(g2.chunk(2)):
        s = torch.load(f"shard_{k}.pt")
        vs = s["momentum"] if keep_momentum else torch.zeros_like(s["momentum"])
        out.append(step(s["param"], vs, gs)[0])
    return torch.cat(out)

assert torch.equal(resume(True), ref)
assert not torch.allclose(resume(False), ref)
print("full shard restore matches:", torch.equal(resume(True), ref))
print("momentum dropped matches:", torch.allclose(resume(False), ref))
```

```text
full shard restore matches: True
momentum dropped matches: False
```

A real sharded checkpoint needs **every piece**, plus an index saying which piece holds what. It also needs the step number, schedule position, random-number states, data position and run configuration. PyTorch's Distributed Checkpoint tool can reload onto a different number of workers by re-splitting the pieces.

### First-Principles Mechanism & Misconceptions

#### Why data parallelism works

The derivative of a sum is the sum of the derivatives. So each worker can differentiate its own part of the loss, and the parts can be added afterwards.

Replicas stay in step for a chain of reasons: **same weights and optimizer state → same reduced gradient → same update → same new weights**. If any link differs, the replicas drift apart.

#### Unequal shards

Split the first four examples 1 and 3 instead:

- Worker 0 has a mean of $-1$.
- Worker 1 has a mean of $(2-6+8)/3 = 4/3$.
- The plain average is $1/6$, which is **wrong**.
- The weighted average $(1(-1) + 3(4/3))/4 = 0.75$ is **right**.

In general, use $\sum_k n_k \bar g_k / \sum_k n_k$, where $n_k$ is the count on worker $k$ and $\bar g_k$ is its mean gradient.

This matters for language models. With ignored label positions, equal numbers of sequences can contain very different numbers of **scored tokens**. DDP's equal-weight average does not correct for that. One fix is to all-reduce the scored-token count first, then use:

`loss = local_loss_sum * K / total_scored_count`

The factor $K$ cancels DDP's later division by $K$.

#### Where the time goes

A common all-reduce method arranges workers in a ring. Trace two workers holding $[4,8]$ and $[2,6]$:

| Stage | Worker 0 has | Worker 1 has |
| --- | --- | --- |
| Start | $[4,8]$ | $[2,6]$ |
| Each owner sums one position | position 0: $4+2=6$ | position 1: $8+6=14$ |
| Share the finished sums | $[6,14]$ | $[6,14]$ |

Each worker sent 2 numbers in total. Divide by 2 to get the average $[3,7]$.

For a gradient of $G$ bytes, each worker sends about $2\frac{K-1}{K}G$ bytes. **Bandwidth** $B$ is the number of bytes a connection moves per second. A simple model of step time, with compute time $C$ on one worker, is

$$
T(K)=\frac{C}{K}+2\,\frac{K-1}{K}\,\frac{G}{B},\qquad \text{speedup}=\frac{C}{T(K)}
$$

Take $C = 400$ ms, $G = 0.4$ GB and a fast connection with $B = 10$ GB/s:

| $K$ | Compute (ms) | Communication (ms) | Total (ms) | Speedup |
| --- | --- | --- | --- | --- |
| 1 | 400 | 0 | 400 | 1.00 |
| 2 | 200 | 40 | 240 | 1.67 |
| 4 | 100 | 60 | 160 | 2.50 |
| 8 | 50 | 70 | 120 | 3.33 |
| 16 | 25 | 75 | 100 | 4.00 |

Compute time shrinks toward zero, but communication approaches 80 ms. In this model the speedup can never exceed $400/80 = 5$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" width="100%" role="img">  
 <title>Speedup versus number of workers (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1" fill="none">  
 <path d="M60 25 V270 H520" />  
 <path d="M60 70 H520" stroke-dasharray="3 5" opacity="0.6" />  
 <path d="M60 230 H520" stroke-dasharray="2 6" opacity="0.4" />  
 </g>  
 <g fill="currentColor" font-size="12" font-family="sans-serif">  
 <text x="60" y="15">Speedup (svg_diagram)</text>  
 <text x="45" y="274">0</text><text x="45" y="234">1</text><text x="45" y="154">3</text><text x="45" y="74">5</text>  
 <text x="76" y="288">1</text><text x="176" y="288">2</text><text x="276" y="288">4</text><text x="376" y="288">8</text><text x="473" y="288">16</text>  
 <text x="250" y="308">Workers K</text>  
 <text x="375" y="63">ceiling 5×, fast link</text>  
 <text x="290" y="105">ideal (speedup = K)</text>  
 <text x="400" y="135">fast link</text>  
 <text x="385" y="222">1× = one worker</text>  
 <text x="400" y="265">slow link</text>  
 </g>  
 <polyline points="80,230 180,190 280,110" fill="none" stroke="`#888888`" stroke-width="2" stroke-dasharray="7 4" />  
 <polyline points="80,230 180,203 280,170 380,137 480,110" fill="none" stroke="`#2f7de1`" stroke-width="3" />  
 <polyline points="80,230 180,243 280,247 380,249 480,249" fill="none" stroke="`#e0662b`" stroke-width="3" />  
</svg>

The "slow link" line uses $B = 1$ GB/s. Two workers then take $200 + 400 = 600$ ms, which is **slower than one worker**.

**Boundaries of this model:**

- It assumes compute divides evenly.
- It ignores delays from waiting for the slowest worker.
- It adds communication after compute. DDP can overlap the two, so measured time may be lower than this simple sum.
- It keeps the total batch fixed. If each worker instead keeps the same batch size, you process more examples per second, but the larger global batch changes training. Faster throughput does not guarantee reaching a target loss sooner, and the learning rate may need retuning.

#### Misconception 1: "Doubling GPUs always doubles training speed"

> [!question] Predict  
> $C = 600$ ms, $G = 1$ GB and $B = 10$ GB/s. You go from 2 workers to 4. By what factor does the step get faster?

> [!check]- Answer & Why  
> **Refute:** $T(2) = 300 + 100 = 400$ ms and $T(4) = 150 + 150 = 300$ ms. The step is only $400/300 \approx 1.33$ times faster.
>
> **Repair:** More workers reduce each worker's compute share. They do not remove communication. Estimate or measure both.

#### Misconception 2: "In data parallelism each worker holds a different slice of the model"

> [!question] Predict  
> A job's weights, gradients and optimizer numbers total 1600 MB. You use plain data parallelism on 2 workers. How much of this does each worker store?

> [!check]- Answer & Why  
> **Refute:** Each stores **all 1600 MB**. The simulation used `deepcopy(model)` once per worker, and only `x` and `y` were split.
>
> **Repair:** Ask what is being divided. *Examples* means data parallelism. *Computation inside a layer* means tensor parallelism. *Layers* means pipeline parallelism. *Stored state* means sharding, which can be combined with data parallelism.

### Contrasting Cases

| Situation | Is one-worker math reproduced? | Why |
| --- | --- | --- |
| Equal shards, mean loss, LayerNorm | Yes, up to rounding | Each example is processed independently of the others |
| Unequal scored-token counts, plain average | **No** | Items on the smaller shard get more weight |
| Equal shards, BatchNorm | **Generally no** | Each worker computes mean and variance from only its own examples |
| Dropout turned on | Not value for value | Random masks differ, although replicas can still share weights |
| **Non-example:** two workers train alone and never exchange anything | **No** | They become two different models. This is not data-parallel training |

I checked the normalization rows on a small network with 8 examples split 4 and 4. The largest gradient difference from the full batch was about $0.14$ with BatchNorm and about $2\times10^{-16}$ with LayerNorm. PyTorch offers `SyncBatchNorm` when BatchNorm statistics must be shared across workers.

**For reproducible comparisons,** record $K$, the micro-batch size per worker, the accumulation steps, the precision type, the seed and the data split. With equal counts:

$$
\text{examples per optimizer step} = K \times \text{micro-batch size} \times \text{accumulation steps}
$$

For example, $4 \times 8 \times 2 = 64$. Changing $K$ can change the order of floating-point additions, so expect small differences and compare with a tolerance.

### Exit Check (Unassisted Production)

Answer on paper before opening any block.

> [!question] 1. Mechanism recall  
> List the steps of one data-parallel training step, starting with identical replicas. Explain why they are still identical at the end.

> [!check]- Answer & Why
>
> 1. Each worker reads a different shard.
> 2. Each clears its old gradients.
> 3. Each runs forward, loss and backward.
> 4. The gradients are all-reduced and averaged, using weights if counts differ.
> 5. Each takes the same optimizer step.
>
> They start with equal weights and optimizer state, receive equal gradients and apply the same rule. So they end equal.

> [!question] 2. Discrimination  
> Name the method in each case.
>
> - (a) Worker 0 runs layers 1–6 and worker 1 runs layers 7–12.
> - (b) Both workers compute part of every large matrix product.
> - (c) Each worker stores a quarter of the weights and optimizer numbers, gathers a layer when needed and trains on its own examples.
> - (d) Each worker stores the whole model and trains on its own examples, then gradients are averaged.

> [!check]- Answer & Why
>
> - (a) **Pipeline parallelism**, because whole layers are divided.
> - (b) **Tensor parallelism**, because the work inside one layer is divided.
> - (c) **Sharded data parallelism**, because storage and examples are both divided.
> - (d) **Plain data parallelism**, because only the examples are divided.

> [!question] 3. Novel transfer: tokens  
> Worker 0 has 100 scored tokens and a mean-loss gradient of 2.0. Worker 1 has 300 scored tokens and a mean-loss gradient of 6.0. What should the combined gradient be, and what would a plain average give?

> [!check]- Answer & Why  
> Correct: $(100\times2 + 300\times6)/400 = 5.0$. Plain average: $4.0$.
>
> The target is a mean over **tokens**, so each worker's mean must be weighted by its token count.

> [!question] 4. Novel transfer: speed  
> $C = 800$ ms, $G = 2$ GB, $B = 20$ GB/s and $K = 8$. Using the simple model, find the step time, the speedup and the largest speedup possible with ever more workers.

> [!check]- Answer & Why  
> Compute: $800/8 = 100$ ms. Communication: $2\times\tfrac78\times100 = 175$ ms. Total: $275$ ms, so the speedup is about $2.9$.
>
> As $K$ grows, communication approaches $200$ ms, so the ceiling is $800/200 = 4$.

> [!question] 5. Novel transfer: recovery  
> A sharded job saves only the weight pieces. After restarting, the weights load correctly. Is this a full resume?

> [!check]- Answer & Why  
> **No.** Optimizer state is missing, so later updates can differ, as the momentum test showed. A full resume also needs the schedule position, step number, random-number states, data position and configuration, with an index for the pieces.

> [!question] 6. Spiral link: training loop (ch03.it04)  
> You combine data parallelism, gradient accumulation and gradient-norm clipping. Where do the all-reduce, clipping and optimizer step belong?

> [!check]- Answer & Why  
> Clear gradients → several rounds of forward, loss and backward → **all-reduce** → **clip** → **optimizer step**.
>
> Clipping should apply to the final combined gradient. Clipping each worker's gradient first is a different operation. (DDP normally communicates on every backward pass. Its `no_sync()` context lets you delay that during the earlier accumulation rounds.)

> [!question] 7. Spiral link: sums and means (ch00.it05)  
> For shard sizes $n_k$ and local mean gradients $\bar g_k$, derive the full-batch mean. When does it reduce to $\frac1K\sum_k\bar g_k$?

> [!check]- Answer & Why  
> Since $\bar g_k = \frac{1}{n_k}\sum_{i\in\mathcal S_k} g_i$, the shard's total is $n_k\bar g_k$. Therefore
>
> $$
> \bar g=\frac{\sum_k\sum_{i\in\mathcal S_k}g_i}{\sum_k n_k}=\frac{\sum_k n_k\bar g_k}{\sum_k n_k}
> $$
>
> If every $n_k = n$, then $n$ cancels and $\bar g = \frac1K\sum_k\bar g_k$.

### Retention Anchors

**Primitives**

- **All-reduce:** every worker contributes, and every worker gets the combined result.
- **Data parallelism:** same model, different examples.
- **Tensor parallelism:** split the work inside a layer.
- **Pipeline parallelism:** split the sequence of layers.
- **Sharded state:** each worker stores only a slice.

**Causal edges**

- Same state + same gradient + same update → replicas stay identical.
- Unequal counts → weight by count.
- Partial sums → add them.
- More workers → less compute each, but communication remains → speedup flattens or can fall.
- Sharding → less stored per worker, but more gathering.
- Incomplete checkpoint → training can continue along a different path.

**Refuted**

- ✗ "Twice the GPUs means twice the speed."
- ✗ "Data parallelism cuts the model into slices."

**Sources:**

- [PyTorch notes: Distributed Data Parallel](https://docs.pytorch.org/docs/stable/notes/ddp.md)
- [PyTorch API: `fully_shard` (FSDP)](https://docs.pytorch.org/docs/stable/distributed.fsdp.fully_shard.md)
- [PyTorch recipe: Distributed Checkpoint](https://docs.pytorch.org/tutorials/_sources/recipes/distributed_checkpoint_recipe.rst.txt)
