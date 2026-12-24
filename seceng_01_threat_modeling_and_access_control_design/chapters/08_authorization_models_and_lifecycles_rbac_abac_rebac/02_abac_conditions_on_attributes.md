## ABAC: Conditions on Attributes

### Advance Organizer

**Where you are:** Chapter 8, Authorization Models and Lifecycles. You have roles. This unit adds *conditions* to them.

**What you need first:**

- **Tenant-scoped RBAC (role-based access control):** a user holds a role *inside one tenant* (one customer organization), and the role grants permissions such as `refund:create`.
- **Claimed versus verified:** a value is only as trustworthy as the way the server learned it, and anything the caller can choose is attacker-controlled input.

**The problem:** "Support agents may issue refunds" is easy to express as a role. "Support agents may issue refunds *for orders in their own region, up to their personal limit*" is not.

**Two plain-language terms:**

- An **attribute** is a named fact with a value, such as `region = "apac"`.
- **ABAC (attribute-based access control)** decides access by testing attributes.

All names and systems below are hypothetical teaching examples.

---

> [!question] Entry Prediction  
> Priya is a support agent at tenant `acme`. She sends this request:
>
> 
>
```http
POST /refunds HTTP/1.1
Host: api.shopdesk.example
Authorization: Bearer <JWT>
Content-Type: application/json

{"order_id": "ord_881", "amount": 450, "region": "apac"}
```
>
> Her token passes the signature, algorithm, issuer, audience, and expiry checks:
>
> 
>
```json
{"iss": "https://idp.example", "aud": "https://api.shopdesk.example",
 "sub": "u_priya", "tenant": "acme", "role": "support",
 "region": "apac", "refund_limit": 500,
 "iat": 1798160000, "exp": 1798160900}
```
>
> The server allows the refund if `role == "support"`, `body.region == token.region`, and `body.amount <= token.refund_limit`.
>
> Can Priya refund an order from the `emea` region? Write down your answer and your reason before opening the next block.

> [!check]- Answer & Why  
> **Yes.** The rule never looks at the order. It compares `body.region`, which Priya types, with her own region. She can send an `emea` order ID together with `"region": "apac"`.
>
> The token was fully verified, and the decision is still wrong. **Authentication** told the server who is calling. It did not tell the server whether this caller may act on *this order*.

---

### Concrete-to-Abstract Model

#### Step 1: Why roles alone get crowded

Suppose you try to express the refund rule using only role names: `support_apac_100`, `support_apac_500`, `support_emea_100`, and so on.

| Independent things the rule depends on | Possible roles |
| --- | --- |
| 4 regions | 4 |
| × 3 refund limits | 12 |
| × 5 product lines | 60 |
| × 2 support languages | 120 |

This is **role explosion**: the number of roles multiplies because each role name has to encode one *combination* of conditions.

Tenant-scoped assignment already keeps the tenant out of the role name. ABAC does the same for region and limit: keep one `support` role and test the rest as data.

#### Step 2: Write the condition

An **attribute-based condition** is a true-or-false test over attributes, drawn from three places you already know from the authorization decision (subject, action, resource, context):

| Attribute of | Meaning | Refund example |
| --- | --- | --- |
| **Subject** | who is acting | region, refund limit |
| **Resource** | what is acted on | order's region, status, total |
| **Context** | circumstances of this request | seconds since step-up authentication |

The action is "create a refund of this amount." Written as one rule:

$$
allow = permission \land (order.region = subject.region) \land (0 < amount \le subject.limit) \land \ldots
$$

The symbol $\land$ means "and". Anything not explicitly allowed is denied.

> [!question] Checkpoint 1  
> A company adds a sixth product line. Compare the change needed with role names only and with a condition `order.product_line in subject.product_lines`.

> [!check]- Answer & Why  
> With role names, you may need a new variant for every region, limit, and language combination: $4 \times 3 \times 2 = 24$ more roles.
>
> With the condition, the rule stays the same. You update the data listing each person's product lines. The work does not vanish: those values now have to be maintained and protected, which is the next step.

---

#### Step 3: Ask where each attribute came from

A condition can be written correctly and still be worthless, because it trusts whatever values you feed it.

**Attribute source integrity** means that an attribute is fit to decide on only when you know it was set by someone you trust for that decision, arrived without being altered, and is current enough.

For every attribute, ask three questions:

1. **Who can write it?** Include self-service profile pages and update APIs.
2. **Can it be changed on the way here?** Request bodies and client-sent headers can.
3. **How old can it be?** Token claims and cached values are copies.

Suppose the identity provider (IdP, the third-party service that logs users in) fills the `region` claim from an "office location" field that **Priya can edit on her profile page**.

She changes it to `emea`, gets a new token, and the claim is correctly signed.

| A valid signature tells you | It does **not** tell you |
| --- | --- |
| The holder of the issuer's key signed this | The value is true |
| The content was not altered after signing | The user could not choose the value before signing |
| What the issuer put there at issue time | The value is still current |

#### The structure

```mermaid
flowchart LR
    C["Caller request body<br/>writer: the caller"] -->|"what is requested: order_id, amount"| P["API handler (enforcement point)"]
    T["Verified token<br/>writer: issuer"] -->|"who: iss, sub"| P
    P --> D{"can_refund (decision point)"}
    M[("memberships<br/>writer: tenant admin")] -->|"subject attributes"| D
    O[("orders<br/>writer: order service")] -->|"resource attributes"| D
    S["Session record and clock<br/>writer: server"] -->|"context attributes"| D
    D -->|allow| R["Execute refund"]
    D -->|deny| X["Reject"]
```

The caller says **what they want**. The caller does not supply the **facts that justify it**.

`amount` is a special case. The caller chooses it because it is the thing being requested. That is safe only if the server checks it against a trusted limit and then executes *that same checked value*.

**Invariant:** every attribute that can turn a deny into an allow comes from a source whose writers are trusted for that decision, and is no older than the business can tolerate. This must hold on every path to the action.

---

#### Step 4: Stale attributes

This connects to the **exposure window** you derived for tokens: how long old authority keeps working after the truth changes.

Priya's limit is cut from 500 to 100. Assume:

- the authorization server caches user attributes for 5 minutes,
- access tokens live for 15 minutes,
- the API allows 1 minute of clock leeway.

In the worst case, a token is minted from the old cache entry just before that entry expires:

$$
W = 5 + 15 + 1 = 21 \text{ minutes}
$$

A signed, self-contained JWT does not remove the need for server-side state when changes must apply sooner than this. You need a fresh read at decision time, a per-user token version, or a denylist.

Freshness has a cost. With 6,000 active sessions, each refreshing once per token lifetime:

| Token lifetime | Average refresh load |
| --- | --- |
| 900 seconds | $6000 / 900 \approx 6.7$ requests per second |
| 300 seconds | $6000 / 300 = 20$ requests per second |

> [!question] Checkpoint 2  
> You cut the token lifetime to 5 minutes and change nothing else. What is the new worst-case window? Is that enough if a limit cut must apply to the very next request?

> [!check]- Answer & Why  
> $W = 5 + 5 + 1 = 11$ minutes. It is not enough. Shorter lifetimes shrink the window but do not close it. For "the next request," read the current limit from the authoritative database at decision time, with no stale cache in between.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit and repair the refund endpoint

**1. State the invariant.** A refund executes only if the order belongs to the caller's tenant, the caller currently holds `refund:create` there, the order is in the caller's assigned region, and the amount is within both the caller's current limit and the order total.

*Why first:* a threat is a reachable violation of an invariant. Without the invariant, you have nothing to test the design against.

**2. Find a counterexample.** Priya sends the ID of an order belonging to tenant `globex`, with `"region": "apac"` and `"amount": 450`. The original rule never loads the order, so it allows the request. If `issue_refund` looks orders up by ID alone, this is a cross-tenant refund.

**3. Audit each attribute.**

| Value used | Problem | Repair |
| --- | --- | --- |
| `body.region` | Caller writes it | Read region from the order row |
| `token.region` | User can edit its source | Use an admin-managed membership record |
| `token.role`, `token.refund_limit` | Copies that can be stale | Read current values |
| `body.order_id` | May name another tenant's order | Query with a tenant predicate |
| `body.amount` | Caller chooses it | Check type and bounds, then use that same value |

**4. Write the decision in one place.**

```python
def can_refund(member, order, amount, ctx):
    if member is None or order is None:
        return False
    if "refund:create" not in ROLE_PERMISSIONS.get(member.role, set()):
        return False
    if member.region is None or order.region != member.region:
        return False
    if member.refund_limit is None or type(amount) is not int:
        return False
    if not 0 < amount <= min(member.refund_limit, order.total):
        return False
    if order.status != "paid":
        return False
    if ctx.step_up_age is None or ctx.step_up_age > 600:
        return False
    return True
```

*Why the `None` checks:* in Python, `None == None` is true. If both regions were missing, a bare equality test would pass. Missing data must **fail closed** (deny).

**5. Load trusted values and guard the write.**

```sql
-- $1 is the tenant context the server verified by membership lookup
SELECT role, region, refund_limit FROM memberships
WHERE tenant_id = $1 AND user_id = $2;

SELECT id, region, status, total FROM orders
WHERE tenant_id = $1 AND id = $2;

-- Run after can_refund allows; proceed only if one row changes
UPDATE orders SET status = 'refunding'
WHERE tenant_id = $1 AND id = $2 AND region = $3 AND status = 'paid';
```

*Why the guarded update:* two simultaneous requests could both read `paid`. Only one can make the transition, which closes that time-of-check to time-of-use gap. This example allows one refund per order.

**6. Test the denials.** Another tenant's order, another region, `amount = 501` against a limit of 500, a missing region, and a second refund of the same order must all be rejected.

**Residual risk:** a per-refund limit does not cap the *total* Priya can refund across many orders. That would need its own rule.

---

#### Faded practice: an agent acting for Priya

A refund agent (a non-human identity) receives a short-lived token through token exchange:

```json
{"iss": "https://auth.shopdesk.example", "aud": "https://api.shopdesk.example",
 "sub": "u_priya", "act": {"sub": "agent_refundbot"},
 "scope": "refunds:write", "iat": 1798160000, "exp": 1798160300}
```

It sends:

```json
{"order_id": "ord_882", "amount": 450,
 "agent_limit": 1000, "approved_by_user": true}
```

The business rule is that an agent may refund at most 100, and never more than the user it acts for. Assume the server has recorded Priya's step-up time for this agent session.

> [!question] Faded Step  
> Complete the three blanks. Then decide the request above.
>
> 
>
```python
if "refunds:write" not in token_scopes:
    return False
agent = db.agent(tenant, ________)
if agent is None or agent.refund_limit is None or member.refund_limit is None:
    return False
effective_limit = ________
# Body fields allowed to influence this decision: ________
```

> [!check]- Answer & Why
>
> 
>
```python
agent = db.agent(tenant, token["act"]["sub"])
effective_limit = min(member.refund_limit, agent.refund_limit)
# Body fields: order_id and amount only, as the request itself
```
>
> Use `effective_limit` in place of `member.refund_limit` in the amount check, and keep every other condition.
>
> **Decision: deny**, because $450 > \min(500, 100) = 100$.
>
> - The agent's identity comes from the verified `act` claim, and its limit from a server-side registry.
> - `min` enforces authority intersection: delegation can narrow Priya's authority but never widen it.
> - `agent_limit` and `approved_by_user` are just text the caller sent. A real approval needs a server-recorded, transaction-bound approval.
> - The scope permits this *kind* of call. It does not replace the order-level checks.
>
> A long-lived API key shared by the agents would give you neither a specific user nor a short expiry, so it cannot support this rule safely, even for an internal service.

---

#### Misconception repair

**"If an attribute is in the token or the user profile, it is safe to decide on."**

| Tempting attribute | Why it can fail |
| --- | --- |
| `department` in a signed token | The user may be able to edit the profile field it was copied from |
| `plan: "enterprise"` in a token | The plan may have been downgraded after issue |
| `is_admin` in a profile | A profile update API may accept it (mass assignment) |
| `email_domain` | An unverified email address is only a claim |
| `tenant_id` from a customer's IdP | That IdP has authority only for the tenants bound to it |

The repair is not "never use token claims." A claim is usable when its issuer is trusted *for that fact*, its writers are acceptable, and its exposure window is within the requirement. Verifying the token is where this audit starts.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In your own words, explain how a token can pass every verification check and still cause a wrong authorization decision. Give two different causes.

> [!check]- Answer & Why  
> Verification establishes that the expected issuer signed the content, for this audience, and that it has not expired. It does not establish either of these:
>
> 1. **Trustworthy origin:** a user-editable field can be copied into a claim and then signed.
> 2. **Current truth:** a claim can be correct at issue time and wrong after a role, limit, or plan changes.
>
> A third valid cause is that the claims say nothing about the specific resource, so the server must still check which object is being acted on.

> [!question] Apply it to a new system  
> A multi-tenant document service allows `GET /documents/{id}/export` when the document is in the caller's tenant, **and** `user.department == doc.department`, **and** the document is not `confidential` or the caller is on the office network.
>
> - `user.department` is set only by the customer's IT admin at that tenant's own IdP. It is copied into an 8-hour server session at login.
> - `doc.department` is set by an admin and no user API can change it.
> - `doc.classification` can be changed with `PATCH /documents/{id}` by anyone who can edit the document.
> - The load balancer *appends* the real client IP to any `X-Forwarded-For` header the client sent. The app reads the **first** entry.
>
> Identify each unsafe attribute, give a request sequence that breaks the intended protection, and propose a repair.

> [!check]- Answer & Why  
> **`doc.classification` is writable by the people it restricts.** An off-network editor sends `PATCH` with `{"classification": "public"}`, then exports. Repair: restrict that field to a separate permission held by trusted classifiers, and reject it in ordinary updates.
>
> **The client IP is caller-controlled.** The caller sends `X-Forwarded-For: <office IP>`. The load balancer appends the real address, but the app reads the forged first entry. Repair: have the trusted proxy overwrite the header, or read only the entry your own proxy added, and block routes that bypass the proxy.
>
> **`user.department` has a suitable writer for this tenant but can be stale.** A user moved to another department keeps the old value for up to 8 hours in an existing session. Repair: set a maximum tolerated window, then shorten the session, end it when the department changes, or read a current server-side record. The app must actually learn of the change for any server-side record to be current.
>
> **`doc.department` is acceptable under the stated facts.** It should still be loaded from the database with the tenant predicate, never taken from the request.
>
> Your tests should include each attack above and show that it is denied.

---

### Retention Anchors

**Core primitives**

- **Attribute-based condition:** a test over subject, resource, and context attributes for a requested action.
- **Attribute source integrity:** trusted writer, unaltered path, acceptable age.
- **Role explosion:** roles multiply when their names encode combinations of conditions.

**Causal edges**

- Conditions encoded in role names → combinations multiply → role explosion.
- Attacker can write an attribute → attacker can steer the decision.
- Attribute copied into a cache or token → old authority survives for an exposure window.
- Delegated action → combine user and agent limits → authority only narrows.

**Boundary conditions**

- A valid signature does not prove a value is true or current.
- Caller input may describe the request; it must not supply its own authority.
- Missing attributes mean deny.
- ABAC conditions sit on top of tenant isolation and permissions; they do not replace them.

**Next unit:** ReBAC: Permission from Relationships.
