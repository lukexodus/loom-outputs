## The Evaluation Harness

[Inference] This whole unit carries an inference label, because a few statements about how LLM services behave rest on reported or observed patterns that I did not test. The toy-model outputs shown below come from running the code on a CPU.

### Advance Organizer

**Goal.** You will build an **evaluation harness**: a program that feeds a fixed list of questions to a model, saves what comes out, and records the settings that produced it.

**When to use it.** Use it whenever you will compare a model output today with one from another day, person, prompt, or model.

**Refreshers**

- **Reproducible runs (ch04.it05):** you saved seeds, checkpoints, and a configuration record so that a training run could be repeated and explained.
- **Greedy decoding (ch07.it03):** at each step, take the token with the highest logit (score), append it, and repeat.

**Two small tools we need first**, because the harness must detect whether a file or a set of weights has changed, and must save records a program can read back.

1. A **hash** turns any sequence of bytes into a short, fixed-length "fingerprint". We use one called SHA-256 and keep its first 12 characters. The text `hello` gives `2cf24dba5fb0`, while `Hello` gives `185f8db32271`. The same bytes always give the same fingerprint, and a change to the bytes gives a different one for all practical purposes.
2. **JSON** is a text format that looks like a Python dictionary. **JSON Lines** (`.jsonl`) is a file with one JSON object per line, so each line is one record.

**Your learning arc:** fingerprint → fixed test set → record of settings → record of each answer → rerun and compare.

**Assumed setup:** a CPU, with the harness saved and run as a script file.

> [!question] Entry Prediction  
> Alice and Bob use the **same model weights**, the **same two questions** ("cat" and "dog"), and **greedy decoding**. Alice gets `meow`, `woof`. Bob gets `cat`, `dog`. Neither program has a bug. How is this possible?

> [!check]- Answer & Why  
> They turned the question into a **different prompt**. Alice sent `cat :` and Bob sent `cat ?`. The model scores the whole context it receives, not your intention. You will trace this by hand below. "Same model and same questions" does not fully describe a run.

---

### Conceptual Why + Worked Example

#### Why record so much?

A function returns outputs that depend on its inputs. A model run has more inputs than it first appears to:

| Input | Example of a change |
| --- | --- |
| Model | different weights |
| Prompt | `{x} :` becomes `{x} ?` |
| Decoding | at most 4 new tokens becomes 1 |
| Data | a question is edited |
| Code | the tie-breaking rule is rewritten |
| Environment | different library version or hardware |

If two results differ and you did not record these, you cannot tell which one caused the difference.

```mermaid
flowchart LR
    D["Versioned evaluation set"] --> R["Harness run"]
    M["Model weights"] --> R
    P["Prompt template"] --> R
    S["Decoding settings"] --> R
    C["Code and environment"] --> R
    R --> L["Per-example log: what happened to each question"]
    R --> F["Run manifest: what produced it"]
```

#### Concept 1: a versioned evaluation set

An **evaluation set** is the fixed list of test questions. **Versioned** means it has a name and a fingerprint, so a silent edit is visible. Each example also gets a permanent **ID**, so you can match the same question across runs.

Save this as `eval_set.jsonl`, with a newline after each line:

```json
{"id": "animal-001", "x": "cat", "expected": "meow"}
{"id": "animal-002", "x": "dog", "expected": "woof"}
```

`x` is the question and `expected` is the answer we hope for. Turning outputs and expected answers into scores is the next unit's job.

> [!question] Checkpoint 1  
> A colleague changes one `expected` value but keeps the name `animals-v1`. What reveals the edit?

> [!check]- Answer & Why  
> The fingerprint of the file changes, because its bytes changed. A name is a label a person has to remember to update. A hash is computed from the content, so it does not depend on anyone's memory.

#### A model small enough to trace

Our toy model has two score tables. Its logits are:

$$
\text{logits} = P[\text{second-to-last token}] + L[\text{last token}]
$$

The vocabulary, in ID order 0 to 6, is `<eos> cat dog meow woof : ?`. Here `<eos>` is the special "stop" token. Each table has shape $(7, 7)$, and each selected row has shape $(7,)$.

Trace the first generated token for two prompts:

| Prompt | Row from $P$ | Row from $L$ | Sum | Winner |
| --- | --- | --- | --- | --- |
| `cat :` | `[0,1,0,2,0,0,0]` | `[0,0,0,0,0,0,0]` | `[0,1,0,2,0,0,0]` | ID 3, `meow` |
| `cat ?` | `[0,1,0,2,0,0,0]` | `[0,2,2,0,0,0,0]` | `[0,3,2,2,0,0,0]` | ID 1, `cat` |

On the next step, the last token is `meow` or `cat`. Its row in $L$ gives `<eos>` a score of 5, so generation stops.

> [!question] Checkpoint 2  
> The row $P[\text{dog}]$ is `[0,0,1,0,2,0,0]`. What is the first token for `dog ?`

> [!check]- Answer & Why  
> Add $L[?]$ to get `[0,2,3,0,2,0,0]`. The largest score is 3 at ID 2, so the output is `dog`. The `?` row raises the scores of both animal words enough to beat the sound.

#### Concept 2: the run manifest

A **run manifest** is one file that states what produced a set of outputs. It extends the run configuration record from ch04.it05 to evaluation.

#### Concept 3: per-example logging

**Per-example logging** saves one record for every question: its ID, the exact prompt, the input token IDs, the output token IDs, the decoded text, and why generation stopped. A total such as "2 answers looked right" cannot tell you *which* answer changed.

#### The complete harness

Save the next three blocks, in order, as `harness.py`.

**Step 1: build the model and decode.** Each comment gives the reason or the shape.

```python
import hashlib, json, platform
from pathlib import Path
import torch

VOCAB = ["<eos>", "cat", "dog", "meow", "woof", ":", "?"]
ID = {token: i for i, token in enumerate(VOCAB)}

def sha(data):                              # bytes -> short fingerprint
    return hashlib.sha256(data).hexdigest()[:12]

def build_model():
    V = len(VOCAB)
    P = torch.zeros(V, V)                   # row = second-to-last token
    L = torch.zeros(V, V)                   # row = last token
    P[ID["cat"], ID["cat"]], P[ID["cat"], ID["meow"]] = 1, 2
    P[ID["dog"], ID["dog"]], P[ID["dog"], ID["woof"]] = 1, 2
    L[ID["?"], ID["cat"]], L[ID["?"], ID["dog"]] = 2, 2
    for word in ["cat", "dog", "meow", "woof"]:
        L[ID[word], ID["<eos>"]] = 5
    return P, L

def greedy(P, L, prompt_ids, max_new_tokens):
    ids, new = list(prompt_ids), []
    for _ in range(max_new_tokens):
        logits = P[ids[-2]] + L[ids[-1]]    # shape (V,)
        token = int(logits.argmax())        # tie: lowest ID in this run
        ids.append(token)
        new.append(token)
        if token == ID["<eos>"]:
            return new, "eos"
    return new, "max_new_tokens"
```

**Step 2: record settings, then answers.** We fingerprint the actual bytes of the weights, data, and code, because file names can stay the same while contents change.

```python
def run(template, out_dir, max_new_tokens=4):
    data_bytes = Path("eval_set.jsonl").read_bytes()
    examples = [json.loads(line) for line in data_bytes.decode().splitlines()]
    assert len({e["id"] for e in examples}) == len(examples), "duplicate id"
    P, L = build_model()

    manifest = {
        "model": {"name": "toy-two-table",
                  "weights_sha": sha(P.numpy().tobytes() + L.numpy().tobytes())},
        "prompt": {"template": template,
                   "vocab_sha": sha(json.dumps(VOCAB).encode())},
        "decoding": {"method": "greedy", "max_new_tokens": max_new_tokens,
                     "stop_id": ID["<eos>"]},
        "data": {"name": "animals-v1", "sha": sha(data_bytes), "n": len(examples)},
        "code": {"sha": sha(Path(__file__).read_bytes())},
        "environment": {"python": platform.python_version(),
                        "torch": torch.__version__, "device": "cpu",
                        "dtype": "float32", "batch_size": 1},
    }

    log = []
    for example in examples:
        prompt = template.format(x=example["x"])
        prompt_ids = [ID[piece] for piece in prompt.split()]    # shape (T,)
        output_ids, stop = greedy(P, L, prompt_ids, max_new_tokens)
        log.append({"id": example["id"], "prompt": prompt,
                    "prompt_ids": prompt_ids, "output_ids": output_ids,
                    "output": " ".join(VOCAB[i] for i in output_ids),
                    "stop": stop})

    out = Path(out_dir)
    out.mkdir(exist_ok=True)
    (out / "manifest.json").write_text(json.dumps(manifest, indent=2, sort_keys=True))
    (out / "log.jsonl").write_text("".join(json.dumps(r) + "\n" for r in log))
    return manifest, log
```

**Step 3: rerun and check.** Running twice tests the repeatability claim instead of assuming it. The files contain no timestamps, so we can compare them byte for byte.

```python
if __name__ == "__main__":
    man_a, log_a = run("{x} :", "run_a")
    man_b, log_b = run("{x} :", "run_b")
    for name in ["manifest.json", "log.jsonl"]:
        assert Path("run_a", name).read_bytes() == Path("run_b", name).read_bytes()
    print(json.dumps(man_a, indent=2))
    print(Path("run_a/log.jsonl").read_text(), end="")
    print("rerun identical: True")
```

#### What it printed

```text
{
  "model": {"name": "toy-two-table", "weights_sha": "bae3783ab878"},
  "prompt": {"template": "{x} :", "vocab_sha": "a5814f79649d"},
  "decoding": {"method": "greedy", "max_new_tokens": 4, "stop_id": 0},
  "data": {"name": "animals-v1", "sha": "6f2bd16fab77", "n": 2},
  "code": {"sha": "96a6039b99a6"},
  "environment": {"python": "3.12.3", "torch": "2.16.0+cu132",
                  "device": "cpu", "dtype": "float32", "batch_size": 1}
}
{"id": "animal-001", "prompt": "cat :", "prompt_ids": [1, 5], "output_ids": [3, 0], "output": "meow <eos>", "stop": "eos"}
{"id": "animal-002", "prompt": "dog :", "prompt_ids": [2, 5], "output_ids": [4, 0], "output": "woof <eos>", "stop": "eos"}
rerun identical: True
```

The manifest is condensed here to save space. Your code fingerprint and environment values may differ.

#### Misconception 1: "A score means something on its own"

Changing only the template to `{x} ?` changed both outputs to `cat` and `dog`. So "2 of 2 correct" and "0 of 2 correct" can both describe the same weights and data. A score needs its prompt and decoding settings attached.

#### Misconception 2: "Temperature zero guarantees identical outputs everywhere"

Temperature divides the logits, so it cannot literally be zero. Tools that accept a zero setting typically treat it as "pick the top token". The picking rule is then fixed, but the **computed scores** can still differ.

Computers round decimal numbers, so the order of addition can change a result:

```python
x = (0.1 + 0.2) + 0.3      # 0.6000000000000001
y = 0.1 + (0.2 + 0.3)      # 0.6
for s in (x, y):
    scores = torch.tensor([0.6, s], dtype=torch.float64)
    print(int(scores.argmax()))       # prints 1, then 0
```

When two tokens are nearly tied, a tiny difference can flip the winner. Generation is autoregressive (each token is fed back in), so later tokens then follow a different context.

---

### Faded Example

You now have two runs and want to know **what changed**. Fill in blanks (1) and (2).

> [!question] Faded Step: compare two runs
>
> 
>
```python
from harness import run

def flatten(d, prefix=""):          # {"a": {"b": 1}} -> {"a.b": 1}
    flat = {}
    for k, v in d.items():
        if isinstance(v, dict):
            flat.update(flatten(v, prefix + k + "."))
        else:
            flat[prefix + k] = v
    return flat

def diff_runs(man_a, man_b, log_a, log_b):
    fa, fb = flatten(man_a), flatten(man_b)
    settings = [k for k in sorted(set(fa) | set(fb)) if ______(1)______]
    b = {row["id"]: row for row in log_b}
    assert len(log_a) == len(log_b) and {r["id"] for r in log_a} == set(b)
    ids = [r["id"] for r in log_a if ______(2)______]
    return settings, ids
```
>
> (3) Predict the result when the second run differs only by `max_new_tokens=1`.
>
> (4) What should you suspect if the result is `([], ["animal-002"])`?

> [!check]- Answer & Why  
> (1) `fa.get(k) != fb.get(k)`. Looping over the union of keys also catches a setting present in only one manifest.
>
> (2) `r["output_ids"] != b[r["id"]]["output_ids"]`. Matching by ID stays correct if the line order changes. Comparing token IDs avoids differences hidden by text decoding.
>
> (3) `(['decoding.max_new_tokens'], ['animal-001', 'animal-002'])`. Each output loses its `<eos>`, so the token IDs differ even though the visible words are the same. The log's `stop` field explains why.
>
> (4) Every **recorded** setting matches, yet an output differs. Either something that matters was not recorded, or the computation itself varies between runs. Check the environment and repeat both runs before blaming the model.

---

### Boundary Conditions & Failure Modes

#### Where exact repetition can break

**Changed software or hardware.** PyTorch's documentation says that exact reproduction is not guaranteed across releases, commits, or platforms, and this can apply between CPU and GPU even with the same seeds. Our rerun check supports only the setup on which it ran. [android.googlesource.com](https://android.googlesource.com/platform/external/pytorch/+/8daed86e4e/docs/source/notes/randomness.rst)[android.googlesource.com](https://android.googlesource.com/platform/external/pytorch/+/8df0400a50/docs/source/notes/randomness.rst)

**Hosted models** (you send text to someone else's server). [Inference] Based on observed patterns, you usually cannot fingerprint the weights or control the server's code. Anthropic's documentation states that temperature 0 still does not make API results fully deterministic. [platform.claude.com](https://platform.claude.com/en/docs/about-claude/glossary)

**Batched serving.** [Inference] Based on reported observations, the number of requests processed together can change rounding. In a reported experiment by Thinking Machines Lab, one prompt run 1,000 times at temperature 0 on an open model produced 80 different completions. [towardsdatascience](https://towardsdatascience.com/why-temperature-0-isnt-deterministic/)

For a hosted model, record the provider, the exact model identifier, the date, every request setting, and the raw responses. The saved responses remain evidence even if you cannot regenerate them.

#### Ways the harness itself can mislead

| Failure | Why it happens | Response |
| --- | --- | --- |
| Code hash unchanged after a helper file was edited | It covers only `harness.py` | Hash every source file, or record the Git commit (saved code snapshot) and whether there are unsaved-to-Git edits |
| Data hash changed but the text looks the same | Invisible bytes, such as line endings, differ | Inspect the file difference |
| Identical reruns of wrong answers | Repeatable does not mean correct | Score the outputs separately |
| A crash leaves no records | This harness writes the log only at the end | For long runs, append each record as it finishes |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: repeatable sampling  
> Replace greedy decoding with temperature sampling. Write `run_sampled(examples, temperature, base_seed)` so that:
>
> 1. the same call on the same setup gives the same outputs, and
> 2. reversing the example order does not change the output for any ID.
>
> You may use `torch.Generator().manual_seed(seed)` and `torch.multinomial(probs, 1, generator=gen)`. Then list what the manifest must add.

> [!check]- Answer & Why
>
> 
>
```python
import hashlib, torch
from harness import ID, build_model

def example_seed(base_seed, example_id):
    text = f"{base_seed}:{example_id}".encode()
    return int(hashlib.sha256(text).hexdigest()[:8], 16)

def sample(P, L, prompt_ids, temperature, gen, max_new_tokens=4):
    ids, new = list(prompt_ids), []
    for _ in range(max_new_tokens):
        logits = P[ids[-2]] + L[ids[-1]]
        probs = torch.softmax(logits / temperature, dim=-1)
        token = int(torch.multinomial(probs, 1, generator=gen))
        ids.append(token)
        new.append(token)
        if token == ID["<eos>"]:
            break
    return new

def run_sampled(examples, temperature, base_seed):
    P, L = build_model()
    outputs = {}
    for ex in examples:
        gen = torch.Generator().manual_seed(example_seed(base_seed, ex["id"]))
        prompt_ids = [ID[ex["x"]], ID[":"]]
        outputs[ex["id"]] = sample(P, L, prompt_ids, temperature, gen)
    return outputs
```
>
> **Why one generator per example:** a shared generator hands out random draws in processing order, so reordering gives each question different draws. In a test over 1,000 seeds, the shared version changed outputs after reordering for 897 of them. The per-example version changed none.
>
> **Why not Python's `hash()`:** for strings, it normally changes from one Python process to the next.
>
> **Manifest additions:** method `sample`, temperature, base seed, and the rule for deriving each seed. Add top-k or nucleus settings if you use them.

> [!question] Transfer: a mysterious drop  
> A team reports that a hosted model got 81 of 100 answers right last month and 74 of 100 today, both at temperature 0. They saved only the two counts and the model's display name. Can they conclude that the model got worse? What should they have saved, and what should they do now?

> [!check]- Answer & Why  
> They cannot conclude that from these records. The prompt, questions, decoding settings, scoring procedure, serving backend, or model behind the name may have changed. Ordinary run-to-run variation is also possible.
>
> They should have saved the versioned question file, the manifest (exact model identifier, template, all request settings, code version, date), and every raw response by ID. The scoring code needs a version too, since a changed judging rule changes a count without changing any output.
>
> Now they should freeze those items, run today's setup more than once, and keep every response. This shows how much today's outputs vary. It cannot recover what happened last month.

---

### Retention Anchors

**Decision triggers**

- You are about to report a number: attach its manifest and log.
- You edited the questions: issue a new version name and fingerprint.
- Two runs disagree: compare manifests first, then outputs by ID.
- You use sampling: record the seed rule, not just "we set a seed".

**Invariants**

- Every output can be traced to one example ID and one manifest.
- Fingerprints are computed from content, not typed by hand.
- A claim of repeatability names the setup on which it was checked.

**Error traps**

- "Same model" does not mean same run.
- "Temperature zero" does not mean identical everywhere.
- "Identical rerun" does not mean correct answer.

**Next:** Metrics and Scorers takes these per-example logs and turns them into numbers.
