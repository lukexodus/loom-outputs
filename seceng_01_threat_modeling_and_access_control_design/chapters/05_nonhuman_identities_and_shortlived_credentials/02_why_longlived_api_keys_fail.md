## Why Long-Lived API Keys Fail

**Refreshers.** In *Finding the Machines That Act* (ch05.it01), you listed every **non-human identity** (a service, scheduled job or agent that acts without a person typing) with its credential, owner and purpose. In *Deriving the Exposure Window and Its Cost* (ch03.it05), you worked out how long a stolen credential keeps working.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| **API key** | A long random string that a program sends with each request to show which caller it is |
| **Log store** | A searchable collection of the messages that running programs write down |
| **Repository history** | Every past saved version of a project's files, including deleted lines |
| **Environment variable** | A named setting handed to a program when it starts, often used to hold secrets |
| **CI server** | A machine that automatically builds, tests and releases code after changes (CI means continuous integration) |
| **AI agent** | A program that uses a language model to decide which requests to make |

### Advance Organizer

| Where you have been | This unit | What it prepares |
| --- | --- | --- |
| Bearer tokens (ch03.it01): possession is authority | What one leaked key can cost | Giving each service a credential that expires soon |
| Exposure window (ch03.it05): how long | Adds **what** and **from where** | Ranking which non-human identities to fix first |
| Inventory of machines (ch05.it01): who acts | Follows each credential's copies | Finding paths in a threat model that nobody intended |

The problem this solves: a design can authenticate every caller correctly and still lose every tenant's data when one string is copied.

### Entry Prediction

Ledgerly is an invoicing app shared by several customer companies (**tenants**). A nightly `report-worker` service sends this request:

```http
GET /internal/invoices?tenant_id=acme HTTP/1.1
Host: api.ledgerly.example
Authorization: Bearer lk_live_EXAMPLE7Qm2r9
```

The server runs:

```python
key = api_keys.get(sha256(presented_key))
if key is None:
    return 401
tenant_id = request.query["tenant_id"]
return db.query("SELECT * FROM invoices WHERE tenant_id = %s", [tenant_id])
```

Five months ago, a debugging message wrote the full `Authorization` header into the log store. The host is reachable from the public internet.

> [!question] Entry Prediction  
> A contractor who can search the logs finds the key today. Write down three things: **which** data they can read, **from where**, and **until when**.

> [!check]- Answer & Why  
> **Which:** every tenant's invoices. The server checks only that the key is known, then trusts the `tenant_id` that the caller typed. **From where:** any machine that can reach the public host, because nothing checks the source. **Until when:** until someone removes or replaces the key, because no expiry is checked.
>
> The word `internal` in the path appears in none of the checks, so it stops nothing.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete record

Here is what Ledgerly stores about that key. It stores a **cryptographic hash** of the key rather than the key itself, which is reasonable for a long random string.

```json
{
  "key_id": "k_12",
  "name": "internal",
  "used_by": ["report-worker", "billing-job", "support-agent"],
  "allowed": "*",
  "expires_at": null
}
```

`"allowed": "*"` means every internal operation: read invoices, edit invoices and issue refunds.

This is a **long-lived static secret**:

- **Secret:** knowing it grants authority.
- **Static:** the same value is sent on every request until someone deliberately changes it.
- **Long-lived:** it stays valid far longer than any task needs, here with no end date.

#### Step 2: The leak and the replay

```text
2026-07-14T02:00:07Z DEBUG report-worker outbound
  headers={"Authorization": "Bearer lk_live_EXAMPLE7Qm2r9"}
```

From a personal laptop, the finder changes the tenant and replays the key:

```http
GET /internal/invoices?tenant_id=bistro HTTP/1.1
Host: api.ledgerly.example
Authorization: Bearer lk_live_EXAMPLE7Qm2r9
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"invoice_id": 8812, "tenant_id": "bistro", "total": 45200}]
```

TLS protected this request perfectly. It protected the finder's connection, because TLS secures the channel and says nothing about whether the sender *should* hold the key.

#### Step 3: Count the copies

**Secret sprawl** is the spread of one secret into many places, until nobody can list every copy or everyone able to read it.

| Copy of `k_12` | How it got there | Who can read it |
| --- | --- | --- |
| Settings of three services | Deliberate setup | Operators of each service |
| Log store | Debug message | Staff and the log vendor |
| Repository history | Someone committed a settings file | Anyone who can download the repository |
| Team chat | "Here's the key so you can test" | Channel members, including later joiners |

Each copy is as powerful as the original. A server cannot tell a copy from the original, because both are the same bytes.

#### Step 4: The picture

```mermaid
flowchart LR
    K["Key k_12<br/>no expiry, allows everything"]
    subgraph SPRAWL["Secret sprawl: copies"]
        E["Settings of 3 services"]
        L["Log store"]
        R["Repository history"]
    end
    K --> E
    K --> L
    K --> R
    L -->|"finder copies the string"| A["Finder's laptop"]
    A -->|"crosses trust boundary<br/>from public internet"| API["Ledgerly API<br/>checks only: is the key known?"]
    subgraph BLAST["Blast radius"]
        T1["acme: read, edit, refund"]
        T2["bistro: read, edit, refund"]
        T3["all other tenants: same"]
    end
    API --> T1
    API --> T2
    API --> T3
```

#### Step 5: Worked example, sizing the damage

**Blast radius** is everything a holder of the leaked secret can reach: which actions, on which assets, for which tenants, and from which places. The **exposure window** says for how long.

| Question | Evidence to look for | Ledgerly | Why it follows |
| --- | --- | --- | --- |
| 1. What actions? | The key's permissions and the endpoint checks | Read, edit, refund | `allowed` is `*` |
| 2. Whose data? | Where `tenant_id` comes from | All tenants | It is attacker-controlled input |
| 3. From where? | Network and source checks | Anywhere on the internet | Public host, no source check |
| 4. For how long? | Expiry, detection, revocation, caching | No fixed limit | `expires_at` is `null` |

Now put times on question 4. Count in days from the key's creation:

- The key is logged on day 30.
- Someone notices on day 180.
- Updating three services and removing the old key takes 2 days.
- The API remembers (caches) accepted keys for 5 more minutes.

The key stops working on day 182 plus 5 minutes. The exposure window is therefore **152 days and 5 minutes**. If nobody had noticed, it would still be open.

#### Step 6: The abstract rule

For a leaked credential $c$:

$$
\text{Reach}(c) = \{(\text{action}, \text{resource}) : \text{the server allows it when a holder presents } c\}
$$

$$
W = \min\big(t_{\text{expiry}} + \text{leeway},\;\; t_{\text{detect}} + t_{\text{act}} + t_{\text{cache}}\big) - t_{\text{leak}}
$$

Here $t_{\text{detect}}$ is the moment someone notices, $t_{\text{act}}$ is the time needed to revoke, and leeway is the allowance for clock differences. A missing expiry makes the first term infinite. A leak nobody notices makes the second infinite.

The **security invariant** (what must always hold) is: *only `report-worker`, doing its reporting job, can read invoices with its credential.* The counterexample trace is short: key logged → contractor reads log → contractor sends request → `200 OK`.

This is why threat modeling is more than a checklist. "Secret kept in an environment variable: yes" can be ticked while the trace above still succeeds through the log.

#### Faded example: now you fill it in

A CI server releases Ledgerly using this key. Someone committed it to the repository, then deleted the line in the next commit.

```json
{"key_id": "k_20", "used_by": ["ci"], "allowed": ["deploy:production"],
 "expires_at": null, "source_check": null}
```

> [!question] Faded Step  
> Fill in: (1) actions, (2) whose data, (3) from where, (4) how long. Then say whether deleting the line helped.

> [!check]- Answer & Why
>
> 1. **Actions:** release code to production.
> 2. **Whose data:** potentially every tenant's. The list shows only one permission, but whoever chooses the running code chooses what that code reads. [Inference] This assumes the deployed code can reach the database, as an application server normally can.
> 3. **From where:** anywhere that can reach the release endpoint.
> 4. **How long:** until the key is revoked.
>
> Deleting the line did **not** close the window. The old version remains in repository history and in copies already downloaded. Revoke the key; cleaning history is secondary.
>
> The lesson: a short permission list can still have a huge blast radius.

### First-Principles Mechanism & Misconceptions

#### Why the failure happens

| Property | Direct consequence | What it does to you |
| --- | --- | --- |
| Bearer: possession is authority | Any holder is treated as the caller | A copy is enough |
| Static: same value every time | A copy from any past moment matches | Old logs and backups stay dangerous |
| No near expiry | Time alone never removes access | Someone must notice and act |
| Copied widely | More places can leak it | You cannot prove who has seen it |
| Shared by services | One identity for several jobs | Permissions pile up, and logs cannot say who acted |
| Hard to replace | Every user of the key must be updated | Teams postpone replacement, or cause an outage |

These reinforce each other. A key that lives longer collects more copies, and a key with more users is harder to replace, so it lives longer.

#### Boundary conditions

- **Short life limits time, not reach.** A 10-minute token allowed to do everything can still copy every tenant's data in that time.
- **Narrow permission limits reach, not time.** A read-only key with no expiry reads forever.
- **Revocation does not undo actions.** Copied data stays copied, and issued refunds stay issued.
- **A key that can create keys outlives its own removal.** The new key must be found and revoked too.
- **A continuing leak defeats a short life.** If the finder can keep reading the log, each newly logged token is available to them.

#### Misconception: "Long-lived keys are fine for internal services and agents"

> [!question] Predict  
> Ledgerly moves its `/internal/` endpoints onto a private network. The key is unchanged. Is the long-lived key now acceptable?

> [!check]- Answer & Why  
> **No.** The private network narrows *from where*, which is a real improvement. It leaves *what*, *whose* and *how long* untouched.

**Refute.** "Internal" describes who you *intended* to use the key. The server enforces only what it *checks*. Someone inside the network can be a contractor, a compromised service or a harmful software package running during a CI job. Any of them who gets the string passes the same check.

An agent adds another route. The `support-agent` reads ticket text written by outsiders, which is attacker-controlled input. If it can see its own key, a crafted ticket might persuade it to include the key in a reply or a log. Instructions telling the model not to do this are not an enforcement point.

**Repair.** Judge every credential by **reach and time**, whoever was meant to hold it:

```python
key = api_keys.get(sha256(presented_key))
if key is None or key.revoked or now >= key.expires_at:
    return 401
if "invoices:read" not in key.scopes:
    return 403
if tenant_id not in key.allowed_tenants:   # server-verified, from the key record
    return 403
```

Also give each service its own key, keep the agent's key in the code that sends requests and out of the model's text, and strip `Authorization` headers from logs.

**Residual risk:** a stolen key still works within its limits until it expires or is revoked. A nightly job that needs every tenant still has a wide tenant reach.

#### Two related traps

| Claim | Why it fails | Repair |
| --- | --- | --- |
| "The key is valid, so the request is allowed." | Authentication says *who*. Authorization decides *this action on this resource*. | Check action and tenant on every path |
| "Use a one-year signed JWT, so the server needs no revocation state." | It is still a long-lived bearer secret. A valid signature remains valid after a leak. | Shorten its life. Early stopping needs server state, such as a denylist or token version |

### Contrasting Cases

| Case | What leaks | What | From where | How long |
| --- | --- | --- | --- | --- |
| **A.** Shared service key in a log | `k_12` | All tenants: read, edit, refund | Anywhere | Until noticed and revoked |
| **B.** Assistant agent acting for Maria | Refresh token from her consent screen, scopes `invoices:read invoices:write` | Those actions on whatever Maria can access, possibly several tenants | Wherever the authorization server accepts it | Until the token or grant expires or is revoked |
| **C.** Contrast: access token in a log | 10-minute token, `invoices:read`, tenant `acme` | Read `acme` invoices | Anywhere the API is reachable | At most the remaining life plus leeway |
| **Non-example** | The issuer's **public** verification key | Checks signatures; cannot create them | Anywhere | May be long-lived without harm from being read |

**Case B** shows that the blast radius of a consent grant depends on both the scopes and the user's own access. This assumes the API enforces both limits. It also depends on the client: if the authorization server requires a client secret to use the refresh token, the token alone is not enough.

**Case C** is still a leak that needs fixing. For a token issued at minute 0, logged at minute 2, with 60 seconds of leeway and no denylist, it is accepted until minute 11. The window is 9 minutes.

**The non-example** shows that "long-lived and widely copied" is not the problem by itself. The problem arises when possessing the copy grants authority.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain the chain that turns one debug message into a months-long breach of every tenant. Name which link each of the three new terms describes.

> [!check]- Answer & Why  
> The key is a **long-lived static secret**, so any copy works for as long as the key does. **Secret sprawl** put a copy in the log store, where more people can read it than can legitimately act as the service. The server treats any holder as the caller and applies no narrow action or tenant check, so the **blast radius** covers every tenant. With no expiry, only detection and revocation end it.
>
> If your answer was only "the key was exposed", it misses why exposure still mattered months later.

> [!question] 2. Discrimination  
> Which has the larger blast radius, and which has the longer exposure window?
>
> - **X:** a key with no expiry that reads one tenant's public product list.
> - **Y:** a 5-minute token that can read and delete all tenants' invoices.

> [!check]- Answer & Why  
> **Y has the larger blast radius; X has the longer window.** These are separate measurements. "Short-lived" does not make Y safe, since deletion within 5 minutes is severe. X may be low priority if the list really is public, though it should still have an owner and a way to revoke it.

> [!question] 3. Novel transfer  
> A clinic booking platform has a `calendar-agent`. When it crashes, it posts all its environment variables into an issue tracker that an outside support firm can read. Its key record is:
>
> 
>
```json
{"scopes": ["appointments:read", "appointments:write", "keys:create"],
 "tenant": null, "expires_at": null}
```
>
> The server reads `tenant_id` from the request body. The API is public. Predict what, whose, from where and how long. State the violated invariant and give your fixes.

> [!check]- Answer & Why
>
> - **What:** read and change appointments, and create new keys.
> - **Whose:** every clinic's, since the caller chooses `tenant_id`.
> - **From where:** anywhere.
> - **How long:** until revoked. Because of `keys:create`, access can continue after the original is removed.
>
> **Invariant violated:** only the agent, within the clinic it is currently serving, may read or change that clinic's appointments.
>
> **Fixes:** revoke the key, then look for keys created with it and review what it did. Remove `keys:create`. Bind the tenant in a server-side record. Set a short expiry, and specify how a replacement reaches the agent. Stop dumping environment variables, and delete the posted copies.
>
> Deleting the issue alone fails, because someone may already have copied the string.

> [!question] 4. Spiral link: exposure window  
> Compare these two leaks.
>
> - **Key:** no expiry, leaked on day 10, noticed and revoked on day 40, cached for 15 minutes afterward.
> - **JWT:** 15-minute life, leaked 5 minutes after issue, 60 seconds of leeway, no denylist.
>
> Compute both windows. Why is possession enough in both?

> [!check]- Answer & Why  
> **Key:** $(\text{day } 40 + 15 \text{ min}) - \text{day } 10 = 30$ days and 15 minutes.
>
> **JWT:** it is accepted until minute $15 + 1 = 16$ and leaked at minute 5, so $W = 11$ minutes.
>
> Both are **bearer** credentials: the server asks for the string (and checks it), not for further evidence of who is sending it. Expiry limits how long a copy works without anyone having to notice.

### Retention Anchors

**Primitives**

- **Long-lived static secret:** same value, grants authority, outlives the task.
- **Secret sprawl:** copies you cannot fully list.
- **Blast radius:** which actions, assets and tenants a holder can reach, and from where.
- **Exposure window:** how long until the copy stops working.

**Causal edges**

- Long life → more time to copy → more sprawl.
- Sprawl → more possible leak points.
- Bearer secret + leak → the finder passes as the caller.
- Broad permissions + caller-chosen tenant → wide blast radius.
- No expiry + no detection → no end.

**Refuted**

- "Internal means safe." The server enforces checks, not intentions.
- "Valid key means authorized." Check each action and tenant.
- "A signed JWT needs no revocation state." Stopping it early does.
- "Deleting the leaked line fixes it." Revoke the credential.

**The four questions to carry forward:** *What can it touch? Whose? From where? For how long before someone can stop it?*
