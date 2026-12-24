## Deriving the Exposure Window and Its Cost

### Advance Organizer

**Where this sits.** Chapter 3, *Tokens: Signed Claims, Validation, and Revocation*, unit 5.

**Prerequisite refreshers.**

- *Revocation: Where the State Hides:* to reject a token before it expires, some verifier must consult stored state, such as a denylist, an introspection answer, or a per-user token version.
- *Arithmetic:* an equation such as $N = r \times R$ can be rearranged to $R = N / r$ when $r$ is not zero.

**Problem solved.** An incident ticket says, "We revoked the leaked token. Is the attacker locked out?" You need to answer with a number of seconds, and say how much state that answer costs.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Exposure window** | The worst-case time after revocation during which the token can still be accepted |
| **Cache staleness** | How out of date a saved copy of an answer can be, compared with the original |
| **Denylist size bound** | A ceiling on how many entries the denylist must hold at once |

A **cache** is a saved copy of an answer, reused so the verifier does not have to ask again. Its **TTL** (time to live) is how long the copy may be reused.

**Symbols** (times are in seconds)

| Symbol | Meaning |
| --- | --- |
| $L$ | Token lifetime: `exp` minus `iat` (the issued-at claim) |
| $\ell$ | Clock leeway: extra time a verifier allows after `exp` |
| $C$ | Cache TTL |
| $t_r$ | The moment of revocation |
| $W$ | Exposure window |
| $r$ | Peak revocation rate, in tokens per second |
| $R$ | Retention time: how long a denylist entry must be kept |
| $N$ | Number of denylist entries |

> [!question] Entry Prediction  
> A token is issued at 10:00:00 with $L = 300$. The verifier allows $\ell = 60$ and checks no revocation state. An operator revokes the token at 10:00:10.
>
> Until when can it still be accepted?  
> **A.** 10:00:10 **B.** just before 10:05:00 **C.** just before 10:06:00
>
> Commit to one answer and name the line of verifier code that decides it.

> [!check]- Answer & Why  
> **C.** The only time-based test is "is now earlier than `exp` plus leeway?", which stays true until 10:06:00. The operator's action changes a record that this verifier never reads. So $W = 350$ s here. A is wrong because revoking does not alter a token the attacker already holds. B forgets the leeway.

---

### Concrete-to-Abstract Model

#### 1. Concrete: one request, two moments

The agent `report-agent` (a program making calls for the user `maya`) holds this token payload. The `agent` claim is a custom claim for this example, and the clock is simplified to small numbers.

```json
{
  "iss": "https://id.example",
  "sub": "maya",
  "agent": "report-agent",
  "tenant": "acme",
  "aud": "https://invoices.example",
  "iat": 1000,
  "exp": 1300,
  "jti": "t-81"
}
```

`jti` is the token's unique ID. The same request is sent at $t = 1002$ and at $t = 1350$:

```http
GET /invoices/441 HTTP/1.1
Host: invoices.example
Authorization: Bearer <signed token t-81>
```

The operator revoked `t-81` at $t = 1010$. With $\ell = 60$ and no revocation check, **both requests get `200 OK`**, because $1350 < 1360$.

Here is a verifier that does check, after the signature, issuer, and audience have already passed:

```python
def accept(claims, now):
    if now >= claims["exp"] + LEEWAY:
        return False                      # expiry gate
    if claims["jti"] in revoked_copy():   # copy may be up to C seconds old
        return False                      # revocation gate
    return True
```

Acceptance only says who is calling. The data query must still enforce tenant and object rules, using the verified claims:

```sql
SELECT id, total FROM invoices
WHERE id = :invoice_id
  AND tenant_id = :verified_tenant
  AND owner_user = :verified_sub;
```

#### 2. Representational: the stale copy

Now let the verifier cache the denylist for $C = 30$.

```mermaid
sequenceDiagram
    participant A as report-agent
    participant V as Invoice API with cached copy
    participant D as Denylist at issuer
    V->>D: t=1009 fetch list
    D-->>V: t-81 not listed
    Note over D: t=1010 t-81 is revoked
    A->>V: t=1038 GET /invoices/441
    V-->>A: 200 OK, copy is 29 s old
    Note over V: t=1039 copy expires
    A->>V: t=1040 GET /invoices/441
    V->>D: fetch list again
    D-->>V: t-81 listed
    V-->>A: 401 Unauthorized
```

The source was correct from $t = 1010$. The verifier's *knowledge* was not. The closer the fetch happens to the revocation, the closer the delay gets to the full 30 s.

#### 3. Abstract: access ends when the first gate closes

A token must pass **both** gates. The expiry gate closes at $\text{exp} + \ell$. The revocation gate closes, at worst, at $t_r + C$. So:

$$
\text{last acceptance} < \min(\text{exp} + \ell,\; t_r + C)
$$

Here $\min$ means "the smaller of". Subtract $t_r$ to get the window. The worst case is revocation right after issue, when $\text{exp} - t_r = L$:

$$
W_{max} = \min(L + \ell,\; C)
$$

Cache time does **not** automatically add to lifetime. It depends on *what* is cached:

| Verifier design | $W_{max}$ |
| --- | --- |
| Expiry checked every request, no revocation check | $L + \ell$ |
| Whole "accept" result cached, expiry not rechecked, no revocation check | $L + \ell + C$ |
| Expiry checked every request, revocation answer cached | $\min(L + \ell,\; C)$ |
| Whole result cached, including the revocation answer, expiry not rechecked | $C$ |
| Both checked fresh on every request | $0$ for requests checked after the revocation is recorded |

```mermaid
flowchart TD
    S[One path from token to asset] --> Q1{Is revocation checked?}
    Q1 -- No --> Q2{Is expiry rechecked every request?}
    Q2 -- Yes --> A["W = L + leeway"]
    Q2 -- No --> B["W = L + leeway + C"]
    Q1 -- Yes --> Q3{Is a cached answer used?}
    Q3 -- No --> Z["W = 0 for new requests"]
    Q3 -- Yes --> Q4{Is expiry rechecked every request?}
    Q4 -- Yes --> E["W = smaller of C and L + leeway"]
    Q4 -- No --> F["W = C"]
```

**Combining several caches or services**

- **In series** (a service caches what it read from a replica, which cached it from the source): the TTLs **add**, assuming each layer starts a fresh TTL when it receives the copy.
- **Side by side** (several services accept the same token): take the **largest** window. The attacker chooses which door to use.

#### 4. The invariant

A threat model states what must never happen and then looks for a way to reach it.

- **Security invariant:** on every path, no request bearing a revoked token is accepted at or after $t_r + W_{max}$, where $W_{max}$ is the value you claim.
- **Violation condition:** some path accepts it later than that.
- **Residual risk:** everything the principal is allowed to do during the window.

A checklist item reading "`exp` is validated ✓" can pass while a claim of "revocation takes effect within 30 seconds" is false. Only tracing every path shows the gap.

#### 5. The cost: how big is the denylist?

An entry may be deleted once the expiry gate alone rejects the token, at $\text{exp} + \ell$. Measured from revocation, that is never more than:

$$
R = L + \ell
$$

Every entry that must still be in the list was added within the last $R$ seconds. If at most $r$ tokens per second are revoked over any such stretch, then:

$$
N \le r \times R = r \times (L + \ell)
$$

With $r = 2$, $L = 300$, and $\ell = 60$, the bound is $2 \times 360 = 720$ entries, however long the system runs.

Here $r$ must cover bursts. An average taken from quiet days does not bound an incident in which thousands of tokens are revoked at once.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a leaked CI token

**Setup.** `ci-deployer` is a **service account** (an identity for a program, not a person) used by a **CI** pipeline (automated build and release). Its token leaks through a build log.

- $L = 600$, $\ell = 60$, and `aud` lists two services.
- **Deploy API:** checks expiry every time. It caches the denylist for 60 s, reading from a replica that itself refreshes every 30 s.
- **Artifact API:** checks expiry only.
- The attacker can send 10 requests per second. Peak revocation rate is $r = 4$.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. List the paths | Deploy API, Artifact API | The invariant covers every path |
| 2. Cache time on the deploy path | $60 + 30 = 90$ | Caches in series add |
| 3. Deploy window | $\min(660, 90) = 90$ s | The revocation gate closes first |
| 4. Artifact window | $600 + 60 = 660$ s | Only the expiry gate exists |
| 5. Token window | $\max(90, 660) = 660$ s | $\max$ means "the larger of" |
| 6. Cost in attacker requests | $10 \times 660 = 6600$ | Upper bound on requests sent to the Artifact API in the window |
| 7. Retention | $R = 600 + 60 = 660$ s | Keep entries until expiry rejects them |
| 8. Size bound | $N \le 4 \times 660 = 2640$ | Rate times retention |

At an assumed 64 bytes per entry, that is $2640 \times 64 = 168{,}960$ bytes, about 169 kB.

**Design conclusion.** Revocation takes 660 s, not 90 s, despite the denylist. Giving the Artifact API the same cached check cuts the token's window to 90 s and the request ceiling to $10 \times 90 = 900$. The size bound stays 2640.

**Assumption ledger.** Verifier clocks are not slow, every refresh succeeds, and network delay is negligible.

#### Faded practice: an agent acting for a user

> [!question] Complete steps 2 to 5  
> An agent holds a user's token with $L = 900$. Peak revocation rate is $r = 3$.
>
> - **Billing API:** $\ell = 60$, expiry checked every request, denylist answer cached 45 s.
> - **Export API:** $\ell = 300$, the whole "accept" result is cached 120 s, expiry is not rechecked on a cache hit, and there is no revocation check.
>
> 1. Billing window: $\min(900 + 60,\; 45) = 45$ s *(done for you)*
> 2. Export window: ______
> 3. Token window: ______
> 4. The Export API is changed to check expiry every request and to use the same 45 s denylist cache. New token window: ______
> 5. Minimum safe $R$ and bound $N$ after that change: ______

> [!check]- Answer & Why  
> 2. $900 + 300 + 120 = 1320$ s. A result cached just before the leeway ends survives another 120 s.  
> 3. $\max(45, 1320) = 1320$ s. The weakest path sets the token's window.  
> 4. Both paths give $\min(L + \ell, 45) = 45$ s.  
> 5. $R = 900 + 300 = 1200$ s and $N \le 3 \times 1200 = 3600$. Retention follows the **most lenient** verifier. Using Billing's 960 s would let the Export API accept a revoked token again after its entry was deleted.

#### Misconception repair

| Claim | Counterexample | Correct model |
| --- | --- | --- |
| "A short expiry is the same as immediate revocation." | $L = 60$ and $\ell = 60$ still gives 120 s, or 1200 requests at 10 per second | A shorter lifetime shrinks the window. Leeway does not shrink with it |
| "Stateless JWTs eliminate server-side revocation state." | A signature check gives the same "valid" before and after $t_r$ | Ending access earlier than $L + \ell$ requires state that verifiers consult |
| "The token authenticated, so the request is authorized." | `maya`'s valid token asks for another tenant's invoice | Authorize each action on each object, inside and outside any revocation window |
| "Long-lived API keys are fine for internal services and agents." | A key with no expiry, leaked from a log, works indefinitely if nothing checks revocation | With no expiry, $L + \ell$ has no limit, and revoked entries can never be dropped |

For service accounts, CI jobs, and agents, prefer a token minted just before the job, with a lifetime close to the job's length. This limits the window even on a path where someone forgot the revocation check.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Two services both use $L = 300$, $\ell = 30$, and $C = 600$. Service X caches only the denylist answer and checks expiry every time. Service Y caches the whole "accept" result, with no revocation check. Give both windows and explain causally why they differ.

> [!check]- Answer & Why  
> **X:** $\min(330, 600) = 330$ s. The expiry gate is still evaluated on every request, so it closes access even though the revocation copy is stale.
>
> **Y:** $300 + 30 + 600 = 930$ s. The cached result skips the expiry gate, so a result saved just before 330 s is reused for up to 600 s more.
>
> The difference is not the size of the cache. It is **which check the cache bypasses**.

> [!question] Transfer: a cleanup job and a delegation chain  
> A service account's token has `iat` = 0 and `exp` = 3600. Verifiers use $\ell = 120$, check expiry every time, and cache the denylist for 20 s. A cleanup job deletes each entry at exactly `exp`. The token is revoked at $t = 100$.
>
> 1. Trace what happens. Which invariant breaks?
> 2. The fixed store holds 50,000 entries and $r = 5$. With correct retention, what is the longest lifetime $L$ the store can support?
> 3. Separately, at $t = 90$ an agent used this token to obtain a second token for a database service. The second token has a new `jti` and `exp` = 7200. Only the first `jti` is revoked. Is the agent's access over?

> [!check]- Answer & Why
>
> 1. The token is rejected soon after $t = 100$ (within 20 s). The entry is deleted at 3600, and once a verifier refreshes its copy (by 3620 at the latest), the token is **accepted again** until just before 3720. The claim "revocation takes effect within 20 s" is violated. The cleanup job forgot the leeway, so retention must run to at least `exp` + 120.
> 2. $N = r(L + \ell)$ gives $L = N / r - \ell = 50000 / 5 - 120 = 9880$ s. This is a storage limit, not a recommended lifetime. A path without a revocation check would be exposed for the whole 10,000 s.
> 3. **No.** The second token passes the denylist because its `jti` is not listed, and it is accepted until $7200$ plus the database service's leeway. Revocation must reach every token derived along the chain, so the issuer needs a record linking derived tokens to their origin. Without it, the delegated path keeps its own, longer window.

---

### Retention Anchors

**Core primitives**

- **Exposure window:** worst-case acceptance time after revocation.
- **Cache staleness:** the age a reused answer can reach, at most $C$ when refreshes succeed.
- **Denylist size bound:** $N \le r \times (L + \ell)$.

**Causal edges**

- Longer lifetime or leeway → the expiry gate closes later → larger window without revocation checks, and more entries to retain.
- Longer revocation cache → the verifier learns later → larger window, up to the expiry limit.
- Cache that skips the expiry check → access can outlive $\text{exp} + \ell$.
- Caches in series → times add. Services side by side → the largest window wins.

**Boundary conditions**

- A verifier clock that runs $s$ seconds slow adds $s$ to the expiry limit and to the retention needed.
- If a failed refresh leaves the old copy in use, $C$ is no longer a bound. Fail closed once the copy is too old.
- These formulas cover **new** checks. A long export or open connection approved before revocation can keep running unless it checks again.
- A stolen **signing key** can mint tokens with fresh `exp` values, so $L$ does not bound that incident. A verifier's cached issuer key set (JWKS) also delays removal of the key.
- Revoking one `jti` says nothing about other tokens the same principal or delegation chain holds.
