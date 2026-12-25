## Mechanical Citation Checks

### Advance Organizer

**Goal.** Write a **validator**, a function that reads the model's answer and lists every rule the answer breaks. It rejects invented chunk IDs, quotes and figures that don't appear in the cited text, and sentences with no citation.

**Prerequisite refresher.** In *The Evidence Prompt as a Contract*, your prompt labelled each chunk with an ID, kept instructions, evidence and question apart, and required a parseable answer with a citation on every claim.

**When this applies.** Use it on every generated answer that is supposed to rest on retrieved chunks. A prompt only *asks* the model to follow the contract. The model still predicts one token after another, so it can write a neat citation that points nowhere.

**"Mechanical"** means plain code compares characters. No model judges anything, so the same input always gives the same result.

Two terms used throughout:

- A **marker** is a bracketed chunk ID in the answer, such as `[c_1a]`. IDs are shortened here; yours are the content hashes from your chunk records.
- The **request context** is the set of chunks actually placed in *this* prompt, after permission filtering, reranking and budget packing.

> [!question] Entry Prediction  
> A teammate's validator does one thing: for each marker, it confirms that the ID exists in the **chunk store** (every chunk in the corpus). Chunk `c_1a` states a $25 fee. Chunk `c_9f` is in the store but was not placed in this prompt, and this user no longer has access to it.
>
> Which of these lines does the validator reject?
>
> 1. `The processing fee is $35. [c_1a]`
> 2. `The Pro plan allows 600 requests per minute. [c_9f]`
> 3. `Support replies within one business day.`

> [!check]- Answer & Why  
> **None of them.**
>
> - Line 1 cites a real ID, and nobody compared the $35 with the chunk's text.
> - Line 2 passes because the store contains `c_9f`. The model was not given that chunk in this request. If your interface then shows its title or link, restricted material reaches the user.
> - Line 3 has no marker, so a loop over markers never looks at it. The least supported line gets the least checking.
>
> Each hole needs its own check.

### Conceptual Why + Worked Example

#### Three checks, in order

| Check | Question | Why it matters |
| --- | --- | --- |
| Uncited-claim detection | Does every sentence carry a marker? | A sentence with no marker gives you nothing to compare against. |
| Cited ID in this request's context | Was each cited chunk shown to the model this time? | An ID from anywhere else is not evidence for this answer. |
| Quote and number matching | Do the quoted words and figures appear in the cited text? | Exact strings are claims that code can test. |

The order matters. Without a marker there is no ID to look up, and without a valid ID there is no text to search.

```mermaid
flowchart TD
    A["One answer line"] --> B{"Ends with a marker and holds one sentence?"}
    B -- no --> R1["Reject: uncited or two_sentences"]
    B -- yes --> C{"Every cited ID in this request's context?"}
    C -- no --> R2["Reject: unknown_id"]
    C -- yes --> D{"Every quote and figure found in the cited text?"}
    D -- no --> R3["Reject: quote_not_found or figure_not_found"]
    D -- yes --> P["Passes mechanical checks, meaning still unchecked"]
    S["Request context: ID and exact text shown"] --> C
    S --> D
```

#### The context is a dictionary you already have

Build `context` at prompt-assembly time: chunk ID → **the exact text you put in the prompt**. Your chunk records carry stable IDs, versions, tenant and ACL. Because permission filtering ran during retrieval, this dictionary holds only chunks the user was allowed to see. Because you save the exact text, a document updated mid-request cannot change what you compare against.

#### The text patterns

A **regular expression** is a small pattern for finding text. In Python's `re` module, `findall` returns all matches, `sub` replaces them, and `search` looks for one.

| Pattern | Plain meaning |
| --- | --- |
| `\[([^\[\]]*)\]` | A `[`, any non-bracket characters, then `]`. Keeps the inside. |
| `"([^"]*)"` | Text between two double quotes. |
| `[A-Za-z0-9]+(?:[-.][A-Za-z0-9]+)*` | A run of letters or digits, possibly joined by `-` or `.`, so `ERR-4012` stays whole. |
| `(?<=\d),(?=\d{3})` | A comma with a digit before it and three digits after it. |
| `[.!?]\s+[A-Z]` | End punctuation, space, capital letter: a second sentence starting. |

A **figure** here means any such token that contains a digit.

#### Worked example

The answer format is one sentence per line, with markers at the end.

```python
import re

MARKER = re.compile(r"\[([^\[\]]*)\]")   # ANY bracketed ID, so oddly shaped fakes are caught too
QUOTED = re.compile(r'"([^"]*)"')
TOKEN  = re.compile(r"[A-Za-z0-9]+(?:[-.][A-Za-z0-9]+)*")

def normalize(text):
    # Remove harmless differences only. Apply the SAME rules to claim and source.
    text = text.replace("\u201c", '"').replace("\u201d", '"')  # curly quotes
    text = re.sub(r"(?<=\d),(?=\d{3})", "", text)              # 1,000 -> 1000
    return " ".join(text.split()).casefold()                   # spacing, letter case

def figures(text):
    # Whole tokens, so "40" can never match inside "400".
    return {t for t in TOKEN.findall(normalize(text))
            if any(ch.isdigit() for ch in t)}

def check_line(line, context):
    ids = MARKER.findall(line)
    # Step 1: a marker must exist AND close the line, so no text trails uncited.
    if not ids or not line.rstrip(" .").endswith("]"):
        return [("uncited", line)]
    # Step 1b: otherwise one marker could cover a second, unrelated sentence.
    if re.search(r"[.!?]\s+[A-Z]", QUOTED.sub("", MARKER.sub("", line))):
        return [("two_sentences", line)]
    # Step 2: look only in this request's context, never in the chunk store.
    unknown = [i for i in ids if i not in context]
    if unknown:
        return [("unknown_id", i) for i in unknown]  # no text to compare, so stop

    # Step 3: remove markers first, or digits inside IDs would count as figures.
    body = normalize(MARKER.sub("", line))
    sources = [normalize(context[i]) for i in ids]
    problems = []
    for quote in QUOTED.findall(body):
        # Each source separately: a quote must not be stitched across two chunks.
        if not any(quote in s for s in sources):
            problems.append(("quote_not_found", quote))
    known = set()
    for s in sources:
        known |= figures(s)                     # add this chunk's figures
    for f in sorted(figures(body) - known):     # in the claim, not in any source
        problems.append(("figure_not_found", f))
    return problems

def validate(answer, context):
    report = []
    for number, line in enumerate(answer.splitlines(), start=1):
        if line.strip():
            for reason, detail in check_line(line.strip(), context):
                report.append((number, reason, detail))
    return report
```

Now run it:

```python
context = {
    "c_1a": "Refund policy > Annual plans\n"
            "Customers may request a refund within 30 days of purchase. "
            "A processing fee of $25 applies.",
    "c_2b": "API > Rate limits\n"
            "Plan | Requests per minute | Burst size\n"
            "Starter | 60 | 100\n"
            "Pro | 600 | 1000",
}

answer = """\
The policy allows a refund "within 30 days of purchase". [c_1a]
You receive a "full refund" with no conditions. [c_1a]
The processing fee is $35. [c_1a]
The Pro plan allows 600 requests per minute. [c_9f]
The Starter plan allows 100 requests per minute. [c_2b]
Support replies within one business day.
"""

for row in validate(answer, context):
    print(row)
```

```text
(2, 'quote_not_found', 'full refund')
(3, 'figure_not_found', '35')
(4, 'unknown_id', 'c_9f')
(6, 'uncited', 'Support replies within one business day.')
```

#### Look hard at line 5

Line 5 **passed, and it is false**. The Starter plan allows 60 requests per minute; 100 is its burst size. The ID is real, the chunk was shown, and "100" is in it.

**A citation to a real chunk does not prove the claim.** It proves that the model pointed at text you supplied. Matching a figure proves those digits occur somewhere in that text, not that they mean what the sentence says. Checking meaning is the next unit's job.

#### Retrieval failure or generation failure?

A rejection tells you the output broke a rule. To find the cause, open the per-stage trace and ask whether the **gold evidence** (the source span that really answers the question) reached the context.

| Validator | Gold evidence in context? | Diagnosis |
| --- | --- | --- |
| Rejects | Yes | Generation failure: the right text was there and the output mishandled it. |
| Rejects | No | Trace retrieval first (chunking, recall, ranking, cutoff). Generation also filled the gap. |
| Passes | Yes | Mechanically clean. The meaning may still be wrong, as in line 5. |
| Passes | No | A retrieval failure that these checks did not see. |

### Faded Example

> [!question] Fill three blanks, then predict the report  
> These are the core lines of `check_line`:
>
> 
>
```python
unknown = [i for i in ids if ________]              # blank 1
...
if not ________(quote in s for s in sources):       # blank 2
...
for f in sorted(________):                          # blank 3
```
>
> Then predict what `validate` returns for this input:
>
> 
>
```python
context = {
    "c_4e": "Leave > Parental\nEmployees receive 16 weeks of paid parental "
            "leave. Notice of 8 weeks is required.",
    "c_5b": "Expenses > Travel\nMeals are reimbursed up to $1,500 per trip.",
}
answer = """\
Meals are reimbursed up to $1500 per trip. [c_5b]
Employees receive 8 weeks of "paid parental leave". [c_4e]
Employees receive 16 weeks of leave. [c_4e][c_zz]
Notice of 6 weeks is required. [c_4e]
"""
```

> [!check]- Answer & Why  
> **Blanks**
>
> 1. `i not in context`. Membership in *this request's* dictionary is the whole test.
> 2. `any`. One cited chunk containing the quote is enough. `all` would wrongly demand it in every cited chunk.
> 3. `figures(body) - known`. You want figures the claim has and the sources lack. The reverse would flag every source figure the answer didn't mention.
>
> **Report**
>
> 
>
```text
(3, 'unknown_id', 'c_zz')
(4, 'figure_not_found', '6')
```
>
> - Line 1 passes because normalization turns `1,500` and `1500` into the same token.
> - Line 2 passes, **yet it is wrong**. The quote is exact and "8" exists, but 8 is the notice period and the leave is 16 weeks.
> - Line 3 is rejected even though one of its IDs is valid. One invented ID breaks the contract.

### Boundary Conditions & Failure Modes

#### Wrong sentences that pass

| Situation | Why it slips through |
| --- | --- |
| Right figure, wrong column, row or unit ("30 hours" for "30 days") | Only the digits are compared. |
| "Refunds are **not** available within 30 days" | No check reads "not". |
| Quoting only "be restored" from "cannot be restored" | The fragment really is in the source. |
| Numbers written as words ("thirty", "one") | With no digit, there is no figure to check. |
| Claim figure "4" and a heading that says "Section 4" | Any occurrence counts. |
| Several cited chunks | Figures are pooled, so a number from one can be attached to the subject of another. |
| A table chunk that lost its header row in fixed-size splitting | The digits still match, although their meaning was lost at chunking time. |

#### Right sentences that get rejected

| Situation | Why |
| --- | --- |
| A computed figure ("$5 left after the fee" from $30 and $25) | "5" appears in no source. |
| Format variants: "4.50" and "4.5", or "30 days" and "30-day" | The tokens differ. |
| Abbreviations before a capital ("approx. A4 size") | It looks like a second sentence. |
| `[c_1a, c_2b]` or `[sic]` | Each bracket is read as one ID, which is unknown. |

When you loosen a rule to fix a rejected sentence, add a test showing what must still fail. A looser rule can start accepting wrong sentences, and nothing will announce it.

#### A leak to avoid

For an unknown ID, record only the ID the model wrote. Do not look it up in the chunk store to produce a friendlier error with a title. That reopens the path you closed in step 2. A good test is to put another tenant's canary chunk ID into a fake answer and assert that the result is `unknown_id`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: write it yourself  
> Your pipeline now returns records instead of marked-up lines. Without scrolling back, write `validate_records(records, context)` returning `(index, reason, detail)` tuples. You may reuse `normalize`, `figures` and `QUOTED`. Then give its output here:
>
> 
>
```python
context = {
    "c_a1": "Backups > Retention\nBackups are kept for 14 days. "
            "Deleted backups cannot be restored.",
    "c_b2": "Backups > Schedule\nA snapshot runs every 6 hours.",
}
records = [
    {"text": "Backups are kept for 14 days.",       "cites": ["c_a1"]},
    {"text": "Snapshots run every 14 days.",        "cites": ["c_b2"]},
    {"text": 'Deleted backups "can be restored".',  "cites": ["c_a1"]},
    {"text": "Restores take under an hour.",        "cites": []},
    {"text": "Snapshots run every 6 hours.",        "cites": ["c_b2", "c_q9"]},
]
```

> [!check]- Answer & Why
>
> 
>
```python
def validate_records(records, context):
    report = []
    for n, record in enumerate(records):
        text, cites = record["text"], record["cites"]
        if not cites:
            report.append((n, "uncited", text))
            continue
        if re.search(r"[.!?]\s+[A-Z]", QUOTED.sub("", text)):
            report.append((n, "two_sentences", text))
            continue
        unknown = [i for i in cites if i not in context]
        if unknown:
            report += [(n, "unknown_id", i) for i in unknown]
            continue
        body = normalize(text)
        sources = [normalize(context[i]) for i in cites]
        for quote in QUOTED.findall(body):
            if not any(quote in s for s in sources):
                report.append((n, "quote_not_found", quote))
        known = set()
        for s in sources:
            known |= figures(s)
        report += [(n, "figure_not_found", f)
                   for f in sorted(figures(body) - known)]
    return report
```
>
> 
>
```text
(1, 'figure_not_found', '14')
(2, 'quote_not_found', 'can be restored')
(3, 'uncited', 'Restores take under an hour.')
(4, 'unknown_id', 'c_q9')
```
>
> - Record 1: "14" exists in the context, but not in the **cited** chunk. Searching the whole context would hide the mistake.
> - Record 2: the source says "cannot be", so the quoted words are not there.
> - Record 3: an empty list is the record form of a missing marker.
> - A structured format still needs the two-sentence test, because one `cites` list could cover two sentences.

> [!question] Transfer: a look-alike error code  
> A user asks how to fix `ERR-4012`. Dense-only retrieval places one chunk in context: `c_e1`, "ERR-4021: Restart the sync agent." The model answers `To fix ERR-4012, restart the sync agent. [c_e1]`
>
> 1. What does the validator report?
> 2. Is this a retrieval or a generation failure, and what would you change?
> 3. What if the model had written `To fix this error, restart the sync agent. [c_e1]`?

> [!check]- Answer & Why
>
> 1. `figure_not_found: err-4012`. Keeping the identifier as one token makes the mismatch visible.
> 2. Retrieval failed first: assuming the corpus documents `ERR-4012`, its chunk never reached the context. Generation also failed by applying a neighbor's fix to the user's code. Dense retrieval blurs look-alike identifiers, so it does not replace lexical search. Add BM25 with identifier-preserving tokenization, fuse the two ranked lists, then use the trace to confirm the right chunk survives reranking and the cutoff.
> 3. **It passes.** The sentence has no digit and no quote, although the advice is for a different error. The validator has nothing to compare, so this is the "passes, gold evidence missing" row of the diagnosis table.

> [!question] Transfer: a tempting change  
> In multi-turn chats the model often re-cites chunks from earlier turns, and these get rejected. A teammate proposes `if i not in chunk_store`. What breaks?

> [!check]- Answer & Why  
> The check would accept any ID in the corpus, including other tenants' chunks and chunks this user has since lost access to. It would also accept citations to text the model was not given in this request. If an earlier chunk is still needed, retrieve it again, re-authorize it and place it in **this** request's context. Then the unchanged check accepts it for the right reason.

### Retention Anchors

**Decision triggers**

- The answer claims to rest on retrieved text → run the validator on that answer.
- You see `unknown_id` → compare against the request context. Never widen the lookup.
- You see any rejection → check the trace for the gold evidence before blaming the model.

**Invariants**

- Every sentence has a marker.
- Every cited ID is a key in this request's context.
- Every quote and figure appears in a chunk that the sentence cites.
- The text you compare against is the exact text the model saw.

**Error traps**

- "The ID exists, so it's fine." Existing in the corpus is not the same as being shown.
- "The citation is real, so the claim is true." A burst size can pose as a rate limit.
- Looping over markers only, which skips the uncited sentences.
- Matching figures as substrings, so "40" matches "400".
- Reading "passed" as "correct". It means only that no mechanical rule was broken.
