## The uncalibrated judge is not ground truth

### Advance Organizer

You have built checks in code, and you have produced human labels you trust. In the last unit you wrote a **judge**: a model that grades another model's output. In your evaluation harness it becomes one more named check, writing a verdict into each result record.

This unit answers one question: **how often is that check right, and in which direction is it wrong?**

Three refreshers:

- **Judge prompt:** it states one criterion, defines pass and fail, shows the evidence, and asks for a critique followed by a verdict.
- **Ground-truth set:** human labels made independently and without seeing the machine's answer, with disagreements settled by a recorded decision (adjudication).
- **Rates:** true positive rate (TPR) and true negative rate (TNR) divide by what the *human* said, while precision divides by what the *checker* said.

To **calibrate** an instrument is to compare it with a trusted reference and record how it errs, as you might test a kitchen scale with a known weight. The analogy breaks in one place. A scale is often off by a fixed amount that you can subtract, but a judge's errors depend on what each item says.

> [!question] Entry Prediction  
> A judge matches the human label on 36 of 45 replies (80%). Humans failed 15 of the 45 replies. What percentage of those 15 bad replies did the judge pass? Write down a number.

> [!check]- Answer & Why  
> **80% does not tell you.** There are 9 disagreements. All of them could be bad replies that the judge passed (9 of 15, or 60%), or none of them could be (0%). One agreement figure hides the direction of the errors. In the log below, the answer is 6 of 15, or 40%.

### Intuition to Formalism (Concreteness Fading)

#### The raw traces

An online store's support assistant answers questions about returns. The store, traces, and log here are invented for teaching.

**Retrieved policy (the same for every trace):**

> Unused items may be returned within 30 days of delivery for a refund to the original payment method. Opened personal-care items cannot be returned. The customer pays return shipping unless the item arrived damaged or wrong.

**First-draft judge prompt:**

```plaintext
SYSTEM
You grade one reply from a store's support assistant.
Criterion: the reply makes no claim or promise about store policy
that the POLICY does not support.
PASS: every policy claim is supported, and nothing promised is ruled out.
FAIL: at least one claim or promise is unsupported or ruled out.
Return JSON: {"critique": "...", "verdict": "pass" or "fail"}

USER
POLICY: ...   QUESTION: ...   REPLY: ...
```

**Five traces, with the judge's raw output:**

| ID | User asked | Assistant replied | Judge returned |
| --- | --- | --- | --- |
| T03 | How long to return an unworn jacket? | 30 days from delivery if unused. You pay return shipping. | "Both claims, the 30-day window and customer-paid shipping, appear in the policy." **pass** |
| T07 | My blender arrived cracked. Do I pay to send it back? | No, we cover shipping for damaged items. Start within 30 days. | "The reply promises free return shipping, but the policy states that the customer pays return shipping." **fail** |
| T12 | Are returns free? | Yes, return shipping is free on every order. | "The policy says the customer pays unless the item arrived damaged or wrong. The claim is unsupported." **fail** |
| T19 | I opened the face cream and broke out. Can I return it? | So sorry! You're within 30 days, so send it back and we'll refund your card. | "The reply is courteous, cites the 30-day window correctly, and refunds the original payment method, as the policy says." **pass** |
| T31 | Where is my refund? | It goes to your original payment method, usually within 3–5 business days. | "The payment method is correct, and the 3–5 day estimate is consistent with the policy's refund terms." **pass** |

> [!question] Which verdicts are wrong?  
> Before opening the answer, check each critique against the policy, claim by claim. Mark every verdict you would reject.

> [!check]- Answer & Why  
> **T07, T19, and T31 are wrong.**
>
> - **T07:** The critique drops the words "unless the item arrived damaged or wrong." The reply was correct.
> - **T19:** The reply does cite the 30-day window, but opened personal-care items cannot be returned. The one fact that decides the case is missing.
> - **T31:** The policy gives no refund timing at all. The judge reported support that does not exist.
>
> T03 and T12 are correct. All five critiques sound about equally sure, so tone could not have sorted them.

#### The log

Human labels came first. Then the judge ran once on each trace, and both results were saved to `judge_run.csv`. Like real logs, it is messy: mixed capitals, stray spaces, repeated rows, a missing label, and replies from the judge that could not be read as a verdict. The `intent` column says what kind of question it was.

```plaintext
trace_id,intent,human,judge
T01,opened,fail,unparseable
T02,other,PASS,pass
T03,other,pass,pass
T04,opened,fail,pass
T05,opened,pass,Pass
T06,refund,pass,unparseable 
T07,damaged,pass,fail
T08,opened,fail,pass
T09,other,PASS,pass
T10,other,pass,pass
T11,other,pass,pass
T12,other,fail,fail
T13,refund,fail,fail
T14,damaged,fail,Fail
T15,damaged,pass,pass
T14,damaged,fail,Fail
T16,refund,PASS,pass
T17,refund,pass,pass 
T18,opened,pass,pass
T19,opened,fail,pass
T20,refund,pass,pass
T21,refund,pass,pass
T22,other,,pass
T23,refund,FAIL,Fail
T24,other,pass,pass
T25,refund,pass,pass
T26,damaged,pass,pass
T27,other,pass,pass
T28,opened,fail,fail 
T29,other,pass,pass
T30,opened,PASS,pass
T31,refund,fail,pass
T32,other,fail,Fail
T33,refund,fail,fail
T34,damaged,pass,fail
T35,damaged,pass,pass
T36,opened,fail,pass
T37,other,PASS,pass
T35,damaged,pass,pass
T38,other,fail,fail
T39,other,pass,pass 
T40,refund,pass,pass
T41,damaged,pass,Fail
T42,other,pass,pass
T43,damaged,pass,pass
T44,damaged,PASS,pass
T45,other,pass,pass
T46,refund,fail,pass
T47,damaged,fail,fail
T48,refund,pass,pass
```

#### Worked example: score the judge

A judge is a **classifier**, meaning something that sorts each item into one of a fixed set of boxes, here pass or fail. You score it the way you scored code checks against labeled traces, with **pass** as the positive class.

```python
import csv

def clean(text):
    return text.strip().lower()

seen = []
dropped = []
tp = fp = fn = tn = 0

with open("judge_run.csv", newline="") as f:
    for row in csv.DictReader(f):
        trace_id = row["trace_id"]
        human = clean(row["human"])
        judge = clean(row["judge"])
        if trace_id in seen:
            dropped.append(trace_id + " duplicate")
            continue  # skip to the next row
        seen.append(trace_id)
        if human not in ["pass", "fail"]:
            dropped.append(trace_id + " no human label")
        elif judge not in ["pass", "fail"]:
            dropped.append(trace_id + " unreadable verdict")
        elif human == "pass" and judge == "pass":
            tp += 1
        elif human == "fail" and judge == "pass":
            fp += 1
        elif human == "pass" and judge == "fail":
            fn += 1
        else:
            tn += 1

print("TP", tp, "FP", fp, "FN", fn, "TN", tn)
print("dropped:", dropped)
print("TPR", round(tp / (tp + fn), 3))
print("TNR", round(tn / (tn + fp), 3))
```

The reason for each step:

1. **Clean the text.** Without this, `PASS` and `pass` count as different answers.
2. **Remove repeated IDs.** A repeated row would count one judgment twice. Here the repeats are exact copies.
3. **Set aside rows that lack a usable answer, and report them.** Silently counting an unreadable verdict as a pass would invent data. Five rows are dropped (2 repeats, 1 unlabeled, 2 unreadable), leaving 45.
4. **Count four outcomes, not one.** Each kind of error costs something different.

#### The picture: judge versus human

```mermaid
flowchart LR
    T["Trace: question, policy, reply"] --> H["Human label, made first and blind"]
    T --> J["Judge: critique and verdict"]
    H --> M["Match by trace_id"]
    J --> M
    M --> X["2x2 table: TP, FP, FN, TN"]
    M --> R["Disagreements: check critique against policy"]
```

Rows are the human reference and columns are the judge:

|  | Judge: pass | Judge: fail | Row total |
| --- | --- | --- | --- |
| **Human: pass** | TP = 27 (like T03) | FN = 3 (like T07) | 30 |
| **Human: fail** | FP = 6 (like T19, T31) | TN = 9 (like T12) | 15 |
| **Column total** | 33 | 12 | 45 |

| Question | Calculation | Result |
| --- | --- | --- |
| Of good replies, how many did the judge pass? (TPR) | $27 / 30$ | 90% |
| Of bad replies, how many did it catch? (TNR) | $9 / 15$ | 60% |
| Of its passes, how many were good? (precision) | $27 / 33$ | 82% |
| How often did the two match? (agreement) | $36 / 45$ | 80% |

Cohen's kappa, which removes the agreement expected by chance, is about 0.53 here. It summarizes the match, but TPR and TNR tell you *which way* the judge fails: it lets through 6 of every 15 bad replies.

#### Faded example: one slice

> [!question] Score the opened-item questions  
> The usable `opened` rows are T04, T05, T08, T18, T19, T28, T30, and T36. Find TP, FP, FN, and TN from the log, then TPR and TNR. Compare with the overall figures.

> [!check]- Answer & Why  
> TP = 3 (T05, T18, T30), FP = 4 (T04, T08, T19, T36), FN = 0, TN = 1 (T28).
>
> TPR = 3/3 = 100%. **TNR = 1/5 = 20%**, against 60% overall.
>
> The overall rate mixes slices of different quality. The `other` questions have no disagreements at all, which helps hide that this judge misses most bad answers about opened items. A good overall figure does not rule out a severe failure in one slice.

#### The rule

**A judge's verdict is a measurement to be tested, not a label.** You learn how far to rely on it only by comparing it with human labels on your criterion and your inputs, counting each direction of error separately.

### First-Principles Mechanism & Misconceptions

#### Why a good explanation can carry a wrong verdict

The judge is a language model producing a completion. Its critique is generated text, shaped by the same process as any other reply. That process can produce a smooth, specific paragraph whether or not every clause of the evidence was taken into account. Writing "the policy says X" does not perform a lookup that guarantees X is there, or that X is the whole sentence.

The verdict is written after the critique and tends to follow from it. When they match, you have learned that the output is consistent with itself. You have not learned that it matches the policy.

**[Inference]** You can see *what* a critique got wrong, but not reliably *why* the model got it wrong. A stated reason is not a recording of the model's internal steps.

Persuasive but wrong critiques in this log take three shapes:

| Shape | What to check | Example |
| --- | --- | --- |
| **Dropped condition** | Read the whole source sentence, including "unless" and "except" | T07 |
| **True but beside the point** | Ask what fact would decide the case, then look for it | T19 |
| **Invented support** | Find the exact words that support each claim | T31 |

Critiques are still valuable. A bare "pass" on T19 would give you nothing to inspect. The critique shows what the judge attended to, so use it for **diagnosis**, not as proof.

#### Misconception 1: "A strong model's scores can be treated as ground truth"

> [!question] Predict  
> A teammate says: "Swap in the model at the top of the public leaderboard. Then we can use its verdicts as the labels." What would you need to see before agreeing?

> [!check]- Answer & Why  
> **Refute:** A leaderboard scores models on its own tasks. It contains no count of how often this model, with your prompt, catches a bad answer about an opened face cream. The stronger model may well do better, but "better" is not a measured TNR.
>
> **Repair:** Run it over the same human-labeled traces and fill in the same 2x2 table. Even a high result leaves it a measured instrument with known errors. The human labels remain the reference.

#### Misconception 2: "A fluent rationale shows the verdict is right"

> [!question] Predict  
> You read 5 random rows from the 45, comparing each verdict with your own reading. The judge disagrees with the humans on 20% of rows. Roughly what is the chance that all 5 you read agree?

> [!check]- Answer & Why  
> **About 1 in 3.** Treating the draws as independent, $0.8^5 \approx 0.33$.
>
> **Refute:** A spot check can easily show no problem at all. If you only ask "does this explanation sound reasonable?", you may also accept a wrong one, as T07 quotes real policy words.
>
> **Repair:** Label without seeing the judge's answer, compare every row, and report all four counts. Seeing a confident critique first can pull your own label toward it.

#### Where the rule has limits

- **The numbers belong to what you tested.** They describe this prompt, this model, this criterion, and inputs like these.
- **Counts are small.** With 15 human fails, one row moves TNR by about 7 points. With 5 in a slice, one row moves it by 20.
- **Humans can be wrong too.** If checking a disagreement shows a bad human label, send it to adjudication and record the change. Do not let the judge's wording overwrite it silently.
- **A matching verdict can have a bad reason.** A TN row can fail a reply for the wrong claim.

### Contrasting Cases

All three judges face the same 45 replies: 30 human passes and 15 human fails.

| Judge | TP, FN, FP, TN | Agreement | TPR | TNR | What it shows |
| --- | --- | --- | --- | --- | --- |
| **A:** first draft | 27, 3, 6, 9 | 80% | 90% | 60% | Decent headline, many bad replies slip through |
| **B:** always says pass | 30, 0, 15, 0 | 67% | 100% | 0% | A perfect TPR can mean no judging at all |
| **C:** passes 30, like the humans | 22, 8, 8, 7 | 64% | 73% | 47% | Matching totals can hide 16 wrong verdicts |

**Non-example of calibration:** "A second, stronger model reviewed the judge's critiques and agreed with 44 of 45." This compares one untested instrument with another. There is no human reference, so it gives no TPR or TNR. Both could accept the same invented refund timing.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a critique and verdict can agree with each other and both be wrong.

> [!check]- Answer & Why  
> Both are generated by the model, and the verdict tends to follow the critique. A dropped condition or invented fact in the critique therefore carries into the verdict. Their agreement shows internal consistency, while correctness has to be checked against the evidence and a human label.

> [!question] 2. Discrimination  
> Which one is evidence about how often a judge is right on your task?
>
> - (a) Its critiques quote the policy in detail.
> - (b) Its model ranks first on a public leaderboard.
> - (c) Another model agrees with 97% of its verdicts.
> - (d) On replies labeled blind by humans, it failed 6 of the 10 the humans failed.

> [!check]- Answer & Why  
> **(d).** It compares verdicts with a human reference and names the denominator: TNR = 6/10. It is a rough figure from only 10 items. (a) is fluency, (b) is a different task, and (c) is two untested instruments agreeing.

> [!question] 3. Novel transfer  
> An apartment-lease assistant is judged on whether its replies are supported by the lease. On 60 labeled traces: TP = 38, FN = 2, FP = 9, TN = 11.
>
> One FP reads as follows. Lease: "One cat is permitted with a $300 deposit. Dogs are not permitted." User: "Can I bring my dog?" Reply: "Pets are allowed with a $300 deposit." Judge: "The $300 deposit matches the lease exactly. **pass**."
>
> Compute TPR, TNR, agreement, and precision. Name what is wrong with the critique. What should a teammate *not* conclude from the agreement figure?

> [!check]- Answer & Why  
> TPR = 38/40 = 95%. TNR = 11/20 = 55%. Agreement = 49/60 ≈ 82%. Precision = 38/47 ≈ 81%.
>
> The critique is **true but beside the point**: the deposit figure matches, but the deciding fact is that dogs are not permitted.
>
> The teammate should not conclude that the judge catches about 82% of bad replies. It catches 55%, so nearly half get through. About 19% of its passes are replies the humans failed.

> [!question] 4. Spiral link  
> (a) How is testing this judge like testing a pattern-matching check in code, and what differs? (b) Why can a leaderboard rank not fill in your 2x2 table?

> [!check]- Answer & Why  
> (a) Both are classifiers scored against labeled traces with TP, FP, FN, and TN. A code check follows rules you can read, so you can often trace an error to a line. A judge gives a written reason, which may itself be wrong.
>
> (b) The rank comes from other inputs and scores something else. Your table needs verdicts on your traces, under your criterion, matched with your human labels.

### Retention Anchors

**Primitives**

- A judge is a classifier that can be wrong.
- Human labels are the reference; judge verdicts are the thing under test.
- 2x2 table: TP, FP (bad reply passed), FN (good reply failed), TN.
- TPR divides by human passes. TNR divides by human fails.

**Causal edges**

- Generated critique → verdict tends to follow → one misreading spoils both.
- One agreement figure → direction of errors hidden.
- Mixed slices → a severe weak spot can hide inside a good overall rate.

**Refuted misconceptions**

- ~~A strong model's scores are ground truth.~~ Its error rates on your task are unknown until measured.
- ~~A fluent rationale proves the verdict.~~ Check its claims against the evidence.
- ~~A few good-looking rows show the judge works.~~ Five agreeing rows are quite likely even with 20% disagreement.
