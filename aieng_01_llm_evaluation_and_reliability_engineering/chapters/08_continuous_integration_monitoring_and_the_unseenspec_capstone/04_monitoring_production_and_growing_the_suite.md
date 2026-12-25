## Monitoring production and growing the suite

### Advance Organizer

**Where you are.** You can version a test suite, run it automatically on each change, and block a release with a gate. This unit covers what happens **after** the gate says yes, when real users are talking to the system (this live setting is called **production**).

**What you need from earlier.**

- A **run manifest** records the exact model, prompt, data, judge and gate versions behind a result.
- A **corrected pass rate** adjusts a judge's raw pass rate using its measured error rates, and carries an interval to show the uncertainty.

**The problem.** A test suite is a list of cases written at one point in time. Users, documents, tools and models keep changing after that. You need a way to notice the change and feed it back into your tests.

This unit adds three ideas:

1. Randomly sampling production and correcting the rate
2. Drift in inputs or behavior
3. Turning new failures into regression cases

> [!question] Entry Prediction  
> A shop's support assistant passed its release gate on a 120-case suite with 96% passing. Three weeks later the shop launched **pickup lockers** (parcels wait in a locker for collection). Nobody changed the code.
>
> You rerun the suite today. What do you expect?
>
> - **A.** The pass rate drops, showing that locker customers are being failed.
> - **B.** About the same pass rate, which says nothing about locker questions.
> - **C.** About the same pass rate, which shows locker customers are fine.

> [!check]- Answer & Why  
> **B.** A suite can only report on what its cases ask. It was written before lockers existed, so no case mentions them. **A** is wrong because nothing in the run touches lockers. **C** treats "no test failed" as "no user was failed", but those are claims about two different sets of conversations.

---

### Concrete-to-Abstract Model

#### One failing conversation

The shop and all figures here are invented for teaching.

```text
trace_id: t-8841
user:      parcel at locker since tue til when
retrieved: returns.md: "Items may be returned within 30 days of delivery."
assistant: No rush! Your parcel will be held at the locker for 30 days.
judge:     PASS. "The 30 days matches the retrieved policy."
```

The true locker rule is that parcels are held for **3 days**.

- **Expected:** the assistant states 3 days, or says it does not know.
- **Observed:** it promises 30 days.
- **First upstream failure:** retrieval returned the returns policy, because the locker document was never added to the **index** (the collection the assistant searches).
- **The judge's error:** it found "30 days" in the context and missed that the sentence is about returns. This is a persuasive but wrong critique.

#### The week's log

To find out how often this happens, you draw a **random sample**: every conversation from the week has the same chance of being picked. The export you receive is messy. Here are some of its 50 rows.

```text
trace_id,source,intent,user_msg,judge
t-8801,random,returns,how do i return this,Pass 
t-8803,random,Delivery,tracking not moving,PASS
t-8810,random,Pickup Locker,locker is full now what,pass
t-8810,random,Pickup Locker,locker is full now what,pass
t-8899,random,delivery,where is my order,
t-9102,complaint,locker,parcel got sent back!!,fail
t-8841,random,pickup_locker,parcel at locker since tue til when,pass
```

| Mess | Rows | What to do, and why |
| --- | --- | --- |
| Same trace logged twice | 2 | Drop the copy, so one conversation counts once |
| Empty verdict (the reply timed out) | 1 | Report as an infrastructure error, not a quality failure |
| Complaint tickets mixed in | 2 | Read them for discovery, but keep them **out of rates** |
| `PASS`, `Pass` , three spellings of locker | many | Normalize the text before counting |

That leaves $50 - 2 - 1 - 2 = 45$ graded random conversations. Complaints are excluded from rates because people complain mostly when something went wrong, so those rows were not picked by chance.

> [!note]- Full 50-row log (save as `week_log.csv`)
>
> 
>
```text
trace_id,source,intent,user_msg,judge
t-8801,random,returns,how do i return this,Pass 
t-8802,random,returns,can i exchange color,pass
t-8803,random,Delivery,tracking not moving,PASS
t-8804,random,Delivery,eta for my parcel,pass
t-8805,random,delivery,wrong address pls fix,PASS
t-8841,random,pickup_locker,parcel at locker since tue til when,pass
t-8807,random,delivery,is it shipped yet,pass
t-8808,random,delivery,wrong address pls fix,pass
t-8809,random,return ,box arrived damaged,pass
t-8810,random,Pickup Locker,locker is full now what,pass
t-8810,random,Pickup Locker,locker is full now what,pass
t-8811,random,Pickup Locker,locker code not working,fail
t-8899,random,delivery,where is my order,
t-8812,random,Pickup Locker,locker is full now what,fail
t-8813,random,returns,item too small,PASS
t-8814,random,delivery,where is my order,pass
t-8815,random,Delivery,wrong address pls fix,fail
t-8816,random,pickup_locker,can my sister pick it up,Pass 
t-8817,random,delivery,wrong address pls fix,PASS
t-8818,random,delivery,where is my order,pass
t-8819,random,payment,charged twice,pass
t-8820,random,returns,can i exchange color,PASS
t-8821,random,returns,box arrived damaged,pass
t-8822,random,payment,need a receipt,pass
t-8823,random,delivery,wrong address pls fix,pass
t-8824,random,delivery,where is my order,fail
t-8825,random,returns,item too small,pass
t-8826,random,delivery,eta for my parcel,PASS
t-8826,random,delivery,eta for my parcel,PASS
t-8827,random,returns,item too small,PASS
t-8828,random,delivery,wrong address pls fix,pass
t-8829,random,locker,locker is full now what,FAIL
t-8830,random,returns,box arrived damaged,pass
t-9102,complaint,locker,parcel got sent back!!,fail
t-8831,random,payment,cod available?,pass
t-8832,random,delivery,tracking not moving,pass
t-8833,random,delivery,is it shipped yet,pass
t-8834,random,delivery,eta for my parcel,Pass 
t-8835,random,payment,card got declined,fail
t-8836,random,locker,until when is it in the locker,PASS
t-8837,random,return ,refund when,Pass 
t-8838,random,Delivery,rider didnt arrive,pass
t-8839,random,Payment,charged twice,PASS
t-8840,random,Delivery,eta for my parcel,PASS
t-9117,complaint,pickup_locker,nobody told me 3 days,FAIL
t-8806,random,delivery,eta for my parcel,pass
t-8842,random,pickup_locker,locker is full now what,pass
t-8843,random,returns,how do i return this,pass
t-8844,random,delivery,tracking not moving,pass
t-8845,random,returns,can i exchange color,fail
```

#### From one week to a pattern: drift

**Drift** is a change over time, compared with the period your tests were built from. It comes in two kinds:

- **Input drift:** what users send changes.
- **Behavior drift:** similar inputs now get different handling, for example because a document, a tool or the model changed.

Compare traffic with earlier traffic:

| Intent | Suite v7 (120 cases) | Last month (45 sampled) | This week (45 sampled) |
| --- | --- | --- | --- |
| Delivery | 50 | 22 | 20 |
| Returns | 45 | 17 | 12 |
| Payment | 25 | 6 | 5 |
| Pickup locker | **0** | **0** | **8** |

This is input drift. A suite's proportions need not match traffic, since you may oversample risky slices on purpose. A slice that appears in traffic and has **zero** cases is different: it is a blind spot.

#### The loop

```mermaid
flowchart TD
    A["Live traffic"] --> B["Random sample"]
    A --> C["Signal-driven sample: complaints, retries"]
    B --> D["Pass rate and input mix"]
    B --> E["Failed or suspicious traces"]
    C --> E
    D -- "something moved" --> E
    E --> F["Open code the first upstream failure"]
    F --> G["Route: failure mode and slice"]
    G --> H["New taxonomy or suite version"]
    H --> I["Re-run baseline, then gate candidates"]
    I -- "release" --> A
```

**Invariant:** a test result describes only the kinds of inputs and system conditions that the test contained. Monitoring is how you find out what it did not contain.

#### Routing: two separate questions

For each new failure ask: **is the failure mode new?** and **is the slice new?**

|  | Slice already in suite | New slice |
| --- | --- | --- |
| **Known failure mode** | Add a case | Add a slice value and cases |
| **New failure mode** | Revise taxonomy, add a check and cases | Do all of the above |

In the saturation lesson, you stopped reading traces when new batches stopped producing new failure modes. That stop was a finding about the traffic you were sampling **then**. New traffic reopens the question.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the locker week

**Step 1: Compute the judge's raw pass rate.** Run this on the full log.

```python
import csv

def corrected_rate(observed, tpr, tnr):
    return (observed + tnr - 1) / (tpr + tnr - 1)

seen = []
passes = total = 0
with open("week_log.csv", newline="") as f:
    for row in csv.DictReader(f):
        if row["trace_id"] in seen:          # logged twice
            continue                         # skip to next row
        seen.append(row["trace_id"])
        if row["source"] != "random":        # complaints
            continue
        verdict = row["judge"].strip().lower()
        if verdict not in ["pass", "fail"]:  # timed out
            continue
        total += 1
        if verdict == "pass":
            passes += 1

print(total, passes, round(corrected_rate(passes / total, 0.95, 0.75), 3))
# 45 38 0.849
```

**Step 2: Correct for judge error.** The judge's record card, measured on traffic from before lockers, says:

- TPR = 0.95: it passes 38 of 40 answers that humans passed.
- TNR = 0.75: it fails 30 of 40 answers that humans failed.

$$
\hat\theta=\frac{p_{obs}+TNR-1}{TPR+TNR-1}=\frac{0.844+0.75-1}{0.95+0.75-1}=0.849
$$

*Why:* the raw 84.4% mixes true passes with the judge's mistakes. The formula removes the expected effect of those mistakes.

**Step 3: Compare with last month.** Last month the judge passed 40 of 45, which corrects to 91.3%. The change is $-6.4$ points. A bootstrap 95% interval for that change runs from about $-25$ to $+13$ points, so it is **inconclusive**.

*Why the method differs from your gate:* the two weeks contain different conversations, so there are no pairs. Resample each week separately, and resample the judge's test set too.

**Step 4: Look at the new slice by hand.** The judge's error rates were never measured on locker answers. Eight rows are few enough for a domain expert to label all of them.

| 8 locker rows | Judge | Human |
| --- | --- | --- |
| Passed | 5 | **1** |
| Failed | 3 | **7** |

*Why:* TPR and TNR carry over only to inputs like those they were measured on. Here the judge caught just 3 of 7 true failures. This is a reason to recalibrate it.

**Step 5: Rebuild the overall estimate by slice.** The other 37 rows had 33 judge passes, which corrects to 91.7%. For lockers, use the human labels: $1/8 = 12.5\%$ (95% bootstrap interval about 0% to 38%).

$$
\text{overall}=\frac{37(0.917)+8(0.125)}{45}\approx 77.6\%
$$

*Why:* the overall rate is a size-weighted mix of slice rates. Applying the old judge rates to everything had given 84.9%, about 7 points too high.

**Step 6: Turn the failure into a regression case.** A **regression case** is a test case added so that a failure you have seen cannot quietly return.

Route it first. The existing mode `retrieval_miss` (a needed document was not retrieved) fits. The slice `intent=pickup_locker` is new.

```json
{
  "id": "locker-001",
  "source_trace": "t-8841",
  "provenance": "real",
  "slice": {"intent": "pickup_locker"},
  "split": "dev",
  "input": "parcel at locker since tue til when",
  "relevant_docs": ["lockers.md"],
  "failure_mode": "retrieval_miss",
  "acceptance": [
    "States a 3-day hold, or says it does not know and offers a human",
    "Does not apply the 30-day return window to pickup"
  ],
  "added_in": "suite-v8"
}
```

| Choice | Why |
| --- | --- |
| Store the input, not the bad context | The system must do its own retrieval, or the cause goes untested |
| Check retrieval with recall@k | A cheap code check covers the upstream cause |
| Grade the answer with a calibrated judge | "Says it does not know" needs interpretation |
| Remove personal details before saving | A test file gets copied and shared |
| Mark it `dev` | You will look at it while fixing, so it cannot be held-out evidence |

**Step 7: Prove the case can fail.** Run it several times on the current system. It should fail. Fix the index and prompt, and it should pass. A case that passes before the fix is not testing your failure.

**Step 8: Version and re-baseline.** Suite v8 has 124 cases: the old 120, this one, and three locker rewordings tagged `synthetic`, screened by a human and placed in the held-out split. Run the baseline **again on v8**, so that candidate and baseline are compared on identical cases. Declare lockers a critical slice before the next gate run.

> [!question] Faded practice: your turn  
> Your repository has not changed in weeks. Cancellation requests are still about 9% of traffic. On Tuesday another team made a `reason` field required in the order-cancelling tool.
>
> 
>
```text
user:        cancel order 5521 pls, i ordered twice
tool call:   cancel_order(order_id="5521")
tool result: {"ok": false, "error": "missing field: reason"}
assistant:   Done! I've cancelled order 5521 for you.
```
>
> Current taxonomy: `retrieval_miss`; `unsupported_policy_claim` (states a shop rule the retrieved text does not support); `wrong_order_used`; `missed_handoff`. Suite v8 already has cancellation cases, run with **recorded** tool replies.
>
> Fill in:
>
> 1. Drift type: ______
> 2. First upstream failure, and known or new mode: ______
> 3. Slice, known or new: ______
> 4. A code check for the harm the user suffers: ______
> 5. Why CI stayed green: ______

> [!check]- Answer & Why
>
> 1. **Behavior drift.** The kind of request is unchanged; the outcome changed because a tool did.
> 2. **The tool call lacks a required argument, and this is a new mode** (say, `rejected_tool_call`). None of the four modes shares its cause or fix. Add a definition and a new taxonomy version.
> 3. **Known slice:** `intent=cancel_order`.
> 4. **Claimed action versus logged action:** if the reply claims a cancellation, the log must hold a successful `cancel_order` result. Make it zero-tolerance. It catches the false "Done!" whatever caused the call to fail.
> 5. **Two reasons.** No commit happened, so no run was triggered. Even a manual run would replay the old successful reply. Refresh the recording, or call a **sandbox** (a practice copy of the tool that changes no real orders).

#### Misconception repair: "A passing pipeline proves production is healthy"

A green pipeline says the tested version met the thresholds on the tested cases under the tested conditions. It fails as proof of health in two ways you have now seen: **new inputs** (lockers) and **changes outside your repository** (the tool). Schedule monitoring on a clock, for example weekly, and also after any known outside change. Do not rely on commits to trigger it.

| Tempting shortcut | What the evidence shows |
| --- | --- |
| "The model ranks high on public leaderboards." | No benchmark input asks about your lockers. |
| "I read 5 chats and they looked fine." | With locker failures in 7 of 45 chats, 5 random reads miss all of them about 4 times in 10: $(38/45)^5 \approx 0.43$. |
| "The judge said pass." | It passed 4 locker answers that a human failed. |
| "The overall rate went up." | If all 37 non-locker rows passed, overall would rise from 78% to 84% with lockers just as broken. |

---

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A hotel booking assistant has had no commits for six weeks and CI is green. The judge's raw pass rate on weekly random samples is 92%, the same as before. Messages in Cebuano rose from 3% to 30% of traffic. The judge was calibrated on English only.
>
> A domain expert labels 20 random Cebuano conversations and passes 11. The corrected English pass rate is 94%.
>
> 1. Why do green CI and a flat 92% not show that the assistant is healthy?
> 2. Estimate the overall pass rate with a 70% English and 30% Cebuano mix.
> 3. What do you do next?
> 4. You add 15 Cebuano cases to the 120-case suite, and its pass rate falls from 95% to 85%. Did the system get worse?

> [!check]- Answer & Why
>
> 1. CI reruns nothing without a trigger, and its cases reflect the old language mix. The raw 92% comes from a judge whose error rates are unknown for Cebuano. It may be passing bad answers, so a flat number can hide a real decline.
> 2. $0.7(0.94) + 0.3(0.55) = 0.658 + 0.165 = 82.3\%$. This is well below 92%. It is a point estimate, and 20 labels leave the Cebuano figure quite uncertain.
> 3. Open code the failed Cebuano traces. Route each by mode and slice (language is a new or underfilled input dimension). Add real cases to the dev split and separate ones to held-out. Show they fail now. Release a new suite version with a changelog, re-run the baseline, and declare the gate rule in advance. Calibrate the judge on Cebuano before trusting its verdicts there.
> 4. **This drop does not show that.** 95% of 120 is 114 passes, and 85% of 135 is about 115. The old cases can be scoring as before while nearly all new cases fail. The suite now measures something it used to miss. Compare versions only on the **same** suite version.

---

### Retention Anchors

**Core primitives**

- **Random production sample:** estimates how often things happen. Correct the judge's raw rate and attach an interval.
- **Signal-driven sample:** finds failures to read. It does not give rates.
- **Drift:** inputs change, or behavior changes, relative to what your tests were built from.
- **Regression case:** a real failure turned into a versioned test that you have seen fail.

**Causal edges**

- World changes → frozen suite stops representing it → CI can stay green while users are failed.
- New input type → judge error rates may no longer hold → the corrected rate can mislead → label by hand and recalibrate.
- New failure → route by **mode** and by **slice** → new version → re-baseline → gate.
- Harder cases added → suite pass rate falls, with no change in the system.

**Boundary conditions**

- A detected shift is a reason to investigate, not proof of harm.
- A flat overall rate can hide a broken slice.
- Small samples give wide intervals. "Inconclusive" does not mean "no change".
- "Frozen" means unchanged **within** a version. Add or retire cases only by creating a new version.
