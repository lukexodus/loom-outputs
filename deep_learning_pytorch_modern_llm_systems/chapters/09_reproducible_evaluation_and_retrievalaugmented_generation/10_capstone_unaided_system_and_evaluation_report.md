## Capstone: Unaided System and Evaluation Report

### Advance Organizer

**Goal.** Starting from a blank repository (an empty project folder under version control), you build three **variants** of one question-answering system (base, fine-tuned, retrieval-augmented) and report results that another person can reproduce.

**Prerequisite refreshers**

- **Rebuilding GPT:** your model code must pass causality and cache-equivalence tests before any score from it means anything.
- **Quantized inference:** lower-precision weights can change outputs, so precision is part of the configuration.
- **Evaluating RAG:** score retrieval (did the right passage arrive?) separately from generation (was it used correctly?).

**Two new ideas**

| Term | Plain meaning |
| --- | --- |
| **Pre-specified comparison plan** | A file, written and committed *before* you see test results, that says what will be compared, how, and what result counts as success |
| **Claim-evidence-limitation report** | For each conclusion: what you assert, what supports it, and where it may not hold |

**When to use this procedure:** whenever you intend to say "system A is better than system B".

**Defaults for this capstone:** you may load one small pretrained checkpoint and its tokenizer. You write the model code, training loop, low-rank adapter (the BA update), retrieval, and evaluation yourself. All variants run at the same numeric precision.

> [!question] Entry Prediction  
> You show three questions. The base model gets all three wrong and your fine-tuned model gets all three right. On the full 40-question test set, fine-tuned scores 17 and base scores 12.
>
> What can you claim about fine-tuning? How could the demo look so one-sided?

> [!check]- Answer & Why  
> You cannot yet claim an improvement. Suppose the fine-tuned model alone is right on 7 questions, and the base model alone is right on 2. A presenter can pick 3 of the 7 and never show the 2.
>
> A demo shows that success is **possible**. It does not show how **often** it happens, or what got worse. The worked example shows that a 7-versus-2 split is quite compatible with luck.

---

### Conceptual Why + Worked Example

#### Why the plan comes first

After seeing results, you can change the metric, drop "unfair" questions, try another prompt, or highlight a favourable subgroup. Each choice may sound reasonable. Together they give luck many chances to look like progress. A plan written beforehand removes those choices.

```mermaid
flowchart TD
    A[Build and debug using train and dev data] --> B[Write comparison plan]
    B --> C[Commit plan, code and test-file fingerprint]
    C --> D[Run each variant once on test data]
    D --> E[Save one log row per example]
    E --> F[Apply the planned decision rule]
    F --> G[Claim, evidence, limitation report]
    E -. new idea after seeing results .-> H[Label exploratory and confirm on fresh data]
```

#### The concrete case

A help desk answers 40 test questions about an appliance manual. **All scores below are invented for teaching. They are not measurements of a real model.**

| Variant | What it is | What differs from base |
| --- | --- | --- |
| `base` | Checkpoint plus instruction template | nothing |
| `finetuned` | Base plus trained low-rank adapter | weights |
| `rag` | Base plus BM25 retrieval and a cited prompt with an abstention rule | input context and prompt |

Both planned comparisons are against `base`, so each asks about one intervention. Note that the RAG intervention is a *bundle*: retrieval and prompt change together.

#### Step 1: Write the plan

| Plan item | Decision | Why |
| --- | --- | --- |
| Primary metric | Normalized exact match | One headline number, fixed in advance |
| Comparisons | `finetuned − base`, `rag − base` | Prevents choosing the best pair later |
| Test of luck | Paired sign-flip permutation test | All variants answer the same questions |
| Significance level | 0.05 total, so 0.05 / 2 = 0.025 each | Two comparisons give two chances of a false alarm |
| Practical threshold | A change of at least 0.10 (4 of 40 questions) | A detectable change can still be too small to matter |
| Uncertainty | 97.5% bootstrap interval | Matches the 0.025 level |
| Crashes, empty outputs | Count as wrong; drop nothing | Dropping hard cases inflates scores |
| Diagnostics | RAG recall@3, failures by stage | Explains results without changing the verdict |

The decision rule, in order:

1. If $p \ge 0.025$: **not shown**.
2. Otherwise, if the change is smaller than 0.10: **detected, but too small to matter**.
3. Otherwise: **improvement supported** or **harm supported**, according to the sign.

#### Step 2: Build from the blank repository

```text
cap/
  data/   model.py   lora.py   train.py   retrieve.py
  harness.py   analyze.py   tests/   runs/   REPORT.md
```

Do not move to the next row until its gate (a pass/fail check) passes.

| Build | Gate |
| --- | --- |
| Train, dev, test splits | No repeated questions or leaked answers across splits |
| Model and cache | Causality and cache-equivalence tests pass |
| Adapter | Untrained adapter matches base; can overfit one batch; merged and unmerged outputs agree within tolerance |
| Retrieval | recall@k measured on dev; prompt always fits the token budget |
| Scoring | Five hand-scored examples match the code |

Tune prompts, $k$, and training settings on **dev only**.

#### Step 3: Run variants and log every example

Each variant has the same interface: a `generate(question)` function that returns a string. Sharing one harness means scoring cannot silently differ between variants. Use greedy decoding (always pick the highest-scoring token) to remove sampling randomness.

```python
# harness.py
import json, re, string

def normalize(text):
    text = re.sub(r"\[[^\]]*\]", " ", text.lower())   # drop citations like [doc3]
    text = text.translate(str.maketrans("", "", string.punctuation))
    return " ".join(text.split())                     # collapse spaces

def run_variant(name, generate, examples, out_path):
    with open(out_path, "x", encoding="utf-8") as f:  # "x": never overwrite a run
        for ex in examples:
            raw = generate(ex["question"])
            row = {"id": ex["id"], "variant": name, "raw": raw,
                   "gold": ex["gold"],                # gold = reference answer
                   "correct": int(normalize(raw) == normalize(ex["gold"]))}
            f.write(json.dumps(row) + "\n")           # keep raw text for auditing
```

Without the citation-removal line, `12 months [doc3]` would be marked wrong against `12 months`, penalizing RAG for citing.

#### Step 4: Analyze exactly what you planned

**Pairing** means subtracting scores question by question. Each difference is $+1$ (new variant wins), $-1$ (old wins), or $0$ (tie).

| `finetuned` versus `base` | Count |
| --- | --- |
| Both right | 10 |
| Only fine-tuned right | 7 |
| Only base right | 2 |
| Both wrong | 21 |

The mean difference is $(7-2)/40 = 0.125$.

**Hand check of the test.** The null hypothesis says neither variant is favoured. Then each of the 9 disagreements is a fair coin. We ask how often 9 coins split at least as unevenly as 7 to 2, in either direction:

$$
p=\frac{2\left[\binom{9}{7}+\binom{9}{8}+\binom{9}{9}\right]}{2^9}=\frac{92}{512}\approx 0.180
$$

Here $\binom{9}{7}$ counts the ways to choose which 7 of the 9 coins land in favour.

```python
# analyze.py
import hashlib, json, random
from math import comb

PLAN = {
    "metric": "normalized exact match",
    "test_file": "data/test.jsonl",
    "comparisons": [["finetuned", "base"], ["rag", "base"]],
    "alpha_total": 0.05,
    "min_gain": 0.10,
    "bootstrap_draws": 10000,
    "bootstrap_seed": 0,
}

def fingerprint(obj):          # SHA-256: a short identity code for exact content
    text = json.dumps(obj, sort_keys=True).encode()
    return hashlib.sha256(text).hexdigest()

def sign_flip_p(d):            # exact test for differences in {-1, 0, +1}
    n = sum(x != 0 for x in d)
    observed = abs(sum(d))
    hits = sum(comb(n, w) for w in range(n + 1) if abs(2 * w - n) >= observed)
    return hits / 2**n

def bootstrap_ci(d, level, draws, seed):
    rng = random.Random(seed)  # private seeded generator
    n = len(d)
    means = sorted(sum(rng.choices(d, k=n)) / n for _ in range(draws))
    tail = (1 - level) / 2
    return means[int(tail * draws)], means[int((1 - tail) * draws) - 1]

def verdict(diff, p, alpha, min_gain):
    if p >= alpha:
        return "not shown"
    if abs(diff) < min_gain:
        return "detected, but too small to matter"
    return "improvement supported" if diff > 0 else "harm supported"

def analyze(scores, plan):
    alpha = plan["alpha_total"] / len(plan["comparisons"])
    rows = []
    for new, old in plan["comparisons"]:
        assert scores[new].keys() == scores[old].keys(), "question IDs differ"
        d = [scores[new][q] - scores[old][q] for q in sorted(scores[new])]
        diff = sum(d) / len(d)
        p = sign_flip_p(d)
        lo, hi = bootstrap_ci(d, 1 - alpha, plan["bootstrap_draws"],
                              plan["bootstrap_seed"])
        rows.append((f"{new} - {old}", diff, lo, hi, p,
                     verdict(diff, p, alpha, plan["min_gain"])))
    return rows

def toy(both, new_only, old_only, neither):    # invented teaching data
    new = [1]*both + [1]*new_only + [0]*old_only + [0]*neither
    old = [1]*both + [0]*new_only + [1]*old_only + [0]*neither
    return new, old

if __name__ == "__main__":
    ft, base = toy(10, 7, 2, 21)
    n = len(base)
    ids = [f"q{i:02d}" for i in range(n)]
    base_by_id = dict(zip(ids, base))
    # rag: 10 shared with base, 2 base-only, 16 rag-only, 12 neither
    base_right = [q for q in ids if base_by_id[q]]
    base_wrong = [q for q in ids if not base_by_id[q]]
    rag_right = set(base_right[:10] + base_wrong[:16])
    scores = {
        "base": base_by_id,
        "finetuned": dict(zip(ids, ft)),
        "rag": {q: int(q in rag_right) for q in ids},
    }
    print("plan", fingerprint(PLAN)[:12])
    for name in scores:
        print(name, sum(scores[name].values()), "/", n)
    for name, diff, lo, hi, p, v in analyze(scores, PLAN):
        print(f"{name:18s} diff={diff:+.3f} CI=[{lo:+.3f}, {hi:+.3f}] "
              f"p={p:.4f} {v}")
    assert sign_flip_p([1]*7 + [-1]*2) == 92/512
    assert sign_flip_p([0, 0]) == 1.0
```

Output:

```text
plan 63c08b05d5f8
base 12 / 40
finetuned 17 / 40
rag 26 / 40
finetuned - base   diff=+0.125 CI=[-0.025, +0.300] p=0.1797 not shown
rag - base         diff=+0.350 CI=[+0.150, +0.550] p=0.0013 improvement supported
```

In your project, replace the toy data with the `correct` values from your logs:

```python
def load(path):
    with open(path, encoding="utf-8") as f:
        return {r["id"]: r["correct"] for r in map(json.loads, f)}
```

Notice that `finetuned` has a point estimate (0.125) above the 0.10 threshold, yet its verdict is **not shown**. The interval includes both a small loss and a large gain.

#### Step 5: Record the run manifest

```json
{
  "plan_sha256": "<from fingerprint>",
  "test_file_sha256": "<hash of file bytes>",
  "code_commit": "<commit ID>",
  "model_revision": "<exact checkpoint and tokenizer version>",
  "adapter_sha256": "<hash>",
  "seeds": {"train": 0, "bootstrap": 0},
  "versions": {"python": "<v>", "torch": "<v>"},
  "device": "<name>",
  "dtype": "<e.g. float16>",
  "generation": {"decoding": "greedy", "max_new_tokens": 32},
  "retrieval": {"method": "BM25", "k": 3, "chunk_tokens": 200},
  "prompt_files": ["<paths>"]
}
```

A hash shows *whether* content changed. It does not show *when* it was written. Commit the plan to a shared history before the test run so that the order is visible.

To check reproduction, run from a fresh copy of the repository and compare each question's answer and score, not only the totals. A fixed seed does not guarantee bit-identical results across different hardware or library versions, so report any mismatches.

#### Step 6: Write claim, evidence, limitation

| Claim | Evidence | Limitation |
| --- | --- | --- |
| On this test set and configuration, the RAG bundle raised exact match over base. | 26/40 vs 12/40; +0.350; 97.5% interval [+0.150, +0.550]; $p=0.0013$ | 40 questions, one manual; the effects of retrieval and prompt are not separated |
| An improvement from fine-tuning was not shown. | 17/40 vs 12/40; +0.125; interval [−0.025, +0.300]; $p=0.180$ | Small test set; one training seed |

Diagnostics (also invented): the right passage was in the top 3 for 34 of 40 questions. Of RAG's 14 failures, 6 lacked that passage and 8 had it. So both retrieval and generation need work.

"RAG beats fine-tuning" is **not** in this report's claims. That pair was not planned.

---

### Faded Example

> [!question] Complete the analysis  
> A new plan, committed before a **fresh** 50-question test set was opened, has one comparison: fine-tuned with RAG (`ft_rag`) versus `rag`. The level is 0.05 and the threshold is 0.10. The data are invented.
>
| Outcome | Count |
| --- | --- |
| Both right | 28 |
| Only `ft_rag` right | 9 |
| Only `rag` right | 1 |
| Both wrong | 12 |
>
> The 95% bootstrap interval is [+0.040, +0.280].
>
> 1. Scores: `ft_rag` = ____ / 50, `rag` = ____ / 50, difference = ____
> 2. $p = $ ____ (10 disagreements; count splits of 9 to 1 or more extreme)
> 3. Verdict: ____
> 4. Write the claim and one limitation that mentions the interval.
> 5. Afterwards you notice 5 warranty questions where the two differ, all won by `ft_rag`. What is its two-sided $p$, and how do you report it?

> [!check]- Answer & Why
>
> 1. $37/50$ and $29/50$. The difference is $+0.160$.
> 2. $p = 2(10+1)/2^{10} = 22/1024 \approx 0.0215$. The factor 2 covers splits favouring either side.
> 3. **Improvement supported**, because $0.0215 < 0.05$ and $0.160 \ge 0.10$.
> 4. *Claim:* on this fresh test set and configuration, fine-tuning improved exact match of the RAG system. *Limitation:* the interval reaches down to +0.040, so the underlying gain could be below the practical threshold. The rule tests whether the **observed** change reaches 0.10, not whether the true change certainly does.
> 5. $p = 2/2^5 = 0.0625$. Report it as **exploratory**: you chose the warranty slice after looking. It suggests a question for new data. It does not support a warranty-specific claim.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | Response |
| --- | --- | --- |
| Very few disagreements | The exact test needs at least 6 to reach $p<0.05$, and 7 to reach $p<0.025$ | Collect more test questions |
| Many questions are paraphrases of one fact | They are not independent, so uncertainty looks too small | Group by fact; resample and sign-flip whole groups |
| Test questions differ from real use | The result does not transfer | Limit the claim to the tested data |
| One fine-tuning seed | Question resampling says nothing about variation between training runs | Train several seeds, or state this limitation |
| Test set reused after many revisions | It has effectively become dev data | Confirm on fresh data |
| Exact match on open-ended answers | Valid paraphrases count as wrong | Plan a model judge and validate it against human labels |
| Numeric answers | Removing punctuation makes `3.5` equal `35` | Use a number-aware comparison, fixed before the test run |
| Unequal precision, e.g. only RAG quantized | Two causes are mixed | Match precision, or plan it as its own comparison |
| A bug is found after the test run | The planned run is invalid | Fix it, rerun all affected variants, and disclose the change |

**Two misconceptions to reject**

- **"A convincing demo proves quality."** A demo is a selected sample. Quality claims need all planned examples, including losses.
- **"Not shown means the two are equally good."** The fine-tuning interval extends to +0.300. The data are too uncertain to establish either a gain or equivalence.

---

### Exit Check (Unassisted Problem & Transfer)

#### Gate A: The capstone build

> [!question] Build it unaided  
> Choose a small document collection. In a blank repository, build `base`, `finetuned`, and `rag`. Commit a comparison plan, run the test set once, and write `REPORT.md`. Do not copy code from this unit or your earlier units. Then run the whole evaluation from a fresh copy.

> [!check]- Answer & Why  
> There is no single correct score. A negative or inconclusive result can pass. Require all of the following:
>
| Requirement | Why it matters |
| --- | --- |
| All build gates pass | Scores from broken components cannot be interpreted |
| Plan commit comes before test logs | Shows choices were not fitted to results |
| Every variant has a log row for every test question | Allows pairing and auditing |
| Manifest is complete | Lets another person recreate the conditions |
| Fresh run matches, or mismatches are listed and explained | Tests reproducibility instead of assuming it |
| Each planned comparison has a claim, evidence, and limitation | Keeps conclusions tied to data |
| Exploratory findings are labelled | Separates suggestions from tested claims |
>
> Reproducible does not mean general: a rerun can faithfully repeat a conclusion that holds only for your 40 questions.

#### Gate B: Apply the rule

> [!question] Two planned comparisons  
> The plan has two comparisons with a total level of 0.05 and a threshold of 0.10. There are 60 test questions, and `base` gets 30 right.
>
| Comparison | Only new variant right | Only base right | 97.5% interval |
| --- | --- | --- | --- |
| `rag − base` | 12 | 3 | [+0.017, +0.283] |
| `finetuned − base` | 1 | 9 | [−0.250, −0.033] |
>
> For each, compute the difference and $p$, give the verdict, and write a one-sentence claim.

> [!check]- Answer & Why  
> Each comparison uses $\alpha = 0.025$.
>
> **RAG:** difference $= (12-3)/60 = +0.150$.  
> $p = 2(455+105+15+1)/2^{15} = 1152/32768 \approx 0.035$.  
> Verdict: **not shown**. Claim: "An improvement from the RAG bundle was not shown under the planned rule."
>
> The interval excludes zero, but $p$ exceeds 0.025. The bootstrap interval and exact test are different approximations to uncertainty and can disagree near a boundary. The plan named $p$ as the deciding quantity, so you may not switch now.
>
> **Fine-tuned:** difference $= (1-9)/60 \approx -0.133$.  
> $p = 2(10+1)/2^{10} \approx 0.0215$.  
> Verdict: **harm supported**. Claim: "On this test set and configuration, fine-tuning reduced exact match."
>
> Catastrophic forgetting is a possible explanation, but these counts alone do not establish the cause.

#### Gate C: Transfer to a new case

> [!question] Repair this report  
> A teammate writes: "I trained a small Transformer with 5 seeds and a CNN with 1 seed. The best Transformer scored 88.4% on the test images and the CNN scored 87.1%. Transformers are better for vision."
>
> List the flaws. Then write a short replacement plan.

> [!check]- Answer & Why  
> **Flaws**
>
> - The best seed was chosen using test accuracy, so the test set was used for selection.
> - The Transformer had 5 chances and the CNN had 1.
> - No rule was fixed beforehand, and no paired uncertainty is reported.
> - One dataset cannot support a claim about vision in general.
>
> **Replacement plan**
>
> - Give both architectures the same tuning budget and number of seeds, and select settings on validation data.
> - State in advance the metric, practical threshold, test, significance level, and how seeds are combined. One option is to average each image's correctness over all seeds for each model, then analyze paired differences.
> - Because those averages can be fractions, flip the signs of the actual differences at random many times. The `sign_flip_p` function above assumes only −1, 0, and +1.
> - Report every seed's score, and evaluate once on an unused test set.
> - Limit the claim to these implementations, this dataset, and this training setup.
>
> Question-level or image-level resampling describes uncertainty from **which examples were tested**. Seed spread describes variation between **training runs**. Report both.

---

### Retention Anchors

**Decision triggers**

| When you think... | Do this |
| --- | --- |
| "This demo looks great." | Run every planned test question |
| "A different metric looks better." | Label it exploratory |
| "The average went up." | Count wins and losses, then apply the planned rule |
| "It did not reach significance." | Say "not shown", not "no difference" |

**Invariants (things that must stay true)**

- The plan precedes the test results.
- Variants answer the same question IDs under one scorer.
- Every reported number traces back to logs and a manifest.
- Every claim states its tested data, models, and configuration.

**Error traps:** selecting examples, tuning on test data, silently dropping failures, comparing unequal budgets or precision, and treating a successful rerun as proof of generalization.

**One-line memory:** *decide the rule, then look; report what happened, where it holds, and what remains unknown.*
