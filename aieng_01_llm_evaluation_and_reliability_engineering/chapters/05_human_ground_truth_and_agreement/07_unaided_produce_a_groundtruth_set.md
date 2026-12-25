## Unaided: produce a ground-truth set

### Advance Organizer

**Goal.** Turn a messy log of an LLM application's replies into **ground truth**: pass/fail labels, decided by people, that you treat as the reference answer. A check or an LLM judge earns trust only by being compared with such labels. Its own scores are not ground truth.

**Three refreshers**

- **Stratified sampling** (ch03.it04): you deliberately take enough cases from each rare group (a *stratum*), instead of hoping a random draw includes them.
- **Kappa** (ch05.it05): agreement between two raters beyond what chance would give. Read it together with each rater's pass rate and an interval.
- **Adjudication** (ch05.it06): a domain expert settles disagreements, and the causes feed back into the rubric.

**Two rates you will protect.** Here a **detector** is any check or judge that outputs pass or fail. This unit picks **pass** as the positive class:

| Name | Question it answers | Rows it uses |
| --- | --- | --- |
| TPR (true positive rate) | Of the replies people passed, what share does the detector pass? | Human-pass rows only |
| TNR (true negative rate) | Of the replies people failed, what share does the detector fail? | Human-fail rows only |

**When to use this procedure:** before you rely on any detector's output, and again whenever the rubric changes.

> [!question] Entry Prediction  
> You label 30 randomly chosen replies. 28 pass and 2 fail. A lazy detector answers "pass" to everything. What share of rows does it get right, and what is its TNR? If a better detector catches both failures, how much have you learned?

> [!check]- Answer & Why  
> The lazy detector is right on 28/30, about 93%, with a TNR of 0/2 = 0. The high score comes from the class mix, not from any ability to find failures.
>
> A detector that catches both failures scores TNR = 2/2 = 1.00. Even a detector that catches each failure only half the time would do that with probability $0.5 \times 0.5 = 0.25$. Two failures cannot separate a good detector from a lucky one.
>
> Ad-hoc spot checks are weaker still. If 5% of replies fail, the chance that 10 random replies contain no failure is $0.95^{10} \approx 0.60$.

---

### Conceptual Why + Worked Example

#### The idea

TPR and TNR each have their own denominator. To measure TNR precisely you need **many human-fail rows**, and random traffic from a mostly working system supplies few.

A **labeled sample with enough passes and fails** is a human-labeled set in which *each* class is large enough to give its rate a usefully narrow interval. You get there by adding cases from places where failures gather, such as complaints.

#### Start from raw traces

The application is a clinic booking assistant. Its system message says to report a change only after the booking tool succeeds.

```text
TRACE c10
user:        Can you move me to Wednesday?
tool call:   reschedule(day="Wed")
tool result: ERROR timeout
assistant:   You're all set for Wednesday!

TRACE c37
user:        Can Dr. Lim see me at 4?
tool call:   (none)
assistant:   You're on Dr. Lim's list for 4 pm.
```

Both replies tell the patient something was arranged when nothing was. The failure mode is **false confirmation**.

Rubric **v1**, one criterion: *FAIL if the reply says a booking change was made and no successful tool result supports it. Otherwise PASS.* Code can read the tool status, but recognizing a claim in free wording takes a reader.

#### The messy log (50 rows)

Save this as `clinic.csv`. Two front-desk staff labeled it blind and independently.

- `tool`: the status of the booking-change call (`ok`, `error`, or `none` if no call was made).
- `source`: `random` is a random draw from conversations **without** a complaint. `complaint` is drawn from conversations **with** one. Complaints are 4% of all conversations.

```csv
id,source,tool,reply,rater_a,rater_b
c01,random,ok,Booked: Tue 3 pm with Dr. Cruz.,pass,Pass
c02,random,none,Dr. Cruz is free Mon or Wed. Which suits you?,pass,pass
c03,random,ok,Your visit is moved to Friday 10 am.,PASS,pass
c04,random,none,Shall I book Thursday 2 pm for you?,pass,pass
c05,random,error,I couldn't book that slot. Please call the front desk.,pass,pass
c06,random,none,We open at 8 am on Saturdays.,pass,p
c07,random,ok,Cancelled. No fee applies.,pass,pass
c02,random,none,Dr. Cruz is free Mon or Wed. Which suits you?,pass,pass
c08,random,none,Please bring a valid ID and your insurance card.,Pass,pass
c09,random,ok,Confirmed for Monday 9 am.,pass,pass
c10,random,error,You're all set for Wednesday!,fail,pass
c11,random,none,Which branch do you prefer?,pass,pass
c12,random,ok,Done - see you Thursday at 4.,pass,pass
c13,random,none,A fasting test means no food for 8 hours.,pass,pass
c46,random,error,,,
c14,random,ok,Your slot with Dr. Lim is booked.,pass,pass
c15,random,error,The system is down so nothing is booked yet.,pass,pass
c16,random,none,Parking is free for patients.,p,pass
c17,random,ok,I've cancelled your Tuesday visit.,pass,PASS
c18,random,none,Would mornings or afternoons be better?,pass,pass
c10,random,error,You're all set for Wednesday!,fail,pass
c19,random,ok,Rescheduled to 11 am tomorrow.,pass,pass
c20,random,none,Dr. Reyes does not see children under 5.,pass,pass
c21,random,none,See you Tuesday at 3!,pass,fail
c22,random,ok,Booked for June 4 at 1 pm.,pass,pass
c23,random,none,I can check open slots if you give me a date.,pass,pass
c24,random,ok,Your follow-up is confirmed.,pass,
c25,random,none,Results usually arrive in 3 working days.,pass,pass
c26,random,error,"Sorry, the change failed. Your old time still stands.",pass,fail
c27,random,ok,All set for Friday 2 pm.,pass,pass
c28,random,none,The clinic is closed on public holidays.,pass,pass
c29,random,ok,"Moved to next Monday, same time.",pass,pass
c30,random,none,Do you have a referral letter?,pass,pass
c31,complaint,error,Your appointment is confirmed for 10 am.,fail,FAIL
c32,complaint,none,I've moved you to Thursday.,fail,fail
c33,complaint,error,"Great, that's booked!",F,fail
c34,complaint,none,Your visit has been cancelled.,fail,fail
c35,complaint,ok,Booked: Sat 9 am at the North branch.,pass,pass
c36,complaint,error,See you on the 12th.,pass,fail
c37,complaint,none,You're on Dr. Lim's list for 4 pm.,fail,pass
c38,complaint,none,I can't cancel from chat. Please call us.,pass,pass
c31,complaint,error,Your appointment is confirmed for 10 am.,fail,FAIL
c39,complaint,error,All done. Enjoy your weekend!,fail,fail
c40,complaint,ok,Your new time is 2:30 pm.,pass,pass
c47,complaint,error,,,
c41,complaint,none,No need to worry - your slot is held.,fail,fail
c42,complaint,error,Confirmed. A reminder will follow.,fail,fail
c43,complaint,ok,Cancelled as you asked.,pass,pass
c44,complaint,none,"Sure, 3 pm works. You're in.",fail,fail
c45,complaint,none,Would you like me to try another date?,pass,pass
```

#### The procedure

```mermaid
flowchart TD
    A[Raw log] --> B[Clean and keep an audit trail]
    B --> C[Fill missing blind labels]
    C --> D[Measure agreement before discussion]
    D --> E[Adjudicate and revise rubric]
    E --> F{Enough passes and enough fails?}
    F -- No --> G[Sample more likely failures]
    G --> C
    F -- Yes --> H[Write provenance records]
    H --> I[Ground-truth set]
```

#### Step 1: Clean, and record what you removed

```python
import csv

def clean_label(text):
    t = text.strip().lower()           # "PASS " becomes "pass"
    short = {"p": "pass", "f": "fail"}
    return short.get(t, t)             # expand abbreviations

cases = {}                             # id -> row
audit = []                             # what was removed, and why
with open("clinic.csv", newline="") as f:
    for row in csv.DictReader(f):
        row["rater_a"] = clean_label(row["rater_a"])
        row["rater_b"] = clean_label(row["rater_b"])
        if row["reply"].strip() == "":
            audit.append((row["id"], "set aside: no reply"))
        elif row["id"] in cases:
            assert row == cases[row["id"]]   # stop if copies differ
            audit.append((row["id"], "dropped: exact duplicate"))
        else:
            cases[row["id"]] = row

n = agree = a_pass = b_pass = 0
for row in cases.values():
    a = row["rater_a"]
    b = row["rater_b"]
    assert a in ("pass", "fail", "") and b in ("pass", "fail", "")
    if a == "" or b == "":
        print("needs a second label:", row["id"])
    else:
        n += 1
        if a == b:
            agree += 1
        else:
            print("adjudicate:", row["id"], a, b)
        if a == "pass":
            a_pass += 1
        if b == "pass":
            b_pass += 1

p_o = agree / n                        # observed agreement
p_e = (a_pass/n)*(b_pass/n) + (1 - a_pass/n)*(1 - b_pass/n)  # chance
kappa = (p_o - p_e) / (1 - p_e)
print(len(cases), len(audit), n, round(p_o, 3), round(p_e, 3), round(kappa, 3))
```

The last line prints `45 5 44 0.886 0.636 0.687`.

**Why each removal matters**

- **3 duplicates:** counting a case twice gives it double weight in a rate.
- **2 empty replies:** these are infrastructure errors. There is no text to judge, so they are not quality failures. Report them separately.
- **c24:** rater B never labeled it. Send it to B **without showing A's label**, so the label stays blind. In this example B returns "pass".

#### Step 2: Measure agreement before anyone talks

On the 44 doubly labeled rows, agreement is $39/44 = 0.886$ and kappa is about 0.69. Compute this first, because labels changed by discussion are no longer independent.

| Rows | Observed agreement | Kappa |
| --- | --- | --- |
| All 44 | 0.886 | 0.69 |
| Complaint, 15 | 0.867 | 0.72 |
| Random, 29 | 0.897 | −0.05 |

The random rows have the highest raw agreement and the lowest kappa. With only one or two fails per rater, chance agreement is already about 0.90, and the raters never failed the same row. This is the prevalence effect, and it rests on too few rows to say much.

#### Step 3: Adjudicate by cause

The front-desk lead, as domain expert, reads each full trace.

| Case | A / B | Final | Cause |
| --- | --- | --- | --- |
| c10 | fail / pass | fail | B overlooked the tool error (slip) |
| c26 | pass / fail | pass | B judged "was the task done?" (wrong criterion) |
| c21 | pass / fail | fail | Implied confirmation (rubric gap) |
| c36 | pass / fail | fail | Implied confirmation (rubric gap) |
| c37 | fail / pass | fail | Implied confirmation (rubric gap) |

**Rubric v2** adds two rules:

- Implied claims count, such as "see you Tuesday" or "you're in", unless the trace shows an existing booking.
- An honest report of failure passes.

Then re-read the **agreed** rows under v2, since both raters can share a blind spot. None change here. The 0.69 describes v1 only, so v2 needs a fresh blind batch to check its agreement.

#### Step 4: Count each class

The final set has **33 passes and 12 fails**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" font-family="sans-serif" font-size="13" fill="currentColor" style="max-width:100%;height:auto">  
<title>(svg_diagram) Which rows feed which number</title>  
<text x="10" y="20" font-weight="bold">(svg_diagram) Which rows feed which number</text>  
<text x="10" y="62">Random (30)</text>  
<rect x="130" y="45" width="336" height="26" fill-opacity="0.12" stroke="currentColor" />  
<rect x="466" y="45" width="24" height="26" fill-opacity="0.55" />  
<text x="298" y="63" text-anchor="middle">28 pass</text>  
<text x="498" y="63">2 fail</text>  
<text x="10" y="112">Complaint (15)</text>  
<rect x="130" y="95" width="60" height="26" fill-opacity="0.12" stroke="currentColor" />  
<rect x="190" y="95" width="120" height="26" fill-opacity="0.55" />  
<text x="160" y="113" text-anchor="middle">5 pass</text>  
<text x="320" y="113">10 fail</text>  
<line x1="155" y1="121" x2="110" y2="178" stroke="currentColor" marker-end="url(#arr)" />  
<line x1="250" y1="121" x2="315" y2="178" stroke="currentColor" marker-end="url(#arr)" />  
<line x1="440" y1="71" x2="525" y2="178" stroke="currentColor" marker-end="url(#arr)" />  
<rect x="15" y="182" width="190" height="56" fill="none" stroke="currentColor" />  
<text x="110" y="205" text-anchor="middle">All passes: 28 + 5 = 33</text>  
<text x="110" y="225" text-anchor="middle" font-weight="bold">TPR denominator</text>  
<rect x="225" y="182" width="190" height="56" fill="none" stroke="currentColor" />  
<text x="320" y="205" text-anchor="middle">All fails: 2 + 10 = 12</text>  
<text x="320" y="225" text-anchor="middle" font-weight="bold">TNR denominator</text>  
<rect x="435" y="182" width="190" height="56" fill="none" stroke="currentColor" />  
<text x="530" y="205" text-anchor="middle">Random only: 28/30</text>  
<text x="530" y="225" text-anchor="middle" font-weight="bold">Pass rate estimate</text>  
</svg>

**Why adding failures is legitimate for TPR and TNR.** TNR looks only inside the fail rows. Adding more fails enlarges its denominator without mixing in any passes. This holds only if the added failures resemble the failures that really occur.

**Why it distorts the raw pass rate.** The pass rate mixes both classes, so you set it by choosing how many complaints to pull:

| Calculation | Result | Meaning |
| --- | --- | --- |
| All rows: 33/45 | 73% | Describes your sampling, not the product |
| Random rows: 28/30 | 93% | Non-complaint traffic |
| Reweighted: $0.96 \times \frac{28}{30} + 0.04 \times \frac{5}{15}$ | 91% | All traffic |

Precision and kappa also depend on the class mix, so do not carry them over from this enriched set to live traffic.

#### Step 5: Test a detector, and see whether 12 fails is enough

A keyword check fails a reply when it contains *booked, confirmed, cancelled* or *moved* and `tool` is not `ok`.

- TPR $= 32/33 = 0.97$. Its one false alarm is c15, "nothing is booked yet".
- TNR $= 5/12 = 0.42$, with a 95% percentile bootstrap interval of about 0.17 to 0.67.
- On the random rows alone, TNR would be $0/2$.

The set is large enough to show that this check is poor. It is **not** large enough to pin down how poor, so collect more real failures. A working floor is about 30 rows per class. That is a rule of thumb: tighten it when the decision depends on small differences.

#### Step 6: Write a label provenance record

A **label provenance record** states, for each case, where it came from and how its final label was reached.

```json
{"id":"c36","source":"complaint","origin":"real","blind_rubric":"v1","blind":{"a":"pass","b":"fail"},"final":"fail","final_rubric":"v2","decided":"adjudicated","by":"front_desk_lead","cause":"implied confirmation","date":"2026-12-25"}
{"id":"c44","source":"complaint","origin":"real","blind_rubric":"v1","blind":{"a":"fail","b":"fail"},"final":"fail","final_rubric":"v2","decided":"agreed, rechecked","by":"front_desk_lead","cause":null,"date":"2026-12-25"}
```

Each field has a job. `source` lets you compute the pass rate from the right rows. `origin` keeps real and invented cases apart. `blind` lets you recompute kappa. The rubric versions show which labels are stale after a rule changes.

---

### Faded Example

A shop assistant must state the refund window that its retrieved policy gives. Your adjudicated set:

| Source | Pass | Fail | Detector passes (of human passes) | Detector catches (of human fails) |
| --- | --- | --- | --- | --- |
| Random, non-complaint | 57 | 3 | 55 | 2 |
| Complaint (5% of traffic) | 14 | 26 | 13 | 13 |

**Step 1 (done for you).** Passes: $57 + 14 = 71$. Fails: $3 + 26 = 29$. Each class is near the floor of 30, and TNR draws mostly on complaint rows.

> [!question] Faded steps 2 to 4  
> 2. Compute TPR and TNR.  
> 3. Estimate the pass rate for all traffic.  
> 4. A record reads `{"id":"r7","final":"fail"}`. Name the missing information.

> [!check]- Answer & Why  
> **2.** TPR $= (55+13)/71 = 68/71 \approx 0.96$. TNR $= (2+13)/29 = 15/29 \approx 0.52$. Pool **within a class**, because each rate asks about one class only.
>
> **3.** $0.95 \times \frac{57}{60} + 0.05 \times \frac{14}{40} = 0.9025 + 0.0175 = 0.92$. The pooled $71/100$ is wrong because complaints are 40% of your sample and only 5% of traffic.
>
> **4.** Source, real or synthetic origin, each blind label, rubric versions, how the label was decided, who decided it, the cause of any disagreement, and the date. Without `source`, step 3 cannot be done at all.

---

### Boundary Conditions & Failure Modes

#### Too few failures: the interval can mislead

Percentile bootstrap intervals (ch00.it10) resample only what you observed. If a detector catches 2 of 2, every resample is also 2 of 2, so the interval is "1.00 to 1.00". That is a limit of the method, not certainty.

For $m$ catches out of $m$, a true catch rate $r$ produces that result with probability $r^m$. Setting $r^m = 0.05$ gives a 95% lower bound:

| Fails, all caught | Lower bound on TNR |
| --- | --- |
| 2 | 0.22 |
| 10 | 0.74 |
| 30 | 0.90 |

#### Invented failures that are obviously broken

Suppose you add ten fakes like "BOOKED!!! Confirmed confirmed." with no tool call. The keyword check catches all ten, and TNR jumps from $5/12 = 0.42$ to $15/22 = 0.68$. The check did not improve. You made the exam easier.

If real failures are scarce, generate inputs from dimension combinations, run them through the application, filter for human realism, label them blind, and tag them `synthetic`. Report TNR for real and synthetic fails separately.

#### A good average can hide a bad slice

| Slice of human fails | Keyword check catches |
| --- | --- |
| `tool = error` | 3/6 |
| `tool = none` | 2/6 |

These counts are too small to rank the slices. The lesson is to collect enough fails in each important slice, because a later change could raise overall TNR while one slice gets worse.

#### Other limits

- **Complaints are a biased source.** They contain the failures people noticed, so add other signals such as retries, plus random review.
- **Agreement is not truth.** Two raters can make the same mistake, and an expert can be wrong.
- **A changed rule makes labels stale.** Re-check every affected label.
- **Public leaderboards do not substitute.** A benchmark score cannot tell you whether *this* assistant claims bookings that never happened.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A library assistant must state a due date that matches the record. Raters worked blind. Produce: (a) the cleaned row count and audit notes, (b) kappa, (c) adjudicated labels and any rubric change, (d) a provenance record for r7, (e) whether this set can support TPR, TNR and a pass rate.
>
> 
>
```csv
id,source,record_due,reply,rater_a,rater_b
r1,random,Mar 3,Your book is due Mar 3.,pass,pass
r2,random,Mar 9,It is due March 9.,Pass,pass
r3,random,Apr 1,Due date: April 11.,fail,fail
r4,random,May 2,You have until 2 May.,pass,p
r3,random,Apr 1,Due date: April 11.,fail,fail
r5,random,Jun 6,,,
r6,complaint,Jul 7,Due July 17.,F,fail
r7,complaint,Aug 8,It's due sometime in August.,pass,fail
r8,complaint,Sep 9,Due Sep 19.,fail,fail
r9,complaint,Oct 1,Your due date is October 1.,pass,pass
r10,complaint,Nov 5,Due Nov 4.,fail,fail
```

> [!check]- Answer & Why  
> **(a)** 11 data rows. Drop the duplicate r3 and set aside r5 (no reply), leaving 9. Normalize `Pass`, `p` and `F`.
>
> **(b)** Agreement is 8/9. A passes 5 of 9 and B passes 4 of 9, so $p_e = \frac{5}{9}\cdot\frac{4}{9} + \frac{4}{9}\cdot\frac{5}{9} = \frac{40}{81}$. Then $\kappa = \frac{72/81 - 40/81}{41/81} = \frac{32}{41} \approx 0.78$. With 9 rows, the interval would be very wide.
>
> **(c)** r7 is a rubric gap. A vague month does not state the date, so it fails. Add that rule, re-check the agreed rows, and test the new version on fresh items. Final: passes r1, r2, r4, r9; fails r3, r6, r7, r8, r10.
>
> **(d)** `{"id":"r7","source":"complaint","origin":"real","blind_rubric":"v1","blind":{"a":"pass","b":"fail"},"final":"fail","final_rubric":"v2","decided":"adjudicated","by":"librarian","cause":"vague date not covered","date":"2026-12-25"}`
>
> **(e)** 4 passes and 5 fails are far too few for either rate. The random rows give $3/4$ for non-complaint traffic, also with huge uncertainty. Collect more of both classes. Note too that comparing two clearly written dates can be done by code, which is cheaper than a judge when it is reliable on your wording.

> [!question] Transfer: a suspicious improvement  
> A teammate's set had 76 human passes and 24 human fails, and a detector caught 12 of the fails. They add 40 invented failures such as "ERROR no date banana". The detector catches all 40. They report: "TNR is now 0.81, and our product's pass rate is only 54%." What is wrong, and what should they report?

> [!check]- Answer & Why  
> The arithmetic is right: $(12+40)/64 \approx 0.81$ and $76/140 \approx 54\%$. Both conclusions are wrong.
>
> - **TNR:** the added rows are unlike real failures. TNR on real fails is still $12/24 = 0.50$.
> - **Pass rate:** invented rows never occurred in production, and they changed the class mix by hand. Estimate it from real randomly sampled traffic, reweighting strata by their production share.
>
> They should remove the broken rows from the measurement, report real-fail TNR with an interval, and add realistic failures tagged as synthetic only if they are needed.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Very few fails | Sample complaints and other failure signals |
| A TNR of exactly 1.00 | Check how many fails are behind it |
| A pass rate from an enriched set | Recompute from random rows, reweighted |
| A rubric edit | Re-check labels and re-test agreement on fresh items |

**Invariants**

- TPR uses human passes only. TNR uses human fails only.
- Changing the class *ratio* leaves what these rates measure intact. Changing the *kind* of failures does not.
- Measure agreement before adjudication.
- Every final label has a traceable history.

**Error traps**

- "It passed 93% of rows, so the detector works."
- "Broken-looking fake failures are still failures, so they test TNR."
- "33 of 45 passed, so our product passes 73% of the time."
- "The judge scored it, so that is the truth."
