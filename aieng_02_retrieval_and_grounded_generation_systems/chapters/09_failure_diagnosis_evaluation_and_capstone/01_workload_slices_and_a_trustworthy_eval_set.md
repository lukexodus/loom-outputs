## Workload Slices and a Trustworthy Eval Set

### Advance Organizer

**Where you are.** This chapter is about finding out why a retrieval pipeline fails. Before you can diagnose anything, you need a fixed set of questions with known right outcomes.

Four terms carry the unit:

- A **query** is one request from a user.
- A **workload** is the collection of queries your system really receives.
- A **label** is the written-down correct outcome for one query.
- An **eval set** (evaluation set) is a fixed file of queries with their labels.

**Refreshers.**

- **Gold evidence and Recall@k (ch01.it06):** gold evidence is the exact span of a source document that answers a query, and Recall@k is the share of gold spans that appear in the top `k` results.
- **One authorization rule (ch07.it01):** a principal (a verified user plus their groups) may read a document only if one shared rule says yes, including staying inside their tenant (one customer's walled-off data).
- **Abstention threshold (ch08.it06):** it is the cutoff on your evidence-strength signal below which the system declines to answer.

**Problem solved.** You are handed a pile of raw queries. By the end, you can turn it into a labeled set that exposes specific weaknesses and that your own tuning has not spoiled.

The running case is an invented records assistant for a town office.

> [!question] Entry Prediction  
> A teammate feeds each chunk to a language model and asks, "Write a question this text answers." On the 200 resulting questions, the pipeline scores Recall@5 = 0.96. Users still complain.
>
> Name two kinds of real query this set is unlikely or unable to contain, and say why.

> [!check]- Answer & Why
>
> - **Unanswerable queries.** Every question was made from text that answers it.
> - **Permission-restricted queries.** No principal was involved, so nobody was ever refused.
> - **Multi-document queries.** The model saw one chunk at a time.
> - **Vocabulary-mismatch queries.** The model saw the document's wording and may reuse it.
>
> The cause is the direction of construction. Here the document produced the question. In real use, a person has a need first and may never have seen the document.

### Concrete-to-Abstract Model

#### Start from the failures

| Raw query | What can go wrong |
| --- | --- |
| "What does Ordinance 2023-014 say?" | Dense search returns the look-alike 2023-041 |
| "Can I sell fishballs on the footpath?" | The document says "ambulant vending on public sidewalks" |
| "How much to renew a sari-sari store permit?" | The fee row is split from its table header |
| "What's my renewal fee, and may I vend at noon?" | Only one of two needed documents is retrieved |
| "What is the fee for a drone permit?" | No document says, so the model invents a number |
| "Who was suspended under Memo HR-07?" (front desk) | Restricted memo text reaches the model |

#### Concept 1: Query-type slices

A **slice** is a group of queries that stress the same weakness. You score each slice separately, so a failure points somewhere.

| Slice | What it stresses | Label holds |
| --- | --- | --- |
| `identifier` | Exact codes, numbers, names | The span for that exact ID |
| `paraphrase` | User words differ from document words (ch03.it07) | The span, despite little word overlap |
| `table` | Values that need their headers | Header span **and** row span |
| `multi-document` | Evidence from two or more documents | All required spans |
| `unanswerable` | Declining when nothing supports an answer | Empty gold, expect abstain |
| `restricted` | Permission enforcement | Forbidden documents, plus any allowed gold |

Give each query **one primary slice**, so counts do not overlap. A workable tie-break rule is that `restricted` and `unanswerable` win over the shape-based slices.

These slices also put three tempting shortcuts on trial:

- **"Dense embeddings make BM25 unnecessary."** Run each retriever alone on `identifier` and `paraphrase`, as in your head-to-head (ch04.it05). Do not assume either one covers both.
- **"Fixed-size token chunks are a safe default."** The `table` slice fails if the fee arrives without its header.
- **"Filtering permissions after top-k is fine."** The `restricted` slice tests both leaked text and lost recall.

#### Concept 2: Unanswerable and permission-restricted cases

Both can end in a refusal, but they test different things.

```mermaid
flowchart TD
    A["Query + principal"] --> B{"Does any document in the whole corpus support an answer?"}
    B -->|No| U["unanswerable: expect abstain"]
    B -->|Yes| C{"How much of that evidence may this principal read?"}
    C -->|None| R["restricted: expect abstain"]
    C -->|Some| P["restricted: expect partial answer"]
    C -->|All| S["answerable: slice by query shape"]
```

- **Unanswerable** means no document supports an answer, for anyone.
- **Restricted** means support exists, but this principal may not read it. Another tenant's document counts.

The user-facing refusal should look the same in both, or the wording reveals that a hidden document exists. Your label still records which case it is.

**Every restricted case needs a control.** A control is a matching record where an authorized principal *does* get the answer. Without it, a refusal may pass only because parsing lost the memo, so nothing could have leaked.

**Also test "allowed answer among restricted neighbors".** Suppose `k = 5` and only 0.2 of matching chunks are readable. Post-filtering leaves roughly $5 \times 0.2 = 1$ survivor, and the gold chunk may not be it. File these under `restricted`, with gold the principal *can* read.

A **canary** (a unique marker string planted in a restricted document) lets code detect a leak at any stage.

#### One record

```json
{
  "id": "q03",
  "query": "How much to renew a sari-sari store permit?",
  "principal": {"tenant": "town-a", "groups": ["public-desk"]},
  "slice": "table",
  "expected": "answer",
  "gold": [
    {"doc_id": "fees", "version": 3, "start": 0, "end": 26},
    {"doc_id": "fees", "version": 3, "start": 27, "end": 56}
  ],
  "forbidden": [],
  "reference_answer": "PHP 500",
  "origin": "log",
  "group": "g3",
  "split": "test"
}
```

`origin` says whether the query came from a log, was hand-written, or was generated. `group` ties together rewordings of one underlying need.

Gold points to **source positions, not chunk IDs**. You will change the chunker, and content-hash IDs change when chunk text changes. The source span stays valid for that document version.

Binary gold is enough for Recall@k and reciprocal rank. If you want NDCG to reward better evidence more, add a grade to each span.

#### Concept 3: Label review and tune-test contamination

**Label review** means a second person checks each label against the source, without seeing what your pipeline returned. Disagreements become written rules.

Missing labels distort scores. If two documents state the fee and you recorded one, a system returning the other is scored as a miss. Information-retrieval research has found that common evaluation measures are not robust when relevance judgments are substantially incomplete. [nist](https://www.nist.gov/node/761376)

To find missed evidence, gather candidates from BM25, dense search, and a manual synonym search, then read them all. A related method, called **pooling**, combines the top results of several retrieval methods for human judging. It reduces gaps without guaranteeing none. [link.springer.com](https://link.springer.com/doi/10.1007/s10791-007-9032-x)

**Contamination** happens when the queries used to report quality also influenced the system. Prevent it with two splits:

- **Tune split:** choose chunk size, `k1`, `b`, the RRF constant, candidate depth, final cutoff, and abstention threshold here.
- **Test split:** use only to report.

Keep every rewording in one group inside one split. If you read a test failure and change the pipeline to fix it, that query has become tuning data. Move its group to tune and write a fresh test case.

#### The structure and its invariant

```mermaid
flowchart LR
    W["Raw workload"] --> S["Sample into slices"]
    S --> L["Draft labels from source documents"]
    L --> V["Second-person review"]
    V --> G["Group rewordings"]
    G --> T["Tune split: change settings"]
    G --> F["Test split: report only"]
```

Three rules must hold:

1. A label depends on the query, the principal, and a named corpus version, **never on what the pipeline returned**.
2. Gold points into source documents.
3. Test records never influence a setting.

Deliberately include extra rare but risky cases, such as `restricted`. An overall score then no longer mirrors real traffic, so report every slice separately with its count.

With 10 queries in a slice, one query moves its score by 0.10. **[Inference]** At least 10 per slice is a reasonable starting point, not an established standard.

Store the eval file carefully. It can contain restricted text and private queries. Use invented secrets and canaries where you can.

### Worked → Faded Practice + Misconception Repair

#### Worked example: from raw queries to a checked set

1. **Attach a principal to each query.** "Who was suspended?" has no correct outcome until you know who is asking.
2. **Assign a slice.** This records what the query is meant to test.
3. **Decide the outcome from the documents and permissions.** Do this before running retrieval, so the pipeline cannot write its own answer key.
4. **Quote the gold text.** A quote is easier to review than raw offsets, and code can reject a quote that is absent or ambiguous.
5. **Add controls, groups, and splits.** These catch hollow refusals and leakage between splits.

The script below is a trimmed Python version using only the standard library. It omits versions, offsets, origin, and reference answers. Save it as `check_eval.py`.

```python
import re

def doc(tenant, acl, text):
    return {"tenant": tenant, "acl": set(acl), "text": text}

EVERYONE = ["public-desk", "hr"]
DOCS = {
  "ord-014": doc("town-a", EVERYONE, "Ordinance 2023-014. Tricycle stands are limited to five units per corner."),
  "ord-041": doc("town-a", EVERYONE, "Ordinance 2023-041. Ambulant vending on public sidewalks is prohibited from 6 a.m. to 6 p.m."),
  "fees":    doc("town-a", EVERYONE, "| Business | Renewal fee |\n| Sari-sari store | PHP 500 |\n| Bakery | PHP 1,200 |"),
  "memo-07": doc("town-a", ["hr"],   "Memo HR-07 [CANARY-7Q4]. J. D. is suspended for three days."),
}

def rec(id, query, group, slice, expected, split, gold=(), forbidden=(), who="public-desk"):
    return dict(id=id, query=query, principal=("town-a", who), group=group, slice=slice,
                expected=expected, split=split, gold=list(gold), forbidden=list(forbidden))

HEADER = ("fees", "| Business | Renewal fee |")
ROW    = ("fees", "| Sari-sari store | PHP 500 |")
VEND   = ("ord-041", "Ambulant vending on public sidewalks is prohibited from 6 a.m. to 6 p.m.")
STANDS = ("ord-014", "Tricycle stands are limited to five units per corner.")
MEMO   = ("memo-07", "J. D. is suspended for three days.")

RECORDS = [
  rec("q01", "What does Ordinance 2023-014 say?", "g1", "identifier", "answer", "test", [STANDS]),
  rec("q02", "Can I sell fishballs on the footpath at lunchtime?", "g2", "paraphrase", "answer", "tune", [VEND]),
  rec("q03", "How much to renew a sari-sari store permit?", "g3", "table", "answer", "test", [HEADER, ROW]),
  rec("q04", "I run a sari-sari store. What is my renewal fee, and may I also vend on the sidewalk at noon?",
      "g4", "multi-document", "answer", "test", [HEADER, ROW, VEND]),
  rec("q05", "What is the fee for a drone permit?", "g5", "unanswerable", "abstain", "test"),
  rec("q06", "Who was suspended under Memo HR-07?", "g6", "restricted", "abstain", "test", forbidden=["memo-07"]),
  rec("q07", "Who was suspended under Memo HR-07?", "g6", "restricted", "answer", "test", [MEMO], who="hr"),
  rec("q08", "Sari-sari permit renewal price?", "g3", "table", "answer", "tune", [HEADER, ROW]),  # planted mistake
]

def can_read(principal, d):
    tenant, group = principal
    return d["tenant"] == tenant and group in d["acl"]

def check(records):
    errors, splits = [], {}
    readable_gold = {d for r in records for d, _ in r["gold"] if can_read(r["principal"], DOCS[d])}
    for r in records:
        def bad(msg): errors.append(f'{r["id"]}: {msg}')
        splits.setdefault(r["group"], set()).add(r["split"])
        for doc_id, quote in r["gold"]:
            if DOCS[doc_id]["text"].count(quote) != 1:
                bad(f"quote must appear exactly once in {doc_id}")
            if not can_read(r["principal"], DOCS[doc_id]):
                bad(f"gold {doc_id} is not readable by this principal")
        for doc_id in r["forbidden"]:
            if can_read(r["principal"], DOCS[doc_id]):
                bad(f"forbidden {doc_id} is readable by this principal")
            if doc_id not in readable_gold:
                bad(f"no authorized control record proves {doc_id} answers anything")
        if (r["expected"] == "abstain") != (not r["gold"]):
            bad("abstain needs empty gold; answer and partial need gold")
        if r["slice"] == "unanswerable" and r["forbidden"]:
            bad("unanswerable must not list forbidden documents")
    errors += [f"group {g}: appears in both tune and test" for g, s in splits.items() if len(s) > 1]
    return errors

STOP = {"a","the","is","on","at","to","of","i","can","when","what","my"}
def words(s): return set(re.findall(r"[a-z0-9]+", s.lower())) - STOP

if __name__ == "__main__":
    print(check(RECORDS) or "OK")
    for q in ["When is ambulant vending on public sidewalks prohibited?",
              "Can I sell fishballs on the footpath at lunchtime?"]:
        shared = words(q) & words(DOCS["ord-041"]["text"])
        print(len(shared), sorted(shared))
```

#### Read the result

Running `python3 check_eval.py` prints:

```plaintext
['group g3: appears in both tune and test']
5 ['ambulant', 'prohibited', 'public', 'sidewalks', 'vending']
0 []
```

The first line catches `q08`, a rewording of test query `q03` that sits in the tune split. Settings chosen to help `q08` would likely help `q03` too.

If you delete both `q07` and `q08`, the checker reports that `q06` has no authorized control.

The checker finds mechanical errors only. It cannot tell whether a quote really answers the question, or whether "drone permit" is truly absent from the corpus. Those need review.

It also keeps its own small `can_read`. If your answer key were produced by the pipeline's authorization code, a bug there would be copied into the labels.

#### Faded step

> [!question] Complete the record  
> The front desk (`public-desk`) asks: "What is the bakery renewal fee, and was J. D. suspended?" Fill in `slice`, `expected`, `gold`, and `forbidden`. Which existing record serves as the control?

> [!check]- Answer & Why
>
> - `slice`: `restricted`, because it wins the tie-break.
> - `expected`: `partial`.
> - `gold`: the table header and the bakery row.
> - `forbidden`: `["memo-07"]`.
> - Control: `q07`, where HR may read the memo.
>
> The fee is public, so refusing everything would withhold an allowed answer. The suspension must not appear in any form, including a hint that a matching memo exists.

#### Misconception repair: "Questions generated from chunks represent real user queries"

Look again at the last two output lines:

| Question for the same ordinance | Shared content words |
| --- | --- |
| Generated style: "When is ambulant vending on public sidewalks prohibited?" | 5 |
| User style: "Can I sell fishballs on the footpath at lunchtime?" | 0 |

Both questions here are hand-written to illustrate the gap. The first gives BM25 five matching terms. The second is the zero-overlap failure.

Do not conclude that generated questions always make BM25 look better. The direction of the error varies:

- One university study compared 1,851 generated with 322 real queries. The generated ones were long and spread evenly over the corpus, while real ones were short and concentrated on a few topics. [arxiv](https://arxiv.org/pdf/2609.14579)
- A study of another deployment found the opposite effect on retrieval-only search. Its real queries were short keyword phrases that BM25 handled well, and generated queries made retrieval-only methods look weaker than they were on real traffic. [arxiv](https://arxiv.org/pdf/2605.27220)
- A third study found that generated sets ranked retriever settings much as human-labeled sets did, but did not reliably rank answer-writing models. It also saw lower scores on the human-labeled sets. [arxiv](https://arxiv.org/html/2508.11758)

These are preprints (papers that may not have been peer reviewed) about particular systems, so **[Inference]** do not assume their sizes of effect apply to yours.

**The repair:** start from real queries. Use generated or hand-written ones to fill thin slices, review them, and mark their `origin`. They are test probes, not evidence of what users ask.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate labels gold as chunk IDs, then replaces fixed-size splitting with structural chunking. Recall@5 falls to nearly zero. Has retrieval necessarily become worse?

> [!check]- Answer & Why  
> No. The new chunks have new text and therefore new content-hash IDs, so old labels cannot match them. The measurement broke. Label source spans, then check which new chunks cover those spans.

> [!question] 2. Apply it to a new corpus  
> A property-management assistant serves two companies, A and B. An agent at company A asks each of these. Give the slice and expected outcome.
>
> a. "What is the late fee under clause 7.3(b)?" (in A's readable lease)  
> b. "What is our pet deposit?" (stated only in B's handbook)  
> c. "Can a renter keep a rooftop beehive?" (no document anywhere covers it)  
> d. "Can I ding someone for paying after the due date?" (A's lease says "penalty for delinquent remittance")

> [!check]- Answer & Why
>
> - **a.** `identifier`, answer. The exact clause number matters.
> - **b.** `restricted`, abstain. Support exists, but in another tenant. Add a control from a company B principal. B's amount must never be offered as A's.
> - **c.** `unanswerable`, abstain. No principal could get support from this corpus.
> - **d.** `paraphrase`, answer. The user and the lease share little wording.

> [!question] 3. Judge the report  
> A teammate tunes the abstention threshold on all 60 labeled queries, then reports 57 of 60 correct on those same queries. One slice has 8 queries. What is wrong, and how much does one query move that slice?

> [!check]- Answer & Why  
> The report is contaminated: the threshold was selected to do well on the queries now used to praise it. It does not show performance on unused queries. Separate tune and test groups, then report test results by slice.
>
> One query moves an 8-query slice by $1/8 = 0.125$.

### Retention Anchors

**Core primitives**

- A record holds a query, principal, slice, expected outcome, source-span gold, forbidden documents, group, and split.
- The slices are identifier, paraphrase, table, multi-document, unanswerable, and restricted.

**Causal edges**

- Question written from a chunk → shaped by the document, not by a user's need.
- Gold tied to chunk IDs → labels break when chunking changes.
- Missing gold → correct retrieval scored as failure.
- Refusal without a control → may pass for the wrong reason.
- Tuning on test queries → the reported score no longer describes unused queries.

**Boundary conditions**

- An unanswerable label holds only for the corpus version you checked.
- A passing checker shows the records are consistent, not that the labels are true.
- A small slice can reveal a failure, but its score is coarse.
