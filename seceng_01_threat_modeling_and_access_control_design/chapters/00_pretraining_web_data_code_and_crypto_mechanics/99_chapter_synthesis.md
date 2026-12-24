## Chapter 0 Synthesis: Pre-training: Web, Data, Code, and Crypto Mechanics

One idea runs through this chapter: **a request is a set of claims, and the server has to earn every "yes".** It asks who sent this, whether they meant to, whether they may do it, and whether it can be done *now*.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    B["Browser page or any other program"] -->|writes| R["Request: method, path, headers, body"]
    C["Cookie attached automatically"] --> R
    F["Another page makes the victim's browser send: CSRF"] --> R
    X["Attacker text runs as your origin: XSS"] --> R
    R -->|"TLS protects it between endpoints"| S["Server: every part is a claim"]
    S --> I{"Who is this? Session lookup, MAC check or signature check"}
    I -->|"no valid proof"| D["Refuse and leave state alone"]
    I -->|identified| K{"Cookie-based change? Require CSRF token or exact Origin"}
    K -->|fails| D
    K -->|"passes or not needed"| P{"May they do this to this item? Default deny"}
    P -->|no| D
    P -->|yes| T{"Does the current state allow it now?"}
    T -->|no| D
    T -->|yes| Q["Check and change state in one step, using parameters and row limits"]
    Q --> O["Response: status code, headers, body"]
    O -->|"data treated as code"| X
    O -->|"same-origin policy limits reading, CORS loosens it"| B
```

This is a thinking map, not a fixed code order. For example, the permission rule may live partly in a Python function and partly in a query's `WHERE` clause.

### Side-by-Side Discrimination Table

| Confusable pair | First idea: use it or suspect it when... | Second idea: use it or suspect it when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Authentication** vs **authorization** | You need to know *who* is asking | You need to know *what they may do* to *this* item | Any signed-in user reaches other people's records |
| **TLS** vs **MAC or signature** | Data needs privacy and tamper evidence between two endpoints | A message needs a proof of origin and integrity that travels with it | Trusting data just because it arrived over TLS |
| **Encoding** vs **encryption** | You need to represent bytes as convenient text | You need to hide contents from anyone without a key | Secrets placed in readable Base64url |
| **Hash** vs **MAC** | You compare data against a fingerprint you already trust | The fingerprint itself could be replaced by an attacker | Attacker alters the data and recomputes the hash |
| **MAC** vs **signature** | Everyone who checks is also trusted to create | Checkers must not be able to create | One compromised checker forges messages |
| **Session ID** vs **signed or MACed token** | You want a server record that you can delete to cancel | You want claims checked from the message itself | Assuming logout cancels a copied token |
| **Origin** vs **site** | Deciding what a page may read (scheme, host, port) | Deciding how `SameSite` treats a request (scheme, registrable domain) | Treating a sibling subdomain as a stranger |
| **CSRF** vs **XSS** | The victim's browser is made to *send* | Attacker text *runs* inside your origin | Adding a CSRF token and believing XSS is handled |
| **CORS** vs **server permission check** | A browser page on another origin needs to read a reply | Every request, from every caller | Scripts and tools ignore CORS entirely |
| **Query parameter** vs **row filter** | Keeping a value from becoming SQL code | Limiting which rows this user may touch | A safe query that returns someone else's data |
| **Expiry** vs **state change** | Limiting *how long* something works | Limiting *how often* an action happens | A valid approval gets used twice before it expires |

### Interleaved Practice Set

Write your answer before opening each solution.

> [!question] Problem 1: The friendly neighbour  
> An app at `https://app.example.com` sets this cookie:  
> `Set-Cookie: session=k3J9xQ; HttpOnly; Secure; SameSite=Strict`
>
> A page on `https://blog.example.com`, which an attacker has managed to edit, submits a form. The victim's browser sends:
>
> 
>
```
POST /invoices/58/approve HTTP/1.1
Host: app.example.com
Origin: https://blog.example.com
Content-Type: application/x-www-form-urlencoded
```
>
> 1. Will the browser add the session cookie?
> 2. Do `HttpOnly`, TLS or CORS stop the approval?
> 3. What should the server check?

> [!check]- Answer & Why
>
> 1. **Yes.** With no `Domain`, the cookie goes only to `app.example.com`, and that is where this request is going. The two pages are different origins but the **same site**, so `SameSite=Strict` does not hold it back.
> 2. **No.** `HttpOnly` stops scripts reading the value, but the attacker does not need to read it. TLS faithfully delivers the forged request. A plain form submission is sent without CORS asking permission first, so the write can happen even though the blog cannot read the reply.
> 3. Require that `Origin` is exactly `https://app.example.com`, and/or require a CSRF token that the blog page cannot read. Then **separately** check that this user may approve invoice 58.
>
> The `Origin` check works here because a web page cannot choose the `Origin` the victim's browser sends. It would not stop a custom program from writing any `Origin` it likes, but that program would not have the victim's cookie unless it had already been stolen.

> [!question] Problem 2: Four lines of trust  
> The policy: users who are not suspended may `GET` invoices of their own organization. Admins of that organization may also `DELETE` them. Everything else is refused.
>
> 
>
```python
def decide(user, method, invoice):
    if method == "GET" and user.get("org_id") == invoice.get("org_id"):
        return "allow"
    if user.get("suspended"):
        return "deny"
    if user.get("role") in ("admin"):
        return "allow"
    return "deny"

invoice = load_invoice(invoice_id)   # a dictionary, or None
if decide(user, method, invoice):
    do_action(method, invoice)
```
>
> Find at least four faults.

> [!check]- Answer & Why
>
> - **The caller lets everyone through.** `"deny"` is a non-empty string, so it counts as true. Compare with `== "allow"`.
> - **The suspension rule is too low.** A suspended user can still `GET`.
> - **Two missing values match.** If both `org_id` values are absent, `None == None`.
> - **`("admin")` is a string, not a set.** A role of `"ad"` or `""` passes, and a missing role raises a `TypeError`.
> - **The admin branch is too broad.** It ignores both organization and method.
> - **A missing invoice crashes the function**, because `None` has no `.get`.
>
> 
>
```python
def decide(user, method, invoice):
    if user.get("suspended") is not False:
        return "deny"
    org = user.get("org_id")
    if org is None or invoice is None or invoice.get("org_id") != org:
        return "deny"
    if method == "GET":
        return "allow"
    if method == "DELETE" and user.get("role") in {"admin"}:
        return "allow"
    return "deny"

if decide(user, method, invoice) == "allow":
    do_action(method, invoice)
```
>
> Then test each refusal as well as each success, especially another organization's invoice.

> [!question] Problem 3: The helpful file service  
> A login service issues tokens made of a Base64url payload, such as `{"user":"ana","role":"viewer","exp":...}`, plus a MAC using key $K$. A separate file service holds $K$ so it can check them.
>
> 1. Ana decodes her token and reads it. Is the MAC broken?
> 2. She changes `viewer` to `admin` and attaches a fresh SHA-256 hash. Will it pass?
> 3. An attacker takes over the file service. What new power do they gain over tokens?
> 4. Ana logs out, but someone copied her token earlier. Does it still work?

> [!check]- Answer & Why
>
> 1. **No.** Base64url hides nothing, and a MAC does not promise privacy.
> 2. **No**, assuming the service really verifies the MAC. A plain hash is not a MAC, and she does not have $K$.
> 3. They can **create** tokens for any user and role, because checking a MAC needs the same key that makes it. With a signature, the file service would hold only the public key.
> 4. **It can**, until `exp`, unless the server also keeps something that cancels it, such as a list of revoked tokens. Changing to a signature would *not* fix this.

> [!question] Problem 4: Paid twice  
> A claim should move `approved → paid`. A signed-in finance officer's request runs this:
>
> 
>
```python
row = db.execute(
    "SELECT status FROM claims WHERE id = ?", (claim_id,)
).fetchone()
if row is not None and row[0] == "approved":
    send_money(claim_id)
    db.execute("UPDATE claims SET status = 'paid' WHERE id = ?", (claim_id,))
```
>
> The query uses parameters and the user is signed in. Name two serious faults and repair them.

> [!check]- Answer & Why
>
> - **No permission check.** The officer could pay another organization's claim by sending its id.
> - **Check and change are separate.** Two simultaneous requests can both read `approved`, and both send money.
>
> 
>
```python
if decide(user, "pay", claim) == "allow":
    cur = db.execute(
        "UPDATE claims SET status = 'paying' "
        "WHERE id = ? AND org_id = ? AND status = 'approved'",
        (claim_id, user["org_id"]),
    )
    db.commit()
    if cur.rowcount == 1:          # only the winner continues
        send_money(claim_id)
        db.execute("UPDATE claims SET status = 'paid' WHERE id = ?", (claim_id,))
        db.commit()
```
>
> The new `paying` state claims the job before money moves. If sending fails partway, the claim stays visibly stuck for someone to investigate, and is not silently paid again.

### Novel Transfer Challenge

> [!question] The message with no browser  
> Your online shop receives payment notices from a payment company's **server**:
>
> 
>
```
POST /payment-events HTTP/1.1
Host: shop.example.com
Origin: https://pay.example.net
Signature: <made with the payment company's private key over the body>
Content-Type: application/json

{"merchant_id":"m_20","order_id":112,"amount":4500,"currency":"USD","status":"paid"}
```
>
> The company uses the same signing key for all its merchants. Your current handler checks `Origin`, then marks order 112 as paid. A teammate suggests adding a CSRF token.
>
> What is wrong with this design? List the checks you would make, and say what each one stops.

> [!check]- Answer & Why  
> **The two false leads**
>
> - `Origin` proves nothing here, since any program can write that header.
> - A CSRF token solves a different problem. This endpoint does not rely on a cookie that a browser attaches automatically.
>
> **The checks**
>
| Check | What it stops |
| --- | --- |
| Verify the signature over the exact body received, using a public key you obtained and trusted beforehand | Forged or altered notices |
| `merchant_id` is yours | A genuine notice meant for another shop being redirected to you |
| `status` is `paid` | A genuine notice about a failure or other event being treated as payment |
| Amount and currency match your stored order | Paying less than the order costs |
| Order is still `awaiting_payment`, changed in the same step | Repeated or simultaneous delivery triggering shipment twice |
>
> 
>
```python
# Run only after the signature, merchant_id and status checks pass
cur = db.execute(
    "UPDATE orders SET status = 'paid' "
    "WHERE id = ? AND status = 'awaiting_payment' "
    "AND total = ? AND currency = ?",
    (order_id, amount, currency),
)
db.commit()
if cur.rowcount == 1:
    start_shipping(order_id)
```
>
> **Why it transfers:** TLS protects the trip, the signature shows who wrote the body and that it is unchanged, your rules decide whether it applies, and the state change makes it count only once. None of these does another's job.
>
> A repeated notice may receive an error or a harmless "already handled" reply, depending on how the sender retries. In either case, nothing should ship again.
