## Context Assembly Under a Token Budget

### Advance Organizer

**Goal.** Turn a reranked list of chunks into the text the model will read. That text must be free of repeats, within a token budget and labeled, with a record of what was left out and why.

**What you bring.**

- **Breadcrumbs and parents:** a heading path tells the reader where a chunk came from, and a small *child* chunk can be matched while its larger *parent* section is read.
- **Retrieve-then-rerank:** a fast first stage picks candidates and a cross-encoder reorders them, but it cannot recover anything the first stage missed.

**When this applies.** Use it after reranking and before generation. Your first end-to-end baseline simply joined the top-k chunks into a prompt. This procedure replaces that step.

**Input assumption.** Every candidate has already passed the tenant and access-control list (ACL) check upstream.

> [!question] Entry Prediction  
> A user asks: *"On the Pro plan, how many requests per minute can one API key send, and can it burst higher?"* (To **burst** is to exceed the usual rate for a short time.)
>
> The reranker returns the candidates below. **Cost** is the number of tokens the chunk uses, including its heading line. The budget for evidence is **170 tokens**.
>
| ID | Score | Cost | Source | Text |
| --- | --- | --- | --- | --- |
| c1 | 0.96 | 40 | limits guide | On the Pro plan each API key may send up to 600 requests per minute before the service returns error 429 to the caller. |
| c2 | 0.95 | 42 | help center | *Reminder:* followed by the same sentence as c1 |
| c3 | 0.88 | 40 | sales FAQ | Same sentence as c1, but with **300** instead of 600 |
| c4 | 0.81 | 65 | limits guide | A Pro key may reach 900 requests in a single minute if its ten-minute average stays at or under 600. A Free key has no burst allowance. |
| c5 | 0.77 | 65 | limits guide | A second child of c4's parent, so it expands to the same text |
| c6 | 0.64 | 35 | support guide | To ask for a higher rate limit, open a support ticket and state your expected peak traffic. |
| c7 | 0.52 | 20 | limits guide | Rate limit counters reset at the start of each minute. |
| c8 | 0.07 | 22 | pricing page | The Pro plan includes priority email support. |
>
> A naive assembler adds chunks in rank order and stops at the first one that does not fit. Which part of the user's question can the model **not** answer from that context?

> [!check]- Answer & Why  
> It cannot answer the **burst** part. c1, c2 and c3 use $40 + 42 + 40 = 122$ tokens. c4 needs 65, which would make 187, so the loop stops.
>
> c2 spent 42 tokens repeating c1, and those tokens would have helped make room for c4. Another 48 tokens are left unused.
>
> Cutting the joined string at exactly 170 tokens is no better. It can keep "900 requests" and cut off the condition about the ten-minute average.

### Conceptual Why + Worked Example

#### The idea: the context is a limited shelf

A **context** is the evidence text placed in the prompt. Space in it is limited, and each block competes with the others.

It is tempting to think that **adding more chunks can only help**. It can hurt in three ways:

- **Repeats** use space without adding facts, and may make one claim look better supported than it is. `[Inference]`
- **Off-topic text** can distract the model. Shi et al. (2023) found that irrelevant sentences added to math problems lowered accuracy.
- **Position** can matter. Liu et al. ("Lost in the Middle") found that the models they tested used information at the start or end of a long input better than information in the middle.

These results depend on the model and task, so measure the effect on your own queries.

#### The procedure

```mermaid
flowchart TD
    A["Next candidate, best score first"] --> B{"Score at or above floor?"}
    B -- no --> X1["Log: below_floor"]
    B -- yes --> C{"Parent already kept?"}
    C -- yes --> X2["Log: merged_parent"]
    C -- no --> D{"Near-duplicate of a kept block?"}
    D -- yes --> X3["Log: near_duplicate"]
    D -- no --> E{"Cost fits remaining budget?"}
    E -- no --> X4["Log: over_budget"]
    E -- yes --> F["Keep it and subtract its cost"]
    F --> G["When all candidates are done: order, label, render"]
```

**Set the budget first.** Subtract everything else that must fit in the model's window $W$: instructions $I$, question $Q$ and room for the answer $A$.

$$
B = W - I - Q - A
$$

For example, $8000 - 300 - 50 - 1000 = 6650$ tokens. Our example uses 170 so that you can follow every decision by hand.

**Apply a score floor.** A **floor** is a minimum reranker score. Free space is no reason to add a weak chunk. Choose the floor using labeled queries, because score scales differ between models.

**Merge shared parents.** Expand each child to its parent before counting cost, then include each parent once.

#### Near-duplicate removal

An exact copy has the same content hash. A **near-duplicate** differs slightly, such as by an added "Reminder:", so its hash differs.

To detect it, cut each text into **shingles**, which are overlapping runs of three words. "The Pro plan allows" gives *(the, pro, plan)* and *(pro, plan, allows)*. Then ask what share of the new chunk's shingles a kept chunk already has:

$$
\text{coverage}(c,k)=\frac{|S_c \cap S_k|}{|S_c|}
$$

Here $S_c$ is the candidate's shingle set and $S_k$ is the kept chunk's. We call it a duplicate at 0.80 or higher, a starting value that you should tune.

High overlap does **not** mean same meaning. So we add a guard: numbers, identifiers containing digits, and negation words must match. Otherwise both chunks survive this check.

| Pair | Coverage | Guarded tokens | Decision |
| --- | --- | --- | --- |
| c2 against c1 | $22/23 = 0.96$ | both 600, 429 | Drop c2 |
| c3 against c1 | $19/22 = 0.86$ | 300 differs from 600 | Keep, flag a conflict |

Without the guard, the conflicting 300 would disappear silently.

#### Budgeted packing

**Packing** means choosing whole blocks greedily, in score order. If one does not fit, log it and **keep going**, since a smaller one may fit. Never cut a block partway.

| Candidate | Decision | Remaining (starts at 170) |
| --- | --- | --- |
| c1 | keep, cost 40 | 130 |
| c2 | near_duplicate of c1 | 130 |
| c3 | keep, cost 40, conflict with c1 | 90 |
| c4 | keep, cost 65 | 25 |
| c5 | merged_parent with c4 | 25 |
| c6 | over_budget, since 35 > 25 | 25 |
| c7 | keep, cost 20 | 5 |
| c8 | below_floor, since 0.07 < 0.30 | 5 |

#### Ordering and ID-labeled evidence blocks

**Order** decides where each kept block sits. Our default puts strong blocks at the two edges: rank 1 first, rank 2 last, and weaker ones toward the middle. So the kept list `c1, c3, c4, c7` becomes `c1, c4, c7, c3`.

An **ID-labeled evidence block** has a short label, its source and clear start and end markers. A separate **label map** links each label to the stored chunk ID and version. An answer can then say "[E2]", and your code can look up exactly which text that was. A label makes checking possible, but does not prove that the answer is supported.

#### The complete code

```python
import re

NEGATIONS = {"no", "not", "never", "without", "cannot"}

def words(text):
    text = text.lower().replace("'", "'").replace("n't", " not")
    # Keeps identifiers such as e-4012 as one word
    return re.findall(r"[a-z0-9]+(?:[-_.][a-z0-9]+)*", text)

def shingles(text, n=3):
    w = words(text)
    return {tuple(w[i:i+n]) for i in range(max(1, len(w) - n + 1))}

def coverage(cand, kept):
    a, b = shingles(cand), shingles(kept)
    return len(a & b) / len(a)          # share of the NEW text already held

def guarded(text):
    return sorted(w for w in words(text)
                  if w in NEGATIONS or any(ch.isdigit() for ch in w))

def assemble(ranked, budget, floor=0.30, dup_at=0.80):
    kept, dropped, conflicts, parents = [], [], [], {}
    remaining = budget
    for c in ranked:                    # already sorted, best first
        pid = c["parent_id"]
        if c["score"] < floor:          # weak text stays out, even if it fits
            dropped.append((c["id"], "below_floor", c["score"]))
            continue
        if pid in parents:              # same parent text is already in
            dropped.append((c["id"], "merged_parent", parents[pid]))
            continue
        twin = None
        for k in kept:                  # compare only with KEPT blocks
            if coverage(c["text"], k["text"]) >= dup_at:
                if guarded(c["text"]) == guarded(k["text"]):
                    twin = k
                    break
                conflicts.append((c["id"], k["id"]))
        if twin:
            dropped.append((c["id"], "near_duplicate", twin["id"]))
            continue
        if c["cost"] > remaining:       # skip it, but keep looking
            dropped.append((c["id"], "over_budget", c["cost"]))
            continue
        kept.append(c)
        remaining -= c["cost"]
        if pid:
            parents[pid] = c["id"]
    return kept, dropped, conflicts

def order_for_reading(kept):
    return kept[0::2] + kept[1::2][::-1]   # ranks 1,3,5... then ...6,4,2

def render(kept):
    blocks, label_map = [], {}
    for n, c in enumerate(order_for_reading(kept), start=1):
        label = f"E{n}"
        label_map[label] = {"chunk_id": c["id"], "version": c["version"]}
        blocks.append(f"[{label}] {c['path']} (source: {c['doc']} v{c['version']})\n"
                      f"{c['text']}\n[/{label}]")
    return "\n\n".join(blocks), label_map

# Worked example data
def chunk(cid, score, cost, doc, version, path, text, parent_id=None):
    return dict(id=cid, score=score, cost=cost, doc=doc, version=version,
                path=path, text=text, parent_id=parent_id)

RATE = ("On the Pro plan each API key may send up to 600 requests per minute "
        "before the service returns error 429 to the caller.")
BURST = ("A Pro key may reach 900 requests in a single minute if its ten-minute "
         "average stays at or under 600. A Free key has no burst allowance.")

ranked = [
    chunk("c1", .96, 40, "limits-guide", 7, "Limits > Rate", RATE),
    chunk("c2", .95, 42, "help-center", 2, "Help > API", "Reminder: " + RATE),
    chunk("c3", .88, 40, "sales-faq", 3, "Sales > Pro", RATE.replace("600", "300")),
    chunk("c4", .81, 65, "limits-guide", 7, "Limits > Burst", BURST, "p-burst"),
    chunk("c5", .77, 65, "limits-guide", 7, "Limits > Burst", BURST, "p-burst"),
    chunk("c6", .64, 35, "support-guide", 4, "Support > Limits",
          "To ask for a higher rate limit, open a support ticket and state "
          "your expected peak traffic."),
    chunk("c7", .52, 20, "limits-guide", 7, "Limits > Reset",
          "Rate limit counters reset at the start of each minute."),
    chunk("c8", .07, 22, "pricing", 9, "Pricing > Support",
          "The Pro plan includes priority email support."),
]

kept, dropped, conflicts = assemble(ranked, budget=170)
context, label_map = render(kept)

assert [c["id"] for c in kept] == ["c1", "c3", "c4", "c7"]
assert len(kept) + len(dropped) == len(ranked)   # nothing vanishes
assert sum(c["cost"] for c in kept) == 165
assert conflicts == [("c3", "c1")]
print(context, label_map, dropped, sep="\n\n")
```

In your own pipeline, compute `cost` by running the model's tokenizer on the **whole rendered block**, with a placeholder label such as `E99`. Then count the final context once more, including separators.

The model now sees both 600 and 300, each with its source. Tell it to report disagreements between blocks, and get the wrong source document fixed.

#### Use the log to locate a failure

For a wrong answer, follow the **gold evidence span** (the source text that answers the question) through the trace. Check these in order:

| What the trace shows | Where it failed |
| --- | --- |
| No chunk holds the evidence intact | Chunking |
| An intact chunk exists but is not a candidate | First-stage recall |
| It is a candidate but scored too low to get in | Ranking, or the floor setting |
| It scored well but assembly dropped its text | Assembly |
| It is intact in the context, yet the answer is wrong | Generation |

If a chunk was dropped as a duplicate, check whether its twin carries the same evidence before blaming assembly.

### Faded Example

A user asks: *"How do I clear error E-4012?"* The budget is **130**, the floor is **0.30** and the duplicate threshold is **0.80**.

| ID | Score | Cost | Text or description | Coverage against r1 |
| --- | --- | --- | --- | --- |
| r1 | 0.93 | 45 | If error E-4012 appears, wipe the door sensor lens with a dry cloth, close the door, and press the Reset button while the unit is powered. | (first) |
| r2 | 0.91 | 47 | "Tip:" followed by the r1 sentence | $24/25 = 0.96$ |
| r3 | 0.84 | 46 | The r1 sentence, ending "while the unit is **not** powered" | $23/25 = 0.92$ |
| r4 | 0.70 | 80 | Full service procedure for the door sensor | low |
| r5 | 0.55 | 30 | Error E-4012 is stored in the event log with a timestamp. | low |
| r6 | 0.10 | 20 | Cleaning the outer casing | low |

> [!question] Fill the missing steps
>
> 1. Decide what happens to r2 and r3, and give the reason.
> 2. Trace the remaining budget through r6, and write the drop log.
> 3. Give the reading order and the labels E1, E2 and so on.

> [!check]- Answer & Why  
> **1.** Drop r2 as a near-duplicate of r1. Coverage passes and the guarded tokens match. Keep r3 and flag a conflict: coverage passes, but "not" differs. It reverses a physical instruction, so it must not vanish.
>
> **2.**
>
| ID | Decision | Remaining |
| --- | --- | --- |
| r1 | keep | 85 |
| r2 | near_duplicate of r1 | 85 |
| r3 | keep, conflict with r1 | 39 |
| r4 | over_budget (80 > 39) | 39 |
| r5 | keep | 9 |
| r6 | below_floor | 9 |
>
> The drop log holds r2, r4 and r6 with those reasons.
>
> **3.** The kept list `r1, r3, r5` is read as `r1, r5, r3`, so E1 = r1, E2 = r5 and E3 = r3. If users need the full service procedure, the log shows that the budget excluded r4.

### Boundary Conditions & Failure Modes

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| The best block is larger than the budget | It is skipped and weaker text fills the space | Alert on this; use the child chunk, or split at structural boundaries and repeat table headers |
| Numbers written as words, or "enabled" against "disabled" | The guard misses the difference and may drop evidence | Test with minimal pairs; when unsure, keep both |
| Paraphrased duplicates | Shingles see different words, so both stay | Accept the token cost, or test a stronger method against the same minimal pairs |
| A short chunk is kept before a longer one containing it | Coverage of the longer one is low, so both stay | For the same document version, compare source offsets |
| An older version of a document outranks the newer one | Stale text may be kept | Fix the index snapshot; for one document, prefer the current version |
| Every score is below the floor | The context is empty | Report that no evidence was found; do not let the model answer closed-book |
| Chunk text itself contains `[E1]` | Block boundaries become ambiguous | Escape label-like text before rendering |

**Assembly is not the permission gate.** Removing forbidden chunks here would still be post-filtering after top-k. Allowed results may already have been crowded out, and restricted text has already reached a later stage.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Use budget **100**, floor **0.25** and threshold **0.80**.
>
| ID | Score | Cost | Information |
| --- | --- | --- | --- |
| x1 | 0.90 | 55 | "Refunds are issued within 14 days of the return arriving at our warehouse." |
| x2 | 0.85 | 60 | Instructions for packing a return |
| x3 | 0.80 | 40 | Coverage against x2 is 0.95 with matching guarded tokens; coverage against x1 is near 0 |
| x4 | 0.50 | 30 | The x1 sentence with **30** days instead of 14 |
| x5 | 0.20 | 5 | Store opening hours |
>
> Give the kept blocks, the drop log, the labels and x4's coverage against x1. Then name one risk in the result.

> [!check]- Answer & Why
>
| ID | Decision | Remaining |
| --- | --- | --- |
| x1 | keep | 45 |
| x2 | over_budget (60 > 45) | 45 |
| x3 | keep | 5 |
| x4 | over_budget (30 > 5) | 5 |
| x5 | below_floor | 5 |
>
> E1 = x1 and E2 = x3.
>
> - **x3 stays** because duplicates are checked only against *kept* blocks. Its twin x2 never entered.
> - **x5 stays out** although it fits, because it is below the floor.
> - **x4's coverage** is $8/11 = 0.73$. The sentence has 11 shingles, and changing one word alters three of them.
> - **The risk:** the context states 14 days while another source says 30. Coverage is below 0.80, so the code raises **no conflict flag**. The log shows that x4 was dropped for budget, but not that it disagrees. Duplicate detection is not a general contradiction detector.

> [!question] Transfer 1: a code repository  
> Two functions are identical except that one checks `count < limit` and the other `count <= limit`. What will this assembler do, and how would you change it?

> [!check]- Answer & Why  
> It drops the lower-ranked function. `words` discards `<` and `<=`, so the shingle sets match completely, and the guarded tokens match too.
>
> For blocks typed as **code**, remove only exact copies using the content hash. The word-based test was built for prose, where punctuation carries less of the meaning.

> [!question] Transfer 2: a bigger budget  
> Raising the budget puts gold evidence in context for 0.92 of queries instead of 0.80. Correct answers **fall** from 0.74 to 0.68. Assume an answer is correct only when the evidence is present. What got worse, and what would you test?

> [!check]- Answer & Why  
> Success *when evidence was present* fell from $0.74/0.80 \approx 0.93$ to $0.68/0.92 \approx 0.74$. More evidence reached the model, but it used the context less successfully.
>
> Distracting blocks or less favorable positions are likely explanations, not proven ones. Run the same queries at several budgets with everything else fixed. Separately, hold the blocks fixed and change only their order. Read the cases that switched from correct to wrong.

### Retention Anchors

**Decision triggers**

- The same fact appears twice → check for a near-duplicate.
- High overlap but different numbers or negations → keep both and flag it.
- A block does not fit → log it and try the next one.
- Space remains but scores are weak → leave it empty.

**Invariants**

- Every candidate is either kept or logged with a reason.
- The rendered context stays within budget.
- Every label maps to one stored chunk ID and version.
- Only permitted candidates enter assembly.

**Common traps**

- Cutting the joined string at the token limit.
- Treating similar wording as the same meaning.
- Forgetting the token cost of headings and labels.
- Treating a label as proof that a claim is supported.
- Blaming retrieval before checking what assembly dropped.

**The one-line model:** keep what adds evidence, fit it whole, label it and record the rest.
