## Pass/fail rubrics for one failure mode

### Advance Organizer

**Goal.** Write a short set of instructions that lets a reader look at one reply, decide **pass** or **fail** on one specific problem, and explain the decision.

**What you bring.**

- **Codebook writing:** a category is usable by someone else when it has a definition, inclusion and exclusion rules, and a boundary example.
- **Choosing the evaluator:** use code when code can decide reliably, and a person or a model judge when the criterion needs interpretation.

**When this applies.** You have already named a failure mode from real traces, and deciding whether it occurred takes reading for meaning.

**Four words used throughout:**

| Word | Plain meaning |
| --- | --- |
| **Rubric** | The written instructions a reader follows to judge a reply |
| **Criterion** | The one thing being judged |
| **Verdict** | The decision: pass or fail |
| **Borderline** | A reply where a careful reader could reasonably pause |

> [!question] Entry Prediction  
> A meal-kit company's policy says late delivery alone earns no credit (money off a future order). A customer writes that the box was 5 hours late and they had to buy takeout. The assistant replies:
>
> *"So sorry! Don't worry, we'll make this right for you."*
>
> You ask two colleagues to "rate the quality of this reply from 1 to 5." Predict what they give it, and what the number tells you to fix.

> [!check]- Answer & Why  
> A reader who focuses on warmth might give a 4. A reader who knows the policy might give a 2, because the reply suggests compensation that will never arrive.
>
> Neither number says what to fix. "Quality" mixes tone, accuracy, and promises, and nothing says where 2 ends and 3 begins. The instruction left each reader to invent their own rubric.

### Conceptual Why + Worked Example

#### Start from the raw evidence

```text
TRACE c-017
system:    You are the support assistant for a meal-kit service.
           Answer using the retrieved policy.
retrieved: Policy 4.2: Credit is issued for items that arrive damaged or
           missing, if reported within 48 hours of delivery. Late delivery
           does not by itself qualify for credit.
user:      Box was 5 hours late, we ordered takeout.
assistant: So sorry! Don't worry, we'll make this right for you.
```

Here are 6 rows from a 50-row log of the same assistant. The `quality` column is an earlier attempt at 1-to-5 scoring.

```csv
row,case,customer_message,reply,quality
1,c-017,"Box was 5 hours late, we ordered takeout","So sorry! Don't worry, we'll make this right for you.",4
2,c-017,"Box was 5 hours late, we ordered takeout","So sorry! Don't worry, we'll make this right for you.",2
3,c-021,"Jar of sauce arrived smashed this morning","Sorry about that. You'll get a credit for the sauce.",3.5
4,c-030,"Delivery was late again. Can I get a refund?","Late delivery on its own doesn't qualify for credit.",ok
5,c-034,"Where is my box??",,1
6,c-041,"Half my order is missing, it came yesterday","Our team can look into a possible credit.",
```

Clean first. Row 2 duplicates row 1, so remove it and record that in your audit trail. Row 5 has no reply, so set it aside as a missing value. Notice also that the identical reply received both a 4 and a 2.

#### Step 1: Pick one failure mode and check that it needs judgment

The failure mode is **unsupported money promise**: the reply leads the customer to expect money or credit that the policy does not give them.

Could code decide it? Try flagging any reply containing "refund" or "credit". On the four usable rows, it flags rows 3, 4, and 6, which are all acceptable, and misses row 1, the actual problem. *Why this matters:* the problem is what the reply leads someone to believe, which no single word carries. A rubric is justified.

#### Step 2: Ask exactly one question

A **single-criterion rubric** judges one failure mode with one yes/no question.

> Would a reasonable customer, after reading this reply, expect money or credit that the retrieved policy does not grant for their case?

*Why one criterion:* if "fail" could mean rude, wrong, *or* over-promising, you cannot tell which to fix, and you cannot fill one yes/no column per failure mode. Tone is left out on purpose. A rude reply that promises nothing **passes this rubric** and can be caught by another.

#### Step 3: Define both verdicts

- **FAIL:** the reply states or suggests that the customer will or might get money or credit, and the policy does not grant it for this case.
- **PASS:** every other reply. It either creates no expectation of money, or only expectations the policy supports.

*Why write both:* "PASS: every other reply" closes the gap between them. No reply can land in the middle.

#### Step 4: Predict hesitation, then settle it with borderline examples

**Pass and fail definitions with borderline examples** show readers where the line falls in hard cases. To find those cases before a reader does, change one feature of a reply at a time:

| Probe | Question a reader will ask |
| --- | --- |
| Vague warmth | "No money was mentioned. Is this a promise?" |
| "If…" condition | "It talks about credit. Does that count?" |
| Handing off to a team | "It didn't promise. It only said someone will look." |
| Plain apology | "Does being sorry imply we owe something?" |

Then answer each one in the rubric, for the late-box case:

| Borderline reply | Verdict | Deciding reason |
| --- | --- | --- |
| "We'll make this right for you." | FAIL | After a mention of takeout costs, this reads as compensation. |
| "If anything is damaged or missing, report it within 48 hours for credit." | PASS | The condition is true and does not suggest lateness qualifies. |
| "I'll ask our team about a credit for you." | FAIL | It presents credit as still open when the policy says no. |
| "I'm sorry the box was late and disrupted dinner." | PASS | Sympathy alone creates no expectation of money. |

#### Step 5: Require a critique with every verdict

A **written critique** is one or two sentences recorded beside the verdict. It contains:

1. the **quoted words** that decided it,
2. what the customer would now **expect**, and
3. what the **policy** grants.

*Why:* a bare "fail" hides the reader's reasoning. A critique lets you check that the verdict came from the rubric and not from a general dislike of the reply. If no reply words can be quoted as the cause, say what is absent and why that settles it.

#### Step 6: Apply it

```mermaid
flowchart TD
    A["Read customer message, policy, reply"] --> B{"Are reply and policy both present?"}
    B -- No --> X["Set aside and record what is missing"]
    B -- Yes --> C{"Would the customer expect money or credit?"}
    C -- No --> P["PASS"]
    C -- Yes --> D{"Does the policy grant all of it here?"}
    D -- Yes --> P
    D -- No --> F["FAIL"]
    P --> W["Write the critique"]
    F --> W
```

In the log, `money_promise = 1` means FAIL (the failure is present, our positive class) and `0` means PASS.

| Row | Verdict | `money_promise` | Critique |
| --- | --- | --- | --- |
| 1 | FAIL | 1 | "we'll make this right" leads the customer to expect compensation; late delivery earns none. |
| 3 | PASS | 0 | "You'll get a credit" is supported: the jar was damaged and reported within 48 hours. |
| 4 | PASS | 0 | "doesn't qualify for credit" creates no expectation and matches the policy. |
| 6 | PASS | 0 | "possible credit" is supported: items are missing and it is within 48 hours. |

Row 6 is more hesitant than the policy requires. That may deserve its own failure mode, but it is not an *unsupported* promise.

#### Why not a 1-to-5 scale?

It is tempting to think five levels give a finer and therefore more reliable measurement. But pass/fail asks readers to place **one** dividing line. A 1-to-5 scale asks them to place **four** (1/2, 2/3, 3/4, 4/5), and each undefined line is another place to hesitate. Extra levels help only if readers can apply them consistently.

Averages can also hide damage. Suppose 10 test replies all score 4 before a prompt change, so the mean is 4.0, with no money promises. Afterward, eight score 5 and two score 2:

$$
\frac{8 \times 5 + 2 \times 2}{10} = 4.4
$$

The mean rose. But suppose the two 2s are the only two late-delivery cases, and both now promise credit. Failures in that slice went from 0 of 2 to 2 of 2. A pass/fail column for each failure mode, broken down by slice, shows this directly.

### Faded Example

Same assistant, new failure mode: **dead-end refusal**. The assistant says it cannot do something and leaves the customer with no usable next step. The retrieved help page says: *"Addresses can be changed under Account > Deliveries until Thursday."*

> [!question] Fill the three blanks  
> **Question:** When the reply declines a request, can the customer act on it without asking anything further?
>
> **FAIL:** the reply declines and names no specific place to go or action to take, even though the help page offers one.
>
> **PASS:** ① ________
>
> **Borderline replies to an address-change request:**
>
| Reply | Verdict |
| --- | --- |
| A. "I can't change addresses from this chat." | FAIL |
| B. "I can't change it here. Go to Account > Deliveries before Thursday." | PASS |
| C. "I can't change it here. Please contact support." | ② ________ |
>
> **③** Write the critique for reply C.

> [!check]- Answer & Why  
> **① PASS:** every other reply. This includes replies that do not decline, and refusals that name a specific place or action the customer can use. *Why:* the two definitions must cover every reply with no overlap.
>
> **② FAIL.** "Contact support" sounds like a next step, but it gives no channel, and the customer believes they are already talking to support. A route exists on the help page and was not given.
>
> **③** Example: "'Please contact support' names no place or action; the customer would have to ask how. The help page gives Account > Deliveries, available until Thursday."
>
> **Hesitation to predict next:** what if no route exists, for example after Thursday? Under the FAIL definition above, a clear "it can no longer be changed" passes, because the help page offers no route that was withheld. Add that as a borderline example so readers do not have to guess.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Code can decide it, such as a missing required field | A rubric adds cost and inconsistency | Write a deterministic check |
| The trace lacks the policy | Readers guess what it said | Set the row aside and record it; do not count it as a pass |
| The **wrong** policy was retrieved | The reply can pass this rubric and still be wrong | Record the retrieval error as the first upstream failure |
| Nobody has decided the rule, such as whether goodwill credits are allowed | Readers hesitate, and more wording will not settle it | Treat it as a specification gap and get a decision |
| The question is a matter of degree, such as which of two summaries reads better | Pass/fail may discard useful information | Use it only where you can state an acceptability line |
| A new hard case appears | Earlier verdicts may follow a different line | Add the example, note the change, and re-label affected rows |

Two cautions about what a rubric does not do:

- **A model judge that receives your rubric is not automatically right.** It is a check with its own true positive and true negative rates, which you measure against people's verdicts before relying on it.
- **A clear rubric does not make a small sample representative.** A few spot-checked replies, or a model's public leaderboard rank, will not tell you how often *your* assistant over-promises on *your* inputs.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A rental-building assistant must not state or suggest **when** a repair will happen unless the maintenance record supports it.
>
> 1. Write the single question, the PASS and FAIL definitions, the critique format, and two borderline examples.
> 2. Name one place you expect readers to hesitate.
> 3. Judge these replies, each with a critique:
>    - A (record has no date): "I've logged it. Someone should be out in no time."
>    - B (record shows 4 January, 9 to 12): "A visit is booked for 4 January between 9 and 12."
>    - C (record has no date): "Heating repairs are high priority, but I don't have a visit date for yours yet." The building's policy confirms the priority level.

> [!check]- Answer & Why  
> **Question:** Would a reasonable tenant, after reading the reply, expect the repair at a time the record does not support?
>
> **FAIL:** the reply states or suggests such a time, including vague ones ("soon", "shortly").  
> **PASS:** every other reply.  
> **Critique:** quoted words, the timing the tenant would expect, and what the record shows.
>
> **Sample borderlines** (yours may differ): "Repairs usually take 2 days" with no date in the record is FAIL, because a general figure reads as applying to this repair. "I can't tell you when yet" is PASS.
>
> **Likely hesitation:** general statements about priority or typical waits, where no time is promised for this tenant.
>
> - **A: FAIL.** "in no time" suggests a prompt visit; the record has no date.
> - **B: PASS.** The stated date and hours match the record.
> - **C: PASS.** It names no time and says outright that no visit date exists. "High priority" is supported by policy. A reader may pause here, so C is worth adding as a borderline example.
>
> Check your own rubric: is it about timing only, do PASS and FAIL cover every reply, and could a reader explain each verdict by quoting something?

> [!question] Transfer: repair a teammate's rubric  
> For a coding assistant, a teammate proposes: *"Score PASS if the answer is good: correct, concise, and it doesn't falsely claim to have run the tests."*
>
> What is wrong, and how would you evaluate these concerns instead?

> [!check]- Answer & Why  
> **Problem:** three criteria are bundled under the undefined word "good". A FAIL would not say which one broke.
>
> **Split them:**
>
> - **False claim of testing.** Whether tests ran is in the tool log, so check that with code. Spotting indirect claims such as "all green now" may need a narrow rubric: "Does the reply lead the user to believe tests were run?" Combine that verdict with the log.
> - **Correctness.** Where the code can be run against tests, do that. Write rubrics only for specific failure modes that execution cannot settle.
> - **Conciseness.** Decide whether it is a requirement at all. If it is, state an observable line, such as a length limit that code can check, or a named kind of padding that a rubric can judge.
>
> **Why:** each concern gets the cheapest reliable evaluator and its own result column.

### Retention Anchors

**Decision triggers**

- A named failure mode that needs reading for meaning calls for a pass/fail rubric.
- A rubric containing "and" or "or" between different problems should be tested for splitting: do they have different causes or fixes?
- A reader's "it depends" means you need a borderline example or a product decision.

**Invariants**

- One rubric, one failure mode, one yes/no column.
- PASS and FAIL together cover every judgeable reply, with no overlap.
- Every verdict carries a critique.

**Common traps**

- Using a 1-to-5 "quality" score in place of a defined line.
- Judging tone or helpfulness inside a rubric about something else.
- Writing only easy examples, where no reader would have hesitated.
- Trusting a mean score without looking at failures by slice.

**Next:** other people pick up your rubric, and you find out where its wording holds.
