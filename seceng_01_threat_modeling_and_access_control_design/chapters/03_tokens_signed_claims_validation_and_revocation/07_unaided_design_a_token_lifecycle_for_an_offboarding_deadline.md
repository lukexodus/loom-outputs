## Unaided: Design a Token Lifecycle for an Offboarding Deadline

### Advance Organizer

**Goal.** You will turn the sentence "a removed user loses access within $N$ seconds" into token types, lifetimes, revocation state, outage behavior, and a state machine that provably meets it.

**When this procedure applies.** Use it whenever permission is *copied* away from the place where it is decided, for example into a token, a cache, an API key (a long random string a program sends to identify itself), or an open connection.

**Refreshers.**

- **ch03.it03, Validating a Token:** you checked the signature with a pinned algorithm, the issuer, the audience, and the expiry with clock leeway.
- **ch03.it05, Exposure Window:** the window is the worst-case time a revoked token is still accepted, and shrinking it costs something.
- **ch03.it06, Refresh Tokens:** each refresh token is used once and replaced, and reuse of an old one revokes its whole family.

**Connections.** In ch02.it07 you hunted for endpoints with a *missing* authorization check. Here you hunt for checks that use *old facts*. In ch03.it04 you found where revocation state hides, and now you put a time limit on how old that state may be.

---

> [!question] Entry Prediction  
> Paperclip is an invoicing app shared by many tenants (customer companies). Priya works at tenant `t_acme`. At 09:59:00 she receives this signed access token. Times are shown as clock times for readability; real tokens store seconds.
>
> 
>
```json
{ "iss": "https://login.paperclip.example",
  "aud": "https://api.paperclip.example",
  "sub": "u_priya", "tenant": "t_acme",
  "exp": "10:09:00" }
```
>
> At 10:00:00 an admin removes her, and the server runs:
>
> 
>
```sql
DELETE FROM memberships WHERE tenant_id = 't_acme' AND user_id = 'u_priya';
```
>
> The API validates tokens (with 5 seconds of leeway) and then runs `SELECT * FROM invoices WHERE id = :id AND tenant_id = :token_tenant`.
>
> 1. What does `GET /tenants/t_acme/invoices/inv_881` return at 10:00:05?
> 2. When does her access end?

> [!check]- Answer & Why
>
> 1. **200 OK, with the invoice.** Nothing the API checks has changed. The signature is still correct, and the query never reads `memberships`.
> 2. **At 10:09:05 at the earliest**, which is 545 seconds after removal. If the refresh path only checks that the refresh token is unused and its family is not revoked, she receives a new access token and her access **never ends**.
>
> Deleting the record did not reach the copies. A valid signature shows that the issuer vouched for Priya at 09:59. It is authentication evidence, and it does not show that she is *authorized* at 10:00:05.

---

### Conceptual Why + Worked Example

#### Why removal does not spread by itself

```mermaid
flowchart LR
    X["Admin removes Priya"] -->|changes only| F["Original fact: Priya is a member of Acme"]
    F -->|copied at login| A["Access token in her browser"]
    F -->|copied at login| R["Refresh token family"]
    F -->|copied at setup| G["Tokens of her AI agent"]
    F -->|copied at creation| K["API key she made for a script"]
    A -->|checked once, then left open| S["Live update stream"]
    A -->|saved to run later| J["Queued export job"]
```

Every copy must do one of two things: **expire** on its own, or be **checked against the original** recently enough. A signed JWT can be validated without a lookup, but that does not remove server-side revocation state. It only removes the lookup, along with your ability to change the answer before expiry.

#### New idea 1: the revocation latency requirement

A **revocation latency requirement** states the longest time allowed between losing permission and being refused everywhere. It needs five parts.

| Part | Paperclip's answer |
| --- | --- |
| What starts the clock | The removal is saved in our database (time $t_x$) |
| Whose access | Priya, plus everything acting on her behalf |
| What stops | Reading or changing `t_acme` data |
| Deadline $N$ | 60 seconds |
| During failures | The deadline still holds |

#### New idea 2: the latency, load, and availability trade-off

You pay for a short deadline in one or both of two ways:

- **Load:** more lookups or more refreshes per second.
- **Availability** (whether the app keeps working when a part fails): if fresh facts are required and cannot be fetched, you must refuse requests.

The design task is to meet $N$ and then choose which cost you can afford.

#### Worked example: Paperclip with $N = 60$

**Traffic assumptions:** 8 API instances (running copies of the API program), 2,000 requests per second in total, and 10,000 users active at peak.

| Symbol | Meaning |
| --- | --- |
| $L$ | Access token lifetime |
| $s$ | Clock leeway (5 s) |
| $P$ | How often an API instance polls (asks on a timer) for removals |
| $M$ | Oldest removal list an instance may still use |
| $r$ | Replica lag: how far a database copy trails the main database (the primary) |

##### Step 1. Write the invariant

> No request accepted at or after $t_x + 60$ s may touch `t_acme` data using authority that came from Priya's membership.

*Why:* this gives you something that a trace can violate. Threat modeling here means searching for a reachable violation. A checklist item such as "tokens expire ✔" would pass the broken design from the Entry Prediction.

##### Step 2. Inventory every path, including non-human ones

The new claim names below (`tenant`, `ver`, `on_behalf_of`) are Paperclip's own.

```json
{ "sub": "u_priya", "tenant": "t_acme", "ver": 3, "exp": "10:09:00" }
```

```json
{ "sub": "agent_7", "on_behalf_of": "u_priya",
  "tenant": "t_acme", "ver": 3, "exp": "10:09:00" }
```

(`iss` and `aud` are omitted for space.) The first token is Priya's. The second belongs to an AI agent (a program that takes actions for a user) that chases late payments for her.

| Path | Rule after removal |
| --- | --- |
| Priya's access and refresh tokens | Must die |
| Agent's access and refresh tokens | Must die, because its authority is Priya's |
| API key Priya created for a script | Must die |
| Live update stream | Must stop sending |
| Export job she queued | Must not run |
| Service account (an account for a program) owned by the tenant | May survive, but replace any secret Priya could have copied |

*Why:* the **blast radius** (how much one leftover credential can reach) includes things that never show a login screen. An "internal" API key with no expiry and no removal hook has an unlimited exposure window.

##### Step 3. Choose the mechanism

Keep a version number on each membership. Mark the row as removed instead of deleting it. A **transaction** makes all of these changes happen together or not at all.

```sql
BEGIN;
UPDATE memberships
   SET status = 'removed', ver = ver + 1, changed_at = now()
 WHERE tenant_id = :tenant AND user_id = :user;
UPDATE refresh_families SET revoked_at = now()   -- includes her agent's families
 WHERE tenant_id = :tenant AND user_id = :user;
UPDATE api_keys SET revoked_at = now()
 WHERE tenant_id = :tenant AND created_by = :user;
COMMIT;
```

The endpoint that runs this must itself verify that the caller is an admin of that tenant.

Each API instance then polls the primary every $P = 10$ s:

```sql
SELECT tenant_id, user_id, ver FROM memberships
 WHERE changed_at > now() - INTERVAL '900 seconds';
```

It stores the result as a **snapshot** (the list as of one moment) and records `asked_at`, the moment it *sent* the query.

```python
MAX_AGE = 45  # this is M, in seconds

def check_revocation(claims, snapshot, now):
    if snapshot is None or now - snapshot.asked_at > MAX_AGE:
        return 503   # fail closed: "service unavailable"
    person = claims.get("on_behalf_of", claims["sub"])
    current = snapshot.versions.get((claims["tenant"], person))
    if current is not None and claims["ver"] < current:
        return 401   # this token predates the change
    return None      # continue to authorization
```

This runs **after** normal token validation and **before** authorization. Passing it grants nothing: the handler still checks the role and that the object belongs to the verified tenant. API keys are looked up in the database on every use.

*Why a list of recent changes?* It is tiny, and its load depends on the number of instances, not the number of requests. *Why keep 900 s?* An old token can be accepted for at most $L + s = 605$ s with $L = 600$, so 900 leaves a margin.

##### Step 4. Derive the worst case

Suppose a request is accepted at time $t$. Its snapshot was asked for at time $q$, where $t - q \le M$. That snapshot contains every change saved up to $q - r$.

So if $t_x < t - M - r$, then $t_x < q - r$. The snapshot includes the new version, and the old token is rejected. Therefore:

$$
\text{window} \le \min(L + s,\; M + r) = \min(605,\; 45 + 0) = 45 \text{ s}
$$

**Notice that $P$ is not in the bound.** The maximum-age rule enforces security even when polls fail. The poll interval affects load and how many failed polls you can survive. With $P = 10$ and $M = 45$, three polls in a row can fail.

The other paths need their own rules:

- **Stream:** run `check_revocation` before every message sent. The bound is 45 s.
- **Queued job:** the worker reads the membership row on the primary before each batch of work.
- **Slow requests:** limit them to 10 s, so work accepted just before 45 s finishes by 55 s.

##### Step 5. Price the alternatives

| Design | Worst window | Lookups for removal per second | Refreshes per second | Token issuer down | Membership database unreachable |
| --- | --- | --- | --- | --- | --- |
| A. $L = 55$ s, no list | 60 s | 0 on API requests | $10{,}000/45 \approx 222$ | Users drop off within 60 s | No added check on API requests, but refreshes fail |
| B. $L = 600$ s, lookup on every request | Only requests already running | 2,000 | $10{,}000/540 \approx 19$ | Users drop off over about 10 min | Refuse at once |
| **C. $L = 600$ s, polled list** | 45 s | $8/10 = 0.8$ | About 19 | Users drop off over about 10 min | Keep serving for at most 45 s, then refuse |

A assumes refreshing 10 s before expiry. B and C refresh 60 s before expiry.

**Choose C.** It meets 60 s with little load and rides out short failures. Design A still needs refresh families and a membership check at every refresh, so it is not stateless either.

The deadline drives the choice:

| $N$ | Reasonable design |
| --- | --- |
| 1 hour | $L = 900$ s, membership checked at refresh, no list |
| 60 s | Design C |
| 5 s | $M = 4$, $P = 1$ (8 polls per second, little tolerance for failure), or design B |
| "Immediately" | Check membership in the same database statement that touches the data |

##### Step 6. Draw the state machines

One machine tracks a person's access to one tenant.

```mermaid
stateDiagram-v2
    [*] --> Active: login, membership is active
    Active --> Active: refresh, if token unused and family live and member active
    Active --> Draining: removal or refresh reuse, raise ver and revoke families
    Draining --> Closed: M plus r seconds have passed
    Closed --> Active: new login, only if membership is active
```

In `Draining`, an API instance with an older snapshot may still accept an old access token. Refresh is a **rejected transition** in both `Draining` and `Closed`.

The second machine tracks each API instance.

```mermaid
stateDiagram-v2
    [*] --> Blind: process starts
    Blind --> Fresh: poll succeeds
    Fresh --> Fresh: poll succeeds, replace snapshot
    Fresh --> Blind: snapshot older than M
```

`Blind` refuses every token-protected request with 503. This includes a newly restarted instance that has no list yet.

##### Step 7. Attack your own design

Remove Priya at 10:00:00 and run these as negative tests.

| Time and condition | Request | Expected |
| --- | --- | --- |
| 10:00:05 | `POST /token` with her refresh token | 401 |
| 10:00:05 | `GET` invoice with her old access token | 200 or 401, both inside the deadline |
| 10:00:46 | Same `GET` | 401 |
| 10:00:46 | `GET` with the agent's old token | 401 |
| 10:00:46, polls blocked since 09:59:59 | `GET` with her old token | 503, never 200 |

**Residual risk:** up to 45 s of continued access, plus anything she already downloaded. **Assumptions:** polls read the primary, requests end within 10 s, and removal is recorded directly in our database.

---

### Faded Example

A helpdesk app needs a removed agent-user, and their AI assistant, to lose access within $N = 20$ s.

**Given:** $L = 300$ s, $s = 5$ s, 6 API instances, polls read a replica with $r \le 4$ s, and the token issuer reads the primary.

> [!question] Fill the five blanks
>
> 1. Largest safe maximum age: $M =$ ____
> 2. A poll interval that survives two failed polls in a row: $P =$ ____, giving ____ polls per second.
> 3. The list must include changes from at least the last ____ seconds.
> 4. The assistant may refresh only if ____.
> 5. The last successful poll was sent at $t_x - 3$ s, and all later polls fail. What happens to an old token at $t_x + 12$ s and at $t_x + 14$ s?

> [!check]- Answer & Why
>
> 1. **$M = 16$ s**, because $M + r \le N$. Using $M = 20$ would forget that the replica can already be 4 s behind.
> 2. **$P = 5$ s**, which is $6/5 = 1.2$ polls per second. Polls at 5 and 10 s can fail, and the poll at 15 s can still land before the age reaches 16 s. Smaller values also work at higher load.
> 3. **305 s** ($L + s$). After that, every token issued before the removal has expired. Add a margin in practice.
> 4. Its refresh token is unused, its family is not revoked, **and the person it acts for is still an active member**, all read from the primary. Checking only the assistant's own identity leaves it alive after its user is gone.
> 5. At $t_x + 12$ the age is 15 s, so the request is **accepted**, which is still within the 20 s deadline. At $t_x + 14$ the age is 17 s, so the answer is **503**. The failure never extends access past the deadline.

---

### Boundary Conditions & Failure Modes

| What breaks | Why | Repair |
| --- | --- | --- |
| Removal happens in an outside HR or login system | You hear about it after a delay $d$, so the window is $d + M + r$ | Count $d$ inside $N$. If $d$ has no limit, you cannot promise $N$ |
| Removals are only *pushed* to instances | A lost message is silent | Require a regular, numbered "nothing missed" message, and fail closed when it is overdue |
| "Serve with the old list during outages" | This is failing open, and the bound disappears | Keep the maximum-age rule, or renegotiate $N$ openly |
| Row deleted, then user re-added | The version restarts and an old token may match again | Keep the row and only increase `ver` |
| Poll asks only for "changes since last poll" | A change saved late with an earlier timestamp can be skipped | Re-read the whole recent period |
| Download link containing its own signature | It is another bearer token | Give it a lifetime within $N$, or check membership when it is used |
| Token signing key is stolen | The attacker can write any `ver` | Replace the key. Versions cannot fix this |

Elapsed age should be measured with a **monotonic clock**, a stopwatch-style timer that never jumps when the wall clock is corrected.

**When "immediately" is required**, check inside the data statement itself. `EXISTS` is true when the inner query finds a row.

```sql
UPDATE invoices SET status = 'paid'
 WHERE id = :id AND tenant_id = :tenant
   AND EXISTS (SELECT 1 FROM memberships
                WHERE tenant_id = :tenant AND user_id = :user
                  AND status = 'active');
```

This covers statements that start after the removal is saved. It cannot recall one already running.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A shared build-and-deploy platform states: "A removed contractor, and anything acting for them, cannot **deploy** after 30 seconds and cannot **read logs** after 15 minutes."
>
> - About 200 deploys per day, and 500 log requests per second.
> - 4 API instances, leeway 5 s.
> - Deploys run as CI jobs (CI is a system that automatically builds and ships code) and can last 20 minutes.
> - Today every job uses one deploy key that never expires, and contractors can read it.
> - Logs are viewed as a live stream.
>
> Produce token types, lifetimes, revocation state, outage behavior, and a state machine. State your invariant first.

> [!check]- Answer & Why  
> **Invariant.** After $t_x + 30$ s, no production change uses authority from the removed membership. After $t_x + 900$ s, no log data is sent to them.
>
> **Deploys: check the original.**
>
> - Delete the shared key from the design and disable it now. A secret the contractor has copied cannot be expired by removing their account.
> - Each job receives a token just in time (issued when the job starts), valid for about 5 minutes, limited to one tenant and to the deploy service's audience. It carries `on_behalf_of` and `ver`.
> - The deploy service reads the membership row on the primary for each deploy request, and again before **each step that changes production**. Limit each step to under 30 s, or make it cancellable within that time.
> - Load is about $200/86{,}400 \approx 0.002$ deploy requests per second, so no cache is justified.
>
> **Logs: let tokens expire.**
>
> - Use $L = 600$ s, so the window is $605 \le 900$. No removal list is needed.
> - The issuer checks membership and family state on the primary at each refresh.
> - The stream closes when its token expires and reopens only with a new token. Without this rule, one open stream lasts forever.
>
> **Removal transaction.** Mark the row removed, raise `ver`, and revoke refresh families and any keys they created.
>
> **Outages.** If the membership database is unreachable, deploys are refused at once, and current log tokens work until they expire. If the issuer is down, no new tokens are issued, so log access fades within 605 s and new deploy jobs cannot start.
>
> **State machine.** `Active` moves to `Removed` at $t_x$. In `Removed`, refresh and new job tokens are rejected, and each deploy step is rejected. Log reading is still possible while old tokens live, and ends by $t_x + 605$ s.
>
> **Why two designs:** the deadlines and traffic differ by action. One 30-second rule everywhere would add cost and fragility to 500 log requests per second for no required benefit.

> [!question] Transfer: offline door locks  
> Office door locks check signed phone passes using the issuer's public key. They have **no network connection**. Each lock's clock can be wrong by up to 60 s, and the leeway is also 60 s. A dismissed employee must be refused within 1 hour. What do you build, and what should happen if the pass issuer is down?

> [!check]- Answer & Why  
> A lock cannot receive a removal list, so **expiry is the only mechanism**. The window is the lifetime plus leeway plus clock error:
>
> $$
> L + 60 + 60 \le 3600 \quad\Rightarrow\quad L \le 3480 \text{ s}
> $$
>
> Phones renew passes over their own internet connection, and the issuer checks employment at each renewal. The lock's clock is now a **trust assumption**: if it can be set backward or drifts beyond 60 s, the bound fails.
>
> If the issuer is down, employees lose entry as their passes expire. That is the availability cost of the 1-hour deadline, so plan a supervised fallback such as a guard. **Exiting must never depend on a token**, because refusing exit creates a safety hazard. "Fail closed" applies to granting access, not to trapping people.

---

### Retention Anchors

**Decision triggers**

- When you see "removed", "offboarded", "fired", or "revoked", ask: *within how many seconds, and measured from what?*
- When a token is validated with no lookup, its window is its remaining lifetime plus leeway, assuming renewal is blocked.
- When a program acts, ask whose authority it uses. If it is a person's, removal must reach it.

**Invariants**

- Every copy of a permission has a maximum age, or it has no bound at all.
- With a polled list, window $\le \min(L + s,\; M + r)$, plus any delay before you learn of the removal.
- The revocation check only removes access. Authorization must still grant it.
- Old facts beyond the maximum age mean **refuse**.

**Common error traps**

- "We deleted the user, so the tokens are dead."
- "JWTs are stateless, so there is nothing to revoke."
- "The poll interval is our guarantee." The enforced maximum age is the guarantee.
- "It's an internal key, so it can live forever."
- Securing the browser while forgetting agents, jobs, streams, and keys.
