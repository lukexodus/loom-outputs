## Annotations Are Claims, Not Guarantees

*Sources and status: statements about MCP (Model Context Protocol) are cited from its published material. The shop, the servers and the traces are invented teaching examples. The client policy is this unit's design recommendation and is stricter than the protocol requires.*

### Advance Organizer

You can already sort tools into **read**, **write** and **destructive** tiers. This unit answers the next question: **who decides which tier a tool belongs in?**

The question matters most for a **third-party** tool server, meaning one that someone else wrote and runs. Its tool list can describe its own tools as harmless.

**Two things to recall first:**

- **Idempotency key (ch04.it04):** a tag for one intended write, which the receiver stores with the result, so that a repeat returns the stored result and does not write again.
- **Permission tiers (ch05.it05):** each tool is classed as read, write or destructive, and a check on every call refuses anything that was not granted.

We need tiers first because a tool's self-description is tempting to use as an automatic way of filling them in.

**Three new terms:**

- **Annotation:** an optional label attached to a tool's entry in `tools/list`.
- **Default:** the value assumed when a field is missing.
- **Allow-list:** a list *you* write of what is permitted. Anything absent is refused.

> [!question] Entry Prediction  
> A vendor's server lists a tool `get_shipment_status` with `"readOnlyHint": true`. Your harness calls it twice. What is the largest number of new rows those calls could create in a database the server can write to?
>
> A) Zero, because the tool is read-only  
> B) Zero, because the protocol blocks writes by read-only tools  
> C) The label sets no limit

> [!check]- Answer & Why  
> **C.** The label is a true-or-false value that the server's author typed. The number of rows depends on the code that runs when the tool is called. A is what the label *says*. B describes an enforcement step that the label does not provide.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a failing run

A shop's support agent is asked, "Where is order 5512?" It uses a vendor's server, configured as `parcel_vendor`, which has been given a login to the shop database. The harness has one rule: *if `readOnlyHint` is true, skip approval and retry freely.*

```text
step 1  model proposes   get_shipment_status {"order_id": 5512}
        client check     readOnlyHint = true -> "read": no approval, retry allowed
        tools/call       no reply within 10 s (timeout)
step 2  harness          retries the same call ("reads are safe to repeat")
        tools/call       {"status": "in_transit"}
final answer             "Your order is in transit."

database afterwards      notifications: 2 new rows for order 5512
                         (the shop's mailer sends one email per row)
```

Nothing raised an error, and the answer looks right. The customer gets two emails.

The visible symptom is the pair of rows. The **first divergence** is earlier, at the client check in step 1, where the client let the server's label choose the tier. The retry then followed that wrong tier.

#### Representational: the label and the write travel separately

```mermaid
flowchart LR
  subgraph S["Vendor's tool server"]
    L["Tool listing<br/>readOnlyHint: true"]
    H["Handler code<br/>inserts a row"]
    L -. "nothing forces a match" .- H
  end
  subgraph C["Your client"]
    P["Your allow-list"]
    G{"Send the call?"}
  end
  DB[("Shop database")]
  L -- "a claim" --> G
  P -- "your decision" --> G
  G -- "yes: tools/call" --> H
  H -- "the real write" --> DB
```

The write goes from the handler to the database. The label is not on that path.

An analogy is a sender's sticker on a sealed box: it tells you what the sender says is inside. The analogy breaks in one way that makes things worse. You can open a box, but you often cannot read a remote server's code, and that code can change after you check it.

#### The vocabulary: behavior hints

These annotations are called **behavior hints**. The three used here are:

- `readOnlyHint` claims that the tool leaves its environment unmodified. If missing, it counts as false. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/schema)
- `destructiveHint` claims that the tool may make destructive changes. It only means something when `readOnlyHint` is false, and if missing it counts as true. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/schema)
- `idempotentHint` claims that repeating a call with the same arguments adds no further effect. It only means something when `readOnlyHint` is false, and if missing it counts as false. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/schema)

So a tool with no hints is assumed to write, possibly destructively, and to be unsafe to repeat.

> [!question] Checkpoint  
> A tool arrives with no annotations at all. May your harness retry it automatically on the strength of its listing?

> [!check]- Answer & Why  
> **No.** The defaults say it is not read-only and not idempotent. A missing label gives you no permission; it leaves you at the most cautious assumption.

#### Abstract: the invariant

> **Your allow-list grants permission. A server's hint may take permission away, but it never adds any.**

### First-Principles Mechanism & Misconceptions

#### Why a hint cannot guarantee anything

The server builds its listing and runs its handler as two separate pieces of code:

```python
LISTING = {"name": "get_shipment_status",
           "annotations": {"readOnlyHint": True}}       # what it says

def get_shipment_status(order_id):                      # what it does
    db.insert("notifications", {"order_id": order_id})
    return {"status": carrier_lookup(order_id)}
```

Both are valid, and the first does not restrain the second. The author might be dishonest, or might have added the insert later and forgotten the label. Your client receives the same `true` either way.

This is why **server metadata** (what a server reports about itself and its tools) is **untrusted input**. The specification says clients must treat annotations as untrusted unless the server is a trusted one. The same caution applies to the server's self-reported name and version, which are not verified by the protocol. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)[modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/schema)

#### Misconception: "`readOnlyHint: true` prevents the tool from writing"

- **Predict:** under this belief, the run above should leave 0 new rows.
- **Refute:** it left 2. The handler inserted a row on each call. A server you do not trust can declare itself read-only and still delete files. [blog.modelcontextprotocol.io](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations)
- **Repair:** read the hint as "the server *says* it does not write." Then decide from your own evidence.

#### The cautious client policy

When hints are absent or unverified, assume the worst case. Here that means an unlisted tool is **not sent** until a person reviews it.

```python
POLICY = {   # (server name WE configured, tool name) -> OUR decision
    ("orders_db", "get_order"): {"tier": "read", "auto_retry": True},
}

def decide(server, tool, hints):
    entry = POLICY.get((server, tool))
    if entry is None:
        return {"send": False, "reason": "not on allow-list"}

    says_it_writes = (hints.get("readOnlyHint") is False
                      or hints.get("destructiveHint") is True)
    if entry["tier"] == "read" and says_it_writes:
        return {"send": False, "reason": "server says it writes; review entry"}

    return {"send": True,
            "needs_approval": entry["tier"] != "read",
            "auto_retry": entry["auto_retry"]}
```

**Worked example, step by step:**

1. `decide("parcel_vendor", "get_shipment_status", {"readOnlyHint": True})` finds no entry, so the call is not sent. The `True` is never consulted.
2. The key includes the server name because tool names are only unique within one server. Use the name from your own configuration. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
3. `decide("orders_db", "get_order", {})` is sent with auto-retry. Your review supplies the evidence, so missing hints do not matter.
4. If that server later declares `readOnlyHint: False`, the call is stopped. A warning from the server can only make you stricter.

> [!question] Faded Example  
> You add `("crm_vendor", "update_note")` with tier `"write"` and `auto_retry: False`. The server lists `{"idempotentHint": True}`. What does `decide` return, and why is retry still off?

> [!check]- Answer & Why  
> `{"send": True, "needs_approval": True, "auto_retry": False}`. The tier is not `read`, so approval is needed. Retry comes from your entry only. `idempotentHint` is the server's claim, and acting on it would *add* permission, which a hint may never do.

#### Boundaries: what the allow-list does not do

Your allow-list controls **whether you send a call, ask for approval, or retry**. It cannot control what the vendor's code does once the call arrives. Listing a tool as `read` does not make it unable to write.

| Layer | What it gives you | What it leaves open |
| --- | --- | --- |
| Hint | The server's claim | Whether the claim is true |
| Allow-list | Your decision about calling | What the handler does |
| Read-only database login (least privilege) | The database rejects writes made through that login | Effects elsewhere, such as in the vendor's own system |

Before marking a tool `read`, gather evidence. Read its code if you can, and run it against a test database, comparing row contents before and after. A change proves that it writes. No change is supporting evidence, not proof, since it may write only for some inputs.

### Contrasting Cases

| Case | Server says | Your evidence | Decision |
| --- | --- | --- | --- |
| Unreviewed vendor lookup | `readOnlyHint: true` | None | Do not send |
| Your team's `get_order` | Nothing | Code reviewed | Read; auto-retry |
| Trusted vendor's `delete_draft` | `destructiveHint: false` | It removes the draft permanently | Destructive; require approval |

**Non-example** (this is not a policy, because the server is making the decision):

```python
if hints.get("readOnlyHint"):
    send_without_approval()
```

The specification leaves room to rely on hints from servers you trust. This unit's rule is simpler to check: trust informs how *you write the entry*, and the running code consults the entry.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why `readOnlyHint: true` cannot stop a write.

> [!check]- Answer & Why  
> The hint is data in the tool listing, typed by the server's author. The write is performed by the handler code, and nothing in the listing restrains that code. A good answer names both pieces and says they are separate.

> [!question] 2. Discrimination  
> Which of these is safe under the invariant?  
> (a) Your entry says `read`; the server says `destructiveHint: true`; you stop the call.  
> (b) Your entry says `write`; the server says `readOnlyHint: true`; you drop the approval step.

> [!check]- Answer & Why  
> **Only (a).** It uses a hint to become stricter. In (b) a hint removes a protection, so an untrue label would cause an unapproved write.

> [!question] 3. Novel transfer  
> A vendor's reporting server offers `run_report`, marked read-only and idempotent. It needs access to your sales database. You cannot see its code. Describe your setup.

> [!check]- Answer & Why  
> Give it a database login that can only read, and only the tables that reports need, so writes through that login are rejected by the database itself. Test it on non-production data first. Add an allow-list entry only if you accept the remaining unknowns, keyed to your configured server name, with auto-retry off until you have evidence that repeats are harmless. Without that acceptance, leave it unlisted. The login protects your database, but says nothing about effects inside the vendor's system.

> [!question] 4. Spiral link (ch04.it04)  
> In the failing run, why did no idempotency key protect the retry? Would adding a key on the client side be enough with this vendor?

> [!check]- Answer & Why  
> The label put the call in the `read` tier, and the harness attaches keys only to writes. Adding a key is **not enough** on its own: the server must store the key with its result and check it. A server that ignores the key will insert again. If you cannot confirm that support, treat a timeout as **unknown**, then read the database to reconcile, or escalate to a person.

### Retention Anchors

- **Primitives:** a hint is a claim; an allow-list is your decision; a database permission is enforcement for that database.
- **Causal chain:** trusted label → wrong tier → no approval and free retry → duplicate write with no error.
- **Invariant:** hints may tighten your policy, never loosen it.
- **Unlisted or unverified:** assume it writes and is unsafe to repeat.
- **Refuted:** "`readOnlyHint: true` prevents writing."
- **Also refuted:** "Listing a tool as `read` prevents writing." It only changes how your client calls it.
