## Principals, Tenants, and One Authorization Rule

### Advance Organizer

**Where you are.** Your pipeline can split documents into chunks, search them by shared terms (BM25) and by vector closeness (dense search), merge and rerank the results, and build a prompt. None of those steps asks whether *this person* may read a given chunk. A salary table can be the most relevant result for someone who must never see it.

**What you already have.**

- **The silent permission leak (ch01.it04):** a system can return a fluent, correct-looking answer built from text the asker was not allowed to read, and no error appears.
- **Chunk records (ch02.it06):** each chunk has a stable ID and a document version, and inherits its document's tenant and access-control list (ACL), the list of who may read it.

**What this unit solves.** You will write **one** function that answers "may this request see this chunk?" and test it on the cases that usually break.

Two terms come first:

- **Authentication** checks *who* is asking.
- **Authorization** decides *what* that asker may read.

> [!question] Entry Prediction  
> A search service receives `{"query": "salary bands", "user_id": "dana", "tenant_id": "acme"}`. The backend runs a flawless ACL check using those two IDs. Dana edits the request to say `"user_id": "lee", "tenant_id": "globex"`. Lee works at a different customer. What happens?
>
> - A. The ACL check notices the switch and refuses.
> - B. Dana receives whatever Lee is allowed to read.
> - C. Dana receives nothing, because Dana is on no Globex list.

> [!check]- Answer & Why  
> **B.** The check never learns that Dana is the one asking. It was told "this is Lee at Globex" and correctly applied Lee's permissions. A flawless rule fed an unverified identity protects nothing. You need to settle *where identity comes from* before *what the rule says*.

### Concrete-to-Abstract Model

#### A grounded case

One assistant serves two customers, Acme and Globex. Each is a **tenant**, a customer whose data is walled off from the others.

| chunk_id | tenant_id | acl | content |
| --- | --- | --- | --- |
| a1 | acme | `group:all-staff` | Acme holiday calendar |
| a2 | acme | `group:hr` | Acme salary bands |
| g1 | globex | `group:all-staff` | Globex holiday calendar |
| a3 | acme | *(field missing)* | Imported board memo |

Dana works at Acme and belongs to the groups `eng` and `all-staff`. Look at `g1`: its ACL names a group Dana belongs to, **by name**. Only the tenant tells the two `all-staff` groups apart.

#### The structure

```mermaid
flowchart TD
    subgraph U["Untrusted: anything the client can edit"]
        B["Request body: user_id, tenant_id, groups"]
        C["Login credential"]
    end
    C --> V{"Server verifies credential"}
    V -- "invalid or absent" --> D["DENY"]
    V -- "valid" --> P["Principal built from server records"]
    B -. "never used as identity" .-> X["Ignored"]
    P --> T{"Chunk tenant present and equal?"}
    K["Chunk record: tenant_id, acl"] --> T
    T -- "no" --> D
    T -- "yes" --> A{"ACL well formed and names this principal?"}
    A -- "no" --> D
    A -- "yes" --> OK["ALLOW"]
```

#### Three ideas in the diagram

1. **Principal:** the verified identity behind a request, made of the user, the user's tenant, and the user's groups. The server builds it. The client does not get to describe it.
2. **Single authorization predicate:** a *predicate* is a function that returns only `True` or `False`. "Single" means every part of the system that needs a permission decision calls this same function. Two hand-written copies of a rule tend to drift apart.
3. **Deny by default:** the answer is `False` unless every required fact is present and matches. A missing field, an empty list, or a strange type never grants access.

#### The invariant

For principal $p$ and chunk $c$:

$$
\text{allow}(p, c) = (t_c = t_p) \ \text{and} \ (I_p \cap A_c \neq \emptyset)
$$

Here $t$ is a tenant ID, $I_p$ is the set of names the principal answers to (`user:dana`, `group:eng`, and so on), $A_c$ is the chunk's ACL, and $\emptyset$ is the empty set. If any of these values is missing or malformed, the result is `False`.

### Worked → Faded Practice + Misconception Repair

#### Worked step 1: build the principal from server records

A **login credential** is proof of a completed login that the client attaches to each request. Below, it is a key into a table of sessions that only the login system writes to. Real credentials are long, hard to guess, and expire.

```python
from dataclasses import dataclass

@dataclass(frozen=True)          # fields cannot be reassigned later
class Principal:
    tenant_id: str
    user_id: str
    groups: frozenset            # a set that cannot be changed

# Server-side data. The client cannot edit either table.
SESSIONS = {"s-9Qx": "dana"}
DIRECTORY = {"dana": {"tenant_id": "acme", "groups": ["eng", "all-staff"]}}

def principal_from_request(headers):
    user_id = SESSIONS.get(headers.get("Authorization"))
    record = DIRECTORY.get(user_id)
    if record is None:
        return None              # no verified identity
    return Principal(record["tenant_id"], user_id,
                     frozenset(record["groups"]))
```

**Why it is written this way:** the function does not even accept the request body. It cannot be fooled by a field it never reads.

Many real systems use a *signed* credential instead, which carries identity facts plus a tamper-evident seal. The client transports it, but the server trusts its contents only after checking the seal and the expiry.

#### Worked step 2: write the predicate

```python
def is_text(value):
    return isinstance(value, str) and value.strip() != ""

def can_read(principal, chunk):
    # Gate 1: a complete, verified principal
    if not isinstance(principal, Principal):
        return False
    if not (is_text(principal.tenant_id) and is_text(principal.user_id)
            and isinstance(principal.groups, frozenset)):
        return False

    # Gate 2: same tenant
    tenant = chunk.get("tenant_id")
    if not is_text(tenant) or tenant != principal.tenant_id:
        return False

    # Gate 3: a well-formed ACL
    acl = chunk.get("acl")
    if not isinstance(acl, list) or not all(isinstance(e, str) for e in acl):
        return False

    # Gate 4: at least one name in common
    mine = {"user:" + principal.user_id}
    for group in principal.groups:
        mine.add("group:" + group)
    return len(mine.intersection(acl)) > 0
```

| Gate | Failure it prevents |
| --- | --- |
| 1 | An anonymous or half-built request being treated as someone |
| 2 | `group:all-staff` at Globex matching `all-staff` at Acme |
| 3 | A text value such as `"group:engineering"` being accepted as a list. A looser test, `"group:eng" in acl`, would match it as a substring |
| 4 | Access without being named. The `user:` and `group:` prefixes also stop a user called `hr` from matching the group `hr` |

#### Worked step 3: trace Dana across the four chunks

| Chunk | Tenant gate | ACL gates | Result |
| --- | --- | --- | --- |
| a1 | acme = acme | `all-staff` matches | **allow** |
| a2 | acme = acme | Dana is not in `hr` | deny |
| g1 | globex ≠ acme | not reached | deny |
| a3 | acme = acme | ACL missing | deny |

Denying `a3` may annoy someone who needed that memo. That is a visible problem that someone can report and fix by repairing the metadata. Allowing it could leak board material without anyone noticing.

#### Worked step 4: test the edges

Start from one chunk that *should* be allowed, then change one thing per case.

```python
dana = Principal("acme", "dana", frozenset({"eng", "all-staff"}))
base = {"tenant_id": "acme", "acl": ["group:eng"]}

# {**base, "acl": []} means: copy base, then replace the acl field
CASES = [
    ("group match",        dana, base, True),
    ("direct user match",  dana, {**base, "acl": ["user:dana"]}, True),
    ("wrong group",        dana, {**base, "acl": ["group:hr"]}, False),
    ("wrong tenant",       dana, {**base, "tenant_id": "globex"}, False),
    ("tenant missing",     dana, {"acl": ["group:eng"]}, False),
    ("acl missing",        dana, {"tenant_id": "acme"}, False),
    ("acl empty",          dana, {**base, "acl": []}, False),
    ("acl is a string",    dana, {**base, "acl": "group:engineering"}, False),
    ("user/group mix-up",  dana, {**base, "acl": ["group:dana"]}, False),
    ("no principal",       None, base, False),
]

failures = 0
for name, who, chunk, expected in CASES:
    got = can_read(who, chunk)
    if got != expected:
        failures += 1
        print("FAIL", name, "expected", expected, "got", got)
print(len(CASES) - failures, "of", len(CASES), "passed")
```

Keep the two `True` cases. Without them, a function that always returns `False` would pass every test.

#### Faded step: a second source format

Your corpus is mixed. A wiki exports permissions under different field names. Do **not** write a second predicate. Convert the records into the same shape during ingestion, the offline path.

> [!question] Fill blanks A–D
>
> 
>
```python
def normalize_wiki_record(raw):
    acl = []
    for user in raw.get("reader_users", ____):      # A
        acl.append("user:" + user)
    for group in raw.get("reader_groups", ____):    # B
        acl.append(____)                            # C
    return {"chunk_id": raw["chunk_id"],
            "tenant_id": raw.get("space_owner", ____),  # D
            "acl": acl,
            "text": raw["text"]}
```

> [!check]- Answer & Why  
> **A:** `[]` **B:** `[]` **C:** `"group:" + group` **D:** `None`
>
> Absent reader fields produce an empty ACL, which `can_read` denies. Writing `["all-staff"]` at B would turn "we do not know who may read this" into "everyone may". At D, a default such as `"acme"` would hand unlabeled documents to a real customer.
>
> Also count and report records that end up with an empty ACL or no tenant, so that denial does not stay unexplained.

#### Misconception repair: "The client sent the tenant ID, so we can use it"

**Why it feels right:** your own app fills in that field, and the screen offers no way to change it.

**Why it is wrong:** the server receives bytes, not your app. Anyone with a valid login can write their own program and send any field values. Knowing an ID, even a long random one, does not prove that it belongs to you.

**Repair:** treat client-sent identity fields as *claims*. Use identity only after verification, and take tenant and groups from a verified source.

The same applies to the language model. A prompt line such as "do not reveal HR data" is not an access rule. No chunk should enter the prompt unless `can_read` returned `True` for it.

#### What this changes in your diagnosis

Relevance and permission are separate questions. BM25 scores, cosine similarity, fused ranks, and reranker scores say nothing about who may read a chunk. So before blaming retrieval quality, check the permission decision for the gold chunk (the one holding the needed evidence).

| Trace shows | Where to look |
| --- | --- |
| Denied, but the user should have access | Permission metadata, directory, or predicate |
| Denied, and correctly so | Nothing to fix; the system should say it lacks evidence |
| Allowed, but never a candidate | Recall or chunking |
| A candidate, but cut before the prompt | Ranking or context budget |
| In the prompt, but the answer is wrong | Generation |

A correct predicate also does not settle **when** to call it. If you filter only after taking the top k, forbidden chunks may already have used up places that allowed chunks needed. The next unit measures that loss.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causal chain  
> Old documents without a `tenant_id` have vanished from search. A teammate "fixes" the tenant gate:
>
> 
>
```python
if tenant and tenant != principal.tenant_id:
    return False
```
>
> Who can now read what? Why is this worse than the original complaint?

> [!check]- Answer & Why  
> A missing tenant makes `tenant` equal to `None`, so the condition is skipped and the chunk goes straight to the ACL gates. An unlabeled chunk with `group:all-staff` is now readable by the `all-staff` group of **every** tenant.
>
> The complaint was a loss of availability, which users notice. The change creates a cross-tenant leak, which produces no error. The right fix is to restore the gate, find each old document's true owner, and backfill the metadata. The "tenant missing" test would still pass here because Dana is not in the listed group only if the ACL differs; with `group:eng` it returns `True` and **fails**, which is exactly why that case exists.

> [!question] 2. Apply it to a new situation  
> A consultant belongs to both Acme and Globex. The app has a workspace switcher that sends `requested_tenant`. The directory now stores groups per tenant:
>
> 
>
```python
DIRECTORY = {"sam": {"acme": ["eng"], "globex": ["hr"]}}
```
>
> Write the function that builds the principal from a verified `user_id` and the requested tenant. Name one test it needs.

> [!check]- Answer & Why
>
> 
>
```python
def principal_for(user_id, requested_tenant):
    memberships = DIRECTORY.get(user_id, {})
    if requested_tenant not in memberships:
        return None
    return Principal(requested_tenant, user_id,
                     frozenset(memberships[requested_tenant]))
```
>
> The client may **choose among** tenants, but the server **confirms** membership before using the choice. `user_id` must still come from the verified credential.
>
> Take only the selected tenant's groups. Combining them would give Sam `hr` rights inside Acme, where Sam has none.
>
> Useful tests: a non-member tenant returns `None`; Sam working in Acme cannot read an Acme chunk restricted to `group:hr`.

### Retention Anchors

**Core primitives**

- **Principal:** verified user, tenant, and groups, built by the server.
- **Predicate:** one `can_read(principal, chunk)` that returns `True` or `False`.
- **Deny by default:** every grant needs positive evidence.

**Causal edges**

- Unverified identity → a correct rule protects the wrong person.
- Missing tenant gate → identical group names cross customer walls.
- Permissive defaults → metadata gaps become silent leaks.
- Strict defaults → metadata gaps become visible missing results.

**Boundary conditions**

- The predicate is only as correct as its inputs. Copied ACLs and cached group lists have a staleness window, so a revoked permission can linger until they refresh.
- This rule only expresses "these users and groups may read." If a source also has explicit blocks ("all staff except contractors"), do not drop the exception. Leave the ACL empty until the rule can express it.
- The rule decides access. It does not decide where in the query path the call happens.
