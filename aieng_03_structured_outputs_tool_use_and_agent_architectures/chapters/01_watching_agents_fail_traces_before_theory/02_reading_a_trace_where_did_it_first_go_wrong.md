## Reading a Trace: Where Did It First Go Wrong?

### Advance Organizer

**Goal.** Given a raw log from a failed run, rebuild what happened and mark the **first step** where the actual state left the intended state.

**Refresher (ch01.it01).** In the bare tool loop, the model writes a tool call as text, your harness (the program around the model) reads it and runs the matching function, and the result, called the observation, is appended to the message list.

**When to use this.** Use it whenever a multi-step run produced a wrong result, an error, or a complaint. It also applies when you only *suspect* something is off.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Execution trace** | The ordered record of one run: what the model proposed, what code ran, what came back, and what changed outside the program |
| **Step boundary** | The point where one pass of the loop has finished and the next has not started |
| **First divergence vs. later symptom** | The *first divergence* is the earliest point where actual state differs from intended state. A *symptom* is where someone or something notices trouble |

**State** here means two things together: what is in the message list, and what is in the outside data, such as database rows.

---

> [!question] Entry Prediction  
> An agent handles a refund in three tool calls. Calls 1 and 2 report success. Call 3, "create a return label," replies with status `409` (the request conflicts with the current state) and the message `return window closed`.
>
> Which call would you fix?

> [!check]- Answer & Why  
> **You cannot tell yet.** The error tells you where trouble was *noticed*. The cause could be in call 3, or in either of the "successful" calls before it. A success status says a request was processed. It does not say the request, or the result, was the one you wanted.

---

### Conceptual Why + Worked Example

#### Why a trace has steps

A raw log is just lines of text in time order. To reason about it, you cut it into steps.

```mermaid
flowchart LR
    A["Message list going in"] --> B["Model proposes a tool call"]
    B --> C["Harness runs the code"]
    C --> D["Outside data read or changed"]
    D --> E["Observation appended"]
    E --> F(["Step boundary: compare actual with intended"])
```

A step boundary is a good place to stop and check, because nothing is half-done in the loop: the call has returned and the model has not yet acted on it. When the model finally answers without calling a tool, count that reply as a last step.

#### Why you walk forward

Each step reads what earlier steps left behind. If step 1 puts a wrong value into the message list, steps 2 and 3 can behave *sensibly* and still produce damage. Reading backward from the error, you may blame a step that did its job correctly with bad input.

```mermaid
flowchart LR
    S1["Step 1: wrong order ID returned<br/>FIRST DIVERGENCE"] -->|"ID carried forward"| S2["Step 2: refund written<br/>to that order"]
    S2 -->|"same ID carried forward"| S3["Step 3: 409 error<br/>SYMPTOM"]
    S3 --> S4["Final reply to customer"]
```

#### The procedure

1. **Write down the intended result first**, before reading the log.
2. **Keep one run.** Filter by its run ID, a label shared by all lines from that run.
3. **Cut at step boundaries.**
4. **For each step, record** the proposal, what ran, the observation, and any outside change.
5. **Walk forward** from step 1 and stop at the first mismatch.
6. **Mark the symptom separately.**
7. **Test your claim:** if only that step had been right, would the later trouble disappear?

#### Worked example

**Task:** "Customer C-7 wants a full refund for their most recent delivered order, and a return label for it."

**Table `orders` before the run** (money is in cents):

| order_id | customer_id | placed_on | status | total_cents | refunded_cents |
| --- | --- | --- | --- | --- | --- |
| O-101 | C-7 | 2026-03-02 | delivered | 1800 | 0 |
| O-205 | C-7 | 2026-08-14 | delivered | 6400 | 0 |
| O-309 | C-7 | 2026-11-20 | delivered | 4250 | 0 |
| O-412 | C-7 | 2026-12-18 | shipped | 2999 | 0 |

**Move 1: intended result.** The target is O-309. O-412 is newer but has not been delivered. So O-309 should end with `refunded_cents = 4250`, have a return label, and no other row should change. Assume its return window is still open.

**The raw log:**

```text
09:14:02.001 run=a1 model_reply  {"tool":"find_latest_delivered","args":{"customer_id":"C-7"}}
09:14:02.040 run=a1 db_query     SELECT order_id, total_cents FROM orders
                                 WHERE customer_id='C-7' AND status='delivered'
                                 ORDER BY placed_on ASC LIMIT 1
09:14:02.052 run=a1 observation  {"status":200,"order_id":"O-101","total_cents":1800}
09:14:02.900 healthcheck ok
09:14:03.400 run=a1 model_reply  {"tool":"refund_order","args":{"order_id":"O-101","amount_cents":1800}}
09:14:03.610 run=a1 db_write     UPDATE orders SET refunded_cents=1800 WHERE order_id='O-101'
09:14:03.622 run=a1 observation  {"status":200,"refunded_cents":1800}
09:14:04.300 run=a1 model_reply  {"tool":"create_return_label","args":{"order_id":"O-101"}}
09:14:04.450 run=a1 observation  {"status":409,"error":"return window closed"}
09:14:05.100 run=a1 model_reply  "I refunded your order, but I could not create a return label because the return window has closed."
```

**Moves 2–4: keep run `a1` and tabulate.** The `healthcheck` line belongs to no run, so drop it.

| Step | Model proposed | Came back | Outside change | Matches intent? |
| --- | --- | --- | --- | --- |
| 1 | Find latest delivered order | O-101, `200` | none | **No:** should be O-309 |
| 2 | Refund O-101, 1800 | success, `200` | O-101 refunded | No |
| 3 | Label for O-101 | `409` | none | No |
| 4 | Final reply | (text) | none | No |

**Move 5: first divergence is step 1.** The model asked for the right thing with the right customer. The function's query was wrong. `ORDER BY placed_on ASC` sorts oldest first, and `LIMIT 1` keeps only the top row. It needed `DESC`, newest first.

**Move 6: symptom is step 3.** The label rule rejected a March order.

**Move 7: test.** With `DESC`, step 1 returns O-309 and 4250. The refund and label then target the intended order. The explanation holds.

Notice two further facts:

- **The first damage to outside data is at step 2**, one step after the cause and one before the error.
- **Fixing the code does not fix the data.** O-101 still shows a refund. A database write persists after the run ends, so that row, and any money actually sent, needs its own correction.

> [!warning] The tempting wrong conclusion  
> "Step 3 showed the error, so the label tool is broken." The label tool enforced its rule correctly on the order it was given. Loosening that rule would remove the only visible alarm and leave the wrong refund in place.

---

### Faded Example

**Task:** "Enroll student S-5 in the course with code `MATH2`, then create the fee invoice."

**Intended result:** one enrollment row (S-5, MATH2) and one invoice for the MATH2 fee.

```text
run=f3 model_reply  {"tool":"lookup_course","args":{"code":"MATH2"}}
run=f3 db_query     SELECT code FROM courses WHERE code LIKE 'MATH2%' LIMIT 1
run=f3 observation  {"status":200,"code":"MATH20"}
run=f3 model_reply  {"tool":"enroll","args":{"student_id":"S-5","code":"MATH20"}}
run=f3 db_write     INSERT INTO enrollments VALUES ('S-5','MATH20')
run=f3 observation  {"status":201,"result":"created"}
run=f3 model_reply  {"tool":"create_invoice","args":{"student_id":"S-5","code":"MATH20"}}
run=f3 observation  {"status":404,"error":"no fee set for MATH20"}
```

Hints: `LIKE 'MATH2%'` matches any code that *starts with* `MATH2`. With no `ORDER BY`, the database does not promise which match comes first. Status `201` means something was created.

> [!question] Fill the blanks
>
| Step | Came back | Outside change | Matches intent? |
| --- | --- | --- | --- |
| 1 | `MATH20` | none | (a) ___ |
| 2 | `201` | (b) ___ | (c) ___ |
| 3 | `404` | none | No |
>
> (d) First divergence: ___  
> (e) Symptom: ___  
> (f) After you fix the query, what still needs attention? ___

> [!check]- Answer & Why  
> **(a)** No. The intended code was `MATH2`.  
> **(b)** A new enrollment row (S-5, MATH20).  
> **(c)** No. It enrolls the student in the wrong course.  
> **(d)** Step 1. The model asked for `MATH2`, but the query allowed a longer code to match. The condition should be exact: `code = 'MATH2'`.  
> **(e)** Step 3, the `404`.  
> **(f)** The wrong enrollment row remains until someone corrects it. Also note why this bug is slippery: the same query might return `MATH2` on another day, so one good rerun would not prove it was fixed.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure struggles | What to do |
| --- | --- | --- |
| **A line is missing** (say, the query was never logged) | You can see that O-101 came out of step 1, but not why | Claim only what the record shows, then log more |
| **The intent is ambiguous** ("latest order": latest *placed* or latest *delivered*?) | No intended state means no divergence to mark | Settle the meaning with whoever owns the task |
| **Runs are mixed together with no run ID** | Time order is not step order for any single run | Add run IDs; treat any reconstruction as tentative |
| **You rerun and it works** | The model samples its output, so a new run can take a different path | Analyze the trace of the run that failed |
| **A second, unrelated mistake exists** | The first divergence does not explain everything | Fix it, then apply step 7 again to what remains |

Two things that look like divergences may not be:

- **An error reply can be the intended result.** If the task is to check whether a record exists, "not found" may be the correct answer.
- **An extra harmless step** may waste time without moving state away from the goal. Note it, but do not call it the cause.

Also, asking the model "what went wrong?" gives you more model-written text. It may suggest where to look, but the evidence is the recorded calls, observations, and rows. The final reply in the worked example sounded reasonable and never mentioned that the wrong order had been refunded.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> **Task (run on 2026-12-26):** "Extend loan L-8 by 14 days from its current due date, then email member M-3 the new date. If someone else has a hold (a reservation) on the book, do not extend."
>
> 
>
```text
run=k2 model_reply  {"tool":"get_loan","args":{"loan_id":"L-8"}}
run=k2 observation  {"status":200,"member_id":"M-3","due_date":"2026-12-30"}
run=m9 model_reply  {"tool":"get_loan","args":{"loan_id":"L-44"}}
run=k2 model_reply  {"tool":"check_holds","args":{"loan_id":"L-8"}}
run=m9 observation  {"status":503,"error":"service unavailable"}
run=k2 observation  {"status":404,"error":"no holds found"}
run=k2 model_reply  {"tool":"renew_loan","args":{"loan_id":"L-8","days":14}}
run=k2 tool_debug   renew_loan base_date=2026-12-26 add_days=14
run=k2 db_write     UPDATE loans SET due_date='2027-01-09' WHERE loan_id='L-8'
run=k2 observation  {"status":200,"due_date":"2027-01-09"}
run=k2 model_reply  {"tool":"send_renewal_email","args":{"member_id":"M-3","due_date":"2027-01-09"}}
run=k2 observation  {"status":422,"error":"renewal shorter than 14 days"}
```
>
> (`503`: the service could not handle the request right now. `422`: the request was understood but could not be processed.)
>
> Give the intended due date, the first divergence, the symptom, and any outside data now wrong.

> [!check]- Answer & Why  
> **Intended due date:** 2026-12-30 plus 14 days is **2027-01-13**.
>
> **First divergence:** the `renew_loan` step. The `tool_debug` line shows the code added 14 days to the run date (12-26) instead of the current due date (12-30). The model's request was correct.
>
> **Symptom:** the `422` from the email tool, one step later.
>
> **Wrong data:** loan L-8 now says 2027-01-09, four days short.
>
> **Two traps:** the `503` belongs to run `m9`, so it is not part of this story. The `404` is the *first error-looking line* in run `k2`, but it means nobody is waiting for the book, which is exactly what allows the renewal.

> [!question] Problem 2: transfer (no error anywhere)  
> **Task:** "Save last week's sales total, in dollars, to the reports table and post it to the team."
>
> 
>
```text
run=w1 model_reply  {"tool":"sum_sales","args":{"week":"2026-W51"}}
run=w1 db_query     SELECT SUM(amount_cents) FROM sales WHERE week='2026-W51'
run=w1 observation  {"status":200,"total_dollars":125000}
run=w1 model_reply  {"tool":"save_report","args":{"week":"2026-W51","total_dollars":125000}}
run=w1 observation  {"status":201}
run=w1 model_reply  {"tool":"post_message","args":{"text":"Week 51 sales: $125000"}}
run=w1 observation  {"status":200}
```
>
> The next morning a manager says the figure is far too high. Where is the first divergence, and what is the symptom?

> [!check]- Answer & Why  
> **First divergence:** step 1. The query adds up **cents**, but the observation labels the number **dollars**. The true total is 125,000 cents, which is $1,250.00. The code needed to divide by 100 before using that label.
>
> **Symptom:** the manager's complaint. It does not appear in the log at all.
>
> **Why it matters:** a trace with only success statuses can still be a failed run. You find the divergence by comparing values with intent, not by searching for the word "error." Both the saved report and the posted message now need correction.

---

### Retention Anchors

**Decision triggers**

| When you notice… | Do this |
| --- | --- |
| An error at step *n* | Check steps 1 through *n* in order before changing anything |
| All successes but a wrong outcome | Compare actual values with intended values at each boundary |
| Lines from several runs | Filter by run ID first |
| You cannot say what should have happened | Define the intent before judging the trace |

**Invariants**

- Intended state is written down before the log is judged.
- The first divergence is at or before the symptom, never after it.
- A status code describes how a request was handled, not whether your goal was met.
- Repairing code and repairing already-changed data are separate jobs.

**Common error traps**

- Blaming the step that printed the error.
- Stopping at the first scary-looking line instead of the first *mismatch*.
- Treating the model's final message as a record of what happened.
- Treating one successful rerun as proof of a fix.

**One-sentence model:** walk forward, compare at every boundary, and name the first mismatch before you explain the loudest one.
