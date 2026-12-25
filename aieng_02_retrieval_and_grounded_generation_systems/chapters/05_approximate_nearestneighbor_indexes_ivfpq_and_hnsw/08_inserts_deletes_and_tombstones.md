## Inserts, Deletes, and Tombstones

### Advance Organizer

So far you have built indexes from a fixed pile of chunks. Real corpora do not stay fixed, because documents are added, edited, withdrawn, and re-permissioned. This steady stream of changes is called **churn**.

Here is the failure this unit prevents:

> At 09:00 a company replaces its refund policy. The window drops from 30 days to 14. At 09:05 a user asks about refunds. The system answers "30 days" and cites the withdrawn policy.

The model may have read its evidence faithfully. The evidence should never have reached it.

**Three refreshers:**

- **Services, copies, and staleness:** an index is a derived copy of a source of truth, and it can lag behind that source for a period called the staleness window.
- **IVF search:** vectors are filed in lists under their nearest centroid, and a query scans only the `nprobe` nearest lists.
- **HNSW:** a query walks a layered graph of linked vectors, keeping `ef` candidates, and each node gets about `M` links.

> [!question] Entry Prediction  
> You delete a document from your source database, and your indexing job then reports "delete applied." Is that document's vector now gone from an HNSW index? Commit to yes or no, and give a reason.

> [!check]- Answer & Why  
> **Often no.** Many indexes only *mark* the entry as dead. The vector and its links stay in place until a later cleanup, because pulling a node out of a graph can cut the paths that other searches depend on. "Delete applied" may mean only "marked."

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a library with printed catalogs

A book is withdrawn from a library, but the printed catalog still lists it. Reprinting the catalog for every withdrawal is too costly, so the librarian keeps a "withdrawn" list at the desk and checks it before fetching anything. Once enough entries are crossed out, the catalog gets reprinted.

That maps to three new terms:

| Library | Term | Meaning |
| --- | --- | --- |
| Entry on the "withdrawn" list | **Tombstone** | A marker saying an entry is dead although its data is still stored |
| Catalog becoming harder to use | **Quality decay under churn** | Search gets slower or less accurate as changes pile up |
| Reprinting the catalog | **Compaction** or **rebuild** | Cleaning out dead entries, or building the index again from live data |

The analogy breaks in one place. A crossed-out catalog line is merely ignored, but a dead entry in a search index can still steer searches and affect scores.

#### Representational: five chunks in two dimensions

The query vector is $q = (0,0)$. Smaller squared distance means closer. The refund document was edited, so its old chunks A and B are tombstoned.

| Chunk | Content | Vector | Squared distance to $q$ | Status |
| --- | --- | --- | --- | --- |
| A | Refunds, old: 30 days | (1, 0) | 1 | **dead** |
| B | Refund exceptions, old | (1, 1) | 2 | **dead** |
| C | Refunds, new: 14 days | (0, 2) | 4 | live |
| E | Damaged goods | (2, 2) | 8 | live |
| D | Shipping times | (3, 0) | 9 | live |

The dead chunks are the two closest. This is common after an edit, because an old version and its replacement usually discuss the same thing.

#### Worked example: where you apply the check matters

We want the top 2.

**Approach 1: search, then filter.**

1. Take the top 2 from the index: `[A, B]`.
2. Remove the dead ones: `[]`.
3. Result: nothing, although three live chunks exist.

*Why it fails:* the dead entries used up both places before the check ran.

**Approach 2: filter while searching.**

1. Score entries one at a time.
2. Skip A and B because they are dead, so they never take a place.
3. Keep the best 2 of what remains: `[C, E]`.

*Why it works:* every place in the result goes to an entry that is allowed to be there.

#### Abstract: the invariant

For a user $u$ asking at the current moment:

$$
\text{returned} = \text{top-}k\,\big(\text{candidates} \cap \text{Live} \cap \text{Readable}(u)\big)
$$

- **candidates** are whatever the index reaches. The index only *proposes*.
- **Live** is the set of chunk IDs that the source of truth currently lists.
- **Readable(u)** is the set of chunks that $u$'s tenant and ACL permit right now.

The intersection happens **before** the top-k cut.

---

### First-Principles Mechanism & Misconceptions

#### Why indexes do not simply erase

Each index is organized so that reading is fast. That organization is what makes changing it awkward.

| Index | Insert | Delete or old version, before cleanup | What can decay |
| --- | --- | --- | --- |
| **BM25** (posting lists) | Add the chunk ID and term counts to the lists for its terms | ID often stays in posting lists and must be skipped | Dead chunks may still count in $N$, document frequency, and average length |
| **Flat** | Append a vector row | Row can be removed directly, or marked | Accuracy does not decay, since search stays exhaustive |
| **IVF** | File under the nearest *existing* centroid | ID often stays in its list | Centroids stop matching the data, and lists grow uneven |
| **IVF-PQ** | Encode the residual with *existing* codebooks | Code often stays in its list | All IVF problems, plus codebooks that fit new vectors poorly |
| **HNSW** | Search for neighbors (`efConstruction`), then add links | Node often stays and is still walked through | Dead nodes add work and may crowd the candidate list |

These are common designs. The exact behavior depends on the library, so test yours.

Note the pattern for inserts. Adding a vector does **not** re-run the assign-then-update loop or retrain the codebooks. The structure learned from old data is reused for new data.

#### Why HNSW keeps dead nodes

A node is both a possible answer and a stepping stone to other nodes. Here D is where the search starts.

```mermaid
flowchart LR
  D["D, live, distance 9 (start)"] --- E["E, live, distance 8"]
  D --- A["A, DEAD, distance 1"]
  A --- B["B, DEAD, distance 2"]
  A --- C["C, live, distance 4"]
  B --- C
```

**Keep A and B as tombstones.** The walk goes D → A → C. A is used for travel but never placed in the results. The result is `[C, E]`, which is correct.

**Erase A and B without repairing links.** The walk goes D → E and stops. The result is `[E, D]`. C is live but unreachable, and raising `ef` cannot help because no path to it exists.

So a tombstone preserves the paths. The price is that dead nodes still cost distance calculations. In some designs they also occupy `ef` slots, leaving fewer for live chunks.

#### A deleted chunk can change the scores of live chunks

Suppose 10 live chunks exist and one contains "restocking." Its BM25 smoothed IDF is

$$
\ln\!\left(\frac{10 - 1 + 0.5}{1 + 0.5} + 1\right) \approx 1.99
$$

Now suppose 4 dead old copies of that chunk are still counted, giving $N = 14$ and document frequency 5:

$$
\ln\!\left(\frac{14 - 5 + 0.5}{5 + 0.5} + 1\right) \approx 1.00
$$

The rare term's weight has roughly halved. Hiding dead results does not repair this. It is repaired when the statistics are recomputed over live chunks, which in many engines happens during cleanup.

#### Misconception: "Deleting a document removes it from every index"

**Predict.** A memo is deleted from the source database. A user then searches for its exact code, `POL-7731`. Can the memo come back?

**Refute.** Yes, in several ways:

1. The indexing job has not run yet (the staleness window).
2. The job tombstoned the dense index but failed on the BM25 index. The exact-code search finds the memo lexically. Dense retrieval does not replace BM25, so **both** need the delete.
3. A cache still holds an earlier result list.
4. The entry is tombstoned, but one search path never checks the tombstone.

**Repair.** A delete is a process with stages, not a single event.

```mermaid
flowchart TD
  S["Source of truth records the delete"] --> W["Staleness window: index unaware"]
  W --> T["Tombstoned: marked dead, data still stored"]
  T --> X["Compacted or rebuilt: entry gone from this index"]
  W -.-> Q["Query-time check against source of truth excludes it"]
  T -.-> Q
```

A tombstone list is itself a derived copy, so it can lag too. That is why the query-time check reads the source of truth:

```python
def squared_distance(a, b):
    total = 0
    for x, y in zip(a, b):
        total += (x - y) ** 2
    return total

def live_top_k(query_vec, index_rows, catalog, user, k):
    scored = []
    for chunk_id, vec in index_rows:      # may still hold dead entries
        record = catalog.get(chunk_id)    # current source-of-truth record
        if record is None:                # deleted or replaced
            continue
        if record["tenant"] != user["tenant"]:
            continue
        if not set(record["acl"]) & set(user["groups"]):
            continue
        scored.append((squared_distance(query_vec, vec), chunk_id))
    scored.sort()                         # ties break on chunk ID
    return [chunk_id for _, chunk_id in scored[:k]]
```

Here `catalog` is a dictionary holding only currently live chunk records. This is a flat scan. In IVF the same checks go inside the list scan. In HNSW they control which nodes enter the results, while dead or forbidden nodes may still be walked through.

**Boundary conditions:**

- **Tombstoned is not erased.** The data is still stored. If a rule requires physical erasure, hiding results is not enough.
- **Filtering after top-k is not a safe substitute.** It can return too few results, as shown above. The unfiltered list also holds restricted text that a log, trace record, or later stage could pick up.
- **A new embedding model is not an ordinary insert.** Vectors from different model versions do not share a space, so the dense index must be rebuilt.

#### Cleaning up: compaction versus rebuild

- **Compaction** removes dead entries and reclaims their space. It does not necessarily relearn anything.
- **Rebuild** constructs the index again from live data. It retrains centroids and codebooks, or grows a new graph.

For IVF-PQ, retrain from the original full vectors or re-encode the source chunks. The stored byte codes have already lost detail.

To detect decay, compare the index's results with an exact search **over live, readable chunks only**, using index recall. Also watch p95 latency and the tombstone fraction (dead entries divided by all stored entries).

#### Faded example: your turn with IVF

Use the same five chunks. There are two cells, built before the edit:

| Cell | Centroid | List |
| --- | --- | --- |
| P | (0.67, 1) | A (dead), B (dead), C |
| R | (2.5, 1) | D, E |

Given: the squared distance from $q$ is about 1.44 to P's centroid and 7.25 to R's. Set `nprobe = 1` and $k = 2$.

> [!question] Step 1  
> Which live chunks are returned, and what is index recall@2 against the exact live answer `[C, E]`?

> [!check]- Answer & Why  
> P is probed. Its only live member is C, so the result is `[C]` and recall is $1/2$. The filtering is correct, but the probed cell is mostly hollow. E sits in a cell that was never opened. Raising `nprobe` to 2 recovers `[C, E]` at the cost of scanning more.

> [!question] Step 2  
> You compact: A and B are removed, but the centroids are unchanged. With `nprobe = 1`, does recall improve?

> [!check]- Answer & Why  
> **No.** P is still the nearest cell and still holds only C. Compaction saves the wasted work on A and B but does not move any centroid or live vector.

> [!question] Step 3  
> You rebuild from C, D, and E. The new cells are {C, E} with centroid (1, 2), and {D} with centroid (3, 0). Which cell is probed, and what is the recall?

> [!check]- Answer & Why  
> The squared distances from $q$ are $1 + 4 = 5$ and $9 + 0 = 9$, so {C, E} is probed. It returns `[C, E]`, with recall $1$ at `nprobe = 1`. The rebuild recovered recall because the cells now describe the live data.

---

### Contrasting Cases

| Case | What changes | Chunk ID (content hash) | Correct handling |
| --- | --- | --- | --- |
| **New document** | New text | New IDs | Insert into BM25 and dense indexes |
| **Edited paragraph** | Text of one chunk | Old ID retired, new ID created | Tombstone old, insert new |
| **Permission revoked** | ACL only | **Unchanged** | Update the ACL record, and check it at query time |
| **Non-example:** file re-saved with identical extracted text | Timestamp only | Unchanged | No tombstone and no new vector |

The third row is easy to miss. A process that reacts only to new hashes will never notice a revoked permission.

**Chunking affects how much churn an edit creates.** Add one sentence near the top of a long manual:

- **Fixed-size token splitting** shifts later boundaries. Many later chunks get new text and new hashes, causing a wave of tombstones and inserts.
- **Structural chunking** usually keeps the change inside the edited section. Later sections keep their hashes.

This is one more reason not to treat fixed-size splitting as a safe default.

**An edit has two halves that may not land together:**

| Order of events | Without a live check | With a live check against the new version |
| --- | --- | --- |
| New inserted, old not yet tombstoned | Both versions can reach the prompt | Only the new version passes |
| Old tombstoned, new not yet inserted | Neither is found | Neither is found, so the system should abstain |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an HNSW index might keep a deleted node, and what that costs.

> [!check]- Answer & Why  
> The node may be the only route, or an important route, to live nodes, so erasing it without repairing links can make them unreachable. Keeping it costs memory and distance calculations, may crowd the candidate list, and requires a check so that it is never returned.

> [!question] 2. Discrimination  
> Index A has 45% dead entries but its centroids still fit the live data. Index B has 0% dead entries, but thousands of chunks on a brand-new topic were inserted after training, and recall has fallen. Which needs compaction, and which needs a rebuild?

> [!check]- Answer & Why  
> **A needs compaction.** Its problem is wasted space and work from dead entries, and its structure still fits. **B needs a rebuild.** There is nothing dead to remove. Its centroids or codebooks were learned before the new topic existed, so they must be relearned. Confirm the diagnosis by measuring index recall against exact search before and after.

> [!question] 3. Novel transfer  
> A tenant's HR system revokes a contractor's access to a salary document at noon. At 12:02 the contractor receives a correct, cited answer drawn from it. The trace record shows the chunk was in the prompt. Is this a generation failure? Name the failed stage and the fix.

> [!check]- Answer & Why  
> **It is not a generation failure.** The model used the evidence it was given. The retrieval stage broke its contract by passing on an unreadable chunk, probably because it trusted ACL data copied into the index that was still stale. A revoke changes no content hash, so no tombstone is triggered. Check the current ACL at query time, before the top-k cut and before any later stage. Changing the prompt would not close this leak.

> [!question] 4. Spiral link  
> Connect this unit to two earlier ideas. Why do "derived copy" (services and staleness) and "stable ID plus version" (chunk records) together make the query-time check possible?

> [!check]- Answer & Why  
> Because the index is a **derived copy**, it cannot be the authority on what is live, and it can lag during the staleness window. Because every chunk has a **stable ID** tied to versioned records, the query path can take an ID proposed by the stale copy and ask the source of truth whether that exact chunk is still current and readable. Without the ID you could not match the two reliably.

---

### Retention Anchors

**Primitives**

- **Tombstone:** marked dead, still stored.
- **Quality decay under churn:** dead entries and outdated structure make search slower or worse.
- **Compaction:** removes the dead. **Rebuild:** relearns the structure from live data.

**Causal edges**

- Edit → new content hash → old entry tombstoned and new entry inserted.
- Index lags the source → query-time check must consult the source of truth.
- Filter after top-k → dead or forbidden entries use up places → lost recall.
- Inserts reuse old centroids and codebooks → data drifts → recall may fall.
- Erasing graph nodes without repair → live nodes can become unreachable.

**Refuted**

- ~~A delete removes the document from every index at once.~~ It passes through stages, separately in each index.
- ~~Tombstoned means erased.~~ The data remains until cleanup.
- ~~Compaction restores any lost recall.~~ Outdated centroids and codebooks need a rebuild.
- ~~A permission change arrives like a content edit.~~ The content hash does not change.
