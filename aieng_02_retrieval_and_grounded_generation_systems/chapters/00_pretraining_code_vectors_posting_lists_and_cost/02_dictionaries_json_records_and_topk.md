## Dictionaries, JSON Records, and Top-k

### Advance Organizer

**Goal.** Load documents from a file, keep only those a user may read, add up a score for each one, and return the best `k` in the same order on every run.

**From ch00.it01 (Blank-File Code).** You can write a function that walks a list, keeps a running total, and returns it. Here the single total becomes one total per document.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Record | The stored facts about one document |
| ID | A name that belongs to one record and never changes |
| Metadata | Facts *about* a document, such as its kind or who may read it |
| Access control | The rule for who may read what |
| Query | What the user is searching for |
| Top-k | The `k` highest-ranked results (top-2 means the best two) |

**When this applies.** Use this procedure when a program must pick a few items from many, each item has an identity, and some items may be off limits. To keep the focus on these steps, the scoring rule here is deliberately simple: **one point for each query word found in a document's tags** (a tag is a short label attached to a document).

### The situation

A company keeps six documents of different kinds. The user belongs to the groups `all-staff` and `eng`, and searches for `salary`, `leave`, `parental`.

| ID (in file order) | Kind | Tags | Who may read |
| --- | --- | --- | --- |
| HR-07 | table | salary, leave, parental | hr |
| HR-09 | memo | salary, leave, parental | hr |
| HR-02 | policy | leave, parental | all-staff |
| ENG-04 | runbook | deploy, rollback | eng |
| HR-01 | policy | leave, vacation | all-staff |
| FAQ-03 | faq | leave, holiday | all-staff, contractor |

> [!question] Entry Prediction  
> A program scores all six documents, keeps the best 2, and **then** deletes any the user may not read. What does the user see?

> [!check]- Answer & Why  
> **Nothing.** HR-07 and HR-09 each score 3, so they take both places. Both are for `hr` only, so both are deleted.
>
> - **Lost results:** HR-02 scores 2 and the user may read it, but it was cut before the permission check ran.
> - **Security risk:** restricted records went through scoring and ranking. Any printout or later step placed before the deletion can expose them. A strangely short result can also hint that hidden documents match the query.
>
> Asking for more results only postpones the problem, because enough restricted matches can fill any fixed number of places. The fix is to **filter first, then rank**.

### Conceptual Why + Worked Example

The procedure has four moves, followed by one complete program.

```mermaid
flowchart TD
    A["corpus.json: text on disk"] --> B["Load: a list of records"]
    B --> C["by_id: each ID points to its record"]
    C --> D{"Do user groups and allowed groups share a name?"}
    D -- "No" --> X["Left out before scoring"]
    D -- "Yes" --> E["Add up a score for each ID"]
    E --> F["Sort: higher score first, then ID"]
    F --> G["Keep the first k"]
```

#### Move 1: Load records from a file

**JSON** is a way of writing data as text. Square brackets `[ ]` hold a list. Curly braces `{ }` hold named fields. Save this as `corpus.json`:

```json
[
  {"id": "HR-07",  "kind": "table",   "tags": ["salary", "leave", "parental"], "allowed_groups": ["hr"]},
  {"id": "HR-09",  "kind": "memo",    "tags": ["salary", "leave", "parental"], "allowed_groups": ["hr"]},
  {"id": "HR-02",  "kind": "policy",  "tags": ["leave", "parental"],           "allowed_groups": ["all-staff"]},
  {"id": "ENG-04", "kind": "runbook", "tags": ["deploy", "rollback"],          "allowed_groups": ["eng"]},
  {"id": "HR-01",  "kind": "policy",  "tags": ["leave", "vacation"],           "allowed_groups": ["all-staff"]},
  {"id": "FAQ-03", "kind": "faq",     "tags": ["leave", "holiday"],            "allowed_groups": ["all-staff", "contractor"]}
]
```

Python's `json.load` turns that text into a list. Each `{ }` becomes a **dictionary**: a collection where you give a **key** (a name) and get back its **value**.

#### Move 2: Look up by ID, never by position

It is tempting to remember a document as "number 1 in the list." Positions count from 0, and they shift when the list changes:

```python
records = [{"id": "HR-07"}, {"id": "HR-02"}]
saved_position = 1                      # we meant HR-02
records.insert(0, {"id": "NEW-01"})     # a new document arrives at the front
print(records[saved_position]["id"])    # prints HR-07, a restricted document
```

No error appears. The program silently hands back the wrong document.

So we build a dictionary whose keys are IDs. Then `by_id["HR-02"]` finds that record wherever it sat in the file. Asking for a missing key with square brackets stops the program with a `KeyError`. The form `scores.get(key, 0)` returns `0` instead, which is useful for starting a running total.

#### Move 3: Check permission with set intersection

A **set** is a collection with no duplicates and no order you should rely on. The **intersection** of two sets, written `&`, contains only the items found in both.

```python
user = {"all-staff", "eng"}
print(user & {"hr"})                      # set()           nothing shared: deny
print(user & {"all-staff", "contractor"}) # {'all-staff'}   something shared: allow
```

In an `if` statement, an empty set counts as false and a non-empty set counts as true. So `if user & allowed:` reads as "if they share at least one group."

The same operation does our scoring: the query words intersected with a document's tags are the words that matched.

#### Move 4: Sort explicitly, and break ties

A dictionary does **not** arrange itself by score. It remembers the order in which keys were first added:

```python
scores = {}
scores["HR-01"] = 1
scores["FAQ-03"] = 1
scores["HR-02"] = 2
print(list(scores))   # ['HR-01', 'FAQ-03', 'HR-02']   the best one is last
```

You must sort. `sorted` returns a new ordered list, and `key=` names a function that says what to compare for each item. Our function returns a **tuple** (a fixed pair in parentheses). Python compares the first parts, and looks at the second parts only if the first are equal.

```python
def rank_key(item):
    doc_id, score = item        # unpack the pair into two names
    return (-score, doc_id)
```

- `-score`: sorting goes from small to large, so the minus sign puts high scores first.
- `doc_id`: equal scores are ordered alphabetically by ID. This is the **tie-break**.

Without a tie-break, tied items keep the order in which they were added. Reordering the file could then change which document makes the cut.

#### The complete program

Save this as `search.py` in the same folder as `corpus.json`, and run it from that folder.

```python
import json  # Python's built-in JSON reader

def load_by_id(path):
    with open(path, encoding="utf-8") as f:    # opens the file, closes it afterwards
        records = json.load(f)
    by_id = {}
    for record in records:
        doc_id = record["id"]
        if doc_id in by_id:                    # a repeat would overwrite silently
            raise ValueError("duplicate ID: " + doc_id)   # stop with a message
        if not isinstance(record["allowed_groups"], list):  # must be a list
            raise ValueError("allowed_groups must be a list: " + doc_id)
        by_id[doc_id] = record
    return by_id

def readable_ids(by_id, user_groups):
    allowed = []
    for doc_id, record in by_id.items():       # items() gives (key, value) pairs
        if set(user_groups) & set(record["allowed_groups"]):
            allowed.append(doc_id)
    return allowed

def score_docs(by_id, doc_ids, query_words):
    scores = {}
    for doc_id in doc_ids:                     # only permitted IDs arrive here
        shared = set(query_words) & set(by_id[doc_id]["tags"])
        for word in shared:                    # running total, one per ID
            scores[doc_id] = scores.get(doc_id, 0) + 1
    return scores

def rank_key(item):
    doc_id, score = item
    return (-score, doc_id)

def top_k(scores, k):
    ordered = sorted(scores.items(), key=rank_key)
    return ordered[:k]                         # [:k] takes the first k items

by_id = load_by_id("corpus.json")
allowed = readable_ids(by_id, ["all-staff", "eng"])
scores = score_docs(by_id, allowed, ["salary", "leave", "parental"])
print(top_k(scores, 2))
```

**Output:** `[('HR-02', 2), ('FAQ-03', 1)]`

**Trace**

| Step | Result | Why |
| --- | --- | --- |
| Permission filter | HR-02, ENG-04, HR-01, FAQ-03 | HR-07 and HR-09 share no group with the user |
| Scoring | HR-02: 2, HR-01: 1, FAQ-03: 1 | ENG-04 matched nothing, so it gets no entry |
| Sorting | HR-02, FAQ-03, HR-01 | FAQ-03 and HR-01 tie, and `F` comes before `H` |
| Cut at 2 | HR-02, FAQ-03 | The tie-break decided the second place |

### Faded Example

Now two searches each report `(ID, points)` pairs: one looked at titles and one at body text. Points for the same ID must be added together. The user belongs to `support`.

```python
by_id = {
    "OPS-2": {"allowed_groups": ["ops"]},
    "OPS-5": {"allowed_groups": ["ops", "support"]},
    "PUB-1": {"allowed_groups": ["support"]},
    "SEC-9": {"allowed_groups": ["security"]},
}
title_hits = [("SEC-9", 5), ("PUB-1", 2), ("OPS-5", 1)]
body_hits  = [("OPS-5", 2), ("SEC-9", 4), ("OPS-2", 1), ("PUB-1", 1)]

def combine(by_id, hit_lists, user_groups):
    scores = {}
    for hits in hit_lists:
        for doc_id, points in hits:
            record = by_id[____]                                     # (A)
            if set(user_groups) ____ set(record["allowed_groups"]):  # (B)
                scores[doc_id] = scores.get(doc_id, ____) + ____     # (C), (D)
    return scores

def rank_key(item):
    doc_id, score = item
    return (____, ____)                                              # (E), (F)
```

> [!question] Fill the blanks  
> Complete (A) to (F). Then predict `sorted(combine(by_id, [title_hits, body_hits], ["support"]).items(), key=rank_key)[:2]`.

> [!check]- Answer & Why
>
> - **(A)** `doc_id`: the ID connects a hit to its permission facts.
> - **(B)** `&`: one shared group is enough to allow reading.
> - **(C)** `0`: an ID seen for the first time starts its total at zero.
> - **(D)** `points`: this adds this hit's points, not just 1.
> - **(E)** `-score`: higher totals come first.
> - **(F)** `doc_id`: ties are ordered by ID.
>
> **Result:** `[('OPS-5', 3), ('PUB-1', 3)]`
>
> PUB-1 gets 2 + 1, and OPS-5 gets 1 + 2. PUB-1 was added to the dictionary first, but the tie-break puts OPS-5 first. SEC-9 has the most raw points and never enters the dictionary, because this user may not read it.

### Boundary Conditions & Failure Modes

#### Permission data

| Failure | What happens | Defense |
| --- | --- | --- |
| Two records share an ID | The later one replaces the earlier one, including its permissions | Check before storing |
| `allowed_groups` is missing | `record["allowed_groups"]` raises `KeyError` | Let it stop. Never default to a public group |
| Groups are plain text, not a list | `set("hr")` becomes the letters `h`, `r` | Require lists on both sides |
| `"HR"` versus `"hr"` | They do not match | Agree on one spelling when data is saved |

The plain-text case can leak. If both sides are text, `set("contractor") & set("hr")` contains `r`, so a contractor passes the HR check. The program above checks the record side. A real system must check the user's groups too.

#### Ranking and loading

- **Fewer than `k` matches:** you get a shorter list. Do not pad it with documents the user may not read.
- **Negative `k`:** `ordered[:-1]` returns everything except the last item. Reject values below 0.
- **Decimal scores:** `0.1 + 0.2` gives `0.30000000000000004`, which does not tie with `0.3`. The tie-break applies only to exactly equal numbers.
- **IDs sort as text:** `"D-10"` comes before `"D-9"`. The order is still repeatable, but it is not numeric order.
- **Mixed kinds of document:** optional facts can use `record.get("title", "")`. Required facts such as `id` and `allowed_groups` should use square brackets so that gaps are noticed.
- **Broken file:** an extra comma after the last record makes `json.load` stop with a `JSONDecodeError`.

#### Limits of this method

- Tag matching is exact. A search for `pay` does not find `salary`. Better scoring comes later in the course.
- Filtering the search does not protect other routes. If a user can open `by_id["HR-07"]` through a direct link, that route needs the same permission check.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Unassisted problem  
> Write a program from a blank file that loads `tickets.json`, keeps what a `sales` user may read, scores one point per matching label for the query `vpn`, `timeout`, and returns the top 2 with ties broken by ID.
>
> 
>
```json
[
  {"id": "T-9",  "labels": ["vpn", "timeout"],  "readers": ["it"]},
  {"id": "T-10", "labels": ["vpn"],             "readers": ["it", "sales"]},
  {"id": "T-2",  "labels": ["vpn", "password"], "readers": ["sales"]},
  {"id": "T-4",  "labels": ["timeout", "vpn"],  "readers": ["finance"]},
  {"id": "T-7",  "labels": ["timeout", "vpn"],  "readers": ["sales"]}
]
```
>
> Before running it, write down the expected output. Also state what the "rank first, filter afterwards" version would return.

> [!check]- Answer & Why
>
> 
>
```python
import json

def rank_key(item):
    doc_id, score = item
    return (-score, doc_id)

def search(path, user_groups, query_words, k):
    with open(path, encoding="utf-8") as f:
        records = json.load(f)
    scores = {}
    seen = set()                       # IDs already met
    for record in records:
        doc_id = record["id"]
        if doc_id in seen:
            raise ValueError("duplicate ID: " + doc_id)
        seen.add(doc_id)
        if not isinstance(record["readers"], list):
            raise ValueError("readers must be a list: " + doc_id)
        if set(user_groups) & set(record["readers"]):
            for word in set(query_words) & set(record["labels"]):
                scores[doc_id] = scores.get(doc_id, 0) + 1
    return sorted(scores.items(), key=rank_key)[:k]

print(search("tickets.json", ["sales"], ["vpn", "timeout"], 2))
```
>
> **Output:** `[('T-7', 2), ('T-10', 1)]`
>
> - T-10, T-2, and T-7 are readable. T-7 scores 2, and the other two score 1.
> - `"T-10"` comes before `"T-2"` because text is compared one character at a time, and `1` comes before `2`.
> - **Rank first, filter afterwards:** T-4, T-7, and T-9 each score 2. The first two are T-4 and T-7, and filtering leaves only `[('T-7', 2)]`. One permitted result is lost.
>
> Your code may be organized differently. It is correct if it filters before the cut, sorts explicitly, and breaks ties by ID.

> [!question] Transfer: two companies, one system  
> A **tenant** is one customer organization sharing your system with others. Acme and Globex each have a group called `finance` and a document with ID `INV-1`. Each record has `tenant`, `id`, and `allowed_groups`. What goes wrong if you reuse the loader and group check, and how do you fix it?

> [!check]- Answer & Why  
> **Two problems.**
>
> 1. **IDs collide.** With the duplicate check, loading stops. Without it, one company's `INV-1` silently replaces the other's.
> 2. **Group names collide.** An Acme finance user shares the name `finance` with Globex records, so intersection alone allows reading another company's data.
>
> **Fix.** Use the pair `(record["tenant"], record["id"])` as the dictionary key, and check for duplicates of that pair. Require both conditions before scoring:
>
> 
>
```python
same_tenant = record["tenant"] == user_tenant
shared_group = set(user_groups) & set(record["allowed_groups"])
if same_tenant and shared_group:
    ...
```
>
> The new key keeps the two records separate. The tenant test keeps the two companies separate. You need both, since a correct key does nothing to check permission. The duplicate error message must also change, because a pair cannot be joined to text with `+`.

### Retention Anchors

**Decision triggers**

| When you need to... | Use |
| --- | --- |
| Find one record again later | A dictionary keyed by a stable ID |
| Ask whether two groups of names overlap | Set intersection, `&` |
| Total several contributions per document | `scores[id] = scores.get(id, 0) + points` |
| Get the best `k` | `sorted(..., key=rank_key)[:k]` |

**Invariants** (statements that must always stay true)

- Every document that reaches scoring has already passed the permission check.
- One ID refers to exactly one record.
- The same records, user, and query give the same result, even if the file is reordered.

**Error traps**

- "The dictionary keeps my best results first." It keeps the order keys were added.
- "Item 3 is always the same document." Positions shift.
- "Filtering afterwards is just as good." It loses permitted results and lets restricted records travel further than they should.
