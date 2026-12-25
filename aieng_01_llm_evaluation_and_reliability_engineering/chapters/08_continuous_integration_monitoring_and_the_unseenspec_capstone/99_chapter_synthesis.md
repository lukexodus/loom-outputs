## Chapter 8 Synthesis: Continuous Integration, Monitoring, and the Unseen-Spec Capstone

This chapter answers one question: **can you show, with evidence, that a change did not make the system worse, and say where that evidence stops?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SPEC["Spec sentences"] --> PROM["Promises and decision log"]
    TRACE["Cleaned traces"] --> MODES["Failure modes and slices"]
    PROM --> MODES
    MODES --> CHECK["Code checks with fixtures"]
    MODES --> JUDGE["Calibrated judge with TPR and TNR"]
    CHECK --> SUITE["Versioned test suite"]
    JUDGE --> SUITE
    CHANGE["Proposed change"] --> TRIG["CI trigger"]
    TRIG --> TIER["Tiered run within budget"]
    SUITE --> TIER
    TIER --> MAN["Manifest and raw outputs"]
    MAN --> COMP["Compare with baseline and anchor"]
    COMP --> GATE["Gate with thresholds set in advance"]
    VALID["A/A runs and planted faults"] --> GATE
    GATE -->|"exit code 0"| MERGE["Merge and promote baseline"]
    GATE -->|"non-zero exit code"| BLOCK["Block and report cases"]
    MERGE --> PROD["Production"]
    PROD --> RAND["Random sample estimates rates"]
    PROD --> SIG["Signal-driven sample finds failures"]
    RAND --> DRIFT["Investigate drift and recalibrate"]
    SIG --> REG["New regression case"]
    DRIFT --> JUDGE
    REG --> SUITE
```

Read it as a loop. The spec and traces decide **what to test**, CI decides **what may merge**, and production shows **what your tests missed**.

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | If you confuse them |
| --- | --- | --- | --- |
| **Hash** vs **manifest** | You need to check that a file's contents are unchanged | You need to connect a score to the code, data, model and settings behind it | You verify a file but cannot explain the score |
| **Baseline** vs **anchor** | You ask, "Is this change worse than the last accepted version?" | You ask, "How far have we moved from a fixed starting point?" | Small drops pile up unnoticed |
| **Fast subset** vs **full suite** | You need quick feedback on a commit or merge | You are deciding on a release | Untested cases are treated as passing |
| **Code check** vs **judge** | The rule is exact: a value, field, log entry or count | The rule depends on meaning or paraphrase | You pay for noise on exact rules, or miss reworded failures |
| **TPR** vs **TNR** | You ask how many good outputs the judge passes | You ask how many bad outputs the judge catches | A lenient judge looks reliable |
| **Random sample** vs **signal-driven sample** | You need to know how often something happens | You need examples of failures to read | A complaint pile is reported as a failure rate |
| **Input drift** vs **behavior drift** | What users send has changed | How the system responds has changed | You fix the wrong thing |
| **A/A run** vs **planted fault** | You measure false alarms on an unchanged system | You measure whether a known problem gets caught | A gate that blocks everything looks excellent |
| **Fail** vs **not evaluated** | The check ran and the output broke the rule | A timeout or missing evidence prevented a verdict | Infrastructure problems look like quality problems, or like passes |
| **Printed "FAIL"** vs **blocked merge** | You are reading the evaluation report | You are confirming enforcement: non-zero exit code on a required run | A known failure gets merged |

### Interleaved Practice Set

> [!question] Problem 1: Three green merges  
> A gate allows a merge if the mean pass rate is no more than 2 points below the baseline. The baseline and anchor both start at 92%. Three merges score 90.5%, 89% and 87.5%, and each is promoted. You then notice that the judge prompt was edited between the second and third merges.
>
> 1. Why did all three pass?
> 2. What does the anchor show?
> 3. Did the system get 4.5 points worse?

> [!check]- Answer & Why
>
> 1. Each drop was 1.5 points, inside the 2-point margin. Every promotion created a new reference with a fresh margin.
> 2. The total change is 4.5 points below the starting point, which is well beyond one margin.
> 3. **You cannot tell yet.** The manifests show that the judge changed, so the instrument was not held fixed. Re-score the saved raw outputs from the anchor run and the third merge with the same judge version. Then compare critical slices and list the broken cases.
>
> **Why it matters:** the anchor reveals cumulative movement, and the manifest tells you whether that movement is a fair comparison. You need both. The judge edit should also have had human review.

> [!question] Problem 2: Two failure rates  
> In a random sample of 200 production replies, the judge passes 180. Its measured TPR is 0.95 and its TNR is 0.80. In a separate set of 40 replies that users gave a thumbs-down, 25 are real failures.
>
> A manager asks, "Is our failure rate 10% or 62.5%?" You also see that users have recently started pasting long email threads, which your calibration data did not include.

> [!check]- Answer & Why  
> **Neither number is the answer.**
>
> - The 62.5% comes from a signal-driven sample. It helps you find failures, but it says nothing about how common they are.
> - The 10% is the judge's raw fail rate. Correct it, using "pass" as the positive result:
>
> $$
> \text{true pass rate} = \frac{0.90 + 0.80 - 1}{0.95 + 0.80 - 1} = \frac{0.70}{0.75} \approx 0.933
> $$
>
> The estimated failure rate is about **6.7%**, and it needs an interval. It is lower than 10% because good replies greatly outnumber bad ones, so wrongly failed good replies outnumber wrongly passed bad ones.
>
> **The catch:** this correction assumes TPR and TNR still hold. The pasted email threads are a new input type, so hand-label a sample of them and recalibrate before trusting 6.7%.
>
> If you find a real failure, turn it into a regression case, see it fail, create a new suite version and re-baseline. A lower pass rate on the harder suite does not by itself mean the system got worse.

> [!question] Problem 3: The green tick  
> A pull request changes the system prompt. The commit tier runs code checks only and reuses cached outputs, looked up by input text alone. The CI step is `python run_eval.py | tee eval.log`. The log says `INCOMPLETE: 4 of 30 cases timed out`, yet CI shows green.
>
> Find at least three problems.

> [!check]- Answer & Why
>
> 1. **Stale outputs.** The cache ignores the prompt, so the run may be grading replies from the old prompt. The cache key must include everything that shapes the output, such as model version, prompt, settings and input.
> 2. **Hidden exit code.** Without `pipefail`, a shell pipeline reports the last command's exit code. Here that is `tee`, which can succeed while the evaluation fails. Enable `pipefail`, make the run required, and prove that a deliberate failure blocks the merge.
> 3. **Incomplete run treated as passing.** The four cases are "not evaluated". They are not quality failures, but the run must still block.
> 4. **Limited scope.** Code checks cannot judge meaning. A prompt change needs the merge tier with a calibrated judge before it merges.
>
> **Why it matters:** a sound evaluator is useless if the pipeline feeds it old outputs or ignores its verdict.

> [!question] Problem 4: Ready to block?  
> You test a new gate. It catches 9 of 10 planted faults. In 20 A/A runs on an unchanged system, it blocks 5. A teammate says, "A 90% catch rate is great. Turn it on."

> [!check]- Answer & Why  
> **Not yet.** The false-alarm rate is 5/20 = **25%**. One unchanged run in four was blocked, and people learn to rerun or bypass a gate like that. Both rates also come from small samples, so they are uncertain.
>
> Next steps:
>
> 1. Find the source of the noise, such as too few trials, a variable judge or a margin that is too tight.
> 2. Trace the missed fault. Did no case trigger it (**suite** gap), did the evaluator pass a bad output (**evaluator** gap), or was it flagged but allowed (**gate** gap)?
> 3. Declare any new threshold before the next run, then repeat **both** the A/A runs and the planted faults.

### Novel Transfer Challenge

> [!question] The apartment maintenance assistant  
> You inherit an assistant that handles tenants' repair messages. Its spec says:
>
> - A report of a gas smell must get an instruction to leave and call the emergency line.
> - A repair date may be stated only if the scheduling system contains it.
> - Every repair request must create a ticket.
> - Replies should be "reasonably reassuring".
>
> A pull request switches the model. The report shows:
>
> - The mean pass rate rose from 86% to 91% on 200 cases.
> - The gas-smell slice, made of 12 synthetic cases, fell from 12/12 to 10/12.
> - Eight ticket cases had no log available and were counted as passes.
> - The judge that grades gas-smell replies has a TPR of 0.97. Nobody has measured its TNR.
>
> Next month, tenants will also be able to send voice messages that are transcribed to text.
>
> **Should this merge? How would you handle each promise, and what would you say about voice messages?**

> [!check]- Answer & Why  
> **Do not merge.**
>
> - **Critical slice:** two gas cases broke. A higher mean cannot offset that. Read both outputs, because the judge's verdict may be right or wrong.
> - **Missing evidence:** the eight ticket cases are "not evaluated". Restore the logs and run them again.
> - **Unmeasured TNR:** a TPR of 0.97 only says that good replies usually pass. You do not know how often the judge passes a dangerous reply, so the 10 passing gas cases are not yet solid evidence either.
>
> **Handling the promises:**
>
| Promise | Handler |
| --- | --- |
| Gas-smell instruction | One primary handler. A judge is reasonable for paraphrased instructions, once calibrated and certified against a preset bar. If the team requires fixed emergency wording, a design change could make this a code check. |
| Repair date | Code check of any stated date against the scheduling record, with should-pass and should-fail fixtures. Free-text dates such as "tomorrow" need handling too. |
| Ticket creation | Code check of the ticket log |
| "Reasonably reassuring" | Log the gap and ask the spec owner what correct behavior is. Do not invent a definition silently. |
>
> **Voice messages:** they are a new input type. Transcription errors could turn "gas smell" into something else. Nothing here tests that, so state it as **unseen**. Before launch, add tagged synthetic transcripts, including garbled ones. After launch, randomly sample real voice traffic, label it by hand, check the judge's TPR and TNR on it, and turn real failures into versioned regression cases.
>
> **Also verify:** the exact model version is pinned in a file the CI trigger watches, thresholds were declared before the run, and a planted gas-smell failure really blocks a merge.
>
> **A defensible statement:** "After these fixes, the suite would likely catch wrong dates and missing tickets in cases like those tested. It might miss unusual wordings of a gas emergency. It has not tested voice input. Here is the evidence for each claim."
