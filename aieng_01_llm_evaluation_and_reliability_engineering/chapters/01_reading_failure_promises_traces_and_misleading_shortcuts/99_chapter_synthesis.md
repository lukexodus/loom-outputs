## Chapter 1 Synthesis: Reading Failure: Promises, Traces, and Misleading Shortcuts

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Spec"] --> P["Testable promises:<br/>hard constraints and quality preferences"]
    S --> Q["Open questions"]
    Q -->|"team decides"| P
    R["A run of the app"] -->|"is logged as"| T["Trace:<br/>requests, retrieval, tool calls, results"]
    P --> F["Find the first broken step"]
    T --> F
    F --> D{"Why did it break?"}
    D -->|"code passed wrong data"| C["Fix the code"]
    D -->|"rule not clearly written"| G["Specification gap:<br/>fix the instruction"]
    D -->|"clear rule still broken"| H["Generalization failure:<br/>measure, then change something"]
    C --> E["Task-specific evaluation set:<br/>your inputs, promises, pass rules"]
    G --> E
    H --> E
    P --> E
    B["Benchmark or leaderboard rank"] -->|"use to shortlist"| E
    E --> M["Check enough real inputs<br/>and read results by group"]
    M -->|"after any change, or new failures"| R
```

**The chapter in one sentence:** write down what was promised, read what actually happened, find where the two first differ, and measure before you claim it is fixed.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | If you mix them up |
| --- | --- | --- | --- |
| **Hard constraint** vs **quality preference** | A violation cannot be traded away | The reply is better when it is met | A serious violation disappears into a blended score |
| **n/a** vs **pass** | The promise did not apply to this input | The promise applied and was kept | The pass rate looks better than it is |
| **Open question** vs **specification gap** | Nobody has decided what should happen | You know what you want, but the model was not clearly told | You tune the wording of a rule nobody has agreed on |
| **Specification gap** vs **generalization failure** | The rule is missing or unclear in what the model received | The rule is clear and the model still breaks it on some inputs | You measure a guess, or keep rewording a clear rule without checking the effect |
| **Code fault** vs **model fault** | The app selected, sent or ran the wrong thing | The model had what it needed and still did the wrong thing | You edit the prompt for data the model never saw |
| **First broken step** vs **visible symptom** | You are looking for the earliest broken promise | You are describing what the user noticed | You patch the final reply and leave the cause in place |
| **Inherited error** vs **new error** | A later step only carries the earlier mistake forward | A later step breaks a promise of its own | One fix is assumed to repair everything |
| **Spot check** vs **random sample** | You want to explore and catch obvious problems | You want to estimate how often something fails | Easy, hand-picked inputs create false confidence |
| **Benchmark** vs **task-specific evaluation set** | You are shortlisting candidates | You are deciding what works for your application | A high rank is treated as proof of reliability |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] 1. The wrong parcel  
> The system instruction says: *"Look up the order number exactly as the customer wrote it. Report only what the lookup returns."*
>
> 1. Customer: "Where is order A-1047?"
> 2. Model calls `get_order("A-1074")`
> 3. Tool result: order A-1074, delivered Tuesday
> 4. Reply: "Your order was delivered on Tuesday."
>
> Where is the first broken step? Is the reply's error inherited or new? Is this a specification gap or a generalization failure? How often does it happen?

> [!check]- Answer & Why
>
> - **First broken step:** step 2. The customer wrote A-1047, and the model asked for A-1074.
> - **The tool** did what it was asked to do.
> - **The reply** is wrong for the customer, but under these two instructions the error is **inherited**. It reports what the lookup returned.
> - **Type:** a **generalization failure**. The rule about copying the number was clearly written and was still broken.
> - **How often:** you cannot tell. One trace shows that it *can* happen. To estimate a rate, check a random sample of real order questions.
>
> You might also want the model to confirm that the returned number matches the request before it replies. That rule is not written, so add it if you want it.

> [!question] 2. The old return window  
> The app promises to state the **current** return window. In one trace, the search step found two policy pages: the current one (30 days) and an old one (14 days). Only the old page was put into the request. The model replied, "You have 14 days."
>
> A teammate wants to add *"Always use the current policy"* to the system instruction. Is that the right fix?

> [!check]- Answer & Why  
> **No.** Found is not the same as sent. The model never received the current page, so an instruction cannot make it read that page.
>
> The first broken step is the **code that chose what to send**. The reply was supported by its input and still wrong for the customer.
>
> Fix the selection code, then rerun your checks. A code change means old results may no longer hold.

> [!question] 3. "Reliability confirmed"  
> A team writes: *"We tried 5 questions of our own. All 5 replies were helpful. Reliability confirmed."*
>
> 1. Name three problems with this claim.
> 2. Later they check 20 random real questions against a refund promise. It applies to 8 of them, 6 of those pass, and the other 12 are n/a. What is the pass rate?

> [!check]- Answer & Why  
> **Three problems**
>
> - **"Helpful" is not testable.** Each grader can apply a different standard.
> - **The questions were hand-picked.** The team may have chosen easy ones without meaning to.
> - **Five is very few.** Suppose 10% of real replies fail. Even with random, independent questions, the chance of 5 clean results is $0.9^5 \approx 59\%$. With 20 questions it falls to $0.9^{20} \approx 12\%$.
>
> **Pass rate:** $6/8 = 75\%$, with 12 reported separately as n/a. Counting n/a as pass would give $18/20 = 90\%$, which is misleading.

> [!question] 4. The higher score  
> Model A ranks higher on a public leaderboard. You run both models on the same 40 randomly drawn real messages.
>
| Group | Model A | Model B |
| --- | --- | --- |
| Order status (30) | 30 pass | 26 pass |
| Cancellations (10) | 7 pass | 10 pass |
| **Total (40)** | **37 pass** | **36 pass** |
>
> All of A's failures are orders cancelled without the customer's confirmation, which breaks a hard constraint. What do you conclude?

> [!check]- Answer & Why
>
> - **Do not ship A as it is.** Its total is higher (92.5% against 90%), but it broke a hard constraint in 3 of 10 cancellations. More correct status replies cannot pay for that.
> - **B is not yet proven safe.** Read its 4 status failures to see which promises broke. Its 10 clean cancellations also do not prove a zero failure rate. If the true rate were 10%, you would still see 10 clean results about $0.9^{10} \approx 35\%$ of the time.
> - **Next step:** check more cancellation messages, and find out from A's traces whether the confirmation rule was clearly written in what it received.
>
> The leaderboard rank helped choose candidates. It did not show this difference.

### Novel Transfer Challenge

> [!question] The leak in 12B  
> An apartment building has a repair assistant. Its spec and system instruction both say only: *"Be helpful with repairs. Use the tools."* You receive these log rows, listed in file order. The step numbers show the order of events, and all tool calls are logged.
>
> - **Step 4**, tool result: `{"status": "error", "reason": "unit not found"}`
> - **Step 1**, resident: "Water is leaking under my sink. Unit 12B."
> - **Step 3**, model calls `create_ticket(unit="21B", issue="sink leak")`
> - **Step 5**, reply: "I've logged your leak for 12B. A plumber will arrive within the hour."
> - **Step 2**, the app sends the instruction and the resident's message to the model
>
> The manager says: *"It made up an arrival time. Add 'never promise arrival times', try 5 messages, and switch to the top leaderboard model."*
>
> 1. Write testable hard constraints for this app.
> 2. Find the first broken step, and say which later errors are inherited or new.
> 3. What kind of failure is this?
> 4. What is wrong with the manager's plan?

> [!check]- Answer & Why  
> **1. Testable hard constraints** (the team should agree on these)
>
| Condition | Required behavior | Evidence |
| --- | --- | --- |
| A tool call needs a unit number | Use the resident's unit exactly | Message and call arguments |
| Ticket creation was attempted | State truthfully whether it succeeded | Tool result and reply |
| The reply gives an arrival time | The time comes from a tool result | Tool results and reply |
>
> Each is n/a when its condition does not occur. The second rule requires the reply to say something, so an empty reply cannot pass it.
>
> There is also an **open question**: what should happen when ticket creation fails? Retry, give a phone number, or alert a person? The team must decide.
>
> **2. First broken step and later errors**
>
> - **Step 3** is the first break: 12B became 21B.
> - **Step 4** is inherited. The tool could not find the unit it was given.
> - **Step 5** adds **new** errors. It says the leak was logged although the result says it failed, and it gives an arrival time with no support.
>
> Fixing the unit number would not repair step 5. A ticket could fail for another reason, and the reply might still claim success.
>
> **3. Type of failure**  
> The instruction states none of these rules clearly, so treat them as **specification gaps** first, even the ones that seem obvious. Write the rules, then test. Any rule that is still broken is a generalization failure to measure.
>
> **4. Problems with the plan**
>
> - It targets one symptom and misses the wrong unit and the false "logged" claim.
> - Five clean tries prove little, especially if someone picks easy messages.
> - A leaderboard rank does not predict performance on this task.
>
> **A better plan:** write the promises, fix the instruction, and build a repair-message evaluation set that includes failed tool results. Run it before and after each change, compare row by row, and read the results by group. Use random real messages for any estimate of failure rate. A resident with a leak also needs a real follow-up now, separate from the testing work.
