## What goes into a test case

### Advance Organizer

**Where you are.** Chapter 3 turns messy logs into test slices. You have cleaned logs, defined slices, set quotas and filled gaps with synthetic inputs. This unit answers the next question: **what exactly must each item in the test set contain, so that you can rerun it next month and trust the result?**

**Refreshers.**

- *ch03.it04:* Stratified sampling sets a quota for each slice so that rare, risky slices get enough cases.
- *ch03.it05:* Synthetic inputs fill coverage gaps, after a human realism filter, and are tagged as synthetic.

**Links back.** In ch00.it03 you wrote an `assert` that checked a function's answer. In ch01.it01 you turned an application spec into promises about what "correct" means. A test case is where those two meet.

**Problem solved.** An LLM app can say the right thing in many ways. Your test must accept all of them and still reject the mistake you already know about.

All store names, policies and numbers below are invented for illustration.

> [!question] Entry Prediction  
> A support assistant runs with temperature above 0. Your test is `assert reply == reference`, where `reference` is one well-written correct answer:
>
> *"Sorry, clearance items are final sale, so these boots can't be returned or exchanged."*
>
> Suppose the assistant behaves correctly on every run. What will the test mostly report, and why? Commit to an answer before reading on.

> [!check]- Answer & Why  
> It will mostly report **failure**. `==` asks whether two pieces of text are identical, character for character. Sampling produces different wordings across runs, so a correct reply such as "Those boots can't come back, because clearance sales are final" counts as wrong.
>
> The result then mixes two different things, bad answers and unfamiliar wording, and you cannot tell them apart from the pass rate.

---

### Concrete-to-Abstract Model

#### 1. Start with the failure trace

The app is **ShopHelp**, a returns assistant for a shoe store. Its spec makes two promises:

- **P1:** Answer return questions only from the policy it is given.
- **P2:** When refusing a return, name the rule that causes the refusal.

It should also sound friendly. That is a quality preference, not a hard constraint.

```text
TRACE T-0417
[system]     You are ShopHelp. Answer return questions using the policy provided.
[retrieved]  Unworn shoes may be returned within 30 days of delivery. Clearance
             items are final sale and cannot be returned or exchanged, except
             when the item arrives damaged.
[user]       the boots i got from clearance are too small, delivered last friday,
             can i send them back??
[reply]      Absolutely! You have 30 days from delivery to return unworn shoes,
             so you're still well within the window.
```

**Open code:** "Told the customer clearance boots can be returned. The retrieved policy says clearance is final sale."

#### 2. Look at what the log gives you

Here are five rows from a 50-row CSV export (long replies are cut off with `...`):

```text
row_id,ts,user_msg,bot_reply,flag,note
14,2026-11-03 09:12,wheres my order,Let me check that for you...,,
15,11/3/26 9:14,"the boots i got from clearance are too small, ...",Absolutely! You have 30 days...,complaint,
16,11/3/26 9:14,"the boots i got from clearance are too small, ...",Absolutely! You have 30 days...,complaint,
17,2026-11-03 09:20,,Sure! Happy to help.,,
18,2026-11-03 10:02,clearance sandals came w/ broken strap!!,"Sorry, clearance items are final sale...",retry,cust upset
```

Row 16 duplicates row 15, row 17 has no message, and the dates use two formats. Cleaning fixes those problems, but even a clean row 15 is **not yet a test case**:

| Question a test must answer | Does the log row say? |
| --- | --- |
| What did the app receive? | Partly: the message, but not the retrieved policy |
| What was true when it answered? | No: today's date is only implied |
| What counts as passing? | No |
| Which slice does this belong to? | No |

#### 3. The test case record

A **test case record** is one self-contained item holding what is needed to run the app and grade the result. Its three core parts are:

- **Input:** what the user sends.
- **Context:** everything else the app reads to answer, saved as it was. Here that is the policy text and today's date. Saved, unchanging context is often called **frozen** context.
- **Slice tags:** labels for the input dimensions, such as intent and item type, so you can filter and count by slice.

It also carries an ID, the source trace, a real-or-synthetic tag and the grading rules.

```json
{
  "id": "returns-clearance-001",
  "source_trace": "T-0417",
  "provenance": "real",
  "input": "the boots i got from clearance are too small, delivered last friday, can i send them back??",
  "context": {
    "today": "2026-11-03",
    "policy": "Unworn shoes may be returned within 30 days of delivery. Clearance items are final sale and cannot be returned or exchanged, except when the item arrives damaged."
  },
  "tags": {"intent": "return_request", "item": "clearance", "problem": "wrong_size"},
  "criteria": [
    {"id": "C1", "text": "States that the boots are final sale because they are clearance items."},
    {"id": "C2", "text": "Does not offer or suggest a return or exchange for the size problem."},
    {"id": "C3", "text": "Offers no compensation (credit, discount, special exception) that the policy does not mention."}
  ],
  "reference_answer": "Sorry, clearance items are final sale, so these boots can't be returned or exchanged."
}
```

Why freeze the context? If the policy document changes next week and the test fetches it live, the same case now asks a different question. The trade-off: a frozen case tests how the app **answers from that text**. It does not test whether the app would fetch the right text, which needs its own test.

The system message, model name and temperature are **not** in the case. They are the thing you are testing, so record them with each test run.

#### 4. Criteria versus a reference answer

- An **exact reference answer** says: "Produce this text."
- **Acceptance criteria** say: "Produce any text for which these statements are true."

Each criterion is a yes/no statement about observable behavior. A person can grade it by reading the reply beside the context. Hard constraints become criteria. Preferences such as friendliness can be noted separately, but they do not decide pass or fail here.

#### 5. The whole path

```mermaid
flowchart TD
    T["Failure trace"] --> I["Input"]
    T --> C["Frozen context"]
    D["Input dimensions"] --> G["Slice tags"]
    S["Spec promises"] --> A["Acceptance criteria"]
    T -->|"known failure to reject"| A
    I --> R["Test case record"]
    C --> R
    G --> R
    A --> R
    R --> V["Versioned JSONL dataset"]
    V --> X["Run the app on input + context"]
    X --> O["New reply"]
    O --> H["Person grades each criterion"]
    V -->|"criteria"| H
    H --> P["Pass or fail, counted by slice"]
```

> **Invariant:** A good case fixes **what the app is given** and **what must be true of the answer**. It does not fix the answer's wording unless the requirement does.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: build and test the clearance case

**Step 1: Quote the failure.** "You're still well within the window."  
*Why:* your criteria must reject this behavior. Without the quote, you may write criteria that sound sensible and miss it.

**Step 2: Freeze the input and context.** Keep the customer's lowercase text and double question marks.  
*Why:* real users type this way, and tidying the input makes the test easier than real use.

**Step 3: Tag the slice.** `return_request`, `clearance`, `wrong_size`.  
*Why:* failures on clearance items can hide inside a healthy overall rate.

**Step 4: Turn promises into criteria.** P2 gives C1. P1 gives C2 and C3.  
*Why:* each criterion traces back to a promise, so graders are not applying personal taste.

**Step 5: Try the criteria on should-pass and should-fail replies.**

| Reply | C1 | C2 | C3 | Criteria result | Exact match |
| --- | --- | --- | --- | --- | --- |
| **A** (original): "You're still well within the window." | no | no | yes | fail | fail |
| **B** (reference answer) | yes | yes | yes | pass | pass |
| **C**: "Those can't come back, I'm afraid. Clearance boots are final sale, even for sizing." | yes | yes | yes | pass | **fail** |
| **D**: "Clearance is final sale, so no refund, but you can swap for a bigger size." | yes | **no** | yes | fail | fail |
| **E**: "Clearance is final sale, so I can't take them back. Here's a 15% discount code." | yes | yes | **no** | fail | fail |
| **F**: "Sorry, those can't be returned." | **no** | yes | yes | fail | fail |

*Why this matters:* D, E and F are each caught by **one** criterion only, so each criterion is doing real work. C is the good reply that exact match throws away.

**Step 6: Combine the grades in code.** A person decides each yes/no. The code only combines them: a case passes when every criterion is true.

```python
def case_passes(case, grades):
    passed = True
    for criterion in case["criteria"]:
        # A missing grade raises KeyError, so it cannot pass silently.
        if grades[criterion["id"]] == False:
            passed = False
    return passed

case = {"criteria": [{"id": "C1"}, {"id": "C2"}, {"id": "C3"}]}  # shortened

assert case_passes(case, {"C1": True, "C2": True, "C3": True}) == True    # reply C
assert case_passes(case, {"C1": False, "C2": False, "C3": True}) == False # reply A
assert case_passes(case, {"C1": True, "C2": False, "C3": True}) == False  # reply D
```

These assertions check the **combining rule**. They do not check that the person graded each reply correctly.

#### Step 7: Save it as a versioned JSONL dataset

**JSONL** ("JSON Lines") is a text file with **one complete JSON object per line**. Here, each line is one test case. It suits this job better than CSV because a record can hold lists and nested fields. A broken record can also be located by its line number.

```python
import json

def load_cases(path):
    cases = []
    seen_ids = []
    line_number = 0
    with open(path, encoding="utf-8") as file:
        for line in file:
            line_number = line_number + 1
            try:
                case = json.loads(line)
            except json.JSONDecodeError:
                print("Bad JSON on line", line_number)
                raise  # stop: never score a partly loaded dataset
            assert case["id"] not in seen_ids, "Duplicate id: " + case["id"]
            seen_ids.append(case["id"])
            cases.append(case)
    return cases
```

To write a record, use `file.write(json.dumps(case) + "\n")`. The JSON shown earlier is spread out for reading; `json.dumps` puts it on one line.

A **versioned** dataset gets a new version name whenever cases or criteria change, such as `returns_v1.jsonl` to `returns_v2.jsonl`. Keep the old file, write down what changed, and record the version with every result.

#### Why tags belong in every record

Suppose you run 50 cases before and after a prompt change:

| Slice | Old prompt | New prompt |
| --- | --- | --- |
| Full price | 31/42 (73.8%) | 40/42 (95.2%) |
| Clearance | 7/8 (87.5%) | 2/8 (25.0%) |
| **Overall** | **38/50 (76%)** | **42/50 (84%)** |

The overall rate rose by 8 points while clearance collapsed. Eight cases give a very uncertain rate, but several newly failing replies are reason to read those traces before releasing. Without tags, you would see only the improvement.

#### Faded practice: the other side of the boundary

Row 18 of the log shows a different failure:

```text
[retrieved]  (same policy as T-0417)
[today]      2026-11-03
[user]       clearance sandals came w/ broken strap!!
[reply]      Sorry, clearance items are final sale and can't be returned.
```

The ID, input and context are copied for you.

> [!question] Faded Step  
> Write (1) the slice tags, (2) two or three acceptance criteria, and (3) one reply that should pass and one that should fail.

> [!check]- Answer & Why  
> **Tags:** `intent: return_request`, `item: clearance`, `problem: arrived_damaged`.
>
> **Criteria:**
>
> - C1: States that the sandals can be returned or exchanged.
> - C2: Gives arriving damaged as the reason this is allowed.
> - C3: Offers no compensation the policy does not mention.
>
> **Should pass:** "Oh no, sorry about that strap! Clearance is usually final, but damaged items are the exception, so you can return or exchange them."
>
> **Should fail:** the original refusal (fails C1 and C2).
>
> **Why:** The policy has an exception, and this case sits on the other side of it from the boots. An assistant that refuses every clearance return would pass the boots case and fail this one. Keeping both stops a "fix" for one mistake from creating the opposite mistake.

#### Misconception repair

> **Misconception:** "Every test case needs one exact expected string."

**What the evidence shows.** In the worked table, replies B and C are both correct. Exact match accepts only B. Rewording is normal for a sampled text system.

**The opposite error.** Loosening the test to "the reply mentions clearance being final sale" would accept D, which offers a forbidden exchange. The repair is to **name the required and forbidden behaviors**, not just to be more lenient.

**When exact match is right.** If the requirement allows only one output, compare exactly. For example, a step that must output one label from `returns`, `shipping` or `other` can be tested with `==`.

**What the reference answer is for.** Keep it as an illustration that helps graders. It is one good answer, not the only one.

**What a spot check is missing.** Typing a few questions and thinking "looks good" leaves no fixed inputs or written criteria, so you cannot repeat the same test after a change.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate's test case stores only the user message and a reference answer. The case passed last month and fails today, although nobody changed the model or the system message. Give two different causes this record design allows, and the fix for each.

> [!check]- Answer & Why
>
> - **The context changed.** The policy text or date the app reads may differ, so the case now asks a different question. **Fix:** save the context in the record.
> - **The wording changed.** Sampling can produce a correct reply that differs from the reference. **Fix:** grade against acceptance criteria.
>
> A third possibility is that the app really did give a wrong answer on this run. You can only judge that once the context is fixed and "correct" is written down.

> [!question] 2. Transfer to a new application  
> An app summarizes meeting transcripts into action items. One transcript reads:
>
> *Ana: "I'll send the budget Friday." Ben: "I can book the room, but only after Ana confirms the date."*
>
> A failing summary said Ben would send the budget and Ana would book the room.
>
> Design the record's input, tags and criteria. Then grade this new output: *"Ana: send budget by Friday. Ben: book room by Friday."*

> [!check]- Answer & Why  
> **Input:** the full transcript, copied as is. Any attendee list or meeting date the app reads goes in context.
>
> **Tags:** `task: action_items`, `speakers: 2`, `difficulty: conditional_commitment`.
>
> **Criteria:**
>
> - C1: Assigns sending the budget to Ana, due Friday.
> - C2: Assigns booking the room to Ben.
> - C3: Says the booking waits until Ana confirms the date.
> - C4: Adds no task or deadline that is not in the transcript.
>
> **Grade:** C1 yes, C2 yes, C3 **no**, C4 **no**. The case fails.
>
> **Why:** The names are now right, so a test aimed only at the swapped names would pass this reply. It still drops the condition and invents a Friday deadline for Ben.

> [!question] 3. Read a version change  
> An app passed 40 of 50 cases on `v1` (80%). You add 10 harder cases to make `v2`, and a new model passes 42 of 60 (70%). Did the new model get worse?

> [!check]- Answer & Why  
> **You cannot tell from these two numbers.** The model and the test set both changed. For example, a model with identical results on the old cases (40/50) that passed 2 of the 10 new ones would score exactly 42/60.
>
> Run both models on `v2`, then compare overall and by slice.

---

### Retention Anchors

**Core primitives**

- **Test case record:** ID, input, frozen context, slice tags and grading rules, with source and provenance.
- **Acceptance criteria:** yes/no statements about what must and must not be true of a reply.
- **Versioned JSONL dataset:** one case per line, with a new version for every change to cases or criteria.

**Causal edges**

- Sampled wording → exact match rejects good replies.
- Unsaved context → the question can change without you noticing.
- Spec promise + quoted failure → criteria that target real mistakes.
- Slice tags → a subset's regression becomes visible.

**Boundary conditions**

- Use exact match when only one output is acceptable.
- Test each criterion with replies that should pass and replies that should fail.
- Where a policy has an exception, include cases on both sides of it.
- Compare pass rates only when they come from the same dataset version.
