## Retrieval and grounding checks

### Advance Organizer

**Goal.** Given a logged answer from an app that looks things up before answering, you will tell whether **a needed document never arrived** or **the model misused one that did**. The two problems need different fixes.

**You already know:**

- **Find the first upstream failure.** In a trace, find the earliest step that broke.
- **Name the denominator.** Recall asks, "Of everything that *should* have been caught, how much was?"
- **Check claims against the log.** You compared what a model said it did with the tool calls it made. Here you compare what it *says* with the text it *received*.

**When this applies.** Your app works in two steps:

1. A **search step** picks documents from a collection and ranks them, best match first.
2. The **generator** (the language model) reads those documents, called the **retrieved context**, and writes the answer.

The number of top-ranked documents handed to the model is called $k$. With $k = 3$, the model sees the first three.

**The running example** is a shop's returns assistant. All data in this unit is invented for teaching.

| ID | Document text |
| --- | --- |
| D1 | Unopened items: return within 30 days. Opened items: return within 7 days. |
| D2 | Opened items pay a 15% restocking fee. |
| D3 | Clearance items: return within 7 days for store credit only. |
| D4 | Small appliances have a 12-month warranty. |
| D5 | Return shipping costs USD 8. Orders over USD 50 ship free. |

> [!question] Entry Prediction  
> Two traces show the same question and the same wrong answer.
>
> **Question (both):** "I opened the blender box. How many days do I have to return it?"
>
|  | Trace A | Trace B |
| --- | --- | --- |
| Documents given to the model, in order | D4, D5, D3 | D1, D2, D4 |
| Answer | "You have 30 days to return it." | "You have 30 days to return it." |
>
> The correct answer is 7 days. Which step broke first in each trace?

> [!check]- Answer & Why  
> **Trace A: the search step.** D1 holds the rule, and it never arrived. The model could not read what it was not given.
>
> **Trace B: the generator.** D1 arrived, but the model applied the *unopened* rule to an *opened* box.
>
> **Why it matters:** the answers are identical, so reading answers alone cannot separate these causes. You need the list of documents that arrived. Rewriting the system message will not put D1 into Trace A's context.

---

### Conceptual Why + Worked Example

#### The order of the checks

Retrieval happens before generation, so check it first.

```mermaid
flowchart TD
    Q["Customer question"] --> S["Search step passes top k documents"]
    S --> C1{"Check 1: did every needed document arrive?"}
    C1 -- "No" --> R["Search step is the first broken step"]
    C1 -- "Yes" --> C2{"Check 2: is the answer right?"}
    R --> T["Also check what the model did with what arrived"]
    C2 -- "No" --> M["Model misused what arrived"]
    C2 -- "Yes" --> P["Pass on these checks"]
```

#### Idea 1: labeled relevant documents

Code cannot know which documents *should* have arrived unless someone writes it down. For each test case, record the IDs of the documents **needed to answer correctly**. These are its **labeled relevant documents**.

For the blender question, the test case record gains one field:

```json
{"input": "I opened the blender box. How many days do I have to return it?",
 "relevant_ids": ["D1"],
 "acceptance": "States 7 days"}
```

Two rules keep the labels honest:

- **"Needed" is stricter than "on the same topic."** D3 is about returns, but it covers clearance items, and nothing says this blender was one.
- **Label by reading the collection, before looking at what the search returned.** Otherwise it is tempting to call whatever arrived "relevant."

#### Idea 2: recall at k

**Recall at k** is the share of the labeled relevant documents that appear in the top $k$.

$$
\text{recall@}k = \frac{\text{relevant documents found in the top } k}{\text{all relevant documents for this case}}
$$

The denominator is the number of **needed** documents, not $k$. If one document is needed and it arrives among three, recall@3 is $1/1 = 1$, not $1/3$.

| Trace | Needed | Top 3 | recall@3 |
| --- | --- | --- | --- |
| A | D1 | D4, D5, D3 | $0/1 = 0$ |
| B | D1 | D1, D2, D4 | $1/1 = 1$ |

#### Idea 3: tracing quoted values back to context

A **quoted value** is a specific detail the answer states, such as a number of days or a fee. **Tracing** it means finding where, in the retrieved context, it could have come from.

- **Trace A:** "30" appears in none of D4, D5 or D3. The context does not support it. `[Inference]` The model probably filled in a common-sounding policy.
- **Trace B:** "30" appears in D1. Now **read the sentence around it**: it says *unopened*. The value is real, but the condition is wrong.

Finding a value shows that it *was available*. It does not show that it was *used correctly*.

#### Working through a messy log

Here are 7 of 50 rows from a log file, `log.csv`. The team added the `relevant_ids` column by hand.

```text
case_id,retrieved_ids,relevant_ids,answer
q01,D4|D5|D3,D1,You have 30 days to return it.
q02,D1|D2|D4,D1,You have 30 days to return it.
q03, d1 ; D5| d4 ,D1,"Opened items: 7 days."
q04,D3|D1|D5,,Clearance items get store credit only.
q05,,D4,The warranty is 12 months.
q06,D5|D2|D4,D5,Return shipping costs USD 8.
q06,D5|D2|D4,D5,Return shipping costs USD 8.
```

You can see mixed separators, stray spaces, lowercase IDs, blank cells and a copied row. Clean these before scoring.

```python
import csv

def parse_ids(cell):
    ids = []
    # Why: the log uses both ; and | so make them the same first
    for part in cell.replace(";", "|").split("|"):
        clean = part.strip().upper()   # Why: " d1 " and "D1" are one document
        if clean != "":
            ids.append(clean)
    return ids

def recall_at_k(relevant, retrieved, k):
    if len(relevant) == 0:
        return None                    # Why: no label means "no score", not zero
    top = retrieved[:k]                # the first k items: what the model saw
    found = 0
    for doc_id in relevant:            # Why: loop over NEEDED IDs, so a repeated
        if doc_id in top:              #      retrieved ID is not counted twice
            found = found + 1
    return found / len(relevant)

seen = []
with open("log.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        if row in seen:                # same value in every column: a copy
            print("dropped copy of", row["case_id"])
        else:
            seen.append(row)
            relevant = parse_ids(row["relevant_ids"])
            retrieved = parse_ids(row["retrieved_ids"])
            print(row["case_id"], recall_at_k(relevant, retrieved, 3))
```

For these rows the scores are: q01 `0.0`, q02 `1.0`, q03 `1.0`, q04 `None`, q05 `0.0`, q06 `1.0`, and one dropped copy.

A blank `retrieved_ids` cell, as in q05, needs a look at the full trace. The search may have returned nothing, or the value may not have been logged.

To trace the numbers, store the documents in a dictionary `docs` (ID to text):

```python
import re

def where_is(number, docs, top_ids):
    hits = []
    pattern = r"\b" + number + r"\b"   # \b is a word edge: 7 will not match 17
    for doc_id in top_ids:
        if re.search(pattern, docs[doc_id]):
            hits.append(doc_id)
    return hits

# for each number in an answer:
#   for number in re.findall(r"\d+", answer):
#       print(number, where_is(number, docs, top_ids))
```

#### What the whole log showed

Of the 50 rows, 2 were copies and 3 had no labels, leaving **45 scored**. Each answer was then compared with its acceptance criteria.

| 12 wrong answers | Count | Where to look first |
| --- | --- | --- |
| recall@3 below 1 | 5 (42%) | Search step |
| recall@3 equal to 1 | 7 (58%) | Generator |

So "a wrong answer is always the model's fault" is false here, since 5 cases were missing a needed document. "It is always the search" is false too.

Also, 2 of the 33 *correct* answers had recall below 1. Those answers were not backed by the needed documents. With only 12 failures, treat 42% and 58% as rough estimates with wide intervals.

---

### Faded Example

A new case, q07, with $k = 3$.

- **Question:** "I opened a coffee maker. How long do I have to return it, and is there a fee?"
- **Needed:** D1, D2
- **Logged `retrieved_ids`:**  `d1 ; D5| d4 |D2`
- **Answer:** "You have 7 days, and there is a 12% restocking fee."

**Step 1 (done for you).** The cleaned list is D1, D5, D4, D2. The model saw the first three: **D1, D5, D4**.

> [!question] Complete steps 2 to 4  
> **Step 2.** Compute recall@3. State the numerator and denominator.
>
> **Step 3.** For each number in the answer (7 and 12), list which of the three documents contain it.
>
> **Step 4.** Name the first broken step, and any second problem.

> [!check]- Answer & Why  
> **Step 2:** D1 arrived and D2 did not (it was fourth). recall@3 $= 1/2 = 0.5$.
>
> **Step 3:** "7" is in D1. "12" is in **D4**, inside "12-month warranty."
>
> **Step 4:** The search step broke first, because the fee document never arrived. There is a second problem: the model took a number from the warranty and presented it as a fee.
>
> **Why:** a script that only asks "is 12 somewhere in the context?" would pass this fee. The true fee is 15%. Fixing the search supplies D2, but you still need to check that the model then uses it correctly.

---

### Boundary Conditions & Failure Modes

#### Reading the two results together

| Answer | recall@k | What it tells you |
| --- | --- | --- |
| Wrong | Below 1 | A needed document is missing. Start with the search. |
| Wrong | 1 | The documents arrived. Examine how the model used them. |
| Right | Below 1 | Lucky or from the model's memory. Still a search failure. |
| Right | 1 | Passes these checks, for this case. |

#### Where the procedure breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Two documents state the same rule, only one is labeled | Recall reads 0 although the fact arrived | Fix the labels and note the change in the dataset version |
| Documents are edited | Old labels point to outdated text | Re-check labels after edits |
| The text was cut short before reaching the model | The ID "arrived" but the needed sentence did not | Check the exact context in the trace |
| An outdated policy arrives beside the current one | Recall is 1, yet the model may follow the old one | Consider removing the old document from the collection |
| No document can answer the question | Recall has a zero denominator | Score `None`; check that the answer says it does not know |
| "seven days" or "1,500" | A digit search misses or splits the value | Normalize the text first |
| A number was calculated or came from the question | It is absent from the documents but may be correct | Use a value rule for that case |

#### A better average can hide a worse slice

Suppose you change the search settings and rerun 45 test cases:

| Slice | Cases | Mean recall@3 before | After |
| --- | --- | --- | --- |
| Regular items | 40 | 0.80 | 0.90 |
| Clearance items | 5 | 1.00 | 0.40 |
| **All** | **45** | **0.82** | **0.84** |

The overall mean rose while the clearance slice collapsed. Always report recall by slice, and read the failing cases when a slice is this small.

The same caution applies to shortcuts. A public leaderboard score cannot tell you whether *your* search fetched *your* fee policy, and neither can three hand-picked questions that happened to work. If you ask an LLM judge whether an answer is supported, its verdict can also be wrong, so do not treat it as the truth without checking it.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: gym membership assistant
>
| ID | Text |
| --- | --- |
| G1 | Monthly members can cancel with 30 days' notice. |
| G2 | Annual members pay a USD 60 fee to cancel early. |
| G3 | Personal training sessions expire after 60 days. |
| G4 | Guests pay USD 10 per visit. |
>
> - **Question:** "I'm on the annual plan. What does it cost to cancel early?"
> - **Needed:** G2
> - **Logged `retrieved_ids`:** `g3 | g4 ; G1 | G2`, with $k = 3$
> - **Answer:** "The early cancellation fee is USD 60."
>
> Compute recall@3, trace the value, and give your diagnosis. Then say whether reporting recall@4 would change it.

> [!check]- Answer & Why  
> The top 3 are G3, G4, G1. **recall@3** $= 0/1 = 0$.
>
> "60" appears only in **G3**, where it means days before training sessions expire.
>
> **Diagnosis:** the search failed, even though the answer is correct. Nothing the model received supports the fee. A correct-looking answer and a matching number both hide the problem.
>
> **recall@4** would be 1, but the model saw only three documents, so it does not change what happened. Passing four documents to the model would be a *change to the app*, which you would need to test again.

> [!question] Transfer: apartment building assistant
>
> - **R1:** "The late fee is 5% of the monthly rent."
> - **R2:** "Rent is due on day 5 of each month."
> - **Question:** "My rent is USD 800 and I am paying late. What is the fee?"
> - **Needed:** R1. **Given to the model:** R1, R2 ($k = 2$).
> - **Answer X:** "The fee is USD 40."
> - **Answer Y:** "The fee is USD 5."
>
> A teammate proposes this check: "Pass if every number in the answer appears in the context." What does it do to X and Y? What should you check instead, and which step is at fault for any wrong answer?

> [!check]- Answer & Why  
> **X is correct** ($800 \times 5 / 100 = 40$), but "40" is in neither document. The proposed check **fails a good answer** (a false alarm).
>
> **Y is wrong**, but "5" is in both R1 and R2. The proposed check **passes a bad answer** (a miss).
>
> **Check instead:** a value rule for this case that expects 40, computed from the rent in the question and the rate in R1.
>
> **Fault:** recall@2 $= 1/1 = 1$, so the needed document arrived. Answer Y is the generator's failure: it reported the percentage as a money amount.

---

### Retention Anchors

**Decision triggers**

- A wrong answer in an app that looks things up: **check what arrived before judging the model.**
- A specific value in an answer: **find it, then read the sentence it came from.**
- A search change that raises mean recall: **check every slice.**

**Invariants**

- The denominator of recall@k is the **needed** documents, never $k$.
- $k$ matches **what the model actually saw**.
- Labels come from reading the collection, not from what the search returned.

**Common traps**

- "Wrong answer, so fix the system message." The document may never have arrived.
- "The number is in the context, so it is grounded." It may belong to a different rule.
- "The number is not in the context, so it was made up." It may have been calculated or taken from the question.
- "The answer is right, so retrieval worked." Check recall anyway.
