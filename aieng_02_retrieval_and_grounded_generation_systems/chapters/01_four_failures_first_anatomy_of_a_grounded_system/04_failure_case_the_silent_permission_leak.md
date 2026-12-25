## Failure Case: The Silent Permission Leak

### Advance Organizer

You are building a system that finds documents and lets a language model answer from them. In *The Table Cut in Half*, the stored text was damaged, so the answer was wrong with no error. In this failure the text is intact and the permission rule is correct, but **two steps run in the wrong order**.

Three ideas you need from earlier units:

- **Dictionaries, JSON records, and top-k:** each document is a record you can look up by ID, and top-k means sort by score and keep the first $k$.
- **Services, copies, and staleness:** an index or cache is a copy of the real data, and it can lag behind the original.
- **The table cut in half:** a system can run cleanly and still hand the model bad evidence.

Four new terms:

| Term | Plain meaning |
| --- | --- |
| **Tenant** | One customer of a shared system, whose data is walled off from every other customer's |
| **Access-control list (ACL)** | A list attached to a document that says which people or groups may read it |
| **Post-filtering after top-k** | Take the best $k$ results from everything, *then* delete the ones the asker may not read |
| **Restricted text reaching a later stage** | Text the asker may not read gets past the search into a log, cache, model, or other later step |

A **log** is a record that a program writes about what it did, usually so that someone can debug it later.

### Entry Prediction

One system serves two companies, Acme and Birch. Dana is an ordinary Acme staff member. She asks: *"How much notice do I give to end my contract?"* The system takes the top 3 documents from everything, removes those Dana may not read, and sends the rest to the model.

> [!question] Commit to an answer  
> Dana has at least 3 documents she is allowed to read. (a) How many results will the model receive? (b) If the removed documents never appear in Dana's answer, has anything leaked?

> [!check]- Answer & Why  
> (a) **Anywhere from 0 to 3.** The top 3 are chosen before anyone asks what Dana may read, so other people's documents can take those places. Her having 3 readable documents does not help if they rank lower.
>
> (b) **It may have.** The answer is only one place text can go. Any step between the search and the filter has already handled the restricted text.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one request

The scores below are made up to keep the example small. A higher score means the search judged the document closer to Dana's question.

| Rank | ID | Tenant | ACL | Score | Text | May Dana read it? |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | D7 | birch | staff | 0.91 | Birch contracts: employees give 90 days' notice | No, wrong tenant |
| 2 | D3 | acme | legal | 0.88 | DRAFT: Acme will end the Orion contract on 1 March | No, she is not in `legal` |
| 3 | D2 | acme | staff | 0.81 | Office lease: Acme gives the landlord 60 days' notice | Yes |
| 4 | D1 | acme | staff | 0.79 | Staff handbook: employees give 30 days' notice | Yes |
| 5 | D5 | acme | staff, legal | 0.66 | Template: notice must be in writing | Yes |

The document that answers Dana is D1. With $k = 3$, it sits one place below the cut.

#### Worked example: the leaky program

Save this as a file and run it.

```python
DOCS = {
  "D1": {"tenant": "acme",  "acl": ["staff"], "score": 0.79,
         "text": "Staff handbook: employees give 30 days' notice."},
  "D2": {"tenant": "acme",  "acl": ["staff"], "score": 0.81,
         "text": "Office lease: Acme gives the landlord 60 days' notice."},
  "D3": {"tenant": "acme",  "acl": ["legal"], "score": 0.88,
         "text": "DRAFT: Acme will end the Orion contract on 1 March."},
  "D5": {"tenant": "acme",  "acl": ["staff", "legal"], "score": 0.66,
         "text": "Template: notice must be in writing."},
  "D7": {"tenant": "birch", "acl": ["staff"], "score": 0.91,
         "text": "Birch contracts: employees give 90 days' notice."},
}
LOG, CACHE = [], {}

def allowed(user, doc):
    same_tenant = doc["tenant"] == user["tenant"]
    shared_groups = set(doc["acl"]) & set(user["groups"])
    return same_tenant and len(shared_groups) > 0

def top_k(ids, k):
    return sorted(ids, key=lambda i: (-DOCS[i]["score"], i))[:k]

def leaky(user, question, k=3):
    hits = top_k(DOCS, k)                      # step 1: rank EVERYTHING
    texts = [DOCS[i]["text"] for i in hits]
    LOG.append((question, texts))              # step 2: log for debugging
    CACHE[question] = texts                    # step 3: save for next time
    return [DOCS[i]["text"] for i in hits      # step 4: filter, too late
            if allowed(user, DOCS[i])]

dana = {"tenant": "acme", "groups": ["staff"]}
question = "How much notice do I give to end my contract?"
print(leaky(dana, question))
print(LOG)
```

Follow the request step by step:

1. **Rank everything.** The top 3 are D7, D3, D2. The search was never told who is asking, so it cannot prefer documents Dana may read.
2. **Log.** All three texts are written down, including Birch's policy and Acme's legal draft. This happens before any permission check.
3. **Cache.** The same three texts are saved a second time.
4. **Filter.** D7 and D3 are removed. Only D2 remains. Removing items cannot pull D1 up, because D1 was never in the list.
5. **Answer.** The model receives only the office lease. It will likely say "60 days" and point to D2. The answer is supported by a real document and is still wrong for Dana.

No line raised an error. Returning 1 result when 3 were requested is perfectly legal Python.

#### Representational: where the text travelled

```mermaid
sequenceDiagram
    participant U as Dana (acme, staff)
    participant A as App code
    participant S as Search
    participant L as Log and cache
    participant M as Language model
    U->>A: How much notice to end my contract?
    A->>S: Top 3 over ALL documents
    S-->>A: D7 (birch), D3 (legal), D2 (lease)
    A->>L: Write all 3 texts
    Note over L: Restricted text is now stored here
    A->>A: Filter by tenant and ACL
    A->>M: D2 only
    M-->>U: 60 days (from D2)
```

Dana never saw D7 or D3. But both now sit in stores that whoever runs or debugs the system may be able to read. The ACL no longer controls who sees that text.

#### Abstract: the invariant

A user $u$ may read a document $d$ only when both conditions hold:

$$
\text{allowed}(u,d) = (\text{tenant}_d = \text{tenant}_u) \ \text{and} \ (\text{ACL}_d \cap \text{groups}_u \neq \varnothing)
$$

Here $\varnothing$ means the empty set, so the second condition says "they share at least one group."

The two programs use the same two operations in opposite orders:

| Order | Written as | What can go wrong |
| --- | --- | --- |
| Post-filter | filter(top-k(all documents)) | Too few results, and restricted text has already moved on |
| Filter first | top-k(filter(all documents)) | Neither of those two problems |

> **Invariant (a rule that must always hold):** no text or result that the asker may not read ever gets past the permission check.

```mermaid
flowchart LR
    Q["User and question"] --> F{"Permission check"}
    D[("All documents")] --> F
    F -->|allowed| R["Rank and take top k"]
    F -->|restricted| X["Goes no further"]
    R --> C["Cache, log, model"]
```

The repaired program:

```python
def safe(user, question, k=3):
    key = (user["tenant"], tuple(sorted(user["groups"])), question, k)
    if key not in CACHE:
        visible = [i for i in DOCS if allowed(user, DOCS[i])]   # filter first
        CACHE[key] = top_k(visible, k)                          # IDs only
    hits = [i for i in CACHE[key] if allowed(user, DOCS[i])]    # check again
    LOG.append((key, hits))                                     # IDs only
    return [DOCS[i]["text"] for i in hits]

print(safe(dana, question))
```

It returns D2, D1, D5, so the handbook now reaches the model. The lease still ranks above the handbook. That is a **ranking** weakness, which permission filtering does not fix.

#### Faded example: your turn

Omar works at Acme and belongs to both `staff` and `legal`. He asks the same question with $k = 2$.

> [!question] Fill in the blanks
>
> 1. `leaky` ranks everything, so its top 2 are ____.
> 2. After filtering, Omar receives ____.
> 3. The text in the log that Omar may not read is ____.
> 4. Filtering first, the visible documents are ____, so the top 2 are ____.
> 5. Does D1 reach the model? Why?

> [!check]- Answer & Why
>
> 1. **D7, D3.** The first step ignores who is asking.
> 2. **D3 only.** D7 belongs to Birch. Omar asked for 2 and got 1.
> 3. **D7.** D3 is allowed for Omar, so what counts as restricted depends on the asker.
> 4. Visible: **D1, D2, D3, D5.** Top 2: **D3, D2.**
> 5. **No.** Omar is allowed to read D1, but two readable documents score higher. This is a ranking limit, not a permission error.

### First-Principles Mechanism & Misconceptions

#### Why results go missing

Top-k gives out exactly $k$ places. Post-filtering lets documents the asker cannot read compete for those places, then throws the winners away. Nothing refills them.

Suppose a fraction $f$ of all documents is visible to a user, and visibility has no connection to score. Then on average:

$$
\text{survivors} \approx k \times f
$$

With $k = 10$ and a tenant that owns 2% of the documents ($f = 0.02$), the average is $10 \times 0.02 = 0.2$ results. Most such searches return nothing. Real data is not evenly mixed, so a particular query can do better or worse than this.

#### Misconception: "Post-filtering keeps results complete and secure"

> [!question] Predict  
> A teammate proposes a fix: "Fetch the top 100 instead of the top 3, filter, then keep 3. That solves it." Does it solve the missing results? Does it solve the leak?

> [!check]- Answer & Why  
> **Refute:** it solves neither reliably. If a user's readable documents all rank below position 100, they still get nothing. And the search now hands over up to 100 unchecked documents instead of 3, so there is *more* restricted text to end up in a log or cache.
>
> **Repair:** give the permission rule to the search step, so only allowed documents compete for the $k$ places. Then the number returned is the smaller of $k$ and the number of allowed matching candidates, and nothing restricted comes out.

#### Boundary conditions

- **A missing ACL means no access.** If a record has no readable permission information, deny it. A default of "everyone" turns one loading mistake into a leak.
- **Every chunk carries its permissions.** The chunk is the unit of retrieval, so each chunk needs its document's tenant and ACL.
- **A prompt instruction is not a permission check.** Telling the model "do not reveal legal drafts" leaves the draft in its context window. The model predicts text and may repeat it.
- **A second check afterwards is fine.** The `safe` function checks again on the way out. The failure is relying on the late check as the *only* one.
- **Real search engines differ.** Many accept a permission condition as part of the query, but they do not all apply it at the same point. Read the documentation for the one you use and test it with a user who can see very little.

### Contrasting Cases

| Case | What happens | Too few results? | Restricted text moves on? | Cause |
| --- | --- | --- | --- | --- |
| **A. Post-filter** | Dana gets only the lease | Yes | Yes, into log and cache | Filter runs after top-k |
| **B. Shared cache** | Omar's filtered results are cached under the question alone, and Dana asks the same question | No | Yes, straight to Dana | Cache key ignores who is asking |
| **C. Old permission copy** | A document becomes legal-only, but the index still lists it for staff | No | Yes, until the copy updates | Staleness window |
| **Non-example** | Kim may read only 1 document in the whole system, asks for 3, and gets 1 | Fewer than $k$, correctly | No | Nothing is broken |

Case B shows that filtering first is not enough if a later step mixes users together. The non-example shows that a short result list is a clue, not proof. You have to ask how many documents that user *could* have received.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how post-filtering can cause both missing results and a leak with no error message.

> [!check]- Answer & Why  
> The search picks $k$ winners without knowing who is asking, so unreadable documents can occupy places that the filter later empties. Those documents have already passed through whatever sits between search and filter, such as a log or cache. A shorter list is valid output, so the program has nothing to complain about.

> [!question] 2. Discrimination  
> Each user asked for 5 results and got 2. Which system is broken?
>
> - System X filters first. The user may read exactly 2 documents.
> - System Y filters after top-k. The user may read 40 documents that match the search.

> [!check]- Answer & Why  
> **System Y.** Enough readable documents existed, but unreadable ones took places in the top 5. System X returned everything it was allowed to return. The result count alone cannot tell these two apart.

> [!question] 3. Transfer  
> A tenant owns 500 of 100,000 documents. The system fetches the top 200, filters, and keeps up to 10. Assume visibility is unrelated to score. (a) How many results survive on average? (b) How many would it need to fetch to *average* 10? (c) Would that make the design acceptable?

> [!check]- Answer & Why  
> (a) $f = 500 / 100{,}000 = 0.005$, so $200 \times 0.005 = 1$ result.
>
> (b) Solve $n \times 0.005 = 10$, which gives $n = 2{,}000$.
>
> (c) **No.** An average of 10 guarantees nothing for a particular query, and up to 2,000 unchecked documents now leave the search. Filter first.

> [!question] 4. Spiral link: copies and staleness  
> Dana belongs only to `staff`. At 09:00, document D5 becomes legal-only. The search index holds a copy of each ACL. It was last refreshed at 08:50 and refreshes every 30 minutes. A cache keeps result *text* for 60 minutes, with no second permission check. What is roughly the latest time Dana could still be shown D5, and what would close the gap?

> [!check]- Answer & Why  
> **Just before 10:20.** Until the 09:20 refresh, the index still says staff may read D5. A search at 09:19 can therefore cache D5, and that entry lasts until 10:19.
>
> The two delays add up: the wait for the index refresh, then the cache lifetime. To close the gap, cache IDs and check each one against the **source of truth** (the current ACL) before returning its text, including on cache hits.

### Retention Anchors

**Primitives**

- **Tenant:** the wall between customers.
- **ACL:** who may read this document.
- **Allowed:** same tenant *and* at least one shared group.

**Causal edges**

- Filter after top-k → unreadable documents take places → too few or weaker results.
- Filter after top-k → unchecked text moves on → logs and caches hold restricted data.
- Cache key without identity → one user receives another's results.
- Stale permission copy → access continues after it was removed.

**Refuted**

- "Filtering after top-k preserves completeness and security." It guarantees neither.
- "Fetching more fixes it." It lowers the chance of missing results and exposes more text.
- "The user never saw it, so nothing leaked." Logs, caches, and models are destinations too.

**One line to keep:** *filter, then rank, and let nothing restricted get past the check.*
