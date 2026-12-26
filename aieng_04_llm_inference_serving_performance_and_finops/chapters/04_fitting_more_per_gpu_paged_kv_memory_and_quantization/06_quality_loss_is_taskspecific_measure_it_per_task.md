## Quality Loss Is Task-Specific: Measure It per Task

### Advance Organizer

**Where you are.** This chapter is about fitting more onto one GPU (graphics processor). Paged KV memory cut wasted cache space, and quantization cut the bytes each weight takes.

**One-sentence refresher.** Quantization stores each weight in fewer bits using scale-and-round, so INT4 (a 4-bit whole number) needs about a quarter of the weight bytes of BF16 (a 16-bit decimal-point format), plus some overhead, and the rounding slightly changes what the model computes.

**The problem this unit solves.** Memory and speed gains show up in your numbers right away. Lost answer quality doesn't. You need a way to find *which kinds of work* got worse.

> [!question] Entry Prediction  
> You run 1,000 test requests through a model twice. BF16 gets 93.0% acceptable answers and INT4 gets 90.8%. The requests cover three tasks: labelling support tickets, pulling fields out of invoices, and calculating refunds.
>
> What happened to refund calculation?
>
> - **A.** It lost about 2 percentage points, like everything else.
> - **B.** It lost much more than 2 points.
> - **C.** These two numbers can't tell you.
>
> Commit to one, and say why.

> [!check]- Answer & Why  
> **C.** The 2.2-point gap (a *percentage point* is the plain difference between two percentages) is a blend of all 1,000 requests. Many different per-task results produce the same blend: three small drops, or two tasks unchanged and one badly damaged. You have to split the number before you can answer. In the worked example below, the second case is what happens.

### Concrete-to-Abstract Model

#### A green dashboard with a blind spot

You replay one refund request through both versions of an 8-billion-weight model. The gateway (the single entry point that receives requests and forwards them to models) logs this. The numbers are illustrative.

```json
{"id":"r-101","precision":"BF16","status":200,"ttft_ms":420,"tpot_ms":19,"output_tokens":201}
{"id":"r-101","precision":"INT4","status":200,"ttft_ms":390,"tpot_ms":7,"output_tokens":201}
```

Using E2E = TTFT + (output tokens − 1) × TPOT:

- BF16: $420 + 200 \times 19 = 4{,}220$ ms
- INT4: $390 + 200 \times 7 = 1{,}790$ ms

The decode speed-up makes sense. Each output token requires reading the weights from memory, and they shrank from $8 \times 10^9 \times 2 = 16$ GB to a nominal $8 \times 10^9 \times 0.5 = 4$ GB, plus overhead. TTFT moved much less, because prefill is limited mostly by compute.

Now look for the field that says whether the refund amount was **correct**. There isn't one. A wrong answer still returns status 200, and it may arrive faster.

#### One compression, unequal damage

<!-- tapestry-visual:start id=ch04.it06.v1 -->
![Two versions of one photograph. In the compressed version the blue sky looks almost identical to the original, but the small lettering on a shop sign has become unreadable blocks.](Attachments/ch04_it06_v1.png)
*The same compression is applied everywhere, but the damage is not the same everywhere.*
<!-- tapestry-visual:end id=ch04.it06.v1 -->

**How the analogy maps.** The single compression setting is INT4 applied to the model. The **Sky looks unchanged** region is a task that keeps its pass rate. The **Lettering unreadable** region is a task that depends on fine distinctions and gets worse.

**Where it breaks.** In a picture, you can see the damage at a glance, and you can guess that small detail will suffer first. A damaged model still writes fluent, confident text, and you can't reliably guess the weak task in advance. You have to test for it.

#### Split the score into task slices

Start with a **test set**: a fixed list of inputs, each with a **pass check**, which is a rule that decides whether an answer is acceptable.

A **per-task evaluation slice** is the part of the test set that belongs to one task. Each slice gets its own pass check and its own pass rate (passed ÷ total).

| Slice | Workflow class | Pass check |
| --- | --- | --- |
| Ticket labelling | Interactive | Label equals the expected label |
| Invoice field extraction | Batch | Output parses as JSON and every field matches |
| Refund calculation | Multi-step agent | Final amount equals the expected amount |

This is the lesson from *Why Average Tokens/sec Hides the User's Wait*, applied to quality. There, one speed average hid the slow requests. Here, one pass rate can hide the damaged task.

#### Pair the answers item by item

A **paired comparison** sends the *identical* input to both models and compares the two results for that one item. Every item lands in one of four boxes:

|  | INT4 passes | INT4 fails |
| --- | --- | --- |
| **BF16 passes** | both pass | **broke** |
| **BF16 fails** | **fixed** | both fail |

A **flip** is an item in the *broke* or *fixed* box. Change only the weight precision:

- Keep the same input text, prompt wording and `max_tokens`.
- Keep the KV-cache precision the same, since it is a separate setting.
- Turn off random token picking, so the model always takes its top-scoring next token (called *greedy decoding*).
- Run BF16 against itself once. Even with greedy decoding, small run-to-run differences in arithmetic can cause a few flips, and this tells you how many to treat as background noise.

```mermaid
flowchart LR
    S["Test items tagged by task"] --> A["BF16 model"]
    S --> B["INT4 model"]
    A --> C["Same pass check for both"]
    B --> C
    C --> D["Pair results by item ID"]
    D --> E["Four boxes per task"]
    E --> F["Read the flipped answers"]
```

#### Why one setting can hurt tasks differently

At each step, the model gives every possible next token a score. Rounding the weights nudges those scores.

- **Wide lead:** `billing` scores 9.0 and `shipping` scores 3.0. A small nudge leaves `billing` on top.
- **Close call:** `1250` scores 5.1 and `1350` scores 4.9. A small nudge can swap them.

```mermaid
flowchart TD
    R["Weights rounded to 4 bits"] --> N["Next-token scores shift slightly"]
    N --> Q{"Top choice far ahead?"}
    Q -- "Yes" --> K["Same token picked"]
    Q -- "No" --> T["Different token may be picked"]
    T --> L["That token is fed back as input"]
    L --> M["The rest of the answer can diverge"]
```

[Inference] A task with long chains of dependent steps gives more chances for one close call to derail the answer, while picking one of five labels gives fewer. Treat this as a guess about where to look. Which task actually suffers depends on the model, the quantization method and your inputs.

> **Invariant:** hold the input and the pass check fixed, change one thing (precision), and report the result **separately for each task**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example, steps 1–2: build the table

The test set has 1,000 items: 800 labelling, 100 extraction and 100 refund calculation.

**Step 1: run both models and save every raw answer.** *Why:* you will need to read them, and you may need to re-check them without generating them again.

**Step 2: pair by item ID and count the boxes per task.** *Why:* two pass rates show the net change only. The boxes show how many answers actually moved.

| Task | Items | Both pass | Broke | Fixed | Both fail | BF16 | INT4 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Labelling | 800 | 751 | 9 | 7 | 33 | 95.0% | 94.75% |
| Extraction | 100 | 86 | 4 | 2 | 8 | 90.0% | 88.0% |
| Refunds | 100 | 58 | 22 | 4 | 16 | 80.0% | 62.0% |

Check one row. For refunds, BF16 passes = both pass + broke = $58 + 22 = 80$. INT4 passes = both pass + fixed = $58 + 4 = 62$.

The same counting as a script, assuming one JSON record per line:

```python
import json

counts = {}

with open("paired_results.jsonl") as f:
    for line in f:
        r = json.loads(line)  # keys: id, task, bf16_pass, int4_pass
        task = r["task"]
        if task not in counts:
            counts[task] = {"both_pass": 0, "broke": 0, "fixed": 0, "both_fail": 0}

        if r["bf16_pass"] and r["int4_pass"]:
            counts[task]["both_pass"] += 1
        elif r["bf16_pass"]:
            counts[task]["broke"] += 1
        elif r["int4_pass"]:
            counts[task]["fixed"] += 1
        else:
            counts[task]["both_fail"] += 1

for task, c in counts.items():
    total = sum(c.values())
    bf16 = (c["both_pass"] + c["broke"]) / total
    int4 = (c["both_pass"] + c["fixed"]) / total
    print(task, total, f"{bf16:.1%}", f"{int4:.1%}", c["broke"], c["fixed"])
```

#### Step 3: compare with the noise

The BF16-against-BF16 rerun flipped 1 labelling item, 0 extraction items and 1 refund item. *Why this matters:* 22 broken refund answers are far beyond that background. The extraction change is a net of only 2 items out of 100, which is weak evidence either way, so collect more extraction items before reading much into it.

#### Step 4: read the answers that flipped

**Inspecting answers that flip** means putting the BF16 and INT4 text side by side and writing down *what* went wrong. The 22 broken refunds sort like this:

| What the INT4 answer did | Count |
| --- | --- |
| Made an arithmetic slip in a middle step | 12 |
| Skipped a rule in the request, such as a restocking fee | 7 |
| Gave the right amount in another format, which the check rejected | 3 |

*Why this matters:* the last 3 are faults in your pass check, not in the model. Fix the check to compare amounts as numbers, then re-check **both** models' saved answers. Here BF16 stays at 80, and INT4 rises to 65, with 19 broke and 4 fixed.

Read the fixed items too. They tell you whether INT4 is truly better on some cases or simply landed differently on close calls.

#### Step 5: report per task

- Labelling: 95.0% → 94.75%, barely moved.
- Extraction: 90% → 88%, small and uncertain.
- Refunds: 80% → 65%, down **15 points**.

> [!question] Faded Step: finish a fourth slice  
> A database-query writing task has 200 items. BF16 passes 170. The paired count shows 31 broke and 5 fixed. The same-model rerun flips 2.
>
> 1. What is INT4's pass rate?
> 2. What is the change in points?
> 3. What share of BF16's correct answers did INT4 break?
> 4. What do you do next?

> [!check]- Answer & Why
>
> 1. INT4 passes $170 - 31 + 5 = 144$, so $144 \div 200 = 72\%$. Start from BF16's passes, remove the broken ones and add the fixed ones.
> 2. BF16 is $170 \div 200 = 85\%$, so the change is **−13 points**.
> 3. $31 \div 170 \approx 18.2\%$. The bottom number is 170 because only answers that passed under BF16 can break.
> 4. Read the 31 broken answers (and the 5 fixed ones), group them by failure kind and confirm the pass check is fair. 31 is far above the rerun's 2 flips, so this is unlikely to be noise.

#### Misconception repair

**"4-bit quantization degrades all tasks uniformly."** It did not here. One setting produced changes of 0.25, 2 and 15 points. The opposite shortcut, "maths always breaks and labelling is always safe," is also unsupported. A labelling task with many near-identical categories has many close calls and could suffer.

**"One benchmark average shows whether quantization is safe."** The average depends on the **task mix**, meaning each task's share of the items:

$$
\text{overall} = \sum (\text{task share} \times \text{task pass rate})
$$

Keep the corrected per-task results and change only the shares:

| Shares (labelling / extraction / refunds) | BF16 | INT4 | Drop |
| --- | --- | --- | --- |
| 80 / 10 / 10 | 93.0% | 91.1% | 1.9 points |
| 20 / 20 / 60 | 85.0% | 75.6% | about 9.5 points |

The models behaved the same in both rows. Only the mix changed. A public benchmark has its own mix and may not include your task at all.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A legal-help service has two tasks. A colleague reports: "BF16 and INT4 both score 92.5% on 1,000 items, so INT4 changes nothing."
>
| Task | Items | BF16 passes | INT4 passes |
| --- | --- | --- | --- |
| Route a question to a department | 900 | 837 | 855 |
| Extract deadlines from contracts | 100 | 88 | 70 |
>
> 1. Check the claim.
> 2. Explain how one precision change can affect two tasks so differently.
> 3. List what you would do before trusting these results.

> [!check]- Answer & Why  
> **1. The claim is false.** The totals match: $837 + 88 = 925$ and $855 + 70 = 925$. But routing rose from 93% to 95%, while deadline extraction fell from 88% to 70%, an 18-point drop. A gain on the large slice cancelled a loss on the small one.
>
> **2. Cause.** Rounding shifts next-token scores slightly. Where the top token has a wide lead, the choice stays the same. Where the lead is small, it can change, and the new token feeds into everything generated after it. Tasks differ in how often their answers depend on such close calls. [Inference] You can't read that reliably from a task's name, which is why you measure.
>
> **3. Before trusting it:**
>
> - Pair by item ID and count broke and fixed for each task. These totals show net change only, so flips may be far more numerous.
> - Run BF16 against itself to size the noise.
> - Read the flipped answers, especially the broken deadlines, since a wrong date can look completely plausible.
> - Check that the pass rule is fair, and that routing's apparent gain isn't noise or a checking fault.
> - Confirm that only the weight precision changed between runs.

### Retention Anchors

**Core primitives**

- **Task slice:** one task's items, with its own pass check and pass rate.
- **Paired comparison:** identical input, both models, four boxes.
- **Flip:** an item that broke or got fixed. Read it.

**Causal edges**

- Rounded weights → shifted token scores → close calls may change → later text can diverge.
- Unequal per-task damage + blended average → a serious drop can look small or vanish.
- Status 200 and fast TPOT → the request was served, with no evidence the answer was right.

**Boundary conditions**

- Results apply to *this* model, quantization method, test set and check. Change one of them and measure again.
- A small net change can hide many flips.
- A few items' difference on a small slice may be noise.
- A task missing from your test set is a task you know nothing about.

**Next:** you'll choose a precision by weighing these per-task results together with memory and speed.
