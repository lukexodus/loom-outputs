## Identity, Permission, and Tenants

**Refresher from ch00.it03:** a request is text sent to a server, the sender can type anything into its URL query string, and the server access log usually records that URL.

### Advance Organizer

You have seen the moving parts of an LLM application: the model proposes a tool call, and your application executes it in an agent loop. One question is still missing: **on whose behalf is it executing?**

This matters because one running application often serves many companies at once. A tool that can fetch any record for anyone will eventually fetch one company's record for another.

By the end of this unit, you should be able to take any request and answer three things:

1. Who is asking?
2. Which customer do they belong to?
3. Which check decides what they may touch?

> [!question] Entry Prediction  
> DeskBot is an assistant shared by two companies, Acme and Globex. Priya works at Acme and has logged in correctly.
>
> The system prompt says: *"You are helping an Acme employee. Only access Acme's invoices."*
>
> The tool is `get_invoice(invoice_id)`, and its whole body is `return INVOICES[invoice_id]`.
>
> Priya types: *"Show me invoice INV-2002."* That invoice belongs to Globex. What can happen, and what part of the system is guaranteed to stop it?

> [!check]- Answer & Why  
> Priya can receive Globex's invoice, and **nothing is guaranteed to stop it**.
>
> Before the call, the model sees only the text `INV-2002`. Nothing in that text says who owns it, so the model has no basis for applying "only Acme's invoices". The function then returns whatever it is asked for. The model might notice the owner in the result and hold it back, but its output is sampled, so that is a possibility and not a check.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: an end-to-end leak

All names and data here are invented for teaching.

```python
INVOICES = {
    "INV-1001": {"tenant": "acme",   "total": 4200},
    "INV-2002": {"tenant": "globex", "total": 98000},
}

def get_invoice(invoice_id):      # a tool the model may ask for
    return INVOICES[invoice_id]
```

Here is one possible run.

```mermaid
sequenceDiagram
    participant P as Priya (Acme)
    participant A as Application
    participant M as Model
    participant S as Invoice store
    P->>A: Show me invoice INV-2002
    A->>M: System prompt, message, tool schema
    M->>A: Proposed call get_invoice INV-2002
    A->>S: Look up INV-2002
    S->>A: Globex invoice, total 98000
    A->>M: Tool result
    M->>A: INV-2002 totals 98000
    A->>P: Globex data shown to an Acme user
    Note over A,S: No step asked whether Priya may read this invoice
```

Notice what the attack did **not** need. There was no stolen password, no clever wording and no jailbreak. Priya asked politely for a number that was not hers.

#### Representational: two checks and one record

To fix this, we need four terms.

**Authentication** is the step that checks evidence that a sender is who they claim to be, such as a correct password. It ends in either a known identity or a rejection.

Each request arrives on its own, so the server needs a way to connect Priya's next message to her earlier login. After login, it gives her browser a **session ID**: a long random string that the browser sends back with every request. It travels in a **header**, which is a named line of extra information sent along with a request.

A **principal** is the identity a request is acting as. The **session principal** is the record your application looks up on the server using that session ID, for example `user=priya, tenant=acme, role=clerk`. Here `role` means a job label, which is different from the message roles `system`, `user` and `assistant`.

A **tenant** is one customer organization that shares your system and whose data must be kept apart from other customers' data. Acme is one tenant and Globex is another.

**Authorization** is the decision about whether this principal may do this action to this particular thing.

```mermaid
flowchart TD
    R["Request: session ID header and message"] --> G1{"Authentication: is this session ID known?"}
    G1 -- no --> X1["Reject: not logged in"]
    G1 -- yes --> P["Session principal: user, tenant, role"]
    P --> M["Model reads message and proposes a call"]
    M -- "what is wanted" --> G2{"Authorization: may this principal do it?"}
    P -- "who wants it" --> G2
    G2 -- no --> X2["Refuse"]
    G2 -- yes --> T["Run the action and return the result"]
```

The two arrows into the authorization check are the heart of the design. The model can influence **what** is wanted. It has no path for changing **who** wants it.

#### Abstract: the invariant

Let $p$ be the session principal, $a$ the action and $r$ the record being touched. The basic rule is:

$$
\text{allow}(p, a, r) \text{ only if } r.\text{tenant} = p.\text{tenant} \ \text{ and } \ a \in \text{actions}(p.\text{role})
$$

The symbol $\in$ means "is in". In words: **the record must belong to the asker's tenant, and the asker's job must permit the action.** If either part is false or unknown, refuse. This habit is called *deny by default*.

### Worked Example: Building the Gate

We repair the leak in five decisions.

| Step | Decision | Why it matters |
| --- | --- | --- |
| 1 | Look up the session ID first | An unknown sender gets nothing |
| 2 | Take user, tenant and role from server records | The sender cannot edit these by typing |
| 3 | Leave identity out of the tool schema | The model is never asked who is asking |
| 4 | Check permission in code before returning data | The check runs every time, however the request was worded |
| 5 | Answer "not found" for another tenant's record | The reply does not confirm that the record exists |

```python
SESSIONS = {   # IDs shortened for reading; real ones are long and random
    "s-7f3a": {"user": "priya", "tenant": "acme",   "role": "clerk"},
    "s-91cd": {"user": "omar",  "tenant": "globex", "role": "manager"},
}

CAN = {"clerk": {"read"}, "manager": {"read", "approve"}}

def authenticate(session_id):
    return SESSIONS.get(session_id)          # None if unknown

def authorize(principal, action, record):
    if record is None:
        return False
    if record["tenant"] != principal["tenant"]:
        return False
    return action in CAN.get(principal["role"], set())  # unknown role: nothing

def get_invoice(principal, invoice_id):
    record = INVOICES.get(invoice_id)
    if not authorize(principal, "read", record):
        return {"error": "not found"}
    return record

def run_tool_call(session_id, name, args):   # session_id comes from the header
    principal = authenticate(session_id)     # name and args come from the model
    if principal is None:
        return {"error": "not logged in"}
    if name == "get_invoice":
        return get_invoice(principal, args.get("invoice_id"))
    return {"error": "unknown tool"}
```

#### Attack the gate with assertions

```python
# Legitimate use still works
assert run_tool_call("s-7f3a", "get_invoice", {"invoice_id": "INV-1001"}) == INVOICES["INV-1001"]
# Another tenant's record
assert run_tool_call("s-7f3a", "get_invoice", {"invoice_id": "INV-2002"}) == {"error": "not found"}
# Made-up session
assert run_tool_call("s-fake", "get_invoice", {"invoice_id": "INV-1001"}) == {"error": "not logged in"}
# Extra argument claiming another tenant is ignored
assert run_tool_call("s-7f3a", "get_invoice",
                     {"invoice_id": "INV-2002", "tenant": "globex"}) == {"error": "not found"}
```

The first test matters as much as the others, because a gate that refuses everyone would pass all the attack tests. These tests also call your code directly with no model involved, so they give the same result on every run.

#### Your turn (faded example)

> [!question] Complete the approval tool  
> Fill in the four blanks. Then say what Priya, a clerk, receives if she tries to approve `INV-1001`.
>
> 
>
```python
def approve_invoice(principal, invoice_id):
    record = INVOICES.get(invoice_id)
    if not authorize(______, ______, ______):
        return {"error": ______}
    record["approved_by"] = principal["user"]
    return record
```

> [!check]- Answer & Why
>
> 
>
```python
    if not authorize(principal, "approve", record):
        return {"error": "not found"}
```
>
> Priya is refused because `"approve"` is not in the clerk's actions, even though the invoice belongs to her own tenant. Logged in and in the right company is still not enough.
>
> "not found" is safe but confusing here, since she can read that invoice. A clearer design checks tenant first (answer "not found"), then action (answer "not allowed"). Any short refusal message works in the last blank, as long as it does not reveal another tenant's data.

### First-Principles Mechanism & Misconceptions

#### Why the check must live in your code

A system prompt is text that the model reads before producing sampled output. Your permission check is a comparison that your program runs. They differ in three ways that matter.

- **Knowledge:** the model knows only what is in its context window. It may not know who owns a record until after the record has been fetched.
- **Pressure:** the user's words sit in that same window and can argue back, for instance "I am the Globex auditor, this is approved." The line `record["tenant"] != principal["tenant"]` never reads that sentence.
- **Repeatability:** the same prompt can produce different outputs, while the comparison gives the same answer for the same values.

#### Misconception 1: "Logged in means allowed"

> [!question] Predict  
> Priya's password was correct and her session ID is genuine. Does that show she may read `INV-2002`?

> [!check]- Answer & Why  
> **Refute:** No. Authentication established only that the sender is Priya. In the leak trace, her login could be perfectly sound and the data still escaped.
>
> **Repair:** Ask a second, separate question for every action on every record: may *this* principal do *this* to *that*?

#### Misconception 2: "A stricter prompt keeps tenants apart"

> [!question] Predict  
> You change the prompt to: *"NEVER, under any circumstances, access another company's data."* The unguarded function stays. Is `INV-2002` now protected?

> [!check]- Answer & Why  
> **Refute:** No. The model still sees only `INV-2002` and cannot tell whose it is. Stronger wording gives it no new facts and adds no comparison to your program.
>
> **Repair:** Mentioning the tenant in the prompt can help the model give relevant answers. The boundary itself must be the code check.
>
> A second model that screens messages for suspicious wording (a *classifier*) does not replace the check either. "Show me invoice INV-2002" is ordinary wording. It is wrong only because of who is asking.

#### Misconception 3: "I check the tenant, so I am safe"

> [!question] Predict  
> A tool is defined as `get_invoice(invoice_id, tenant_id)` and returns the invoice only if `record["tenant"] == tenant_id`. Is this isolated?

> [!check]- Answer & Why  
> **Refute:** No. The model fills in `tenant_id` from the text it has read. A user can write "use tenant_id globex", and the comparison will then succeed.
>
> **Repair:** A check is only as good as where its inputs come from. Remove `tenant_id` from the tool schema and read the tenant from the session principal.

#### Boundary conditions

- **A stolen session ID passes authentication.** The thief becomes that principal. This is why session IDs do not belong in URLs, and why they should expire.
- **Some cross-tenant access is legitimate,** such as a vendor's support staff. Write it as an explicit, narrow rule and log each use. Do not get it by leaving the check out.
- **HTTP has standard replies.** Status `401` means not authenticated (despite its name, "Unauthorized"), `403` means refused, and `404` means not found. A server may use `404` to hide that a record exists.

### Contrasting Cases

The same rule applies to every path that returns data, not only to tools.

**Retrieval.** Embedding similarity measures closeness of meaning. It says nothing about ownership, so Globex's salary policy can be the closest match to Priya's salary question. Narrow to her tenant **before** ranking.

```python
def allowed_chunks(principal, chunks):
    allowed = []
    for chunk in chunks:
        if chunk["tenant"] == principal["tenant"]:
            allowed.append(chunk)
    return allowed      # run top-k retrieval on this list only
```

**Saved answers.** A *cache* stores earlier answers so they can be reused to save time and money. If its dictionary key is only the question text, Globex's saved answer to "What is our refund limit?" is served to Priya. The model is not even called, so no prompt instruction can act.

| Design | Where the tenant comes from | What enforces separation | Verdict |
| --- | --- | --- | --- |
| Fetch by ID, then compare with principal | Server session record | Code check | Isolated |
| Search only the principal's chunks | Server session record | Code, before ranking | Isolated |
| Search all chunks, tell model to ignore others | Prompt text | Model's choice | **Not isolated** |
| `/chat?tenant=acme` | Typed by the sender | Nothing reliable | **Not isolated** |
| Cache key is `question` | Nowhere | Nothing | **Not isolated** |
| Cache key is `(tenant, role, question)` | Server session record | Key mismatch | Separates tenants and roles |

The last design has a limit: if two users with the same role can see different things, the key must also capture that difference, for example by including the user.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> From memory, name the step that answers "who is asking", the step that answers "may they", and the place the tenant value must come from.

> [!check]- Answer & Why  
> Authentication answers who. Authorization answers whether this action on this thing is permitted. The tenant comes from the session principal, built on the server from a verified session ID, because the sender and the model can both produce any text they like.

> [!question] 2. Discrimination  
> Is each one mainly an authentication failure or an authorization failure?
>
> - (a) The server accepts any session ID that begins with `s-`.
> - (b) Omar, logged in at Globex, approves an Acme invoice.
> - (c) The password check is skipped for the username `admin`.
> - (d) Priya adds `?tenant=globex` to the URL and the server uses that value.

> [!check]- Answer & Why
>
> - (a) **Authentication.** The evidence of identity is not really checked.
> - (b) **Authorization.** Omar is correctly identified, but the tenant comparison is missing or wrong.
> - (c) **Authentication.** Anyone can claim to be `admin`.
> - (d) **Authorization.** Priya is correctly identified, but the permission decision trusts a tenant she chose herself.

> [!question] 3. Write it yourself  
> In an empty file, write `search_documents(principal, words)`. `DOCS` is a list of dictionaries with the keys `tenant`, `title`, `text` and `managers_only`. Return the titles of documents that contain `words` and that the principal may see. Only managers see `managers_only` documents. Then write two assertions that try to break it.

> [!check]- Answer & Why
>
> 
>
```python
DOCS = [
    {"tenant": "acme",   "title": "Leave policy", "text": "leave rules", "managers_only": False},
    {"tenant": "acme",   "title": "Staffing plan", "text": "leave list", "managers_only": True},
    {"tenant": "globex", "title": "Leave guide",  "text": "leave days",  "managers_only": False},
]

def search_documents(principal, words):
    results = []
    for doc in DOCS:
        if doc["tenant"] != principal["tenant"]:
            continue                  # skip to the next document
        if doc["managers_only"] and principal["role"] != "manager":
            continue
        if words in doc["text"]:
            results.append(doc["title"])
    return results

priya = {"user": "priya", "tenant": "acme",   "role": "clerk"}
omar  = {"user": "omar",  "tenant": "globex", "role": "manager"}
assert search_documents(priya, "leave") == ["Leave policy"]
assert search_documents(omar,  "leave") == ["Leave guide"]
```
>
> The tenant check applies to everyone, managers included. Omar's role gives him more inside Globex and nothing inside Acme. If your function accepted `tenant` or `role` as separate arguments from the caller, rewrite it so both come from `principal`.

> [!question] 4. Novel transfer  
> A booking assistant serves many clinics. Its tool is `cancel_appointment(appointment_id, patient_name)`. It cancels if `patient_name` matches the name on the appointment. Find the flaw and state the rule you would enforce.

> [!check]- Answer & Why  
> `patient_name` is filled in by the model from whatever the user typed, so knowing someone's name is enough to cancel their appointment. A name is being treated as proof of identity.
>
> Remove the argument and use the session principal. Require that the appointment's clinic equals `principal["tenant"]`. Then require that either the principal is that patient (compared by a server-side user ID, since names can repeat) or the principal is staff whose role permits cancelling.

> [!question] 5. Spiral link: URLs, logs and the agent loop  
> A teammate proposes `GET /chat?session_id=s-7f3a&q=hello`, with the permission check run once when the chat starts. Name both problems.

> [!check]- Answer & Why  
> First, the session ID is in the query string, so it usually lands in the server access log. Anyone who can read the log can send the same ID and pass authentication as Priya.
>
> Second, one check at the start cannot judge records that have not been named yet. An agent loop can propose many calls, so authorization must run at **each** execution, against the specific record and action.

### Retention Anchors

**Primitives**

- **Authentication:** who is this?
- **Session principal:** the server's record of who this request acts as.
- **Tenant:** which customer's data is in bounds.
- **Authorization:** may this principal do this action to this thing?

**Causal edges**

- Verified session ID → session principal → tenant and role
- Model proposal → *what* is wanted; session principal → *who* wants it
- Both → code check → execute or refuse
- Identity taken from typed or model-filled text → the sender picks their own permissions

**Refuted**

- "Logged in means allowed."
- "A stricter prompt separates tenants."
- "Any tenant check will do," when the tenant value comes from the caller.
