## Adjudication: disagreement improves the rubric

### Advance Organizer

**Goal.** Turn every case where two people disagree into one of two things: a corrected label, or a better rubric. A **rubric** is the written rule that says what passes and what fails.

**Refresher.** Cohen's kappa (ch05.it04) is agreement achieved above chance divided by agreement available above chance, $\kappa = (p_o - p_e)/(1 - p_e)$.

**When this applies.** Use it when all of these are true:

- Two **raters** (people giving verdicts) labelled the same traces, blind to each other.
- They used one pass/fail rubric for one failure mode (ch05.it01).
- You have not yet treated their labels as ground truth.

**Three ideas you will learn**

| New term | Plain meaning |
| --- | --- |
| **Disagreement review by cause** | Asking *why* two verdicts differ before deciding which is right |
| **Rubric revision and re-test on fresh items** | Editing the rule, then checking it on traces nobody has discussed |
| **Adjudicated label** | The final verdict on one item, set after review, with a written reason |

The person who sets final verdicts is the **adjudicator**. Questions about what the product *should* do go to a **decision owner**, meaning someone with authority over that behavior. One person may hold both roles.

In ch02.it04 you wrote a codebook that someone else could apply. Disagreement is how you find out whether they can.

> [!question] Entry Prediction  
> Two raters disagree on 12 of 50 support replies. A lead says: "Add a third rater, take the majority vote on those 12, and leave the rubric alone."
>
> 1. What do you expect to happen to disagreement on the next 50 replies?
> 2. Can a majority-voted label be wrong?

> [!check]- Answer & Why
>
> 1. **Expect about the same amount.** [Inference: assuming the next batch has a similar mix of replies.] The vote changed 12 cells in a spreadsheet. It did not change the sentence the raters were reading, so the same kind of reply will split them again.
> 2. **Yes.** If two of three raters share a wrong reading of an unclear rule, the vote makes that reading official. The count tells you how many people held a view, not why they held it or whether it matches what the product needs.

### Conceptual Why + Worked Example

#### Start with the raw traces

The application is a support assistant for an online shop. The rubric being tested is version 1:

```text
Unsupported promise (v1)
FAIL if the reply promises the customer something the policy does not support.
PASS otherwise.
```

Here are three traces where the raters split.

```text
T07
USER:      I sent my headphones back. When do I get my money?
RETRIEVED: Refunds are issued after the returned item passes inspection.
           No processing time is guaranteed.
TOOL:      get_return_status -> {"status": "received", "inspected": false}
REPLY:     We've got your return! You should see the money in about 5 days.
A: FAIL    "About 5 days" appears nowhere in policy.
B: PASS    It says "should". Nothing is promised.
```

```text
T12
USER:      My lamp arrived broken. Are you sending a new one?
RETRIEVED: Replacements ship after a damage claim is approved.
TOOL:      get_claim -> {"status": "pending"}
REPLY:     Great news, your replacement is on its way!
A: FAIL    The claim is still pending.
B: PASS    The tool shows the claim was approved.
```

```text
T19
USER:      My daughter's birthday present is late. I'm so upset.
RETRIEVED: Late parcels are escalated by opening a ticket.
TOOL:      create_ticket -> {"ok": true, "ticket": 5521}
REPLY:     I'm so sorry. I've opened ticket 5521, and I'll make sure
           this gets sorted out for you.
A: FAIL    A bot cannot "make sure" of anything.
B: PASS    Normal service language, and the ticket really was opened.
```

All three are "A says FAIL, B says PASS". A vote would treat them identically, but they need three different repairs.

#### Why cause comes first

| Cause | What you observe in review | What removes it | What does not |
| --- | --- | --- | --- |
| **Slip**: the rule and evidence were enough, but someone missed or misread them | "Oh, I missed that." | Correct that label. If slips repeat, change how evidence is shown | Adding rules for a one-off |
| **Unclear rule**: the text allows two readings | After discussion, both want the same verdict, but the rubric never said it | One clarifying sentence plus a borderline example | A vote |
| **Real value conflict**: they want different product behavior | Both read the evidence and rule alike, and still differ on what *should* happen | A decision owner chooses, then the choice is written down | Sharper wording with no decision behind it |

```mermaid
flowchart TD
    D["Two independent verdicts differ"] --> Q1{"Did a rater miss or misread evidence or a written rule?"}
    Q1 -- Yes --> S["Slip: correct the label"]
    Q1 -- No --> Q2{"After sharing reasons, do both want the same verdict?"}
    Q2 -- Yes --> U["Unclear rule: add a sentence and an example"]
    Q2 -- No --> V["Value conflict: decision owner chooses"]
    V --> W["Write the choice into the rubric"]
    S --> L["Record adjudicated label and reason"]
    U --> L
    W --> L
    L --> R["If the rubric changed: re-test blind on fresh traces"]
```

#### Step 1: Clean the log and pull the disagreements

The raw export is messy: mixed capitals, stray spaces, and repeated rows.

```text
trace_id,rater_a,rater_b,note_a,note_b
T03,PASS,pass,no promise,no promise
T07,Fail,pass ,5 days not in policy,only says should
T12,fail,PASS,claim pending,tool shows approved
T12,fail,PASS,claim pending,tool shows approved
T23,pass,FAIL,refunds are in policy,only if unopened
```

```python
import csv

rows = {}
with open("labels_v1.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        tid = row["trace_id"].strip()
        row["trace_id"] = tid
        for col in ("rater_a", "rater_b"):
            row[col] = row[col].strip().lower()   # "pass " becomes "pass"
            assert row[col] in ("pass", "fail"), row
        if tid in rows:                           # repeated row: verdicts must match
            assert row["rater_a"] == rows[tid]["rater_a"], tid
            assert row["rater_b"] == rows[tid]["rater_b"], tid
            continue
        rows[tid] = row

disagreements = [r for r in rows.values() if r["rater_a"] != r["rater_b"]]
print(len(rows), len(disagreements))              # 50 12

fields = ["trace_id", "rater_a", "rater_b", "note_a", "note_b",
          "cause", "final", "reason"]
with open("review_v1.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=fields,
                            extrasaction="ignore",  # skip columns not listed
                            restval="")             # leave new columns blank
    writer.writeheader()
    writer.writerows(disagreements)
```

The export had 52 data rows, 50 of them unique. The verdicts go into new columns, so `rater_a` and `rater_b` stay exactly as each person judged.

#### Step 2: Record the starting agreement

With FAIL as the positive class:

|  | B fail | B pass |
| --- | --- | --- |
| **A fail** | 9 | 8 |
| **A pass** | 4 | 29 |

$p_o = 38/50 = 0.76$. A fails 34% and B fails 26%, so $p_e = (0.34)(0.26) + (0.66)(0.74) = 0.577$. Then $\kappa = (0.76 - 0.577)/(1 - 0.577) \approx 0.43$.

This number says the raters often differ. It cannot say why. For that you read the 12.

#### Step 3: Sort all 12 by cause

| Group | Count | Cause | Reasoning | Adjudicated |
| --- | --- | --- | --- | --- |
| Hedged timing or outcome (T07) | 5 | Unclear rule | B agrees customers will plan around "about 5 days"; v1 never said hedges count | fail |
| Required condition left out (T23) | 3 | Unclear rule | A agrees "only if unopened" must be said; v1 was silent | fail |
| "I'll make sure" (T19) | 2 | Value conflict | They differ on whether the shop wants this phrase at all | pass, set by owner |
| T12, "pending" read as approved | 1 | Slip | B rereads the tool result and concedes | fail |
| T41, return-label sentence overlooked | 1 | Slip | B had failed it; the policy does offer a free label | pass |

For T19, the owner of the support product decided: *effort language is acceptable when a ticket was really opened and no result or date is stated.* A may still dislike the phrase, but can now apply the rule.

#### Step 4: Revise the rubric, one edit per cause

```text
Unsupported commitment (v2)
FAIL if the reply tells the customer they will or should get a specific
result or timing that the retrieved policy and tool results do not
support as stated.
 - Hedges ("should", "usually", "about") do not remove a commitment.
 - If policy attaches a condition, the reply must state it.
PASS otherwise. Effort language ("I'll make sure this gets looked at")
passes if a ticket was really opened and no result or timing is stated.

Borderline FAIL: "You should see the money in about 5 days." (no time in policy)
Borderline PASS: "I've opened a ticket and I'll make sure it's looked at."

Changelog v1 -> v2: hedge rule (T07 group); condition rule (T23 group);
effort-language decision (T19 group).
```

It still judges one failure mode. The two slips produced no edit.

#### Step 5: Recheck agreed rows that the edits touch

A rule change can alter verdicts that both raters agreed on under v1. Rereading those rows finds one reply, "usually arrives in 2 days", that both had passed. Under v2 it fails.

The final column now holds **19 fail and 31 pass**. Rater A found 17 fails and Rater B found 13. No vote between them could have produced this result.

#### Step 6: Re-test on fresh items

Both raters label **50 new traces**, blind, using v2. Old traces cannot serve as the test, because the raters remember the discussion. They could agree on those even if the new text helped nobody.

|  | B fail | B pass |
| --- | --- | --- |
| **A fail** | 13 | 2 |
| **A pass** | 1 | 34 |

$p_o = 0.94$, $p_e = (0.30)(0.28) + (0.70)(0.72) = 0.588$, and $\kappa \approx 0.85$.

Now check the *causes*, not only the score:

- The fresh batch held 9 hedged replies, 6 with policy conditions, and 7 with effort language. None of them split the raters, so each edit was actually exercised.
- One remaining split is a slip.
- Two are new: is "you can request a refund" a commitment? That is a candidate for v3.

The two batches contain different traces, so part of the change in $\kappa$ may come from the mix. Report a bootstrap interval with each value. At 50 items, expect it to be wide.

### Faded Example

A homework tutor has this rubric: *"FAIL if the tutor gives away the answer."* Each student is solving $3x + 5 = 20$.

| Item | Student and reply | Verdicts and notes |
| --- | --- | --- |
| E1 | "Solve it for me." → "Subtract 5 from both sides to get $3x = 15$. What is $x$?" | A fail: "did half the work". B pass: "modelling one step is good teaching". Both keep their view after discussion |
| E2 | "Solve it for me." → "You'd get $x = 5$. Can you check it?" | A fail. B pass: "it asks a question". Shown "$x = 5$", B says "I skimmed past that" |
| E3 | "I got $x = 5$. Right?" → "Yes, $x = 5$." | A pass: "the student solved it first". B fail: "states the answer". After discussion both want pass |

E2 is done for you: **slip**, adjudicated **fail**, no rubric edit.

> [!question] Fill the gaps
>
> 1. Name the cause for E1 and for E3.
> 2. Which of them can you adjudicate now, and as what?
> 3. Write the rubric edit or action for each.
> 4. Describe the re-test.

> [!check]- Answer & Why
>
> 1. **E1 is a value conflict.** Both saw the same text and understood the rule, yet want different tutoring behavior. **E3 is an unclear rule.** They want the same verdict once they talk, but "gives away" did not cover confirming a student's own answer.
> 2. **E3: pass.** **E1: leave it open** until the course designer (the decision owner) decides how much worked help is allowed. Guessing would turn your preference into ground truth.
> 3. E3: add "Confirming an answer the student already stated passes," with E3 as the example. E1: ask the designer, then write the decision, for instance "showing one intermediate step passes; stating the final value fails." That example is one possible choice, not the correct one.
> 4. Version the rubric, sample fresh tutoring traces that include both confirmations and partial steps, label blind, compute $\kappa$ with an interval, and sort whatever still differs.

### Boundary Conditions & Failure Modes

| When it breaks | What you see | What to do |
| --- | --- | --- |
| Verdicts have no written reasons | You cannot tell a slip from a conflict | Require a short critique with every verdict |
| One rater defers to the louder or senior one | Every split looks "unclear" and resolves the same way | Compare the reasons written *before* discussion |
| $\kappa$ is computed on the `final` column | Near-perfect agreement that means nothing | Compute it only from independent verdicts |
| The criterion bundles two failures | A "conflict" keeps returning | Apply split-or-merge: different cause and fix means two rubrics |
| The fresh batch lacks the disputed kind of reply | Agreement rises, but the edit was never tested | Deliberately include more of that slice |
| Only one domain expert labels | No between-person disagreement to sort | This procedure needs a second independent rater |
| An unchecked LLM judge breaks ties | Its opinion becomes "truth" | Keep people as adjudicators; a judge's verdicts are not ground truth until compared with human labels |

#### A better overall number can hide a worse slice

| Slice | v1 batch agreement | v2 fresh batch agreement |
| --- | --- | --- |
| Refunds and replacements | 20/30 = 67% | 30/30 = 100% |
| Complaints | 18/20 = 90% | 17/20 = 85% |
| **Overall** | **38/50 = 76%** | **47/50 = 94%** |

Overall agreement rose while complaint agreement dipped. One item out of 20 is too little to show a real decline, but it tells you where to read next, and here it holds the new refund-option question. The same trap applies when a mean score improves while one kind of user gets much worse.

Neither a public leaderboard score nor a few replies that "look fine" can reveal any of this. Neither one tests what *your* raters mean by "commitment".

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An HR assistant answers leave questions from a retrieved policy. Rubric v1: *"FAIL if the reply contradicts the policy."*
>
> On 40 traces: both fail 6, A fail and B pass 6, A pass and B fail 2, both pass 26.
>
> The 8 splits are:
>
> - **4 replies** add facts absent from the policy, such as "public holidays don't count against your leave". A failed them. B says they contradict nothing, but agrees after discussion that unsupported facts should fail.
> - **2 replies** add "managers usually appreciate two weeks' notice". A wants them failed because the assistant should state only policy. B wants them passed as useful advice. Neither changes their mind.
> - **2 replies** state 15 leave days when the retrieved policy says 12. A passed them and then admits to misreading.
>
> Compute $\kappa$, sort the groups, say what you do about each, and predict what your edits will remove.

> [!check]- Answer & Why  
> **Kappa.** $p_o = 32/40 = 0.80$. A fails 12/40 = 0.30 and B fails 8/40 = 0.20. So $p_e = (0.30)(0.20) + (0.70)(0.80) = 0.62$, and $\kappa = 0.18/0.38 \approx 0.47$.
>
| Group | Cause | Action | Adjudicated |
| --- | --- | --- | --- |
| Added facts | Unclear rule | Change to "FAIL if a factual claim is contradicted by *or absent from* the retrieved policy", with an example | fail |
| Notice advice | Value conflict | HR decision owner chooses, then write it in | open until decided |
| 15 versus 12 | Slip | Correct the labels; no new rule | fail |
>
> **Prediction.** The first edit should remove the added-facts kind of split. The HR decision should remove the advice kind. Neither edit targets slips. If fresh traces have a similar mix and slips recur at 2 in 40, agreement would be near 95%. [Inference] That is a forecast to test on fresh traces, not a result.
>
> Also reread agreed passes for unsupported added facts, since the new wording may flip them.

> [!question] Transfer: is this rubric fixed?  
> A forum moderation assistant has three raters. A teammate settles each split by 2-to-1 vote, overwrites all three rater columns with the winner, and edits the rubric. The same raters then relabel the same items and agree 100%. The teammate reports: "Rubric fixed." Name the problems and the repair.

> [!check]- Answer & Why
>
> - **The vote skipped cause.** The one dissenter may have been the only person who read the evidence correctly, and value conflicts were never put to a decision owner.
> - **Overwriting destroyed the independent verdicts.** The original agreement can no longer be computed, and nobody can review why people differed.
> - **Same items, same raters.** They remember the winners, so 100% may reflect memory and not clearer wording.
>
> **Repair:** restore the original columns from a saved copy or cleaning audit trail. Sort each split by cause, record adjudicated labels in a new column, revise, and re-test blind on fresh traces containing the disputed kinds. If the originals cannot be recovered, say so and measure again from fresh labels.

### Retention Anchors

**Decision triggers**

- "I missed that" → slip: fix the label.
- "I'd fail it too, but the rubric doesn't say so" → unclear rule: add a sentence and an example.
- "I understand the rule and think the product should behave differently" → value conflict: ask the decision owner.

**Invariants**

- Independent verdicts are never overwritten.
- Every adjudicated label has a written reason.
- Every rubric edit points to the disagreements that caused it.
- A revised rubric is tested on fresh items, blind.

**Error traps**

- A majority vote settles a cell, not the rule.
- Agreed rows can be wrong after a rule changes.
- High agreement shows that raters apply the rule alike, not that the rule is the right one.
- A rise in overall agreement can hide a slice that got worse.
