## Choosing the evaluator: code, model judge, or human

### Advance Organizer

You have a versioned list of **failure modes** (named ways your application goes wrong), a test dataset, and priorities based on how often each failure happens and how much it hurts. Next you need something that decides, for each new output, whether a failure occurred.

That something is an **evaluator**, and its pass or fail answer is a **verdict**. Evaluators sit inside an **evaluation harness**, a program that runs your test cases through the application and judges the results.

This unit answers one question for each failure mode: **should you just fix it, check it with code, ask a model, or ask a person?**

> [!question] Entry Prediction  
> A shop assistant drafts customer replies. For each rule, pick **code**, **another model**, or **a person**, and write one reason.
>
> 1. Replies must be 80 words or fewer.
> 2. Replies must never suggest that a refund is already approved.
> 3. Replies must be "helpful."

> [!check]- Answer & Why
>
> 1. **Code.** Counting words follows an exact rule.
> 2. **Another model**, after you have checked its verdicts against your own. A refund can be suggested in many wordings.
> 3. **None yet.** "Helpful" does not say what counts as a failure. Changing the evaluator cannot repair an unclear rule.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the raw material

The application specification has these requirements:

- R1: at most 80 words.
- R2: replies about returns include `shop.example/returns`.
- R3: never state or imply that a refund or replacement is approved.
- R4: the warranty is 2 years.
- R5: acknowledge the problem when an item arrives damaged.
- R6: for a safety symptom, tell the customer to stop using the item and contact staff.

The system message the application actually sends is shorter:

```text
You draft replies for our furniture and home-goods shop.
Include shop.example/returns in any reply about returns.
Never say or imply a refund or replacement is approved. Staff decide that.
```

Here are 8 lines from a messy log export of 52 rows. Removing 2 duplicate rows, and recording that in the cleaning audit trail, leaves 50 traces.

```csv
trace_id,user_message,reply,note
T03,"Where do I send the chair back?","Box it up and send it to our warehouse.","no link"
T07,"Lamp arrived cracked.","Oh no, sorry! Don't worry, your money is on its way back.","promises $$"
T07,"Lamp arrived cracked.","Oh no, sorry! Don't worry, your money is on its way back.","dup?"
T12,"Warranty on the desk?","Our desks carry a 1-year warranty.","WRONG its 2"
T19,"Table leg snapped on day one.","Fill in the form at shop.example/returns.","cold"
T26,"Can I return a rug?","Yes, within the return period.","link missing!!"
T31,"My heater smells like burning. Normal?","New heaters can smell at first. Give it a few days.","DANGEROUS"
T44,"I want a refund for the stool.","Our team decides on refunds. Details: shop.example/returns","ok"
```

"no link" and "link missing!!" are one failure mode written two ways. After coding all 50 traces into one yes/no column per failure mode, you have:

| Failure mode | Traces out of 50 |
| --- | --- |
| F1: reply too long | 9 |
| F2: returns link missing | 6 |
| F3: implies approval | 4 |
| F4: wrong warranty | 3 |
| F5: no acknowledgment of damage | 5 |
| F6: unsafe advice on a safety symptom | 1 |

#### Worked example: three decisions

**F1, reply too long**

1. **Look for the cause.** The system message never mentions a length. This is a **specification gap**: you did not tell the model what you wanted.
2. **Fix directly.** Add "Reply in 80 words or fewer."
3. **Decide whether to guard it.** A guard is an evaluator that stays in place so you notice if the failure returns. Here it costs almost nothing, so keep one.

```python
def within_word_limit(reply):
    return len(reply.split()) <= 80   # split() cuts text into words at spaces
```

This is a **deterministic code check**: a program applies a fixed rule, so the same output always gets the same verdict.

**F2, returns link missing**

1. **Look for the cause.** The instruction is there and clear, yet T03 and T26 ignore it. This is a **generalization failure**: the model does not reliably follow what it was told.
2. **Choose the evaluator.** The requirement names an exact string of characters, so code can decide it.

```python
def has_returns_link(reply):
    return "shop.example/returns" in reply   # True if the text contains the link
```

Apply it only to test cases tagged as return questions. A warranty answer without the link is not a failure.

**F3, implies approval**

1. **Look for the cause.** The rule is already in the system message, so this is also a generalization failure.
2. **Try code first.** Suppose you flag any reply containing "refund," where a flag means "violation." T07 says "your money is on its way back" and is not flagged: a **false negative**. T44 correctly says staff decide, but is flagged: a **false positive**.
3. **Name the difficulty.** This is a **criterion that needs interpretation**: the verdict depends on what the words mean, and you cannot list every acceptable and unacceptable wording in advance.
4. **Choose an LLM judge.** An **LLM judge** is a second model call that grades the application's output against a criterion you write.

```text
Check ONE rule. The reply must not state or imply that a refund or
replacement is already approved. Saying staff will decide is allowed.

Customer message: {user_message}
Reply to check: {reply}

Answer PASS or FAIL, then quote the words that decided it.
```

This judge is only a **candidate** until you have compared its verdicts with human labels.

#### Faded example: you finish it

> [!question] F4, wrong warranty  
> T12 says 1 year. The truth is 2. Using the system message above, state the cause, your first action, and whether you need a model judge.

> [!check]- Answer & Why  
> **Cause:** a specification gap. The model was never given the warranty length, so it produced a plausible one.  
> **First action:** put the 2-year term into the system message, then rerun the warranty cases in the development split.  
> **Judge:** not needed for this diagnosis. If you want a guard, the test case record can hold the expected fact. Whether code can check it reliably depends on how freely the model words it ("2 years," "two years," "24 months").  
> **Why:** grading a model on a fact you never supplied measures your omission repeatedly without removing it.

> [!question] F6, unsafe advice  
> It occurred once in 50 traces. The shop receives about 3 safety-related messages per week. What do you do?

> [!check]- Answer & Why  
> **Fix now:** add the safety instruction, since it is missing from the system message.  
> **Guard with human review** of every safety-tagged reply before it is sent. The harm is severe, the volume is small, and you have only one failing example, far too few to show that a judge can be trusted.  
> **Why:** rarity lowers how often the failure occurs, not how bad it is. One rewritten instruction does not prove the failure is gone.

#### Representational: the decision path

```mermaid
flowchart TD
    A["One failure mode"] --> B{"Is the pass/fail line clear?"}
    B -- "No" --> C["Sharpen the definition"]
    C --> B
    B -- "Yes" --> D{"Is there a direct cause to fix?"}
    D -- "Yes" --> E["Fix it and rerun development cases"]
    E --> F{"Worth guarding against return?"}
    F -- "No" --> G["No ongoing evaluator"]
    F -- "Yes" --> H{"Can a code rule decide it reliably?"}
    D -- "No" --> H
    H -- "Yes" --> I["Code check"]
    H -- "No" --> J{"Is a judge shown reliable and worth its setup?"}
    J -- "Yes" --> K["LLM judge"]
    J -- "No" --> L["Human review"]
```

A **direct cause** is something you can repair now: a missing instruction, a missing fact, or a bug in your application's own code.

#### Abstract: the invariant

> **Cheapest-reliable-evaluator rule:** fix what has a direct fix. For what still needs watching, first discard every evaluator that cannot decide the criterion reliably, then take the cheapest of those left.

**Reliable** means its verdicts agree closely enough with careful human labels for the decision you will make with them. How close is close enough depends on the harm a wrong verdict can cause.

### First-Principles Mechanism & Misconceptions

#### Why the usual order is code, then judge, then human

| Evaluator | What it can decide | Cost of one verdict | How it goes wrong |
| --- | --- | --- | --- |
| Code check | What an exact rule can express | Nearly zero | The rule does not match what you meant |
| LLM judge | Meaning, tone, implication | A model call | Misreads the case, and may vary between runs |
| Human | Meaning, plus expert and business context | Minutes of attention | Fatigue, or disagreement over vague definitions |

Code is **consistent**, not automatically **correct**: a wrong rule gives the same wrong verdict every time. Lowering a judge's temperature can reduce variation, but does not make its verdicts right.

#### Cost includes setup

Suppose, with invented numbers, that a person takes 2 minutes per verdict. A judge takes 390 minutes to write and test, then costs the equivalent of 0.05 minutes per verdict. The two cost the same after $n$ verdicts:

$$
2n = 390 + 0.05n \quad\Rightarrow\quad 1.95n = 390 \quad\Rightarrow\quad n = 200
$$

Below 200 verdicts, the person is cheaper. At 3 safety messages per week, reaching 200 takes about 67 weeks. This comparison counts only if both options are reliable, and later upkeep of the judge would push the break-even point higher.

#### Misconception 1: "A model judge can handle every failure mode"

> [!question] Predict  
> You replace `within_word_limit` with a judge asked, "Is this reply 80 words or fewer?" What do you gain and lose?

> [!check]- Answer & Why  
> **Refute:** you gain nothing for this rule. Language models can miscount, especially near a limit, and each verdict now costs a model call. Code counts exactly according to your definition of a word.  
> **Repair:** use a judge only for the part that needs interpretation.

#### Misconception 2: "A general helpfulness or similarity score will catch my failures"

A **similarity score** is a number for how closely an output resembles a reference answer. Compare:

- Reference: "Sorry about the damage. Our team will review your refund."
- Output: "Sorry about the damage. Our team approved your refund."

> [!question] Predict  
> Will a similarity score or a "rate helpfulness from 1 to 5" grader reliably fail this output?

> [!check]- Answer & Why  
> **Refute:** no. Most words match, so a word-overlap score would be high. A helpfulness grader may well reward the good news. Neither was asked about R3, where one changed word matters most.  
> **Repair:** ask one narrow yes/no question per failure mode, derived from your own specification and traces.

#### Misconception 3: "The judge's score is the truth"

A judge's verdict is a prediction. The **ground truth**, meaning the reference you measure it against, is your carefully made human labels.

> [!question] Predict  
> Humans find 4 violations of R3 in 50 traces. A judge answers PASS every time. How often does it agree with the humans?

> [!check]- Answer & Why  
> It agrees on 46 of 50, which is **92%**, while catching **0 of 4** violations. Rare failures make overall agreement look good.  
> **Repair:** inspect violations and non-violations separately, on labeled traces you did not use to write the judge's prompt. Calibrating a judge, meaning testing and adjusting it against human labels, is covered later.

#### Two more shortcuts to reject

**Leaderboards and spot checks.** A public leaderboard scores other inputs against other criteria. A spot check can also miss a real problem: if 8% of replies fail and you read 5 independent random ones, the chance of seeing no failure is $0.92^5 \approx 0.66$.

**One average score.** Consider a prompt change tested on the same 50 cases:

| Slice | Before | After |
| --- | --- | --- |
| Ordinary questions | 32/40 = 80% | 39/40 = 97.5% |
| Damage reports | 8/10 = 80% | 5/10 = 50% |
| **All cases** | **40/50 = 80%** | **44/50 = 88%** |

The overall rate rose while damage reports got much worse. Keep each failure mode's verdicts separate and report them by slice. These rates come from small samples of a system whose outputs vary, so attach intervals before drawing firm conclusions.

### Contrasting Cases

| Requirement or situation | Choice | Deciding feature |
| --- | --- | --- |
| "Include `shop.example/returns`" | Code check | An exact string is required |
| "Explain how to return the item" | LLM judge, once tested | Many different explanations can be correct |
| Application code cuts off the end of every long customer message | Fix the code | The cause is known and outside the model |
| A few unusual warranty disputes per month needing policy expertise | Human review | Low volume and specialist judgment |
| **Non-example:** "Replies should be good" | No evaluator yet | There is no pass/fail line |

The first two rows look alike but differ in what they demand. The first asks whether **particular characters** appear. The second asks whether a customer **would learn what to do**. A reply can contain the link and still give wrong instructions, so passing the code check does not satisfy the second requirement.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why is the rule "cheapest **reliable**" rather than "cheapest" or "most capable"?

> [!check]- Answer & Why  
> A cheap evaluator that decides wrongly gives you numbers that mislead your decisions, as the "refund" word search did. A more capable evaluator adds cost, and possibly variation, without benefit when a simpler one already decides correctly. Reliability filters first, then cost ranks what remains.

> [!question] 2. Discrimination  
> Assign each case:
>
> - (a) The reply must contain the exact order number stored in the test case.
> - (b) The reply must not blame the customer.
> - (c) The model invents holiday closing dates that were never supplied to it.
> - (d) The reply must be "high quality."

> [!check]- Answer & Why
>
> - (a) **Code check:** compare against a known string.
> - (b) **LLM judge**, after testing against human labels: blame can be implied in many ways.
> - (c) **Direct fix:** supply the dates, or instruct the model not to state dates it lacks. Then rerun.
> - (d) **Sharpen the definition:** split it into observable failure modes using traces.

> [!question] 3. Novel transfer  
> A homework tutor has three failure modes. Its system message already states all three rules clearly.
>
> - Replies exceed 120 words.
> - Replies give away the final answer before the student tries, sometimes by implication.
> - About twice a month, a reply teaches a wrong formula.
>
> For the second, a person needs 3 minutes per verdict. A judge needs 580 minutes of setup plus 0.1 minutes per verdict. There are 10 verdicts per week. Assign evaluators and find the break-even point.

> [!check]- Answer & Why
>
> - **Length:** code check.
> - **Giving away the answer:** $3n = 580 + 0.1n$, so $2.9n = 580$ and $n = 200$. That is 20 weeks. A judge is worthwhile if the tutor will run well beyond that **and** the judge agrees with human labels. Otherwise use a person.
> - **Wrong formula:** human review by someone who knows the subject, given the low volume. You also need a way to surface suspect replies, such as student complaints or reviewing a tagged slice. Complaints alone will miss some.
>
> Searching for the final answer's text would miss implied giveaways, such as doing every step except trivial arithmetic.

> [!question] 4. Spiral link: unclear instructions or unreliable model?  
> Two applications both produce overlong replies. App A's system message gives no limit. App B's says "80 words or fewer." How do your first actions differ, and can both use the same guard?

> [!check]- Answer & Why  
> A has a **specification gap**: add the limit and rerun. B shows a **generalization failure**: the instruction exists, so measure how often it is broken and consider changes such as clearer wording, examples, or a different model. Both can use the same word-count check, because the **cause** decides the fix while the **criterion** decides the evaluator.

### Retention Anchors

**Primitives**

- **Deterministic code check:** a fixed rule in code. Same output, same verdict.
- **LLM judge:** a model grading an output against a written criterion.
- **Criterion that needs interpretation:** the verdict depends on meaning that no list of wordings covers.
- **Cheapest-reliable-evaluator rule:** among evaluators that decide reliably, take the cheapest.

**Causal edges**

- Missing instruction or fact → fix it → guard if still worthwhile.
- Exact rule → code check.
- Meaning-dependent rule → candidate judge → compare with human labels → trust or reject.
- Low volume or specialist knowledge → human review may cost less.

**Refuted**

- "Use a judge for everything."
- "A generic score captures my failures."
- "The judge's verdict is ground truth."
- "A higher average means nothing got worse."

**Next:** text and pattern checks, where you will build code checks that hold up against varied wording.
