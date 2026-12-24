## Stale Permissions and the New-Enemy Problem

### Advance Organizer

**Where this fits.** RBAC, ABAC and ReBAC answer *which rule decides access*. This unit asks a different question: **how old is the data that the rule reads?** A correct rule run on outdated data can still give the wrong answer.

**Refreshers.**

- In ch08.it04 you wrote a relationship check that walks relationship tuples, such as "Bob is a viewer of document X", using a visited set and staying inside one tenant.
- In ch03.it05 you derived the **exposure window**, the time during which something already revoked is still accepted, and weighed the cost of shrinking it.

**Terms used below.**

| Term | Plain meaning |
| --- | --- |
| Commit | The moment a database change is saved for good |
| Cache | A saved copy of an earlier answer, reused to avoid asking again |
| TTL (time to live) | How long a cached copy may be reused |
| Replica | A second copy of a database that serves reads |
| Replication lag | How far a replica is behind the main copy (the *primary*) |
| Snapshot | The data exactly as it stood at one point: every change up to then, none after |

> [!question] Entry Prediction  
> Alice and Bob work at the tenant `northwind`. The service remembers "may Bob view `q3-plan`?" for 60 seconds.
>
> - 10:00:00: Bob opens the document.
> - 10:00:10: Alice removes Bob's access and receives a success response.
> - 10:00:20: Alice adds salary figures to the document.
> - 10:00:30: Bob reloads.
>
> What does Bob see: a refusal, the old text, or the salary figures? Write down your answer and the reason.

> [!check]- Answer & Why  
> **The salary figures**, if the service reuses its cached "allow". The entry is only 30 seconds old, so it is still within its TTL. The content is read fresh, but the permission answer is from before the removal. Alice did things in a safe order, and the system combined them in an unsafe one.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete trace

Bob's access token is genuine and unexpired:

```json
{
  "iss": "https://idp.example",
  "sub": "bob-7f2",
  "aud": "https://api.example/docs",
  "scope": "docs.read",
  "exp": 1798193700
}
```

Authentication succeeds, and it should, because this is Bob. The scope limits what the client app may request. Neither fact says Bob may read *this document now*.

The three requests that matter:

```http
DELETE /t/northwind/docs/q3-plan/viewers/bob      (Alice)
204 No Content

PUT /t/northwind/docs/q3-plan                     (Alice)
{"body": "Q3 plan. Salary bands: ..."}
200 OK

GET /t/northwind/docs/q3-plan                     (Bob)
200 OK
{"body": "Q3 plan. Salary bands: ..."}            <-- leak
```

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant D as Docs service
    participant Z as Permission service and cache
    participant P as Permission store
    B->>D: 10.00.00 GET q3-plan
    D->>Z: May Bob view q3-plan
    Z->>P: Read tuples at version 40
    Z-->>D: Allow, cached for 60 s
    D-->>B: 200 old text
    A->>Z: 10.00.10 Remove Bob
    Z->>P: Delete tuple, store is now version 41
    Note over Z: Cache still says allow (computed at version 40)
    A->>D: 10.00.20 PUT text with salaries
    D-->>A: 200 saved
    B->>D: 10.00.30 GET q3-plan
    D->>Z: May Bob view q3-plan
    Z-->>D: Allow (from cache)
    D-->>B: 200 text with salaries (LEAK)
```

This is the **new-enemy problem**. Bob was trusted when the old text was written, became an outsider, and then received something written *after* that. The name comes from Google's Zanzibar authorization system; its paper describes failures from ignoring the order of permission updates, or applying old permissions to new content. [authzed](https://authzed.com/docs/spicedb/concepts/zanzibar)

#### Step 2: The picture as a grid

Number every change to the permission store: version 40, 41, and so on. Then ask which data each answer combined.

|  | Old text | New text (salaries) |
| --- | --- | --- |
| **Check uses version 40** (Bob listed) | Stale. Bob sees what he could already see | **New-enemy leak** |
| **Check uses version 41** (Bob removed) | Refused | Refused |

The top-left cell may still break a rule about how fast removal must take effect. The top-right cell is worse: it hands over information Bob **never** had a right to see.

#### Step 3: The abstract rule

Two new ideas describe the failure.

- **Decision staleness** is how far behind the current state the data used for a decision is. It can be measured in seconds or in versions. It comes from caches, lagging replicas, search indexes, and claims copied into tokens.
- **Ordering of permission and content changes** is the requirement that if a permission change committed *before* a content change, no reader may get the new content under the old permissions.

The repair is to label each content version with a minimum freshness. Let $z_c$ be the permission version recorded when content version $c$ was saved, and $s$ the version of the snapshot used to check a read.

$$
\text{serve}(u, c) \implies \text{allowed}_s(u, c) \;\land\; s \ge z_c
$$

In words: **never judge access to content using permissions older than that content's label.**

That label is a **consistency token**: a value marking a point in the permission store's change history, sent with a check to say "answer with data at least this new". It is not a login token. It grants nothing and identifies nobody.

Zanzibar calls it a *zookie*. SpiceDB, an open-source system modelled on Zanzibar, calls it a ZedToken. Real tokens are unreadable strings that only the permission service interprets. This unit writes them as integers so you can compare them. [authzed](https://authzed.com/docs/reference/api-consistency)

### First-Principles Mechanism & Misconceptions

#### Worked example: adding the token

**Save path.** Alice's edit is authorized against the newest data, and the version used is stored with the text.

```python
def save_document(tenant, user, doc_id, new_body):
    # No cache: check against the primary and get back its version.
    allowed, version = authz.check_latest(tenant, user, "editor", doc_id)
    if not allowed:
        return 403
    db.execute(
        "UPDATE documents SET body = %s, authz_version = %s "
        "WHERE tenant_id = %s AND id = %s",
        (new_body, version, tenant, doc_id))
    return 200
```

**Read path.** Text and label come from the same row in one query.

```python
def read_document(tenant, user, doc_id):
    row = db.query_one(
        "SELECT body, authz_version FROM documents "
        "WHERE tenant_id = %s AND id = %s", (tenant, doc_id))
    if row is None or not authz.check_fresh(
            tenant, user, "viewer", doc_id, row.authz_version):
        return 404
    return 200, row.body
```

**Inside the permission service.**

```python
def check_fresh(tenant, user, relation, obj, min_version):
    key = (tenant, user, relation, obj)
    entry = cache.get(key)          # (allowed, version, stored_at) or None
    if entry is not None:
        allowed, version, stored_at = entry
        if version >= min_version and now() - stored_at < TTL:
            return allowed
    snapshot = store.snapshot_at_least(min_version)   # None if unavailable
    if snapshot is None:
        return False                                  # fail closed
    allowed = check(snapshot, tenant, user, relation, obj)  # your graph walk
    cache[key] = (allowed, snapshot.version, now())
    return allowed
```

Here `tenant` and `user` come from the verified token and a membership lookup, never from unchecked request fields.

**Why each step works, using the trace:**

1. Alice's removal commits as version 41 **before** she saves.
2. The save asks the primary, so it records a label of at least 41.
3. Bob's read finds a cache entry computed at version 40.
4. Since $40 < 41$, the entry is rejected, even though its TTL has not run out.
5. The service recomputes on data at version 41 or later, finds no tuple for Bob, and refuses.

#### Faded example: your turn

A contractor, Dana, is removed from a project folder in tenant `globex`. That removal commits as version 815. A CI service account (a non-human identity used by the build pipeline) then uploads a new security report into the folder. The cache holds "Dana may view: allow", computed at version 812, 20 seconds old, with a TTL of 300 seconds.

> [!question] Fill in the three blanks
>
> 1. The report's stored label must be at least ____.
> 2. The cached entry is (usable / not usable) because ____.
> 3. The only reachable replica is at version 814 and the primary is down. The service answers ____.

> [!check]- Answer & Why
>
> 1. **815.** The upload happened after the removal, so its label must cover it. Service-account writes need a label just as human writes do, because the leak depends on *when content changed*, not on who changed it.
> 2. **Not usable**, because $812 < 815$. Being young by the clock (20 s of 300 s) does not make it new enough.
> 3. **Deny.** Version 814 does not include the removal. Refusing costs availability for legitimate readers, but answering from 814 would break the invariant.

#### Misconception: "Caching authorization data only affects performance"

> [!question] Predict, then test the claim  
> A teammate says: "The cache returns the same answers as the database, only faster. Whether to use it is a tuning decision." When is that false, and what goes wrong?

> [!check]- Answer & Why  
> **Refute:** it is false from the moment the underlying data changes until the cache stops serving the old answer. During that time the cache and the database give *different* answers. In the trace, this changes who can read salary data, which is a security outcome.
>
> **Repair:** a cache of authorization data is part of the enforcement logic. State how stale each decision may be, enforce that bound, and include the cache in your threat model.

The same applies to a `"groups": ["finance"]` claim inside a signed JWT. That claim is a cached copy of permission data. The signature shows that the issuer wrote it and that nobody altered it, **not** that it is still true. A stateless JWT does not remove the need for current server-side state when removal must take effect before expiry.

#### How long can stale data live?

Suppose a replica lags by at most $L$, a cache entry lives for $T$, hits do not extend it, and nothing deletes it early. A stale entry can be created up to $L$ after the removal, then survive for $T$:

$$
W_{\max} = L + T
$$

With $L = 5$ s and $T = 60$ s, that is **65 seconds**. Lag is often only *observed*, not guaranteed. If nothing enforces $L$, you have no true maximum.

**Why not always check fresh?** At 200 checks per second with 95% served from cache, the store handles 10 per second. Checking fresh every time means 200 per second, 20 times the load, plus extra delay and a harder dependency on the primary. Tokens force fresh work only where a cached answer is older than the content. That cost rises for frequently edited documents.

**Why not just delete the cache entry on removal?** It helps, but the delete message can arrive late or be lost, and one group change may affect many cached answers. A lagging replica can also refill the cache with old data. The token is checked at read time and does not depend on that message.

SpiceDB shows why this needs deliberate design: its checks default to `minimize_latency`, which favors cached data. Its documentation advises storing the token with the application's content and updating it when the resource or its access changes. [authzed](https://authzed.com/docs/reference/api-consistency)

#### Boundary conditions

- **Old content is not protected by this.** Bob may still read unchanged text for up to $W_{\max}$. If that is too long, lower the TTL or check fresh for sensitive documents.
- **Actions need their own rule.** A removed user deleting or exporting data is not covered by a content label. Check writes and high-impact actions against the latest data.
- **Concurrent changes have no promised order.** A removal that commits between `check_latest` and the `UPDATE` overlaps the save. This is a time-of-check to time-of-use gap. The guarantee covers removals committed before the check.
- **Version order must match real order.** One primary handing out increasing numbers does this. Distributed databases need more care: SpiceDB's documentation warns that on CockroachDB, even a fully consistent read can miss a just-committed write because node clocks differ, and recommends using the stored token there. [authzed](https://authzed.com/docs/reference/api-consistency)
- **The client must not supply the label.** If Bob can send `min_version=40`, he can make the stale entry acceptable.

#### The threat model entry

| Field | Content |
| --- | --- |
| Invariant | No principal receives content written after their access was removed, on any read path |
| Violation condition | Content labelled $z_c$ is served on a decision from $s < z_c$ |
| Attacker capability and precondition | A removed user with a still-valid login reloads while old data is in use |
| Control | Label stored with content, `check_fresh` on every read path, fail closed |
| Negative test | Warm Bob's cache, remove Bob, edit, read as Bob: the new text must not appear |
| Residual risk | Old content stays readable for up to $W_{\max}$ |
| Assumptions | Versions follow commit order, and every writer records a label |

Threat modeling here means finding a reachable sequence of events that breaks the invariant. A checklist item reading "authorization implemented: yes" would pass the leaking system.

### Contrasting Cases

#### Case A: two permission changes, mixed up

No content changes here. Alice removes Bob from the group `planners` (version 50), then grants `planners` access to a confidential document (version 51).

| Data the graph walk reads | Result for Bob |
| --- | --- |
| Everything at version 49 | Refused: the group has no access yet |
| Everything at version 50 | Refused |
| Everything at version 51 | Refused: Bob is not in the group |
| Membership from 49, document grant from 51 | **Allowed**, a state that never existed |

Your graph walk makes several reads. If each can hit a different cache entry or replica, it can stitch together this false state. **All reads in one decision must use one snapshot.**

#### Case B: an agent and a search index

An indexing service account copies new text into a search index. An AI assistant acting for Bob, with a correctly delegated token, searches it. The index filters results using a viewer list copied yesterday, so it returns today's confidential text.

The delegation is valid, but the agent's authority is limited to Bob's *current* authority. Each indexed text must carry its own label, and the search service must call `check_fresh` for Bob on every hit **before** any text reaches the model.

#### Side by side

| Situation | Stale data? | New enemy? | Why |
| --- | --- | --- | --- |
| Removed Bob reads newly added salaries | Yes | **Yes** | Old permissions, new content |
| Case A mixed versions | Yes | **Yes** | Permission changes seen out of order |
| Removed Bob rereads unchanged text | Yes | No | Exposure window problem |
| Newly added Carol is refused for 60 s | Yes | No (non-example) | Annoying, but nothing is exposed |
| Any user reads any document by changing its ID | Not needed | No (non-example) | Missing object-level check (IDOR/BOLA) |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why the label guarantees that Alice's removal is seen. Name the conditions that must hold.

> [!check]- Answer & Why  
> The removal committed first. The save then obtained a version from current data, so the label is at or above the removal's version. Every read requires a snapshot at or above the label, so that snapshot includes the removal.
>
> Conditions: versions follow commit order; the label comes from current data rather than a cache; it is stored with that exact content; every read path enforces it on one snapshot; and failure to meet it means refusal.

> [!question] 2. Discrimination  
> Which of these is a new-enemy leak?  
> (a) A fired admin's still-cached role lets them delete an old record.  
> (b) A removed member receives a notification quoting a comment posted after removal, because the recipient list was cached.  
> (c) A user in tenant A receives tenant B's page because the cache key omitted the tenant.

> [!check]- Answer & Why  
> **(b) only.** New content reached someone under an outdated permission. It also shows that notifications are a read path.
>
> (a) is decision staleness on an *action*: serious, but fixed by checking actions against current data. (c) is a cross-tenant cache leak. No permission ever changed, so freshness would not fix the key.

> [!question] 3. Novel transfer  
> A company uses a third-party IdP. An assistant exchanges Priya's token for a 10-minute token with `"act": {"sub": "assistant"}` and `"groups": ["deals"]`. The file service authorizes reads from the `groups` claim. At minute 1, Priya is removed from `deals` in the app's permission store. At minute 3, a new acquisition memo is added to the group's folder.
>
> Write the counterexample trace, the control, and one remaining risk.

> [!check]- Answer & Why  
> **Trace:** token issued with `deals` → Priya removed → memo saved → assistant requests the memo at minute 4 → signature, audience and expiry all pass → the file service trusts the old group claim → memo returned to an agent working for a removed user.
>
> **Control:** do not decide access from the `groups` claim. Verify the token to learn *who* is acting and for whom, then check the current relationship with `check_fresh`, using the memo's stored label. Require Priya's permission as well as the assistant's permitted scope. A 10-minute lifetime narrows the window but does not close it.
>
> **Remaining risk (any one):** files that existed before removal stay readable for the staleness window; content the agent already fetched cannot be pulled back; a save that overlaps the removal has no promised order.

> [!question] 4. Spiral link: windows and caches  
> A service has replica lag of at most 4 s and a 30 s decision cache whose key includes the tenant. (i) What is the worst-case window for unchanged content? (ii) With correct content labels, what is it for content saved after the removal committed? (iii) Does the tenant in the cache key help with staleness?

> [!check]- Answer & Why  
> (i) $4 + 30 = 34$ s, assuming hits do not extend entries.
>
> (ii) Zero, under the stated assumptions, because any older decision is rejected. The guarantee comes from comparing versions, not from a shorter TTL.
>
> (iii) **No.** It separates tenants, as in ch07.it05. An entry can belong to the right tenant and still be out of date.

### Retention Anchors

**Primitives**

- **Decision staleness:** how far behind the data used for a decision is.
- **Change ordering:** permissions committed before a content change must govern reads of that content.
- **Consistency token:** "judge this with data at least this new".

**Causal edges**

- Cached or lagging permissions + newer content → new-enemy leak.
- Reads from mixed versions → a permission state that never existed.
- Label saved with content + one sufficiently new snapshot → leak prevented.
- Required freshness unavailable → refuse.
- Longer TTL or more lag → longer window for old content.

**Refuted misconceptions**

- "Authorization caching is only about speed." It changes who gets access.
- "A valid signed token means current permission." It can carry old facts.
- "The user is authenticated, so the read is fine." Identity does not establish permission.
- "A token fixes all staleness." It protects newer content, not old content or unrelated actions.
