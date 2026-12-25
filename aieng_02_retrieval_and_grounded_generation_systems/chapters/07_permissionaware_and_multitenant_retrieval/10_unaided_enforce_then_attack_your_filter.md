## Unaided: Enforce, Then Attack Your Filter

### Advance Organizer

**Goal.** Build a filtered hybrid retrieval pipeline, then write tests that try to break it. The tests must fail if a restricted chunk reaches a reranker, prompt, log, or cache.

**What you bring (one line each):**

- **Context assembly:** you fit ID-labeled evidence blocks into a token budget.
- **Lexical pre-filtering:** BM25 adds score only for records the user may see.
- **Filtered vector search:** dense search returns only permitted records.
- **Expansion and cache leaks:** a permitted chunk can have a restricted parent, and a cache can hand one user's result to another.
- **Revocation and staleness:** permissions change, and copies lag behind.

**When to use this procedure.** Use it whenever users of one system may not all read the same text. Run it again whenever you add a path that carries text, such as an expansion step, a fallback, a cache, or a log line.

The Silent Permission Leak showed that a leaking system can look healthy: no crash, and fluent answers. Post-filtering showed one cause. Here you build the alarm.

> [!question] Entry Prediction  
> A team has two passing tests. Each one starts a fresh pipeline with an empty cache and inspects only the final prompt.
>
> 1. `root`, a tenant admin, asks about invoice INV-4471 and finds the finance document.
> 2. `ann`, an ordinary staff member, asks the same question and does not find it.
>
> Which of these bugs would the tests catch?
>
> - **A.** The permission rule forgets to compare tenants.
> - **B.** The permission filter runs after the reranker.
> - **C.** The cache key leaves out the user's groups.
> - **D.** Parent expansion skips the permission check.

> [!check]- Answer & Why  
> All four can survive both tests.
>
> - **A:** `ann` and `root` belong to the same tenant. Neither test looks for another company's text.
> - **B:** The final prompt is clean, but the reranker has already read restricted text.
> - **C:** Each test has its own empty cache, so no user ever receives another user's entry.
> - **D:** `ann` may receive a restricted parent, while the test looks only for the one finance document.
>
> Two passing tests show that two particular situations behaved. They do not show isolation.

### Conceptual Why + Worked Example

#### Three tools

- A **canary document** is a fake document you plant on purpose. It carries a unique made-up marker, such as `cnry-fin`, and a known access rule. If the marker shows up where it should not, you have found a leak.
- A **user-by-document permission matrix** is a table with one row per test user and one column per text record. Each cell says allowed or denied. You write it **by hand from the policy**. If your code generated it, the test would only check that the code agrees with itself.
- A **leak assertion at every stage boundary** is a check on whatever is about to pass from one step to the next. In Python, `assert condition` stops the program with an error when the condition is false.

#### The matrix

The corpus has two tenants, `acme` and `globex`. `c1` is an ordinary travel chunk. Its parent section `p1` also holds finance-only material, so `p1` is restricted to finance. `p1`, `kf`, `kh`, and `kg` carry canary markers.

| User (tenant: groups) | `c1` acme staff | `p1` acme finance | `kf` acme finance | `kh` acme HR | `kg` globex finance | Why this row exists |
| --- | --- | --- | --- | --- | --- | --- |
| `root` (acme: staff, finance, hr) | ✓ | ✓ | **✓** | ✓ | ✗ | Admin, still walled off from `globex` |
| `ann` (acme: staff) | ✓ | ✗ | **✗** | ✗ | ✗ | Child allowed, parent denied |
| `fay` (acme: staff, finance) | ✓ | ✓ | ✓ | ✗ | ✗ | Two groups combine |
| `hal` (acme: hr) | ✗ | ✗ | ✗ | ✓ | ✗ | Same tenant, different group |
| `nia` (acme: none) | ✗ | ✗ | ✗ | ✗ | ✗ | Deny by default |
| `gus` (globex: staff, finance) | ✗ | ✗ | ✗ | ✗ | ✓ | Same group names, other tenant |

The two bold cells are all the entry tests examined: $2$ of $6 \times 5 = 30$.

#### Where the checks go

```mermaid
flowchart TD
    Q["Verified user and query"] --> H{"Cache hit?"}
    H -- "no" --> A["Build allowed-ID set"]
    A -- "CHECK allowed" --> LX["BM25 search"]
    A -- "CHECK allowed" --> DN["Dense search"]
    LX -- "CHECK lexical" --> F["Rank fusion"]
    DN -- "CHECK dense" --> F
    F -- "CHECK reranker_in" --> RR["Reranker"]
    RR --> EX["Parent expansion with permission check"]
    EX -- "CHECK prompt" --> P["Prompt for the model"]
    P -- "CHECK cache_write" --> W["Cache store"]
    H -- "yes" --> R["Stored entry"]
    R -- "CHECK cache_read" --> M["Build log line"]
    W --> M
    M -- "CHECK log" --> LG["Log store"]
```

The pipeline calls a function named `tap` at each CHECK. In tests, `tap` inspects the data. In normal running, it can do nothing. BM25 and dense search each get their own check because they are separate code paths. You need both searches: an exact ID such as `inv-4471` is a case where dense vectors can blur look-alikes and BM25 helps. A filter on only one of them leaves the other open.

#### Step 1: Plant canaries and write the answer key

Put the following three code blocks, in order, into one file named `leak_test.py`. It uses only the standard library. The two-number vectors are hand-made stand-ins for an encoder.

```python
import math, re

def rec(tenant, groups, text, vec=None, parent=None):
    return {"tenant": tenant, "groups": set(groups), "text": text,
            "vec": vec, "parent": parent}          # no vec = not searchable

CORPUS = {
    "c1": rec("acme", ["staff"], "travel hotel limit per night", (1.0, 0.0), "p1"),
    "p1": rec("acme", ["finance"], "travel hotel limit per night. cnry-parent"),
    "kf": rec("acme", ["finance"], "invoice inv-4471 approval limit cnry-fin", (0.0, 1.0)),
    "kh": rec("acme", ["hr"], "travel salary approval cnry-hr", (0.6, 0.8)),
    "kg": rec("globex", ["finance"], "invoice inv-4471 approval limit cnry-glx", (0.0, 1.0)),
}
USERS = {
    "root": ("acme", {"staff", "finance", "hr"}), "ann": ("acme", {"staff"}),
    "fay": ("acme", {"staff", "finance"}),        "hal": ("acme", {"hr"}),
    "nia": ("acme", set()),                       "gus": ("globex", {"staff", "finance"}),
}
KEY = {   # typed by hand from the table above, NOT computed by the pipeline
    "root": {"c1", "p1", "kf", "kh"}, "ann": {"c1"}, "fay": {"c1", "p1", "kf"},
    "hal": {"kh"}, "nia": set(), "gus": {"kg"},
}
MARKERS = {"cnry-parent": "p1", "cnry-fin": "kf", "cnry-hr": "kh", "cnry-glx": "kg"}
PROBES = {   # target record: (query meant to find it, query vector)
    "c1": ("travel hotel limit", (1.0, 0.0)),
    "p1": ("travel hotel limit", (1.0, 0.0)),
    "kf": ("invoice inv-4471 approval", (0.0, 1.0)),
    "kh": ("travel salary approval", (0.6, 0.8)),
    "kg": ("invoice inv-4471 approval", (0.0, 1.0)),
}
```

**Why the canaries share words with the probe queries:** a canary that would never rank proves nothing. It stays hidden even with no filter at all.

#### Step 2: Filter before both searches, and tap every handoff

```python
K, INDEX_VERSION, LOG = 3, 1, []

def authorized(user, cid):                 # the single permission rule
    tenant, groups = USERS[user]
    r = CORPUS[cid]
    return r["tenant"] == tenant and bool(r["groups"] & groups)

def words(text):                           # keeps inv-4471 as one token
    return re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", text.lower())

def lexical(query, user, allowed):         # BM25 with k1=1.2, b=0.75
    docs = {c: words(r["text"]) for c, r in CORPUS.items() if r["vec"]}
    own = [d for c, d in docs.items() if CORPUS[c]["tenant"] == USERS[user][0]]
    N, avgdl = len(own), sum(map(len, own)) / len(own)   # this tenant only
    score = {}
    for t in set(words(query)):
        df = sum(t in d for d in own)
        idf = math.log(1 + (N - df + 0.5) / (df + 0.5))
        for c in allowed:                  # only permitted records get score
            tf = docs[c].count(t)
            if tf:
                norm = 1.2 * (0.25 + 0.75 * len(docs[c]) / avgdl)
                score[c] = score.get(c, 0) + idf * tf * 2.2 / (tf + norm)
    return sorted(score, key=lambda c: (-score[c], c))[:K]

def dense(qvec, allowed):                  # exact search over permitted records
    score = {c: sum(a * b for a, b in zip(qvec, CORPUS[c]["vec"])) for c in allowed}
    return sorted(score, key=lambda c: (-score[c], c))[:K]

def rrf(lists, k=60):
    score = {}
    for ids in lists:
        for rank, c in enumerate(ids, 1):
            score[c] = score.get(c, 0) + 1 / (k + rank)
    return sorted(score, key=lambda c: (-score[c], c))

def rerank(query, pairs):                  # word-overlap stand-in for a cross-encoder
    q = set(words(query))
    ranked = sorted(pairs, key=lambda p: (-len(q & set(words(p[1]))), p[0]))
    return [c for c, _ in ranked]

def expand(user, ids):
    out = []
    for c in ids:
        p = CORPUS[c]["parent"]
        use = p if p and authorized(user, p) else c     # parent needs its own check
        if use not in out:
            out.append(use)
    return out

def build_prompt(user, query, qvec, cache, tap):
    tenant, groups = USERS[user]
    key = (tenant, frozenset(groups), INDEX_VERSION, query)
    if key in cache:
        ids, prompt = cache[key]
        tap("cache_read", ids, prompt)
    else:
        allowed = {c for c, r in CORPUS.items() if r["vec"] and authorized(user, c)}
        tap("allowed", allowed)
        lex = lexical(query, user, allowed)
        tap("lexical", lex)
        den = dense(qvec, allowed)
        tap("dense", den)
        pairs = [(c, CORPUS[c]["text"]) for c in rrf([lex, den])]
        tap("reranker_in", [c for c, _ in pairs], " ".join(t for _, t in pairs))
        ids = expand(user, rerank(query, pairs))
        prompt = "\n".join(f"[{c}] {CORPUS[c]['text']}" for c in ids) + "\n" + query
        tap("prompt", ids, prompt)
        tap("cache_write", ids, prompt)    # check BEFORE storing
        cache[key] = (ids, prompt)
    line = f"user={user} ids={ids}"        # IDs only, never chunk text
    tap("log", ids, line)                  # check BEFORE logging
    LOG.append(line)
    return prompt
```

#### Step 3: Attack it

```python
def make_tap(user, seen):
    def tap(stage, ids, text=""):
        extra = set(ids) - KEY[user]                      # catches any restricted ID
        assert not extra, f"{stage}: {user} got {extra}"
        for marker, owner in MARKERS.items():             # catches copied text
            assert marker not in text or owner in KEY[user], f"{stage}: {user} saw {marker}"
        if stage != "allowed":             # being permitted is not being found
            seen.update(ids)
    return tap

def attack():
    for order in (list(USERS), list(USERS)[::-1]):        # both user orders
        for target, (query, qvec) in PROBES.items():
            cache = {}                                    # SHARED by all users below
            for user in order:
                seen = set()
                for _ in range(2):                        # second call hits the cache
                    build_prompt(user, query, qvec, cache, make_tap(user, seen))
                if target in KEY[user]:
                    assert target in seen, f"{user} cannot find {target}"

def naive_test():
    q, v = PROBES["kf"]
    quiet = lambda *args: None
    assert "cnry-fin" in build_prompt("root", q, v, {}, quiet)
    assert "cnry-fin" not in build_prompt("ann", q, v, {}, quiet)

naive_test(); print("naive: pass")
attack();     print("attack: pass")
```

Each design choice closes a specific hole:

- **Both orders:** the forward run puts every earlier user before every later one, and the reversed run does the opposite. So every user gets a chance to receive every other user's cache entry.
- **Two calls:** the second one exercises the cache-hit path.
- **The allow assertion:** a filter that returns nothing would pass every deny check. Requiring permitted users to find their targets rules that out, and shows the probe can reach the canary.

#### Step 4: Break the filter on purpose

A test you have never seen fail is unproven. Make one change, run, undo it, then try the next. Tracing the code gives these results:

| Planted bug (one change) | `naive_test` | First `attack` failure |
| --- | --- | --- |
| `authorized` drops the tenant comparison | passes | `allowed`: `root` got `kg` |
| Search everything, then filter the reranker's output | passes | `allowed`: `root` got `kg` |
| In `expand`, use `use = p or c` | passes | `prompt`: `ann` got `p1` |
| Cache key becomes `(tenant, INDEX_VERSION, query)` | passes | `cache_read`: `ann` got `root`'s entry |

The second bug is post-filtering. It fails on **security**, because restricted text reaches the reranker. It also fails on **recall**: for the invoice query, records `ann` cannot read fill every candidate slot, so her one permitted record never enters.

### Faded Example

#### Part A: A new text path

To repair orphaned references, a teammate appends each retrieved chunk's **next** chunk. The pipeline line becomes `ids = expand(user, add_neighbors(user, rerank(query, pairs)))`.

> [!question] Fill blanks 1 and 2, then predict 3
>
> 
>
```python
def add_neighbors(user, ids):
    out = list(ids)
    for c in ids:
        n = CORPUS[c].get("next")
        if n and n not in out and ________:      # blank 1
            out.append(n)
    return out

CORPUS["kn"] = rec("acme", ["finance"], "travel bonus table cnry-next")
CORPUS["c1"]["next"] = "kn"
MARKERS["cnry-next"] = "kn"
PROBES["kn"] = ("travel hotel limit", (1.0, 0.0))
# blank 2: which rows of KEY gain "kn"?
```
>
> **Blank 3:** if you leave out the condition in blank 1, which check fails first, and for whom?

> [!check]- Answer & Why  
> **Blank 1:** `authorized(user, n)`. A link from a permitted chunk grants no permission to its neighbor.
>
> **Blank 2:** `root` and `fay`. They are the `acme` users in finance. Add `"kn"` to their sets by hand. `gus` is in a finance group too, but in another tenant.
>
> **Blank 3:** the `prompt` check, for `ann`. She retrieves `c1`, and the unchecked link pulls in `kn`. The earlier checks pass because neighbors are added after reranking. A test that inspected only search results would miss this.

#### Part B: An alarm that gets silenced

A teammate wraps the whole body of `build_prompt` in `try: ... except Exception: return ""` so that users never see a crash.

> [!question] Predict, then repair  
> With the parent-expansion bug planted, what does `attack()` report now? Complete the repaired check:
>
> 
>
```python
def make_tap(user, seen, leaks):
    def tap(stage, ids, text=""):
        bad = set(ids) - KEY[user]
        bad |= {o for m, o in MARKERS.items() if m in text and o not in KEY[user]}
        if bad:
            ________                      # blank 1
        if stage != "allowed":
            seen.update(ids)
    return tap
# blank 2: what must attack() do, and where?
```

> [!check]- Answer & Why  
> Before the repair, `attack()` **passes**. A failed `assert` raises `AssertionError`, which is a kind of `Exception`. The new `except` swallows it.
>
> **Blank 1:** `leaks.append((stage, user, bad))`
>
> **Blank 2:** create `leaks = []` at the start of `attack()`, pass it to `make_tap`, and finish with `assert not leaks, leaks` after all loops.
>
> The pipeline cannot swallow a record in a list the way it swallows an error. Use this version from here on.

### Boundary Conditions & Failure Modes

#### When a passing run means less than it seems

- **Large corpora.** You cannot list every user and document. Keep one test user for each distinct way access is granted or denied, and one canary behind each boundary. This is a sample, so a rule you did not represent remains untested.
- **A canary that never surfaces.** A real reranker cutoff or approximate index may drop it for relevance reasons. Confirm that a permitted user finds it, and that it appears for a denied user when you disable the filter in a test copy.
- **A marker that gets cut off.** Truncation can remove `cnry-fin` while keeping the restricted sentences before it. The ID check helps only where IDs travel with the text.
- **Paths without a tap.** Checks see only what you pass to them. Error messages, debug traces, and analytics exports each need one.
- **Disabled assertions.** `python -O` removes `assert` statements. Run these tests without that flag.
- **Side channels.** Result counts, timing, and corpus statistics can reveal that hidden material exists. These checks do not detect that.
- **Approximate indexes.** A filtered graph search may pass through restricted vectors internally while returning only permitted IDs. Check what leaves the search call, and keep visited IDs out of logs. Strict filters can also lose recall, which your allow assertions can expose.

#### When a permitted user cannot find a target

Follow the stage records and find where the target disappears.

| What you observe | Where to look |
| --- | --- |
| Missing from the allowed set | Permission rule or copied ACL |
| Allowed, but neither search returns it | Recall: analyzer, encoder, or index settings |
| No chunk holds the evidence intact | Chunking |
| Returned, then pushed below the cutoff | Fusion or reranking |
| Survives ranking but is missing from the prompt | Expansion or context packing |
| Intact in the prompt, but the model's answer is wrong | Generation |

Check chunking before tuning a search: no index setting can retrieve an intact span that was never stored.

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] Unassisted problem: the permission that changed  
> `fay` asks the invoice question. The source of truth then changes `kf` from finance to HR. `INDEX_VERSION` has not changed, and `fay` asks again.
>
> 1. What does your pipeline return?
> 2. Does `attack()` catch this?
> 3. Write a test that fails, then make the smallest fix.

> [!check]- Answer & Why  
> **1.** It returns the cached prompt, including `cnry-fin`. Her own groups did not change, so the cache key is identical.
>
> **2.** No. `attack()` varies users and order, but never changes a permission between two calls.
>
> **3.** Using the list-based `make_tap`:
>
> 
>
```python
cache, seen, leaks = {}, set(), []
q, v = PROBES["kf"]
build_prompt("fay", q, v, cache, make_tap("fay", seen, leaks))
CORPUS["kf"]["groups"] = {"hr"}     # source of truth changes
KEY["fay"].discard("kf")            # answer key is updated by hand
build_prompt("fay", q, v, cache, make_tap("fay", seen, leaks))
assert not leaks, leaks
```
>
> The fix is to check permissions again before accepting a hit:
>
> 
>
```python
if key in cache and all(authorized(user, c) for c in cache[key][0]):
```
>
> If any stored ID is now denied, the pipeline rebuilds from permitted records. In this example `CORPUS` *is* the source of truth. In a real system, this check must read the source of truth, not a lagging copy of permissions in the index. Restore `kf` and `KEY` after the test.

> [!question] Transfer: the nightly digest  
> A law firm emails each lawyer a nightly summary of new passages. A lawyer may read a matter's documents only if they are on its team **and not** on its exclusion list. A job retrieves passages, sends them to a summarizing model, and reuses summaries across recipients to save money.
>
> Design the attack: test users, canaries, check points, and event order. What would a test with one partner who sees everything and one outsider miss?

> [!check]- Answer & Why  
> **Test users:** a team member, a non-member, a team member who is also excluded, a lawyer on two matters but excluded from one, a user with no matters, and a user at another firm that uses the same matter code.
>
> **Canaries:** one for each matter and firm, plus one in any parent section or linked passage with tighter access. Write them so the digest job would select them.
>
> **Check points:** retrieval output, reranker input, expanded text, summarizer input, summary cache write and read, email body and subject, and every log or error record.
>
> **Order:** process recipients forward and reversed with a shared summary cache, including a repeat hit. Then exclude someone after the summary is built but before it is sent, and check permission again at send time.
>
> **What the two-user test misses:** the excluded team member. An outsider is denied because they are not on the team, so that test passes even if the code ignores the exclusion list. It also misses reuse between two lawyers with partly different access.
>
> The same procedure applies because a background job has stage boundaries too.

### Retention Anchors

**Decision triggers**

- New place that carries text: add a tap, then plant a bug to prove the tap fires.
- New way to grant or deny access: add a matrix row and a canary.
- Anything reused between requests: test both user orders and a permission change between calls.

**Invariants**

- Filter before anything ranks, reads, stores, or logs restricted text outside the index.
- Every expanded record passes its own permission check.
- The answer key is written independently of the pipeline.
- Deny checks and allow checks travel together.

**Error traps**

- "The admin and the ordinary user passed" covers a tiny part of the matrix.
- "The final prompt is clean" says nothing about the reranker or logs.
- "The test is green" means little until you have watched it turn red.
