## Reproducible Runs: Seeds, Checkpoints, Configs

### Advance Organizer

**Goal.** Stop a training run partway, resume it in a freshly built model, and get the **same loss at every step** as a run that never stopped.

**When you need this.** A job may be killed partway, you may be hunting a bug that appears at step 4,000, or you may want to know whether a change really helped.

**Refreshers**

- **ch04.it02:** Momentum, Adam and AdamW keep running averages for each parameter, so an update depends on past gradients.
- **ch04.it04:** Dropout randomly zeroes activations in train mode, so each forward pass consumes random numbers.
- **ch00.it12:** A score measured from a sample is an estimate, and its standard error is $s/\sqrt{n}$.

This also extends ch03.it05: your train-and-validate loop now has to survive being switched off.

**Words used in this unit**

| Word | Plain meaning |
| --- | --- |
| RNG (random number generator) | A program that produces random-looking numbers by repeatedly updating a hidden value |
| State | That hidden value, or more generally anything that changes while a program runs |
| Seed | The number used to set the *starting* state |
| Checkpoint | A file holding what you need to continue later |
| Kernel | The compiled routine that carries out one operation, such as a matrix product |
| `state_dict()` | A method returning an object's saveable contents as a dictionary |

> [!question] Entry Prediction  
> You plan to train for 8 steps (numbered 0 to 7). You stop after step 2, save **only the model weights**, restart the script with the **same seed**, load the weights, and run steps 3 to 7.  
> Will the losses match an uninterrupted run? If not, which step differs first?

> [!check]- Answer & Why  
> They do not match, and **step 3 already differs**. Reusing the seed puts the RNG back at its position for step 0, not step 3, so dropout zeroes different activations. The optimizer's running averages and the learning-rate schedule are also lost. You will see real numbers for this below.

---

### Conceptual Why + Worked Example

#### Part 1: A seed is where you start, state is where you are

Here is a toy RNG you can run by hand. Its state is one number $x$, and each draw does:

$$
x_{\text{new}} = (5x + 3) \bmod 16
$$

(`mod 16` means "keep the remainder after dividing by 16".) With seed 7, the first draw is $(5 \cdot 7+3) = 38$, remainder **6**. The next is $(5\cdot 6+3)=33$, remainder **1**.

| Scenario | Draws 1–3 | Draws 4–5 |
| --- | --- | --- |
| Never interrupted | 6, 1, 8 | **11, 10** |
| Restart and reseed with 7 | 6, 1, 8 | 6, 1 (repeats the beginning) |
| Restart and restore state 8 | 6, 1, 8 | **11, 10** |

PyTorch's generator has a much larger state, but the rule is the same: **to continue a random stream, save its state, not its seed.**

#### Part 2: What changes during one training step

```mermaid
flowchart TB
    S["step counter"] --> D["pick the batch"]
    D --> F["forward pass and loss"]
    W["model weights"] --> F
    R["RNG state"] --> F
    F -. "dropout advances it" .-> R
    F --> B["loss.backward()"]
    B --> O["opt.step()"]
    M["optimizer averages and learning rate"] --> O
    O --> W
    O --> M
    O --> N["sched.step()"]
    H["scheduler counter"] --> N
    N --> H
    N --> M
    N --> S
```

Anything the loop **both reads and changes** must survive the interruption. A **full training checkpoint** is exactly that collection.

#### Part 3: The complete program

The next four blocks form one file, `resume.py`.

**Block 1: settings, data, model.**

```python
import os
import torch
from torch import nn

CFG = {"seed": 0, "data_seed": 123, "n": 16, "batch_size": 4, "hidden": 8,
       "dropout": 0.5, "lr": 0.05, "weight_decay": 0.01,
       "warmup_steps": 2, "total_steps": 8}

def make_data(cfg):
    g = torch.Generator().manual_seed(cfg["data_seed"])
    X = torch.randn(cfg["n"], 4, generator=g)          # (16, 4)
    y = X.sum(dim=1, keepdim=True)                     # (16, 1)
    return X, y

def build(cfg):
    torch.manual_seed(cfg["seed"])                     # fixes initial weights
    model = nn.Sequential(nn.Linear(4, cfg["hidden"]), nn.ReLU(),
                          nn.Dropout(cfg["dropout"]), nn.Linear(cfg["hidden"], 1))
    opt = torch.optim.AdamW(model.parameters(), lr=cfg["lr"],
                            weight_decay=cfg["weight_decay"])
    def lr_factor(step):                               # warmup, then linear decay
        w, T = cfg["warmup_steps"], cfg["total_steps"]
        if step < w:
            return (step + 1) / w
        return (T - step) / (T - w)
    sched = torch.optim.lr_scheduler.LambdaLR(opt, lr_factor)
    return model, opt, sched
```

*Why a separate `Generator` for data?* It is a private RNG. Making the data then cannot shift the global stream that initialization and dropout use. A separate `data_seed` also lets you change the training seed while keeping the data fixed.

**Block 2: data order and training.**

```python
def batch_indices(step, cfg):
    B = cfg["batch_size"]
    epoch, pos = divmod(step, cfg["n"] // B)           # quotient, remainder
    g = torch.Generator().manual_seed(cfg["seed"] * 1000 + epoch)
    order = torch.randperm(cfg["n"], generator=g)      # shuffled 0..15
    return order[pos * B:(pos + 1) * B]

def train(model, opt, sched, cfg, start, stop):
    X, y = make_data(cfg)
    losses = []
    model.train()
    for step in range(start, stop):
        idx = batch_indices(step, cfg)
        opt.zero_grad()
        loss = ((model(X[idx]) - y[idx]) ** 2).mean()
        loss.backward()
        opt.step()
        sched.step()
        losses.append(loss.item())
    return losses
```

*Why compute the batch from `step`?* The position in the data then needs no hidden state. Step 3 is always epoch 0, position 3, so saving `step` saves your place.

**Block 3: save and load.**

```python
def save_checkpoint(path, model, opt, sched, step, cfg):
    ckpt = {"step": step,                              # next step to run
            "model": model.state_dict(),
            "optimizer": opt.state_dict(),
            "scheduler": sched.state_dict(),
            "rng": torch.get_rng_state(),
            "config": cfg,
            "torch_version": str(torch.__version__)}
    torch.save(ckpt, path + ".tmp")
    os.replace(path + ".tmp", path)                    # swap in finished file

def load_checkpoint(path, model, opt, sched, cfg):
    ckpt = torch.load(path, map_location="cpu", weights_only=True)
    assert ckpt["config"] == cfg, "config changed since the save"
    assert ckpt["torch_version"] == str(torch.__version__), "library changed"
    model.load_state_dict(ckpt["model"])
    opt.load_state_dict(ckpt["optimizer"])
    sched.load_state_dict(ckpt["scheduler"])
    torch.set_rng_state(ckpt["rng"])                   # restore last
    return ckpt["step"]
```

| Line | Why it is there |
| --- | --- |
| Write to `.tmp`, then `os.replace` | If the process dies while writing, the previous checkpoint is still intact |
| `weights_only=True` | Loads only plain data (tensors, numbers, dictionaries and the like), so a file cannot run arbitrary code this way |
| `map_location="cpu"` | The CPU RNG state must be a CPU tensor |
| RNG restored **last** | Building a layer draws random numbers, so anything built afterwards would shift the stream |

**Block 4: the self-test.**

```python
# Run A: never interrupted
model, opt, sched = build(CFG)
full = train(model, opt, sched, CFG, 0, 8)

# Run B: stop after 3 steps, discard everything, rebuild, resume
model, opt, sched = build(CFG)
first = train(model, opt, sched, CFG, 0, 3)
save_checkpoint("ckpt.pt", model, opt, sched, 3, CFG)
del model, opt, sched
model, opt, sched = build(CFG)
start = load_checkpoint("ckpt.pt", model, opt, sched, CFG)
rest = train(model, opt, sched, CFG, start, 8)

assert full == first + rest
print("exact match")
```

I ran this on a CPU with PyTorch 2.15.0, and it printed `exact match`.

#### Part 4: Remove one piece and watch it break

These are measured losses from the same setup, resuming at step 3 with one item left out. The values jump around because the batches are tiny and dropout is heavy. Only equality matters here.

| Left out on resume | Step 3 | Step 4 | Step 5 | First difference |
| --- | --- | --- | --- | --- |
| Nothing | 6.3670 | 3.9523 | 4.6976 | none |
| Optimizer state | 6.3670 | 4.0444 | 4.6000 | **step 4** |
| Scheduler state | 6.3670 | 3.9523 | 4.4593 | **step 5** |
| RNG state | 6.7168 | 4.6455 | 5.6198 | **step 3** |
| Step counter for data (batches restart at 0) | 5.4076 | 5.3930 | 1.3622 | **step 3** |
| Everything except weights | 4.8638 | 4.8674 | 2.0784 | **step 3** |

This refutes **"saving the model weights is enough to resume training."**

**Why can damage show up late?** Each loss is computed *before* that step's update.

- **Missing optimizer state:** the step-3 loss is correct, but the step-3 update uses empty averages and the wrong learning rate. Step 4 shows it.
- **Missing scheduler state:** the loaded optimizer carries the right learning rate for step 3. The fresh scheduler then sets 0.05 for step 4 instead of about 0.033. Step 5 shows it.

So a resume test must run **several steps past** the restart. Comparing one loss can pass a broken checkpoint.

#### Part 5: Same seed, different arithmetic

Floating-point rounding makes the **order of addition** matter. In `float32`, with $a = 10^8$, $b=-10^8$, $c=1$:

| Order | Result |
| --- | --- |
| $(a+b)+c$ | 1.0 |
| $a+(b+c)$ | 0.0 |

Near $10^8$, neighbouring `float32` values are 8 apart, so $b + c$ rounds back to $b$. A parallel kernel may add numbers in whatever order its workers finish. These **sources of nondeterminism** need different controls:

| Source | Control |
| --- | --- |
| RNG not seeded | Seed each one you use: `torch.manual_seed`, `random.seed`, `np.random.seed` |
| RNG at the wrong position | Save and restore its state |
| Parallel operations with varying order | `torch.use_deterministic_algorithms(True)` |
| Certain GPU matrix operations | Also set the environment variable `CUBLAS_WORKSPACE_CONFIG=:4096:8` before the program starts |
| GPU library choosing an algorithm by timing trials | `torch.backends.cudnn.benchmark = False` |
| Data-loading worker processes | Give `DataLoader` a seeded `generator` and a `worker_init_fn` that seeds other libraries |
| Different hardware or library versions | Record them; no switch guarantees a match |

This refutes **"one seed guarantees identical results everywhere."** PyTorch's documentation says full reproducibility is not guaranteed across releases, commits or platforms, and CPU and GPU results may differ even with identical seeds. [docs.pytorch.org](https://docs.pytorch.org/docs/main/notes/randomness.html)

#### Part 6: The run configuration record

A **run configuration record** lists everything that was decided *before* the run and determines its result.

```json
{
  "config": {"seed": 0, "data_seed": 123, "n": 16, "batch_size": 4,
             "hidden": 8, "dropout": 0.5, "lr": 0.05, "weight_decay": 0.01,
             "warmup_steps": 2, "total_steps": 8},
  "environment": {"torch": "2.15.0", "device": "cpu", "cpu_threads": 4},
  "code": {"git_commit": "a1b2c3d"},
  "data": "make_data() with data_seed 123"
}
```

The commit ID and thread count here are example values.

|  | Configuration record | Checkpoint |
| --- | --- | --- |
| Answers | "How was this run set up?" | "Where had the run got to?" |
| Changes during training? | No | Yes |
| Example contents | learning rate, seed, code version | weights, optimizer averages, step |

Store the configuration **inside** the checkpoint and compare on load. The scheduler's state holds its counter but not your `lr_factor` function, so the settings that define the schedule must come from the configuration.

#### Part 7: Seed-to-seed variation

Making one run repeatable does not tell you how good a *method* is. Changing the seed changes initial weights, batch order and dropout masks. The resulting spread in scores is **seed-to-seed variation**.

Suppose five seeds give these validation losses (made-up numbers): 0.42, 0.45, 0.40, 0.47, 0.41.

1. Mean: $2.15/5 = 0.43$.
2. Squared deviations: $0.0001, 0.0004, 0.0009, 0.0016, 0.0004$, which sum to $0.0034$.
3. Sample variance: $0.0034/(5-1) = 0.00085$, so $s \approx 0.029$.
4. Standard error of the mean: $0.029/\sqrt5 \approx 0.013$.

Report "0.43 ± 0.013 (standard error, 5 seeds)". *Why $n-1$?* You measured deviations from the sample's own mean, which makes them slightly too small on average.

---

### Faded Example

This loop uses SGD with momentum and adds noise from **Python's** `random` module. It interrupts after step 1 and resumes at step 2. Fill the four blanks.

```python
import io, random
import torch
from torch import nn

X = torch.arange(12, dtype=torch.float32).reshape(6, 2) / 12   # (6, 2)
y = X.sum(dim=1, keepdim=True)                                 # (6, 1)

def build():
    torch.manual_seed(1)
    random.seed(1)
    model = nn.Linear(2, 1)
    opt = torch.optim.SGD(model.parameters(), lr=0.1, momentum=0.9)
    return model, opt

def train(model, opt, start, stop):
    out = []
    for step in range(start, stop):
        i = step % 3
        xb, yb = X[2*i:2*i+2], y[2*i:2*i+2]
        xb = xb + random.uniform(-0.1, 0.1)
        opt.zero_grad()
        loss = ((model(xb) - yb) ** 2).mean()
        loss.backward()
        opt.step()
        out.append(loss.item())
    return out

model, opt = build()
full = train(model, opt, 0, 6)

model, opt = build()
first = train(model, opt, 0, 2)
buf = io.BytesIO()                       # an in-memory "file"
torch.save({"step": 2,
            "model": model.state_dict(),
            "optimizer": ____(1)____,
            "py_rng": ____(2)____}, buf)

model, opt = build()
buf.seek(0)                              # rewind before reading
ck = torch.load(buf, weights_only=True)
model.load_state_dict(ck["model"])
____(3)____                              # two lines
rest = train(model, opt, ____(4)____, 6)
assert full == first + rest
```

> [!question] Fill blanks 1–4  
> Then predict the first differing step if you forget (a) the optimizer state, and (b) the Python RNG state.

> [!check]- Answer & Why
>
> 1. `opt.state_dict()`: momentum keeps a velocity for each parameter.
> 2. `random.getstate()`: the noise comes from Python's generator, so `torch.get_rng_state()` would save the wrong stream.
> 3. `opt.load_state_dict(ck["optimizer"])` and `random.setstate(ck["py_rng"])`.
> 4. `ck["step"]`: it selects the right batch and number of remaining steps.
>
> (a) **Step 3.** The step-2 loss comes before the faulty update.  
> (b) **Step 2.** The noise affects that step's forward pass immediately.
>
> No scheduler state is needed because there is no scheduler. No PyTorch RNG state is needed because nothing draws from it after the model is built.

---

### Boundary Conditions & Failure Modes

**Where exact matching can fail even with a complete checkpoint**

- **Different hardware or versions.** A CPU and a GPU, two GPU models, or two library releases may use different kernels.
- **Operations without a deterministic version.** With deterministic algorithms switched on, PyTorch raises an error for a known nondeterministic operation that has no alternative. That tells you where the problem is.
- **Speed.** Determinism can lower single-run performance, though it may save development time in debugging and regression testing. [android.googlesource.com](https://android.googlesource.com/platform/external/pytorch/+/8daed86e4e/docs/source/notes/randomness.rst)

**Where this script is incomplete for a bigger project**

| Situation | What to add |
| --- | --- |
| Training on a GPU | Save `torch.cuda.get_rng_state_all()` and restore with `torch.cuda.set_rng_state_all(...)` |
| Loop uses Python or NumPy randomness | Save those states too; NumPy's contains an array, so convert it to plain types or a tensor for `weights_only=True` |
| `DataLoader` with `shuffle=True` | It has no `state_dict()` for your position; save at epoch boundaries with the generator state, or control the order as above |
| Gradients added over several batches | Save just after `opt.step()`, or also save the gradients and your place in the group |
| Changing the learning rate on purpose | Loading optimizer state restores its old settings, so treat this as a **new run** and record the change |

**When exact equality is the wrong test.** On one machine with one software setup, `==` is a strict and useful check. Across machines, compare with a relative-error tolerance. Small early differences can grow over many updates, so for claims about a method, compare results across several seeds.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Build it yourself  
> A loop trains `nn.Linear(2, 1)` with plain SGD (no momentum, constant learning rate). Step `i` always uses batch `i % 3`. It adds `torch.randn_like` noise to each input batch.  
> Starting from a `build()` that returns `model, opt` and a `train(model, opt, start, stop)` that returns losses, write code that interrupts after 5 of 10 steps and asserts an exact match. Then say what happens if the RNG state is omitted.

> [!check]- Answer & Why
>
> 
>
```python
model, opt = build()
full = train(model, opt, 0, 10)

model, opt = build()
first = train(model, opt, 0, 5)
torch.save({"step": 5, "model": model.state_dict(),
            "rng": torch.get_rng_state()}, "c.pt")

model, opt = build()
ck = torch.load("c.pt", weights_only=True)
model.load_state_dict(ck["model"])
torch.set_rng_state(ck["rng"])
rest = train(model, opt, ck["step"], 10)
assert full == first + rest
```
>
> Without the RNG state, **step 5** differs, because its input noise is different.
>
> Plain SGD here keeps no running averages, and the learning rate is rebuilt from code, so this passes without optimizer state. Saving it anyway is a good habit, since adding momentum later would otherwise break resume.

> [!question] Problem 2: A new kind of state  
> Early stopping uses patience 3. Validation losses for epochs 1–4 are 0.50, 0.45, 0.46, 0.47. You checkpoint the model, optimizer and RNG, then resume. Epoch 5 gives 0.48. The best loss and the bad-epoch counter were **not** saved and restart at infinity and 0. What goes wrong, and what should be saved?

> [!check]- Answer & Why  
> Uninterrupted, the best is 0.45 and the counter is 2 after epoch 4. Epoch 5 makes it 3, so training **stops**.
>
> Resumed, 0.48 beats infinity, so it is recorded as the new best and training continues. It may also overwrite your best-weights file with **worse** weights.
>
> Save `best_loss`, `bad_epochs` and the best weights (or a protected path to them). The rule is unchanged: the loop reads and changes these values, so they are state.

> [!question] Problem 3: Judge a claim  
> A teammate says: "Dropout 0.1 beats dropout 0.0. With seed 42, validation loss fell from 0.420 to 0.412, and I reran both and got identical numbers." Is the claim supported?

> [!check]- Answer & Why  
> **Not yet.** The identical reruns show that each run is repeatable. They say nothing about variation across seeds. The gap is 0.008, while in this unit's example single runs had a spread of about 0.029. That spread came from a different, made-up setup, so measure your own.
>
> Run both settings on several seeds with the same data split, then report each mean, standard error and number of seeds. Choose using validation data and keep the test set for the final check.

---

### Retention Anchors

**Decision triggers**

- "I need to continue this run" → **full checkpoint**
- "I need to know how this result was made" → **configuration record**
- "I want to claim A beats B" → **several seeds**
- "Same code, slightly different numbers" → list the **sources of nondeterminism**

**Invariants**

- If the loop reads and changes it, save it.
- A seed sets the start; a state records the current position.
- Restore RNG state after everything that draws during setup.
- Prove a resume works by comparing several later losses against an uninterrupted run.

**Error traps**

| Trap | Symptom |
| --- | --- |
| Weights-only checkpoint | Losses diverge after restart |
| Reseeding instead of restoring state | Random draws from the start of the run repeat |
| Testing only the first resumed loss | Missing optimizer state goes unnoticed |
| Treating a repeatable run as strong evidence | One seed's luck is reported as an improvement |
