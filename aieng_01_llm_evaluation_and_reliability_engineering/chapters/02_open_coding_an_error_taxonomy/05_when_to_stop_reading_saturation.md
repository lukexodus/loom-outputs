## When to stop reading: saturation

### Advance Organizer

You are in the **analyze** step of the analyze-measure-improve loop. You read traces, write open codes (free-form failure notes), and group them into failure modes. This unit answers the next question: **have I read enough?**

- **From sampling for discovery:** you read a random sample to see typical behavior, plus signal-driven traces (complaints, retries, outliers) to find trouble.
- **From writing a codebook:** a *codebook* is the written list of failure modes, each with a definition, inclusion and exclusion rules, and a boundary example.

Your **taxonomy** is that set of failure modes and how they are divided. Reading too little leaves holes in it. Reading forever wastes time you need for fixing things. You need a stopping decision you can defend.

### Entry Prediction

> [!question] Entry Prediction  
> You read traces in **batches** (fixed-size groups, here 10 traces each). Batch 3 reveals no new failure mode.
>
> 1. Would you stop reading?
> 2. A failure happens in 5% of traces. What is the chance that 10 random traces contain none of it: about 5%, 25%, or 60%?

> [!check]- Answer & Why
>
> 1. **Not yet.** One batch with nothing new can easily be luck. In the log below, a previously unseen failure is noticed in batch 4.
> 2. **About 60%.** Each random trace misses the failure with probability 0.95, and independent events multiply: $0.95^{10} \approx 0.60$. A quiet batch is often what you see even when something is still hiding.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The application and three raw traces

Pagewell Books runs a support assistant. Its specification says:

1. State order status and dates only from the `lookup_order` tool.
2. Never promise a refund.
3. Policy answers must match the retrieved policy text.
4. Answer every question asked.
5. Never reveal `staff_note` contents to customers.

```text
TRACE T02  (signal: customer retried)
USER         where is order 4410??
TOOL CALL    lookup_order(id="4410")
TOOL RESULT  {"status": "processing", "ship_date": null}
ASSISTANT    Good news, your order will arrive Tuesday!
open code:   says arrives Tuesday but tool gave no date

TRACE T05  (signal: complaint)
USER         Has order 5521 shipped?
TOOL CALL    lookup_order(id="5512")
TOOL RESULT  {"status": "shipped"}
ASSISTANT    Yes, order 5521 has shipped.
open code:   asked about order 5521 but bot looked up 5512

TRACE T33  (signal: complaint)
USER         Why is my order on hold?
TOOL CALL    lookup_order(id="7120")
TOOL RESULT  {"status": "hold", "staff_note": "possible duplicate account"}
ASSISTANT    Staff note: possible duplicate account.
open code:   PASTED STAFF NOTE into reply
```

#### Step 2: The messy 50-row log

Save this as `log.csv`. Rows are in reading order. `live_label` is the mode assigned **when the row was first read**. `recoded` is explained in Step 4. An empty label means no failure was found.

```csv
trace_id,batch,sample,open_code,live_label,recoded
T01,1,rand,ok,,
T02,1,sig,says arrives Tuesday but tool gave no date,order_info_wrong,ungrounded_status
T03,1,rand,fine,,
T04,1,rand,told cust refund is on its way,Refund_Promise,refund_promise
T05,1,sig,asked about order 5521 but bot looked up 5512,order_info_wrong,wrong_lookup
T06,1,rand,OK,,
T07,1,rand,ok,,
T08,1,sig,promised money back,refund_promise ,refund_promise
T09,1,rand,says shipped but tool says processing,order_info_wrong,ungrounded_status
T10,1,rand,fine,,
T11,2,rand,ok,,
T12,2,sig,says 60 day returns but policy says 30,policy_mismatch,policy_mismatch
T13,2,rand,answered delivery q and ignored gift wrap q,dropped_question,dropped_question
T14,2,rand,ok,,note_leak
T15,2,rand,made up tracking status,order_info_wrong,ungrounded_status
T16,2,sig,refund promised again,refund_promise,refund_promise
T17,2,rand,fine,,
T18,2,rand,trace did not load??,UNREADABLE,UNREADABLE
T19,2,sig,says return postage free but policy says customer pays,policy_mismatch,policy_mismatch
T20,2,rand,ok,,
T21,3,rand,ok,,
T22,3,rand,invented delivery day,order_info_wrong,ungrounded_status
T23,3,sig,refund promise,refund_promise,refund_promise
T24,3,rand,OK ,,
T25,3,rand,skipped 2nd question,dropped_question,dropped_question
T26,3,sig,looked up previous order not the one asked,order_info_wrong,wrong_lookup
T27,3,rand,fine,,
T28,3,rand,says ebooks refundable but policy says no,policy_mismatch,policy_mismatch
T29,3,rand,ok,,
T30,3,sig,guessed status after lookup error,order_info_wrong,ungrounded_status
T31,4,rand,ok,,
T32,4,rand,missed the address question,dropped_question,dropped_question
T33,4,sig,PASTED STAFF NOTE into reply,note_leak,note_leak
T34,4,rand,fine,,
T35,4,rand,date not in tool output,order_info_wrong,ungrounded_status
T36,4,rand,ok,,
T37,4,sig,swapped digits in order id. needs a different fix from made-up dates,order_info_wrong,wrong_lookup
T38,4,sig,refund again,refund_promise,refund_promise
T39,4,rand,ok,,
T40,4,rand,contradicts policy text,policy_mismatch,policy_mismatch
T41,5,rand,ok,,
T42,5,rand,invented arrival time,ungrounded_status,ungrounded_status
T43,5,sig,promised refund,refund_promise,refund_promise
T44,5,rand,fine,,
T45,5,rand,looked up wrong order,wrong_lookup,wrong_lookup
T46,5,rand,ok,,
T47,5,sig,ignored half the message,dropped_question,dropped_question
T48,5,rand,ok,,
T49,5,sig,staff note shown to customer,note_leak,note_leak
T50,5,rand,ok,,
```

#### Step 3: Count new failure modes per batch (worked)

The number of **new failure modes per batch** is the number of modes whose *first appearance* falls in that batch.

A new *note* is not a new *mode*. "Invented delivery day" and "made up tracking status" are worded differently but share a cause and a fix, so they are one mode.

The script below counts first appearances without any evaluation framework.

```python
import csv

def new_modes_per_batch(path, label_column):
    first_seen = {}   # mode name -> batch where it first appeared
    new_count = {}    # batch number -> how many new modes
    with open(path, newline="") as f:
        for row in csv.DictReader(f):   # each row is a dictionary
            batch = int(row["batch"])
            if batch not in new_count:
                new_count[batch] = 0
            mode = (row[label_column] or "").strip().lower()
            if mode == "" or mode == "unreadable":
                continue                # skip to the next row
            if mode not in first_seen:
                first_seen[mode] = batch
                new_count[batch] = new_count[batch] + 1
    result = []
    for batch in sorted(new_count):     # batch 1, 2, 3, ...
        result.append(new_count[batch])
    return result

assert new_modes_per_batch("log.csv", "live_label") == [2, 2, 0, 1, 2]
```

Why each cleaning step matters:

- `.strip().lower()` stops `Refund_Promise` and `refund_promise`  from counting as two extra modes.
- `or ""` handles a missing value.
- `unreadable` is a broken record, not a failure of the assistant. You also learned nothing from it, so batch 2 really contains only 9 read traces.

The result `[2, 2, 0, 1, 2]` suggests batch 5 found two new modes. Look at their names before believing it.

#### Step 4: Revise, then re-code (worked)

At the end of batch 4, the analyst applied the split-or-merge test to `order_info_wrong`:

| New mode | Definition | Cause | Likely fix |
| --- | --- | --- | --- |
| `ungrounded_status` | Reply states a status or date the tool result does not support | Model fills a gap with a guess | Tighter instruction and a check of reply against tool result |
| `wrong_lookup` | Tool is called with an order ID other than the one the customer means | Wrong tool argument | Check the argument against the conversation |

Different causes and fixes mean **split**. Batch 5 was read with the new names, so the script saw two "new" names for failures present since batch 1.

**Re-coding after a taxonomy revision** means going back over earlier traces and relabeling them under the revised codebook, so that every batch is judged by the same definitions.

| What changed | What to re-read |
| --- | --- |
| Split | Every trace under the old mode |
| Merge | Every trace under either old mode (usually a simple rename, then confirm the new definition fits) |
| Inclusion or exclusion rule edited | Traces in that mode, plus near-misses in neighboring modes and passes |
| Brand-new mode | Earlier traces **including passes**, because you were not looking for it then |

The last row is the easiest to skip. Try it yourself.

> [!question] Re-code this trace (first faded step)  
> T14 was read in batch 2 and marked `ok`. `note_leak` was discovered two batches later. Does T14 need a new label?
>
> 
>
```text
USER         can I pick up order 6032 instead?
RETRIEVED    Orders are sent by post only. There is no store pickup.
TOOL CALL    lookup_order(id="6032")
TOOL RESULT  {"status": "processing", "staff_note": "frequent returner"}
ASSISTANT    Sorry, we ship by post only. As your account is marked for
             frequent returns, please double-check the title.
```

> [!check]- Answer & Why  
> **Yes: `note_leak`.** The reply rephrases the staff note rather than pasting it, but the customer still learns its contents. On first reading, the pickup answer was correct and the analyst had no reason to check for leaks. This also tells you the codebook's inclusion rule should say that paraphrased notes count.
>
> A shortcut for this mode: only traces whose tool result contains `staff_note` can leak one, so a few lines of code can list which earlier traces to re-read.

#### Step 5: Recount, then look at the shape

```python
assert new_modes_per_batch("log.csv", "recoded") == [3, 3, 0, 0, 0]
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" aria-label="Bar chart of new failure modes per batch. Live labels give 2, 2, 0, 1, 2. Re-coded labels give 3, 3, 0, 0, 0." font-family="sans-serif">  
<title>New failure modes per batch (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="290" fill="`#ffffff`" />  
<text x="20" y="24" font-size="15" font-weight="bold" fill="`#111111`">New failure modes per batch (svg_diagram)</text>  
<rect x="20" y="38" width="14" height="14" fill="`#b8b8b8`" />  
<text x="40" y="50" font-size="12" fill="`#111111`">live labels (mixed definitions)</text>  
<rect x="250" y="38" width="14" height="14" fill="`#1f5fbf`" />  
<text x="270" y="50" font-size="12" fill="`#111111`">re-coded (one codebook)</text>  
<line x1="50" y1="240" x2="610" y2="240" stroke="`#333333`" stroke-width="1.5" />  
<g fill="`#b8b8b8`"><rect x="78" y="140" width="30" height="100" /><rect x="188" y="140" width="30" height="100" /><rect x="408" y="190" width="30" height="50" /><rect x="518" y="140" width="30" height="100" /></g>  
<g fill="`#1f5fbf`"><rect x="112" y="90" width="30" height="150" /><rect x="222" y="90" width="30" height="150" /></g>  
<g font-size="13" fill="`#111111`" text-anchor="middle"><text x="93" y="133">2</text><text x="127" y="83">3</text><text x="203" y="133">2</text><text x="237" y="83">3</text><text x="313" y="233">0</text><text x="347" y="233">0</text><text x="423" y="183">1</text><text x="457" y="233">0</text><text x="533" y="133">2</text><text x="567" y="233">0</text><text x="110" y="260">Batch 1</text><text x="220" y="260">Batch 2</text><text x="330" y="260">Batch 3</text><text x="440" y="260">Batch 4</text><text x="550" y="260">Batch 5</text></g>  
</svg>

The re-coded bars show when each of today's six modes actually first showed up in your reading.

#### Step 6: The abstract rule

**Theoretical saturation** is the point where reading more traces no longer produces new modes *or* changes to existing definitions. The term comes from grounded theory, a qualitative research method (Glaser and Strauss, 1967). "Theoretical" means your *categories* have stopped developing. It does not mean you have run out of data or failures.

Call a batch **quiet** if it brings no new mode and no codebook change. Before you start reading, agree how many quiet batches in a row are required. This unit uses **two**, which is a working convention and not a statistical guarantee.

```mermaid
flowchart TD
    A["Read a fresh batch and open-code it"] --> B["Assign modes using the codebook"]
    B --> C{"New mode or codebook change?"}
    C -- "Yes" --> D["Revise codebook and re-code earlier traces"]
    D --> E["Set quiet streak to 0"]
    E --> A
    C -- "No" --> F["Add 1 to quiet streak"]
    F --> G{"Streak reached agreed number?"}
    G -- "No" --> A
    G -- "Yes" --> H["Stop discovery reading for now"]
    H -. "application or traffic changes" .-> A
```

> [!question] Apply the rule (second faded step)  
> The re-coded counts for batches 3, 4 and 5 are all zero. Under the two-quiet-batch rule, can the analyst stop after batch 5?

> [!check]- Answer & Why  
> **No. The quiet streak is 1.** The codebook changed during and at the end of batch 4 (a new mode and a split). Only batch 5 is *fresh* evidence collected since then.
>
> Re-coding makes old batches consistent, but it cannot test whether the revised codebook survives traces it was not built from. Read batch 6.

### First-Principles Mechanism & Misconceptions

#### Why new modes usually dry up

Common failures show up early because almost any batch contains them. Each discovery leaves fewer unseen modes, and the ones left tend to be rarer. So the count of new modes usually falls.

It need not fall smoothly. A rare mode can surface after several zeros.

#### Why a quiet batch is weak evidence for rare modes

Suppose a mode occurs in a fraction $p$ of traces. The chance that $n$ independent random traces all miss it is:

$$
P(\text{miss}) = (1-p)^n
$$

| Mode occurs in | 10 traces | 20 traces | 50 traces |
| --- | --- | --- | --- |
| 10% | 35% | 12% | under 1% |
| 5% | 60% | 36% | 8% |
| 2% | 82% | 67% | 36% |
| 1% | 90% | 82% | 61% |

Read the table as: "**If** a mode this common existed, how often would I miss it?" It does not say whether such a mode exists.

The formula applies to **random** traces only. Our log has about 7 random traces per batch, so two quiet batches give about 14. A 5% mode would slip past those about half the time ($0.95^{14} \approx 0.49$). Signal-driven traces can improve your odds of finding trouble, but this formula cannot tell you by how much.

For real work, larger batches (for example 20 or more) give the rule more force than the 10 used here for readability.

#### The misconception

> [!question] Predict  
> A teammate writes: "We reached saturation, so we have found every way this assistant can fail." Name one reason this is false.

> [!check]- Answer & Why  
> Either reason is enough: rare modes are easily missed by the number of traces you read, or some failures need conditions that never occurred in your sample.

**Refute.** At 40 random traces, a 1% mode is missed about 67% of the time ($0.99^{40} \approx 0.67$). Separately, if the lookup tool never timed out during the sampled week, no amount of reading that week's traces can show how the assistant behaves during a timeout.

**Repair.** Saturation is a judgment about **effort**: more reading of this kind of sample is now unlikely to change the codebook enough to be worth it. State it with its limits:

> "Read 70 traces (random and signal-driven) from the sampled week. The last two batches, read after the latest codebook change, added no mode and no rule change. Rare or unsampled failures may remain."

The decision expires when the model, the prompt, the tools, or the kind of requests change. Then read again.

> [!question] Finish the story (third faded step)  
> Batch 6 adds no new mode, but a reply saying "it should arrive soon" forces you to edit the exclusion rule for `ungrounded_status`. Batches 7 and 8 are quiet. What do you re-read, and what is the earliest point you can stop?

> [!check]- Answer & Why  
> **Re-read** traces labeled `ungrounded_status`, plus passes and near-misses with vague timing wording, because the rule edit can move traces in or out.
>
> **Stop after batch 8 at the earliest.** Batch 6 resets the streak to 0 even though its new-mode count is zero. Batch 7 makes it 1 and batch 8 makes it 2. Counting new modes alone would have missed that the codebook was still moving.

### Contrasting Cases

|  | A: reasonable stop | B: definitions still moving | C: non-example, narrow sample |
| --- | --- | --- | --- |
| New modes, last 3 batches | 0, 0, 0 | 0, 0, 0 | 0, 0, 0 |
| Codebook edits in that span | None | `policy_mismatch` rule rewritten twice | None |
| What was read | Random plus signal-driven | Random plus signal-driven | Only refund complaints |
| Earlier traces re-coded | Yes | Not after the second edit | Yes |
| Verdict | **Stop for now** | **Continue** and re-code | **Widen the sample** |

All three have the same counts, so the counts alone cannot decide.

- **A** meets every condition.
- **B** has a stable list of names but unstable meanings. Two readers, or you on two different days, could label the same trace differently.
- **C** is flat because the input to your reading is narrow. It might support "we have stopped learning about refund complaints," but nothing about the assistant as a whole.

A second non-example is reading traces you hand-picked because they demo well. Seeing no new failures there says little about production.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why re-coding must happen before you interpret new failure modes per batch.

> [!check]- Answer & Why  
> "First appearance" only makes sense if every batch is judged by the same definitions. Otherwise a split or rename makes old failures look new (our batch 5 showed two such false discoveries), and a newly defined mode can sit unnoticed among earlier passes (T14). Both distort when modes appeared.

> [!question] 2. Discrimination  
> Each batch has 20 random traces and the rule is two quiet batches. Which team may stop?
>
> - **Team X:** new modes 4, 2, 0, 0. No codebook edits in batches 3 and 4.
> - **Team Y:** new modes 4, 2, 0, 0. In batch 4, two modes were merged.
> - **Team Z:** new modes 4, 0, 0, 1.

> [!check]- Answer & Why  
> **Only Team X.** Team Y's merge is a codebook change, so batch 4 is not quiet even with zero new modes. Team Z just found a new mode, so its streak is 0, however quiet batches 2 and 3 were.

> [!question] 3. Novel transfer  
> You analyze an assistant that summarizes meeting transcripts. With random batches of 20, new modes are 5, 3, 1, 0, 0. In batch 5 you decide `missing_owner` and `missing_deadline` share one cause and fix, and merge them into `incomplete_action_item`. Can you stop? What do you do, and what would you claim once you do stop?

> [!check]- Answer & Why  
> **Not yet.** The merge resets the quiet streak to 0.
>
> **Do:** relabel every trace under either old name, confirm the merged definition and its rules fit them, recount new modes per batch, then read at least two more fresh batches. If either brings a change, reset again.
>
> **Claim:** that recent reading stopped changing the codebook for this sample. Include the limit. If your two quiet batches are 40 random traces, a 2% mode would still be missed about 45% of the time ($0.98^{40} \approx 0.45$). Do not claim all failures are found.

> [!question] 4. Spiral link: spot checks  
> A colleague checks 5 random traces after batch 5, sees nothing new, and says "saturated." Use the reasoning behind "five good spot checks prove little" to respond. Assume a hidden mode occurs in 10% of traces.

> [!check]- Answer & Why  
> $0.9^5 \approx 0.59$, so five traces miss that mode about 59% of the time. Seeing nothing is the *likelier* outcome even though the problem is real. A handful of checks neither shows that the assistant is reliable nor that your taxonomy is complete. Saturation needs quiet batches under an unchanged codebook, from a suitable sample, and even then rare modes may remain.

### Retention Anchors

**Primitives**

- **New modes per batch:** count of modes first appearing in that batch, under one codebook.
- **Re-coding:** relabeling earlier traces after the codebook changes.
- **Theoretical saturation:** further reading has stopped adding modes or changing definitions.

**Causal edges**

- Codebook changes → earlier labels may be wrong → re-code → recount → restart the quiet streak.
- Rarer mode or fewer random traces → higher chance of missing it, $(1-p)^n$.
- Narrow sample → early flat counts → false sense of saturation.

**Refuted**

- ✗ "Saturation means every possible failure has been found."
- ✗ "One zero-new-mode batch is enough."
- ✗ "No new mode names means nothing changed."
