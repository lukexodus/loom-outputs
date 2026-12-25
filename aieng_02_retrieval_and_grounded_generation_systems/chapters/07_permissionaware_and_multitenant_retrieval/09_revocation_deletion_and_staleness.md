## Revocation, Deletion, and Staleness

### Advance Organizer

You already have a **pre-filter**: a permission test applied *during* search, so that forbidden chunks never enter the top-k results. This unit asks what happens when **the information that the filter reads is out of date**.

Three refreshers:

- **Source of truth and copies:** the source of truth is the system whose answer counts, an index or cache is a copy of it, and a copy can lag behind.
- **Deletes and tombstones:** a tombstone is a "do not return this" mark on an index entry that may stay physically stored until a later cleanup.
- **One authorization rule:** a principal (a verified user plus their groups) may read a document only if a single shared rule says yes, and the default answer is no.

The **access-control list (ACL)** is the list on a document that says who may read it. **Revocation** means taking that right away.

| Question | Where it was handled |
| --- | --- |
| *Who* may see this chunk? | The authorization rule |
| *When* in the search is the rule applied? | Pre-filtering |
| *How fresh* are the facts the rule reads? | **This unit** |

---

> [!question] Entry Prediction  
> Document D7, "Salary bands", is readable by the group `managers`. Priya is a manager. At **10:00** the owner changes D7 so that only `hr` may read it. The search system copied D7's ACL into its index, and a sync job refreshes that copy every 15 minutes (last run 09:55, next run 10:10).
>
> At **10:03** Priya asks, "What is the range for band M4-B?" The pre-filter code has no bugs. Does D7 reach her answer? Write down yes or no, and why.

> [!check]- Answer & Why  
> **Yes.** The pre-filter compares Priya's groups with the ACL *stored in the index*, which still says `managers`. The code applies the rule correctly to an old fact.
>
> If you answered "no", you probably pictured the filter looking at the document's live permissions. It reads only what it was given.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the failure

The exact code `M4-B` is a good match for BM25 (the shared-terms search). The ANN index (the fast, approximate vector search) might also find the chunk. Both search paths read the same copied ACL, so both let it through. The salary text then goes to the reranker, the prompt, and Priya's screen. No error is raised and nothing looks unusual.

```mermaid
sequenceDiagram
    participant O as Document owner
    participant S as Source of truth
    participant J as Sync job
    participant I as Search index (copy)
    participant P as Priya
    J->>S: 09:55 read changes
    J->>I: 09:57 publish, D7 readers = managers
    O->>S: 10:00 D7 readers = hr
    P->>I: 10:03 asks about band M4-B
    I-->>P: D7 chunk (copy still says managers)
    J->>S: 10:10 read changes
    J->>I: 10:12 publish, D7 readers = hr
    Note over S,I: Copy disagreed with source from 10:00 to 10:12
```

#### Representational: two copies of one fact

| Time | Source says D7 readers | Index says D7 readers | Pre-filter for Priya | Correct? |
| --- | --- | --- | --- | --- |
| 09:58 | managers | managers | allow | yes |
| 10:03 | hr | managers | allow | **no, leak** |
| 10:11 | hr | managers (sync still running) | allow | **no, leak** |
| 10:12 | hr | hr | deny | yes |

The time between a permission change at the source and the moment every copy used for decisions reflects it is the **permission propagation lag**. Here it is 12 minutes. It is the staleness window you already know, applied to permissions.

#### Abstract: the invariant

To remove the dependence on the copy, ask a second time, and ask the source itself. This is the **query-time check against the source of truth**: while handling the question, before using any text, ask "may this user read these documents *right now*?"

$$
\text{use}(u,c) \;=\; \text{allowed}_{\text{copy}}(u,c)\ \ \textbf{and}\ \ \text{allowed}_{\text{source}}(u,\ \text{doc}(c),\ \text{now})
$$

In words: user $u$ may use chunk $c$ only if the index copy says yes **and** the source says yes now for the document that contains $c$.

Because both must say yes, an outdated "yes" in the index is overruled by a current "no" at the source.

---

### First-Principles Mechanism & Misconceptions

#### Why the lag exists, and how to bound it

Copying permissions into the index is what makes pre-filtering fast. The price is that a change must travel: the sync job has to notice it, process it, and publish it.

Suppose the job starts every $P$ minutes, takes at most $D$ minutes from start to publish, and finishes before the next run starts. The worst case is a change made just after a run has read the source. It waits almost $P$ for the next run, then up to $D$ for publishing:

$$
L_{\max} = P + D
$$

This bound holds only while runs succeed. After $m$ failed runs in a row it becomes $(m+1)P + D$. If the job stops altogether, there is **no bound**. A sensible safeguard is to record the time of the last successful sync and refuse to serve results when it is older than your limit.

Other copies can add delay:

- A **login token** is a signed pass issued at sign-in. If it lists the user's groups, that list is a copy that lasts until the token expires.
- A **cached answer** is a stored reply reused for a repeat question. Its **time-to-live (TTL)** is how long it may be reused.

#### Worked example: bounding the whole window

**Setup:** sync every 15 min, each run at most 2 min, answer cache TTL 10 min, cache key built from user and groups but **not** the index version, token lifetime 60 min.

| Step | Reasoning | Result |
| --- | --- | --- |
| 1. Separate the kinds of change | A document's ACL and a person's groups travel by different routes. | two paths |
| 2. Document path: sync | $P + D = 15 + 2$ | 17 min |
| 3. Document path: cache | An answer stored just before the publish can still be served for a full TTL. The two delays happen one after the other, so add them. | $17 + 10 = 27$ min |
| 4. Person path: token | The pre-filter trusts the token's group list until expiry. After that, new groups produce a new cache key, so old entries are not found. | 60 min |
| 5. Combine | The paths are independent, so take the larger, not the sum. | $\max(27, 60) = 60$ min |

The honest statement is: "A revoked user might still retrieve a document for up to **60 minutes**, assuming syncs succeed."

> [!question] Faded example  
> Sync every 30 min, each run at most 5 min. Cache TTL 20 min, and the cache key **includes** the index version. Token lifetime 15 min.
>
> 1. Document path, sync part: $30 + 5 = 35$ min.
> 2. Document path, extra delay from the cache: ______
> 3. Person path: ______
> 4. Overall worst case: ______
> 5. Overall worst case if two sync runs in a row fail: ______

> [!check]- Answer & Why  
> 2. **0 min extra.** Publishing changes the index version, so later requests build a different key and cannot find the old entry.  
> 3. **15 min**, the token lifetime.  
> 4. $\max(35, 15) = 35$ **min**.  
> 5. $(2+1)\times 30 + 5 = 95$ **min**. The person path stays at 15, so the maximum is 95. Failed runs publish no new version, so the version in the cache key does not help during the outage.

#### The second check, mechanically

1. Search both indexes **with the pre-filter**, then merge by rank fusion. Keep only IDs at this point.
2. Collect the distinct document IDs among the candidates.
3. Send the source **one batch request** with the verified user ID and those IDs. The source should use the user's *current* groups, not the list in the token.
4. Keep only documents explicitly allowed. Missing, deleted, error, or timeout all mean **no**.
5. Only then fetch text, rerank, and build the prompt.

This is affordable because it examines a few dozen candidates, not the whole corpus. It is still a network request, so give it a timeout and a place in your latency budget. It is a **must-block** stage: never skip it to save time.

```python
def second_check(candidates, user_id, ask_source):
    """candidates: ranked chunks that already passed the pre-filter."""
    doc_ids = {c["doc_id"] for c in candidates}
    try:
        allowed = ask_source(user_id, doc_ids)   # set of readable doc IDs, right now
    except Exception:
        return [], "check_failed"                # fail closed
    kept = [c for c in candidates if c["doc_id"] in allowed]
    return kept, "checked"

# A stand-in for the real source system
source_acl = {"D7": {"hr"}, "D9": {"managers"}}  # D4 has been deleted
current_groups = {"priya": {"managers"}}

def ask_source(user_id, doc_ids):
    groups = current_groups.get(user_id, set())
    return {d for d in doc_ids if source_acl.get(d, set()) & groups}

candidates = [{"chunk_id": "D7-c2", "doc_id": "D7"},
              {"chunk_id": "D9-c1", "doc_id": "D9"},
              {"chunk_id": "D4-c5", "doc_id": "D4"}]

print(second_check(candidates, "priya", ask_source))
# ([{'chunk_id': 'D9-c1', 'doc_id': 'D9'}], 'checked')
```

D7 is dropped because it was revoked. D4 is dropped because the source no longer knows it, so deny-by-default applies.

#### Where both checks sit

```mermaid
flowchart TD
    Q["Question plus verified user ID"] --> C{"Cached answer found?"}
    C -- no --> F["BM25 and ANN search, each pre-filtered with indexed ACLs"]
    F --> M["Rank fusion, IDs only"]
    M --> K{"Source allows each document now?"}
    K -- yes --> R["Fetch text, rerank, build prompt, generate"]
    K -- "no or error" --> X["Drop the candidate"]
    C -- yes --> H{"Source allows ALL documents behind that answer now?"}
    H -- yes --> A["Return cached answer"]
    H -- "no or error" --> F
```

A cached answer contains document content, so store the contributing document IDs with it and check them on every reuse.

Keeping both checks is the **second check as defense in depth**: two layers that fail for different reasons, so that one failure alone does not expose text.

| Situation | Pre-filter only | Source check only (after top-k) | Both |
| --- | --- | --- | --- |
| Revoked or deleted since last sync | **leaks** | blocked | blocked |
| Bug in one search path's filter | **leaks** | blocked, if every path goes through the check | blocked |
| User may read only 1% of chunks | full results likely | **nearly empty results** | full results likely |

#### Misconception 1: "Permissions copied at ingestion stay correct"

**Predict:** A document was ingested with the right ACL, and its text has not changed since. Must it be re-processed for permissions?

**Refute:** Yes, it can need updating. An ACL can change while the text stays identical. A sync that skips documents whose content hash (a fingerprint of the text) is unchanged will miss that revocation **forever**, so the lag has no bound.

**Repair:** Treat permissions as data with their own change tracking. Sync ACL changes separately from content changes, and still check the source at query time.

#### Misconception 2: "With a source check, the pre-filter is unnecessary"

**Predict:** You search without a filter, take the top 20, and check them at the source. The user may read 1% of chunks. How many survive?

**Refute:** Roughly $20 \times 0.01 = 0.2$, so usually none. This is post-filtering again, and it destroys recall even though it blocks the text.

**Repair:** The pre-filter does the bulk selection. The second check only removes the few items whose permissions changed recently. Keep some spare candidates (for example, check 40 when the final cutoff is 8) so that a removal can be backfilled.

#### Boundary conditions: what the second check does not do

- **The window is not zero.** A revocation that lands after the check but before the answer is delivered is missed. The window shrinks from minutes to at most the life of one request, provided the source itself answers from current data.
- **It cannot take back delivered answers.** If earlier chat turns are re-sent to the model, record their source documents and drop turns the user may no longer read.
- **It only removes.** A newly granted document stays hidden until the index catches up. That is a missed result, not a leak.
- **Permission is not content freshness.** If someone cuts a sensitive paragraph from a document that Priya may still read, the check passes and the old chunk remains. Have the source also return the current document version, and drop chunks whose version differs.

When you diagnose a trace, log the index version and the IDs removed by the second check. A revoked document in a prompt is a **freshness failure**, not a chunking, recall, ranking, or generation failure. Do not tell the user how many items were removed, since that count reveals that hidden material exists.

---

### Contrasting Cases

Assume sync every 15 minutes, and that the pre-filter fetches the user's groups **fresh** on each request.

| Case | What changed | Is the pre-filter wrong? | What fixes it |
| --- | --- | --- | --- |
| A. Priya leaves `managers` | the person's groups | No. Fresh groups no longer match D7's indexed ACL. | already handled |
| B. D7 narrowed to `hr` | the document's ACL | Yes, until sync | second check |
| C. D7 deleted | the document's existence | Yes, until sync | second check, then tombstones |
| D. Priya granted access to D12 | the document's ACL widens | Yes, but in the safe direction | only the sync |

Cases A and B both "remove Priya's access", yet behave differently. The deciding question is: **which fact changed, and is the filter reading that fact from a copy?**

**Non-example:** after search, a function re-reads the ACL stored in the chunk's index metadata and tests it again. It is a second test but **not a second check against staleness**, because it reads the same old copy and gets the same old answer. It might catch a filtering bug, but it cannot catch a revocation.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can a bug-free pre-filter return a revoked document? Give the worst-case lag for a periodic sync.

> [!check]- Answer & Why  
> The filter reads an ACL *copied* into the index, so its correct logic runs on old data until the change propagates. The worst case is $P + D$: a change that just misses one run waits almost a full interval, then the next run's processing time. The bound assumes successful, non-overlapping runs.

> [!question] 2. Discrimination  
> A teammate proposes "defense in depth": run the same authorization rule twice on the index's ACL field, once during search and once before the prompt. Does this close the revocation window?

> [!check]- Answer & Why  
> **No.** Both tests depend on the same copy, so they are wrong at the same time. Layers protect you only against failures they do not share. The later check must read current permissions from the source of truth.

> [!question] 3. Novel transfer  
> A law firm's assistant syncs nightly (every 24 h, at most 1 h per run) and caches answers for 24 h. The cache key has user and groups but no index version. The requirement is that a document revocation takes effect within 1 minute. Find the current worst case for that document change, then give your design.

> [!check]- Answer & Why  
> **Current:** $(24 + 1) + 24 = 49$ h.
>
> **Design:** keep the pre-filter, and add a batch check against the source before any text is used, including on every cache hit, using the stored document IDs. Fail closed, and set a request deadline under 1 minute so that no request can outlive the limit.
>
> **Why not just sync every minute?** A run can take an hour, and failures would stretch the lag further. Adding the index version to the cache key is worthwhile, but still leaves about 25 h.

> [!question] 4. Spiral link: copies and staleness  
> In the D7 story, name the source of truth, the derived copy, and the staleness window. Which direction of disagreement is dangerous?

> [!check]- Answer & Why  
> The source of truth is the document system's ACL. The derived copy is the ACL stored in the search index. The window runs from 10:00 to 10:12. The dangerous direction is **copy says allow, source says deny**, because it exposes text. The reverse only hides a result the user should have had.

> [!question] 5. Spiral link: deletes and tombstones  
> The sync has now tombstoned D7's chunks in an HNSW index (a graph that search walks from vector to neighboring vector). Is D7's text gone? Is it still doing anything in the index?

> [!check]- Answer & Why  
> It is **hidden, not necessarily gone**. Tombstoned entries are excluded from results, but their vectors and graph links may still serve as stepping stones, and data stays stored until compaction or rebuild. Many such entries degrade search quality. A query-time check blocks use of the text but erases nothing, so a requirement to destroy data also needs cleanup of indexes, caches, and logs.

---

### Retention Anchors

**Primitives**

- **Permission propagation lag:** the time from a change at the source until the copies used for decisions reflect it.
- **Query-time source check:** ask the system of record about the candidates now, and deny on any doubt.
- **Defense in depth:** a fast pre-filter plus a fresh second check, failing for different reasons.

**Causal edges**

- Copied permissions → fast filtering → a window where the copy is wrong.
- Delays in a chain **add**, and independent paths take the **maximum**.
- Pre-filter preserves recall. Source check overrules outdated "yes" answers.
- Check before text is used, and again on every cache hit.

**Refuted**

- ~~Permissions copied at ingestion stay correct.~~
- ~~A source check after top-k can replace the pre-filter.~~
- ~~Testing the same copy twice protects against staleness.~~
- ~~A tombstone erases the data.~~
