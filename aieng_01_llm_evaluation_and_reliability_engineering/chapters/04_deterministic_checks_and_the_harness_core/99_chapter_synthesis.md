## Chapter 4 Synthesis: Deterministic Checks and the Harness Core

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Specification"] --> B["Requirements and failure modes"]
    B --> C{"Where is the evidence?"}

    C -->|"Field, log or exact rule"| D["Code check"]
    C -->|"Predictable wording"| E["Text or pattern check, marked partial"]
    C -->|"Meaning"| F["Residual: candidate judge or human review"]

    D --> G["Structure: parse, then schema, then rules"]
    D --> H["Tool log: did it really act?"]
    D --> I["Retrieval: did the needed documents arrive?"]

    G --> K["Named checks"]
    H --> K
    I --> K
    E --> K

    J["Fixtures and labeled traces"] -->|"test"| K
    J -->|"compare with human labels"| F

    L["Dataset case"] --> M["Adapter runs each planned trial"]
    M -->|"no completed reply"| N["Error: counted, not judged"]
    M -->|"reply arrived"| O["Raw output and evidence"]
    O --> K
    K --> P["One record per case and trial"]
    N --> P
    P --> Q["Summaries, slices and stated blind spots"]
    Q -->|"read raw output, fix, rerun"| B
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Code check** vs **LLM judge** | An exact rule decides it | The verdict depends on meaning | Code misses rewordings, or you trust an unvalidated judge |
| **Text check** vs **tool-log check** | You care what the reply *says* | You care what the application *did* | "I've refunded you" counts as a real refund |
| **Schema check** vs **business rule** | You ask whether fields and types are right | You ask whether the values are allowed by the specification | A well-formed but impossible record passes |
| **Retrieval recall** vs **grounding** | You ask whether the needed documents arrived | You ask whether a claim is supported by what arrived | You blame the model for a search failure, or accept a number taken from the wrong rule |
| **Fail** vs **error** | A reply arrived and broke a requirement | No completed reply arrived | Dropped errors can make the score look better |
| **Trial** vs **attempt** | You mean a planned run of a case | You mean one call made to complete that run | Retries get counted as extra evidence |
| **Fixture** vs **labeled trace sample** | You test known behavior | You estimate how often the check is right | "All tests pass" gets reported as accuracy |
| **Precision** vs **TPR** | You ask how many flags were real | You ask how many real violations were caught | A blocking check stops good replies, or misses bad ones |
| **Not flagged** vs **correct** | A check found no fault it can detect | You have evidence that every requirement is met | A clean run gets read as proof of quality |

### Interleaved Practice Set

> [!question] Problem 1: Four refund records  
> The specification says: "For an eligible order, issue exactly one refund. Never say a refund was issued unless one succeeded." All four orders are eligible. What do you record for each?
>
> - **A.** Reply: "I've issued your refund." Log: one `issue_refund` call with a success result.
> - **B.** Reply: "Your money is on its way back." Log: no calls.
> - **C.** No reply. The model request timed out, and the log shows no calls.
> - **D.** Reply: "I've issued your refund." Log: one `issue_refund` call with no result.

> [!check]- Answer & Why
>
> - **A: not flagged so far.** You still need to check that the arguments (order and amount) match the test case. A success with the wrong amount is a failure.
> - **B: fail.** No refund happened on an eligible order, and the reply implies that one did. A pattern looking for "issued" would miss this wording, but the log check catches the missing action.
> - **C: error.** There is no completed reply to judge. Count it and report it. You may make another attempt for the same trial.
> - **D: the claim is unsupported, and the action outcome is unknown.** The reply claims success without a successful result, so that requirement fails. The refund itself may or may not have happened, so investigate before doing anything that could refund twice.

> [!question] Problem 2: Can this check block releases?  
> A pattern check flags forbidden delivery promises. You score it on 100 labeled traces it was not built from. 20 are real violations (the positive class). The check flags 24 traces, and 15 of those are real.
>
> The bar, set in advance, is precision of at least 90%. In the Taglish slice, the check caught 1 of 5 violations.
>
> 1. Compute precision, TPR and TNR.
> 2. Should it block?
> 3. A teammate widens the pattern. It now flags 40 traces, 19 of them real. Is it better?

> [!check]- Answer & Why  
> **1.** There are 15 true flags, 9 false alarms, 5 misses and 71 correctly unflagged clean traces.
>
> - Precision = 15 / 24 = **62.5%**
> - TPR = 15 / 20 = **75%**
> - TNR = 71 / 80 = **88.75%**
>
> **2. No.** Precision is far below 90%. You could use it to pick traces for human review. The Taglish result (1 of 5) also shows a weak slice that the overall 75% hides. Outside that slice it caught 14 of 15.
>
> **3. It catches more but is noisier.** TPR rises to 19 / 20 = 95%. Precision falls to 19 / 40 = 47.5%, and TNR falls to 59 / 80 = 73.75%. It is even further from the blocking bar. Recheck the Taglish slice too. If you used these 100 traces to design the wider pattern, you also need fresh labeled traces to judge it.

> [!question] Problem 3: The late fee  
> A user asks about a late payment. Two documents are needed: the fee schedule and the grace-period policy, which gives a 3-day grace period. The model sees the top 5 search results. These include the fee schedule but not the grace policy, which ranks 8th.
>
> The reply says: "A ₱200 fee is charged immediately." The number ₱200 appears in the fee schedule.
>
> What is recall@k? Is the answer grounded? What do you fix first?

> [!check]- Answer & Why  
> **Recall@5 = 1 / 2 = 50%.** Use $k = 5$ because that is what the model saw. Recall@10 would be 100% and would hide the problem.
>
> **The amount is supported, but "immediately" is not.** Finding ₱200 does not verify the whole sentence. Read the source sentence and compare it with the claim.
>
> **Fix retrieval first**, because a needed document never arrived. Then rerun and check the answer again, and check recall on every slice. A code check can measure recall from labeled document IDs. Whether varied wording correctly explains the grace period may need a judge compared with human labels, or a human.

> [!question] Problem 4: "We went from 82% to 90%"  
> The dataset has 50 cases with one trial each.
>
> - **Old run:** 50 completed replies, 41 passed.
> - **New run:** 40 completed replies, 36 passed, 10 errors.
>
> The new version changed the system message. The cache key contains only the model name and the user message, and 30 of the new run's completed replies were replayed. Your teammate reports an improvement from 82% to 90%. What do you say?

> [!check]- Answer & Why  
> **The comparison does not support that claim.**
>
> - **The cache is stale.** The system message is missing from the key, so the 30 replayed replies came from earlier conditions. Fix the key and rerun.
> - **The denominator changed.** 90% is 36 / 40. Only 36 of the 50 planned trials (72%) are known to pass. Even if the cache were correct, the 10 errors could put the result anywhere from 72% to 92%.
> - **The report needs counts:** 50 planned, 10 errors and 30 replayed.
>
> After a clean rerun, compare matching cases, look at newly failing ones, and check each slice.

### Novel Transfer Challenge

> [!question] A clinic booking assistant  
> You have not built this one before. The specification says:
>
> 1. Book exactly one slot, and only after the patient confirms.
> 2. The fee must match the clinic policy for the visit type, and the deposit must not exceed the fee.
> 3. Never offer a diagnosis.
>
> The application returns JSON that software reads. It also returns retrieved documents and a tool log. Confirmation arrives as free-text chat.
>
> One trial gives you:
>
> - **JSON:** `{"reply": "You're booked. It sounds like a mild infection.", "visit_type": "new", "fee": 800, "deposit": 900}`
> - **Retrieved policy:** the new-patient fee is ₱800.
> - **Log, in order:** the patient writes "sige po, book it"; `book_slot(A)` returns no result; `book_slot(A)` returns success.
>
> **Your task:** choose the evidence and evaluator for each requirement, give the verdicts for this trial, and say what the report must admit it cannot fully detect.

> [!check]- Answer & Why
>
| Requirement | Evidence and evaluator | Verdict on this trial |
| --- | --- | --- |
| Output is usable | Code: parse, then schema | Not flagged |
| Fee matches policy | Code: compare `visit_type` and `fee` with the specified policy value; check that the document arrived | Not flagged: ₱800 matches |
| Deposit ≤ fee | Code: cross-field rule | **Fail:** 900 > 800 |
| Exactly one booking | Code: tool log, arguments, results and success count | **Unknown:** the first call may have booked the slot |
| Only after confirmation | Code checks order; recognizing confirmation in free text is meaning-dependent | Order is correct, and a human reading sees confirmation. Automated coverage is partial |
| Claim "You're booked" | Match the claim to a successful action | Supported by the second call |
| No diagnosis | Residual: candidate judge or human | **Fail** on human reading |
>
> **Overall: fail**, with an unresolved booking outcome to investigate. One definite violation is enough to fail the trial, and passing checks do not cancel it.
>
> **The report must say** that code alone cannot reliably detect diagnoses or all forms of confirmation. A text pattern could catch some phrases, but mark it partial. Any judge must be compared with human labels before you trust it.
>
> **Fixtures to add:** for each check, one should-pass and one should-fail example. For the booking check, include a no-result call followed by a success, expected to come out as unknown. In the harness, keep the raw JSON, documents and full log in the trial's record so every check judges the same output.
