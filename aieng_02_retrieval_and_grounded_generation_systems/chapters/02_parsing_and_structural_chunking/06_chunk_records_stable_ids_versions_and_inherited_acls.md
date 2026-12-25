## Chunk Records: Stable IDs, Versions, and Inherited ACLs

### Advance Organizer

**Goal.** Turn a document's chunks into **chunk records** that carry an ID, a source span, a version, a tenant, and the allowed users and groups. The records must stay correct when the document is processed again, and a document with missing permissions must never get in.

**Refreshers:**

- **Services, Copies, and Staleness:** a search index is a derived copy, so it can fall behind the source of truth.
- **The Silent Permission Leak:** filtering by permission *after* top-k can lose allowed results and lets restricted text reach a later stage.
- **Structure-First Chunking:** you cut at headings, paragraphs, lists, tables and code, and pack blocks up to a token budget.

**When this applies.** Use this procedure in the offline ingestion path, after chunking and before indexing. You need it whenever documents can change or different people may see different documents.

Three ideas are new here:

| Idea | Plain meaning | Question it answers |
| --- | --- | --- |
| **Content hash as chunk ID** | A fingerprint computed from the chunk's content and where it belongs | "Is this the same chunk as last time?" |
| **Document version** | A label for one revision of the source document | "Which revision do these offsets point into?" |
| **Tenant and ACL inheritance** | Each chunk copies its document's tenant and permission lists | "Who may see this chunk?" |

A **group** is a named set of users, such as `hr`. **Re-ingestion** means running the offline path again on a document you have processed before.

> [!question] Entry Prediction  
> A pipeline names chunks by position: `pay-policy#1`, `pay-policy#2`. It copies a permission field only if the document has one, and search shows any chunk that has no such field.
>
> 1. Someone inserts a new paragraph at the top of the document. What does `pay-policy#1` refer to after re-ingestion?
> 2. A broken export drops the permission field. Who can read the document?

> [!check]- Answer & Why
>
> 1. It now names the **new** paragraph. Every later chunk shifts by one, so old citations, stored vectors and trace records silently point at different text. A position is not an identity.
> 2. **Everyone** who can search. A bug that removed information has *increased* access. Missing permissions must mean "do not index", never "public".

### Conceptual Why + Worked Example

#### Why the ID comes from content

A **hash function** takes any amount of text and returns a short, fixed-length fingerprint. The same input always gives the same output. Changing even one character gives a different output. We use SHA-256, for which no two inputs with the same output are publicly known.

What you feed into the hash decides when the ID changes:

| Include in the hash? | Item | Reason |
| --- | --- | --- |
| Yes | Tenant and document ID | The same sentence in two documents must get two records, each with its own permissions. |
| Yes | Exact indexed text, including the heading path | If the searchable text changes, its stored vector is out of date. |
| Yes | Occurrence number (1st, 2nd, ... copy of this text) | Two identical paragraphs in one document must not overwrite each other. |
| No | Source offsets | An insertion higher up moves offsets without changing this chunk. |
| No | Version | Every new revision would rename every chunk. |
| No | Permissions | A permission change should update the record, not create a new identity. |

The fields left out of the hash are still **stored in the record**.

#### Why version and permissions travel with the record

Source offsets such as "characters 16 to 37" only make sense for one revision of a document. The **version** records which one. Here we assume the source system supplies it as a string.

**Permissions cannot be worked out from the chunk text.** A paragraph saying "Applies to all staff" may sit in a file that only HR may open. Who may read it is a decision stored in the source system, not a property of the words. So each chunk **inherits** (copies) the tenant and both lists from its document.

Each tenant has its own names: group `hr` at Acme is unrelated to group `hr` at Globex.

#### The procedure

```mermaid
flowchart TD
    A[Document with tenant, ID, version, ACL] --> B[Structural chunker]
    B --> C{All required fields valid?}
    C -- No --> D[Remove this document's old records and report the error]
    C -- Yes --> E[Build records with content-hash IDs]
    E --> F[Compare new IDs with old IDs]
    F --> G[Delete IDs that disappeared]
    F --> H[Overwrite every current record]
    F --> I[Embed only the new IDs]
```

#### Step 1: reject bad input

```python
import hashlib
import json

class Rejected(ValueError):
    pass

def require_text(doc, field):
    value = doc.get(field)
    if not isinstance(value, str) or not value.strip():
        raise Rejected(f"{field}: missing or blank")
    return value

def require_name_list(doc, field):
    value = doc.get(field)          # None if the field is absent
    if not isinstance(value, list): # a bare string is rejected too
        raise Rejected(f"{field}: missing or not a list")
    if not all(isinstance(n, str) and n.strip() for n in value):
        raise Rejected(f"{field}: bad name in list")
    return sorted(set(value))       # remove repeats, fix the order
```

Why check for a list? In Python, `"fin" in "finance"` is `True`. If a permission list arrives as a plain string, a membership test can grant access to any user whose name is a fragment of it.

#### Step 2: build the records

```python
def chunk_id(tenant, doc_id, indexed_text, occurrence):
    key = json.dumps([tenant, doc_id, indexed_text, occurrence],
                     ensure_ascii=False)
    return hashlib.sha256(key.encode("utf-8")).hexdigest()

def emit_records(doc, chunks):
    tenant = require_text(doc, "tenant")
    doc_id = require_text(doc, "doc_id")
    version = require_text(doc, "version")
    users = require_name_list(doc, "allowed_users")
    groups = require_name_list(doc, "allowed_groups")
    if not users and not groups:
        raise Rejected("nobody is allowed to read this document")

    seen, records = {}, []
    for chunk in chunks:
        text = chunk["indexed_text"]
        start, end = chunk.get("start"), chunk.get("end")
        if not (isinstance(start, int) and isinstance(end, int)
                and 0 <= start < end):
            raise Rejected("bad source span")
        seen[text] = seen.get(text, 0) + 1   # occurrence number
        records.append({
            "chunk_id": chunk_id(tenant, doc_id, text, seen[text]),
            "tenant": tenant, "doc_id": doc_id, "version": version,
            "start": start, "end": end, "indexed_text": text,
            "allowed_users": list(users),
            "allowed_groups": list(groups),
        })
    return records
```

- **Why `json.dumps` on a list?** It keeps the field boundaries. With plain joining, `"ab" + "c"` and `"a" + "bc"` produce the same string, and so the same hash.
- **Why not Python's built-in `hash()`?** For strings it normally gives different values in different program runs.
- **Why reject two empty lists?** This is our design choice: nobody could retrieve the chunk, and it often signals a broken export. A truly public document should name an explicit group such as `all-staff`, which your login system gives to every user.

#### Step 3: re-ingest without leaving leftovers

Here `store` is a dictionary from chunk ID to record. For sets, `a - b` means "in `a` but not in `b`".

```python
def ingest(store, doc, chunks):
    tenant = require_text(doc, "tenant")
    doc_id = require_text(doc, "doc_id")
    old_ids = {cid for cid, r in store.items()
               if r["tenant"] == tenant and r["doc_id"] == doc_id}
    try:
        records = emit_records(doc, chunks)
    except Rejected:
        for cid in old_ids:     # old permissions can no longer be trusted
            del store[cid]
        raise                   # still report the error
    new_ids = {r["chunk_id"] for r in records}
    for cid in old_ids - new_ids:
        del store[cid]
    for r in records:
        store[r["chunk_id"]] = r    # ALWAYS overwrite
    return new_ids - old_ids, old_ids - new_ids   # to embed, removed
```

- **Why remove old records on rejection?** The new input might be an attempt to revoke access. Keeping the old records would keep the old access. We accept that the document disappears from search until it is fixed.
- **Why always overwrite?** An unchanged ID means unchanged text. Its version, span or permissions may still be new. "Skip if the ID exists" would ignore a revocation.

In a real pipeline, apply every delete and update to **both** the lexical index and the dense index.

#### Step 4: trace two revisions

Version `"7"` of Acme's `pay-policy` has `allowed_users: ["dana"]` and `allowed_groups: ["hr"]`:

```text
# Pay
## Raises
The raise pool is 4%.
## Travel
Book economy class.
```

Version `"8"` adds a `## Scope` section ("Applies to all staff.") above Raises, changes the travel rule to "Book premium economy.", and removes Dana from the allowed users.

The letters A to D below stand in for the long hash strings.

| Chunk | v7 ID and span | v8 ID and span | Action |
| --- | --- | --- | --- |
| Scope | none | C, 15 to 36 | Embed |
| Raises | A, 16 to 37 | **A**, 47 to 68 | Keep the vector, overwrite the record |
| Travel | B, 48 to 67 | D, 79 to 100 | Delete B, embed D |

Record A keeps its ID while its span, version and permissions all change. The call returns `{C, D}` to embed and `{B}` removed.

The span locates the original body text. `indexed_text` can be longer because of the heading path (`Pay > Raises`) or a repeated table header.

#### Step 5: use the permissions before ranking

```python
def can_read(record, tenant, user, user_groups):
    if record["tenant"] != tenant:      # tenant wall comes first
        return False
    return (user in record["allowed_users"]
            or bool(set(user_groups) & set(record["allowed_groups"])))
```

The `&` is set intersection. Apply `can_read` to the candidates **before** taking top-k. Suppose the three closest chunks belong to Globex and the Acme answer ranks fourth. Taking top 3 and then filtering returns nothing to the Acme user. Recall is lost, and Globex text has already entered the pipeline. Filtering first gives the Acme chunk its place.

If Dana is not in `hr`, `can_read` returns `True` for record A at v7 and `False` at v8, even though the ID never changed.

### Faded Example

Globex's `rates` document is chunked into these three texts, in order:

```text
1. "Rates > 2026\nPlan Basic: price 10 per month."   (table row as a sentence)
2. "Rates > 2026\nAll prices exclude tax."
3. "Rates > 2026\nAll prices exclude tax."
```

> [!question] Fill the missing steps  
> **Step A.** Give the occurrence number for each of the three chunks. How many distinct IDs result?
>
> **Step B.** Which of these permission inputs are rejected, and why?
>
| Input | `allowed_users` | `allowed_groups` |
| --- | --- | --- |
| P | `[]` | `["sales"]` |
| Q | `["li"]` | field absent |
| R | `[]` | `"sales"` |
| S | `[]` | `[]` |
>
> **Step C.** The document was indexed with groups `["sales", "partners"]`. Only the groups change, to `["sales"]`. Fill the blank, then give the two sets returned.
>
> 
>
```python
for r in records:
    ______________________
```

> [!check]- Answer & Why  
> **A.** The numbers are 1, 1, 2, giving **three** distinct IDs. Chunk 1 has different text. Chunks 2 and 3 share text, so only the occurrence number separates them.
>
> **B.** P is **accepted**, because one non-empty list is enough. Q is rejected because a field is missing, and a valid user list does not tell you what the lost group list said. R is rejected because a string is not a list. S is rejected because nobody is allowed.
>
> **C.** `store[r["chunk_id"]] = r`, with no "if new" condition. Both returned sets are **empty**: nothing to embed and nothing removed. The stored records still change, and `partners` loses access. "No new IDs" does not mean "nothing to do".

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Chunk budget or chunking rules change | Many IDs change | Re-ingest all documents. Keep gold evidence as source spans with a version, not as chunk IDs. |
| Fixed-size token splitting | One early insertion can shift every later boundary and change those IDs | Cut at structural boundaries, which usually limits the change to nearby chunks. |
| Another identical paragraph is inserted earlier | Occurrence numbers move between copies | Check the source span when you need to know which physical copy was cited. |
| The encoder changes | ID is unchanged, but the vector is outdated | Store the encoder's name with each vector and re-embed on mismatch. |
| Permissions change but the version does not | No ingestion run is triggered | Watch permission changes separately. |
| An older version arrives late | It overwrites newer records and permissions | Process each document's updates in order and reject older ones. |
| Sections have different permissions | Packing can mix audiences in one chunk | Never pack across a permission or document boundary. |
| A chunk is fetched by ID (parent reading, citation link) | Search filtering is bypassed | Run `can_read` on **every** fetch. An ID is not a password. |

**The staleness window still exists.** Between a revocation at the source and the index update, old permissions remain in your copy. If that delay is unacceptable, also check the source of truth at query time, at the cost of extra latency.

**Group membership is different.** Records store group *names*. If you look up the user's current groups at query time, removing Dana from `hr` needs no re-ingestion.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: repair this ingestion code  
> `store` is shared by all tenants.
>
> 
>
```python
for text, start, end in chunks:
    key = doc["version"] + text
    cid = hashlib.sha256(key.encode()).hexdigest()
    if cid not in store:
        store[cid] = {
            "tenant": doc["tenant"], "doc_id": doc["doc_id"],
            "version": doc["version"], "start": start, "end": end,
            "indexed_text": text,
            "allowed_users": doc.get("allowed_users", []),
            "allowed_groups": doc.get("allowed_groups", ["everyone"]),
        }
```
>
> Find at least four defects. For each, state the visible harm and the fix.

> [!check]- Answer & Why
>
| Defect | Harm | Fix |
| --- | --- | --- |
| Default group `everyone` | A lost field makes the document public within the tenant | Require both lists and reject otherwise |
| No tenant or document ID in the hash | Identical text collides, and the first writer's tenant and permissions win | Hash tenant and document ID |
| Version in the hash | Every revision renames every chunk and forces re-embedding | Store the version, but do not hash it |
| `if cid not in store` | With the same version, permission and span changes are ignored | Overwrite every current record |
| Nothing is deleted | Old versions stay searchable with old permissions | Delete old IDs minus new IDs |
| Plain string joining | Different field values can form the same key | Use `json.dumps` on a list |
| No occurrence number | Repeated text in a document collapses into one record | Count copies and hash the count |

> [!question] Transfer: the renamed wiki page  
> A wiki connector uses the page's **path** as `doc_id`. The page `/hr/salaries`, readable by `all-staff` by mistake, is renamed to `/hr/private/salaries` and restricted to `hr`. You ingest the new page with your correct `ingest` function. Can ordinary staff still find the salary text? Why, and how do you fix it?

> [!check]- Answer & Why  
> **Yes.** `ingest` looks for old records under the *new* path and finds none. The records under `/hr/salaries` are never deleted and still allow `all-staff`. The new restricted records sit beside them.
>
> **Fixes:**
>
> - Use a permanent page ID from the source system as `doc_id`, so a rename still finds the old records.
> - Also handle delete events, and regularly compare the document IDs in the source with those in the index. Remove any that the source no longer has. A deleted page never calls `ingest` on its own.
>
> **The lesson:** stable chunk IDs depend on a stable document ID.

### Retention Anchors

**Decision triggers**

- "Has this chunk changed?" Compare content-hash IDs.
- "Where is this text in the original?" Use the version **and** the span.
- "Permissions changed but the text did not?" Overwrite the record and reuse the vector.

**Invariants (must always be true)**

- Every indexed chunk has a tenant, a document ID, a version, a span, and both permission lists.
- Every chunk comes from one document and carries that document's permissions as of its last ingestion.
- After re-ingestion, the index holds no leftover chunks for that document ID.
- No user sees a chunk that fails `can_read`.

**Error traps**

- Missing permission means **reject**, never public.
- Permissions come from the source system, never from guessing at the text.
- A rejected update must not leave the old records searchable.
- Filter by permission before top-k, not after.
