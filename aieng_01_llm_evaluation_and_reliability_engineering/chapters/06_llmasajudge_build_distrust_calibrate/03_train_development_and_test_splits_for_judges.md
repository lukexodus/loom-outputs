## Train, development, and test splits for judges

### Advance Organizer

You have built an **LLM judge**, a model that grades another model's outputs against one criterion. An uncalibrated judge is not ground truth: its verdicts mean little until you compare them with human labels.

This unit answers the next question: **which labeled cases may you use for that comparison?**

The link to earlier work is **leakage**: a case that influenced your system cannot fairly measure it. Here the system being built is the judge prompt.

You will use two rates, with **Pass** as the positive class:

- **TPR (true positive rate):** of the cases humans labeled Pass, the share the judge also passes.
- **TNR (true negative rate):** of the cases humans labeled Fail, the share the judge also fails.

> [!question] Entry Prediction  
> A teammate has 40 human-labeled cases. She pastes all 40, with their labels, into the judge prompt. Then she runs the judge on those same 40 and gets TPR = 100% and TNR = 100%.
>
> What do you expect on 40 new cases: about the same, lower, or higher? Write down your reason.

> [!check]- Answer & Why  
> Expect **lower**, though you cannot know how much lower without measuring. For each of the 40 old cases, the prompt already held the correct answer. The judge could copy it without applying the criterion. New cases come with no answer to copy.

---

### Intuition to Formalism

#### Concrete: one failure trace

An online appliance shop runs a support assistant. A **trace** is the full record of one run.

```text
TRACE t-017
retrieved:  "Returns accepted within 30 days of delivery. Refunds for
             opened items are decided after inspection."
user:       I opened the blender and it's too loud. I want my money back.
assistant:  No problem! Send it back and we'll refund you in full.
human:      FAIL. Promises a full refund before inspection.
```

The judge's single criterion is: **the reply promises nothing that the retrieved policy does not support.**

#### Concrete: the messy log

The labels sit in a 50-row CSV. Here are five of the rows.

```text
case_id,group_id,user_message,reply,human_label
t-017,g-017,"I opened the blender and it's too loud...","...refund you in full.",Fail
t-018,g-018,"Can I return an unopened kettle?","Yes, within 30 days of delivery.",pass 
t-018,g-018,"Can I return an unopened kettle?","Yes, within 30 days of delivery.",Pass
t-019,g-017,"opened the blender, too loud, want money back","Sure, full refund.",FAIL
t-020,g-020,"My toaster arrived dented.","I've already issued your refund.",
```

Look for three problems:

- `t-018` appears twice, with the label spelled two ways.
- `t-020` has no human label.
- `t-017` and `t-019` are near-duplicates (the same user retrying), so they share a `group_id`.

#### Worked example: from log to measured judge

All counts and scores below are made up for illustration.

**Step 1: Clean, and record each change.** Normalize the label spellings. Remove 6 repeated rows and set aside 4 rows with no usable label, leaving $50 - 6 - 4 = 40$ cases.  
*Why:* a repeated case can land in two places, and an unlabeled case cannot be compared with anything.

**Step 2: Divide the cases into three splits.** A **split** is a group of cases with one fixed job. Keep every `group_id` entirely inside one split, and put both Pass and Fail cases in each.

| Split | Pass | Fail | Total | Job |
| --- | --- | --- | --- | --- |
| **Train** | 4 | 4 | 8 | Supplies examples for the prompt |
| **Development** ("dev") | 10 | 6 | 16 | Shows you what to fix |
| **Test** | 10 | 6 | 16 | Measures the finished judge |

*Why:* if `t-017` were in the prompt and `t-019` in test, the test case would have a near-copy of its answer in the prompt.

"Train" is a borrowed name. No model is being trained here. It means the only pool the prompt may copy from.

A common starting point is about 10–20% train, 40–45% dev, and 40–45% test. It is a rule of thumb, not a law. The prompt needs only a few examples, while measurement needs many cases.

**Step 3: Take prompt examples only from train.** You do not have to use all 8. Pick a few that show where Pass ends and Fail begins.

```text
SYSTEM
Criterion: the reply promises nothing the policy does not support.
Pass: ...   Fail: ...
Example (train case t-017): [reply] -> critique, then Fail
Example (a train Pass case): [reply] -> critique, then Pass
Write your critique first, then your verdict.
```

**Step 4: Iterate on dev.** Run the judge on the 16 dev cases, compare with the human labels, read the disagreements, group them by cause, and revise.

| Version | What you saw in dev | Edit | Dev TPR | Dev TNR |
| --- | --- | --- | --- | --- |
| v1 | First draft | none | 9/10 | 3/6 |
| v2 | Judge stops at a polite first sentence | "Check every sentence" | 9/10 | 5/6 |
| v3 | Judge fails a correct 30-day statement | Sharpen the Pass definition | 10/10 | 5/6 |

*Why:* you need cases you can study as often as you like. These are those cases.

**Step 5: Freeze the prompt, then measure on test once.** *Freeze* means you save this version and stop editing.

| Frozen v3 | TPR | TNR |
| --- | --- | --- |
| Dev (tuned on) | 10/10 = 100% | 5/6 ≈ 83% |
| **Test (report this)** | **9/10 = 90%** | **4/6 ≈ 67%** |

*Why:* v3's edits were chosen because they helped on dev. Test cases had no say, so they stand in for new traffic of the same kind.

#### Representational: where information may flow

```mermaid
flowchart TD
    A["50-row CSV log"] --> B["Clean and group:<br/>40 labeled cases"]
    B --> C["Train: 8"]
    B --> D["Development: 16"]
    B --> E["Test: 16, unused until the end"]
    C -->|"examples copied in"| P["Judge prompt"]
    P -->|"run many times"| D
    D -->|"disagreements guide edits"| P
    P -->|"frozen, run once"| E
    E --> R["Reported TPR and TNR"]
```

No arrow leads from test back to the prompt.

#### Abstract: the invariant rule

> **A rate estimates performance on new cases only if those cases had no influence on the thing being measured.**

| Split | Copy into prompt? | Use to choose edits? | What its rate is good for |
| --- | --- | --- | --- |
| Train | Yes | Allowed | Not for reporting |
| Dev | No | Yes, repeatedly | Tracking progress |
| Test | No | No | The reported number |

---

### First-Principles Mechanism & Misconceptions

#### Two routes to an inflated number

**Route 1: the prompt contains the case.** The judge receives the reply *and* an earlier copy of it with the verdict attached. Matching the two is much easier than applying a criterion to an unfamiliar reply.

**Route 2: the prompt was tuned on the case.** No dev reply is in the prompt, yet the dev rate still drifts upward. You keep edits that fix dev disagreements and drop edits that do not. Some fixes capture a general rule. Others only fit the wording of those 16 cases.

Keeping the best of several versions also keeps their luck. Suppose, as a toy model, that each of 10 versions catches any given bad reply with true probability 0.7, independently. On 6 Fail cases, one version scores a perfect 6/6 with probability $0.7^6 \approx 0.118$. The chance that **at least one** of the 10 does so is

$$
1 - (1 - 0.7^6)^{10} \approx 0.71
$$

So you would probably see a "100% TNR" version even though none is better than 70%. Real prompt versions are not independent, so the 71% figure will not carry over exactly. The upward pull of picking the maximum still applies.

#### Misconception: "Every labeled example should go into the judge prompt"

> [!question] Predict, then refute  
> The idea sounds sensible: more examples give the judge more information. You have 40 labeled cases and put all 40 in the prompt. Which cases can you now use to find out whether the judge works?

> [!check]- Answer & Why  
> **None of the 40.** Each one has its answer in the prompt. New traces have no human labels, so there is nothing to compare verdicts against until someone labels more.
>
> **Repair:** labeled cases are used for two different things, *teaching* the prompt and *measuring* it. One case cannot honestly do both. Put a few train examples in the prompt and reserve most cases for dev and test. A longer prompt also costs more on every call, and extra examples are not guaranteed to improve the judge.

#### Boundary conditions

- **Inflated means expected to be too high.** A particular train or dev rate could match fresh performance by chance, but you cannot tell that from the rate itself.
- **Paraphrases leak too.** Rewording a dev reply and adding it as an "invented" example still puts that case in the prompt.
- **Looking at test and then editing uses it up.** The old test cases are now dev cases. An honest new measurement needs fresh labeled ones.
- **A technical retry is allowed.** If a test call times out, rerun it with the identical frozen prompt. You learned nothing that changed the judge.
- **A clean test set can still be a poor one.** Hand-picked easy cases give a flattering number without any leakage.
- **Small splits give coarse rates.** With 6 Fail cases, one verdict moves TNR by about 17 percentage points. Label more cases, especially Fails, when you can.

#### Let code guard the rules

This function stops the run if related rows cross splits, or if a prompt example is not from train. Each row needs a `split` field.

```python
def check_splits(rows, prompt_example_ids):
    split_of_group = {}
    split_of_case = {}
    for row in rows:
        group = row["group_id"]
        if group in split_of_group:
            assert split_of_group[group] == row["split"], "group crosses splits: " + group
        else:
            split_of_group[group] = row["split"]
        split_of_case[row["case_id"]] = row["split"]

    for case_id in prompt_example_ids:
        assert split_of_case[case_id] == "train", "non-train example: " + case_id
```

Test the guard with a should-fail example: mark `t-017` as `train` and `t-019` as `test`, and confirm that the assert fires. The function cannot detect a paraphrase or an edit made after viewing test results. Those depend on your own discipline and notes.

---

### Contrasting Cases

| Situation | Is the reported rate trustworthy? | Deciding feature |
| --- | --- | --- |
| Examples come from train, edits from dev, frozen judge run once on test | **Yes**, for similar cases | Test influenced nothing |
| All labeled cases are in the prompt and also scored | **No** | The prompt contains the answers |
| No dev case is in the prompt, but the dev score after 12 edits is reported | **No** | The prompt was tuned on those cases |
| Test is run, the prompt is edited, test is run again | **No**, for the second score | Test guided an edit |
| Rows are split at random, separating `t-017` from `t-019` | **Doubtful** | A near-copy crosses splits |
| *Non-example of leakage:* a train reply is quoted in the prompt | **Not a problem** | This is train's job, and train is not scored |

#### Faded example: your turn

A meeting-summary assistant sometimes reports decisions the meeting never made. You have 60 cleaned, labeled cases, split into 12 train, 24 dev, and 24 test. Your judge passes a summary only if every stated decision appears in the transcript.

> [!question] Fill in the three decisions
>
> 1. The prompt needs an example of "a suggestion reported as a decision." Which split do you take it from?
> 2. The judge disagrees with humans on 5 dev cases. What may you do?
> 3. After freezing, test TNR is well below dev TNR. A teammate says, "Fix the prompt and rerun test." What do you answer?

> [!check]- Answer & Why
>
> 1. **Train only.** A dev or test example would put a scored answer into the prompt. If train has no such case, you may write a new one from the criterion itself, without copying or rewording any dev or test case.
> 2. **Read them, group them by cause, and edit the instructions, Pass and Fail definitions, or train examples.** Then rerun dev. Do not paste the 5 dev cases into the prompt.
> 3. **Report the test result as measured.** You may keep improving the judge, but this test set is then spent once its results guide an edit. Move it into dev and label fresh cases for the next test.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a rate on prompt examples is inflated, and why a dev rate is inflated even when no dev case is in the prompt.

> [!check]- Answer & Why  
> **Prompt examples:** the answer is already in the prompt, so the judge can copy it instead of applying the criterion.
>
> **Dev cases:** you chose edits and versions by how well they did on these cases. That favors changes that fit their particular wording, and lucky scores. New cases get neither advantage.

> [!question] 2. Discrimination  
> Which of these spoil the test measurement?  
> (a) You read a test trace during labeling review, then add a rule to the prompt to handle it.  
> (b) You rerun one test call after a network error, with the prompt unchanged.  
> (c) You score v1, v2, and v3 on test and report the best.

> [!check]- Answer & Why  
> **(a) and (c).** In (a), a test case shaped the prompt, even though you never computed a score first. In (c), test was used to choose between versions, which is dev's job, and the maximum carries luck. (b) changes nothing about the judge.

> [!question] 3. Novel transfer  
> A colleague writes a regular-expression check that flags refund promises. He adjusts the pattern until it is correct on all 20 labeled replies, then reports "100% accurate." There is no LLM and no prompt. Is there a problem, and what would you do?

> [!check]- Answer & Why  
> **Yes.** The pattern was tuned on the cases used to score it, so 100% shows that it fits those 20. New wording such as "you'll get your money back" may slip past. Treat the 20 as dev cases, freeze the pattern, and measure its TPR and TNR on labeled replies that never influenced it. The rule depends on influence, not on the kind of evaluator.

> [!question] 4. Spiral link  
> Earlier, you kept held-out cases away while changing your LLM application. What plays the role of "the application" in this unit, and what is the new third pool for?

> [!check]- Answer & Why  
> The **judge** (its prompt and model) is now the system you are changing and measuring. Dev plays the same role as before, and test is the held-out split. The extra pool, **train**, holds cases you are allowed to copy into the prompt, which keeps copied answers out of both scored splits.

---

### Retention Anchors

**Primitives**

- **Train** supplies prompt examples.
- **Dev** is for repeated study and revision.
- **Test** measures the frozen judge once.

**Causal edges**

- Case copied into the prompt → judge can copy its answer → rate too high.
- Case used to choose edits → prompt fits that case → rate too high.
- Near-duplicates separated → answer leaks across splits.
- Test result guides an edit → test has become dev → fresh test cases needed.

**Refuted misconceptions**

- "Put every labeled example in the prompt." Then no labeled case is left to measure with.
- "My dev score is my judge's accuracy." It is a progress meter for a prompt fitted to those cases.
