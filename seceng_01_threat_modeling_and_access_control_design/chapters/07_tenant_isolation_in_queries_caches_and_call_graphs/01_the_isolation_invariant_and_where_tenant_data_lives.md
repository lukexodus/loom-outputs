## The Isolation Invariant and Where Tenant Data Lives

### Advance Organizer

So far you have protected **one object from the wrong user**. This chapter protects **one customer organization from another**. A *tenant* is one such customer of a shared system, for example a company that pays to use your billing product.

The problem for this unit is where the wall between tenants actually stands, and which single mistake gets through it.

Two refreshers:

- **Security invariant:** a statement that must hold on every path through the system, with a clear condition that counts as breaking it.
- **IDOR (insecure direct object reference):** the server fetches an object by the ID the caller sent, without checking that this caller may act on that object.

> [!question] Entry Prediction  
> A billing product moves from one shared `invoices` table to **a separate database for each customer**. Which of these bugs can no longer leak another customer's data?
>
> - (a) The invoice lookup never checks who owns the invoice.
> - (b) The API picks which database to open from an `X-Tenant` request header.
> - (c) A reporting service holds every database password and takes the customer name from the request body.
>
> Commit to an answer before opening the block.

> [!check]- Answer & Why  
> **Only (a).** A lookup by ID inside Acme's database cannot return a Globex row, because no Globex rows are there. In (b) and (c), the caller still influences *which database gets opened*. The separation is real, but something has to choose a side of it, and that choice can be wrong.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One request that goes wrong

Priya works at Acme. Her browser, or an AI agent acting for her, sends:

```http
GET /api/invoices/8812 HTTP/1.1
Host: billing.example.com
Authorization: Bearer eyJhbGciOi...
```

The server checks the token's signature, issuer, audience and expiry. All pass. The payload is:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-417",
  "aud": "https://billing.example.com/api",
  "scope": "invoices:read",
  "tenant": "acme",
  "exp": 1798186200
}
```

`tenant` is a custom claim that this system's authorization server adds. For an agent, the consent screen that led to this token said *"Billing Assistant can read invoices."*

The server then runs:

```sql
SELECT id, tenant_id, customer, amount_cents FROM invoices WHERE id = ?;   -- ? = 8812
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 8812, "tenant_id": "globex", "customer": "Initech", "amount_cents": 4200000}
```

Priya has just read Globex's invoice. Look at what did *not* stop it:

| Check that passed | What it actually established |
| --- | --- |
| Valid signature, issuer, audience, expiry | The token is genuine, current and meant for this API |
| `sub: user-417` | Who the caller is |
| `scope: invoices:read` | The *kind* of action the client may perform |
| `tenant: acme` | Which tenant she acts for, **but the query never used it** |

The scope says "invoices", not "*whose* invoices". A consent grant limits what a client may attempt. It does not draw the line between tenants, so a broad grant on top of a missing data check has a very large blast radius.

#### Step 2: Three places to put the data

A **schema** is a named folder of tables inside one database, so `t_acme.invoices` and `t_globex.invoices` are two different tables. A **database account** is the username and credential a program uses to connect. A **connection** combines a server address, a database name and an account.

- **Pooled** data means tenants share a storage container. A value in each row says whose it is, and code must compare it.
- **Siloed** data means each tenant has its own container. Separation depends on which container gets opened.

These are two ends of a range. Schema-per-tenant sits between them: the tables are separate, but the database is shared.

```mermaid
flowchart LR
  U["Caller acting for Acme"] -->|"request + token"| API
  subgraph TB["Server side of the trust boundary"]
    API["Billing API verifies the token"]
    API -->|"A. compare which tenant_id?"| S["Shared table: Acme and Globex rows together"]
    API -->|"B. name which schema?"| SC["One database: t_acme and t_globex"]
    API -->|"C. open which connection?"| D["Separate databases: db_acme and db_globex"]
  end
```

Each arrow carries a **choice**. Each choice is a place where isolation can fail.

#### Step 3: Find the single mistake in each layout

Ask three questions of any layout:

1. **Selector:** what narrows the data to one tenant?
2. **Source:** where does that value come from?
3. **Reach:** if the selector is wrong, what can the database account still touch?

| Layout | Selector | One mistake that leaks | What it exposes |
| --- | --- | --- | --- |
| Shared table (pooled) | `tenant_id` comparison in a query | One query omits it | Whatever that query can reach, across all tenants |
| Schema per tenant | Schema name in the SQL | Name taken from caller input | The chosen tenant's tables, through every query using that name |
| Database per tenant (siloed) | Which connection is opened | Connection chosen from caller input | The chosen tenant's whole database, as far as the account allows |

The trade is visible here. A shared table gives **many places** to make a mistake, one per query. Siloing concentrates the choice in **few places**, but a mistake there can open an entire tenant.

#### Step 4: The abstract rule

**Tenant isolation invariant:** on every path, an action on a tenant-owned asset succeeds only if that asset belongs to the tenant the caller is *verifiably* acting for.

$$
\text{succeeds}(\text{caller}, \text{action}, \text{asset}) \Rightarrow \text{owner}(\text{asset}) = \text{actingTenant}(\text{caller})
$$

The violation condition is any successful read or write where the two sides differ. "Verifiably" means that `actingTenant` rests on a server-verified fact, such as a claim in a validated token. A header or body field the caller typed does not qualify. The next unit studies how to establish that value.

**Cross-tenant path:** a concrete chain of steps, starting from something an attacker can do, that ends in a violation of this invariant. It is your counterexample trace. If you can write one, the threat is reachable. If you believe none exists, you must say which control blocks each route.

One boundary condition: some systems allow deliberate crossing, such as a support engineer helping a customer. That needs its own explicit, recorded source of authority and must be denied by default. The rule then changes in a stated way, and is not silently skipped.

---

### First-Principles Mechanism & Misconceptions

#### Why the database does not save you by default

The database sees the **application's** account, not Priya. Suppose the app connects with one service account that can read everything. Every query then runs with that authority, whoever asked.

That makes the application a **confused deputy**: a component with broad authority that can be steered by a caller with narrow authority. Isolation holds only if something narrows the authority before the data is touched. That something is application code, a restricted database account, or both.

Seen as a state machine, each request must pass guards before it is served:

```mermaid
stateDiagram-v2
  [*] --> Received
  Received --> Verified: token checks pass
  Received --> Rejected: a token check fails
  Verified --> StoreChosen: store derived from verified tenant
  Verified --> Rejected: no store for that tenant
  StoreChosen --> Served: asset is in tenant and caller may do this action
  StoreChosen --> Rejected: otherwise
```

To audit a design, look for any route to `Served` that skips a guard, or any guard that reads caller-controlled input.

#### The main misconception

> [!question] Predict  
> "We give every tenant its own database, so the application no longer needs authorization checks." Name two different requests that would prove this wrong.

> [!check]- Answer & Why  
> **Refute, first request (wrong database):** Priya sends her valid Acme token with `X-Tenant: globex`. If the API opens `db_globex` because of the header, she reads Globex data. The token proved who she is, and nothing checked whether she may open that database.
>
> **Refute, second request (right database, wrong object):** Priya requests another Acme employee's private expense report by ID. It is in `db_acme`, so no tenant boundary is crossed, yet it is still IDOR. Likewise, an ordinary user calling `DELETE /api/users/{id}` is a function-level authorization failure.
>
> **Repair:** a silo narrows *which rows a query can find*. The application must still (1) choose the silo from a verified fact and (2) decide whether this subject may perform this action on this object. Tenant isolation is one invariant among several.

A further boundary case: even a separate application copy per tenant needs a check. If the Acme and Globex copies accept the same issuer and audience, Acme's token passes authentication at Globex's copy. Each copy must reject tokens for other tenants, either by using a tenant-specific audience or by checking a verified tenant claim.

#### Worked Example: the siloed design that still leaks

**Spec:** each tenant has its own database. The Billing API calls an internal Report Service. That service uses a static API key to authenticate its callers and holds a password for every database.

```mermaid
flowchart LR
  P["Priya, token says acme"] -->|"POST /reports, body says globex"| API["Billing API"]
  API -->|"static API key, body forwarded"| R["Report Service, holds all passwords"]
  R -->|"opens connection named in body"| G["db_globex"]
  R -.->|"intended"| A["db_acme"]
```

**Step 1. State the invariant.** A report contains only data owned by the tenant Priya verifiably acts for. *Why first:* without it, "the Report Service reads Globex" is just a feature.

**Step 2. Write the cross-tenant path.** The attacker capability is any valid Acme login plus the ability to edit a request body. She sends `{"tenant": "globex"}`. The API authenticates her and forwards the body. The Report Service sees a correct API key and opens `db_globex`. *Why it works:* the key says "the API is calling" and says nothing about for whom.

**Step 3. Locate selector, source and reach.** The selector is the connection, its source is the request body, and its reach is every database. *Why this matters:* the source explains the leak, and the reach explains why it is severe.

**Step 4. Fix the source.** The API exchanges Priya's token (RFC 8693 token exchange) for a short-lived one aimed only at the Report Service. The API authenticates that exchange with its own workload identity, so no static key is needed.

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-417",
  "act": {"sub": "svc-billing-api"},
  "aud": "https://reports.internal.example",
  "scope": "reports:create",
  "tenant": "acme",
  "exp": 1798186200
}
```

The Report Service validates it and maps `tenant` to a connection through a fixed server-side table. An unknown value is rejected. *Why:* the authorization server copies the tenant from Priya's verified token, so the body has no say. The `act` claim records who is acting on her behalf.

**Step 5. Shrink the reach.** Remove the stored passwords. A credential issuer gives the Report Service a short-lived account for **one** database, only after validating the same token. *Why:* a later selection bug then meets an account that cannot open the other database.

**Step 6. Record residual risk.** A compromised Report Service can still misuse the tokens and credentials it currently holds until they expire. The credential issuer now reaches every tenant and needs strong protection. *Why:* a mitigation moves trust, and the threat model should say where it went.

#### Faded Example: your turn

A schema-per-tenant API runs this code with one database account that can read all schemas:

```python
schema = request.headers["X-Workspace"]
sql = "SELECT id, customer, amount_cents FROM " + schema + ".invoices WHERE id = ?"
```

The invariant is given: an invoice is returned only from the schema of the caller's verified tenant.

> [!question] Complete the analysis
>
> 1. Write the cross-tenant path as one request.
> 2. Fill in selector, source and reach.
> 3. Rewrite the source, and say what else is wrong with building SQL this way.
> 4. Reduce the reach.

> [!check]- Answer & Why
>
> 1. An Acme user sends `GET /api/invoices/8812` with a valid Acme token and `X-Workspace: t_globex`.
> 2. The selector is the schema name, the source is a caller-controlled header, and the reach is every schema.
> 3. Look up the schema from the verified claim, for example `SCHEMAS.get(claims["tenant"])`, and reject if nothing is found. String-building also permits SQL injection. A parameterized query's `?` stands for a *value*, not a schema name, so the name must come from a fixed server-side list.
> 4. Connect with an account that can read only that tenant's schema. If each request could freely pick among all accounts using the same header, this would add nothing, because the account choice must also follow the verified tenant.
>
> **Why the parameterized `id` did not help:** it stopped the ID from being read as SQL. It did not decide which table the caller was entitled to search.

#### Four related beliefs, tested against the same invariant

| Belief | Why it fails here | Repair |
| --- | --- | --- |
| "Signed JWTs need no server-side revocation state." | A contractor removed from Acme may hold a token saying `acme` until it expires. The signature stays valid. | Set the exposure window you accept. To cut access sooner, keep state such as a denylist, token version or introspection. |
| "They logged in, so they may access it." | Priya was correctly authenticated while reading Globex's invoice. | Decide on subject, action, resource and context at each access. |
| "Long-lived API keys are fine internally." | The worked example's key identified a caller but no user. A leaked copy keeps working until someone rotates it. | Use workload identity and short-lived, audience-restricted tokens. Delegate the user's authority explicitly. |
| "Threat modeling means ticking a compliance list." | "Separate database per tenant ✓" was true while the Report Service leaked. | State invariants and search for reachable violations. |

---

### Contrasting Cases

| Case | Design and request | Cross-tenant path? | Deciding reason |
| --- | --- | --- | --- |
| A | Shared table; lookup uses only `id` | **Yes** | Nothing narrows the rows to a tenant |
| B | Database per tenant; connection chosen from the `Host` name, never compared with the token | **Yes** | The caller can choose which host to send the token to |
| C (non-example) | Shared table; `WHERE id = ? AND tenant_id = ?`, with the second value from the validated token | **No**, on this path | Pooled data is safe here because the comparison uses a verified value |
| D (non-example) | Database per tenant, connection chosen correctly; Acme user reads a colleague's private draft | **No**, but still a violation | Object-level authorization failed inside one tenant |
| E | Shared table is correct in the API; a nightly export service copies all rows into one file that any tenant's admin can download | **Yes** | A second path reaches the data without the API's check |

Case C does not prove the whole system safe. The invariant has every-path scope, so each export, internal service, agent tool and maintenance script needs the same argument. Siloed data can also become pooled again downstream, for instance when all databases feed one analytics store. A CI token that can migrate every tenant database is another wide-reach identity: issue it just in time, restrict which pipeline may claim it, and include it in the model.

---

### Exit Check (Unassisted Production)

Close the material above and answer in your own words.

> [!question] 1. Mechanism recall  
> Why does a database per tenant not, by itself, enforce the tenant isolation invariant?

> [!check]- Answer & Why  
> The separation only limits what is found *after* a database is opened. Some component must choose the database, and if caller-controlled input drives the choice while that component's authority covers many tenants, it acts as a confused deputy. Object-level and function-level checks are also still needed within a tenant. A complete answer mentions the **choice**, its **source** and the **reach** of the credential.

> [!question] 2. Discrimination  
> Which layout mistake is each of these, and which would a move to separate databases fix?
>
> - (i) `PATCH /api/invoices/8812` updates a row by ID only, in a shared table.
> - (ii) An internal service opens whichever database its caller names.
> - (iii) A user edits another user's invoice within the same company.

> [!check]- Answer & Why
>
> - (i) A missing ownership comparison in pooled data. It is a cross-tenant **write**. Separate databases would stop it crossing tenants, *provided the right database is selected*. Whether this user may edit this invoice still needs checking.
> - (ii) A wrong-selector mistake in siloed data. Separate databases do not fix it.
> - (iii) Not a cross-tenant path. It is horizontal escalation within a tenant, assuming the policy forbids that edit, and changing the layout does not fix it.
>
> **Why:** a layout changes which mistakes can cross tenants. It does not change who is entitled to do what.

> [!question] 3. Novel transfer  
> A clinic scheduling product uses a third-party IdP for staff login and one schema per clinic. An AI scheduling agent, with offline access granted by a clinic administrator, reads patient messages and calls `get_appointments(clinic, date)`. The tool server uses a long-lived key for a database account that can read all schemas, and trusts the `clinic` argument. Produce the invariant, one cross-tenant path, a redesigned authorization chain and the residual risk.

> [!check]- Answer & Why  
> **Invariant:** the agent's tools read or change only data of the clinic for which the delegating user's authority was verified.
>
> **Path:** an attacker who can send a patient message to Clinic A embeds an instruction to fetch Clinic B's appointments. This is indirect prompt injection. The model calls `get_appointments("clinic-b", ...)`, the tool server trusts the argument, and its account reads Clinic B's schema. The result may then leave through the agent's reply.
>
> **Redesign:**
>
> - Bind each clinic to its expected IdP issuer, and identify users by issuer plus subject.
> - Give the agent its own identity. Obtain a short-lived, narrowly scoped token through delegation, with the clinic claim from the verified grant and an `act` claim naming the agent.
> - Have the tool server validate the token, derive the schema from it through a fixed mapping and ignore or remove the `clinic` argument.
> - Replace the long-lived all-schema key with a just-in-time account limited to that schema.
> - Make offline access revocable across the whole chain, and log the user, agent, clinic and action.
> - Require transaction-bound approval for high-impact changes.
>
> **Why:** the control sits outside the model, so a persuaded model still cannot widen its authority.
>
> **Residual risk:** injected text can still make the agent misuse what it may legitimately do within Clinic A. A compromised tool server or credential issuer also remains a risk.

> [!question] 4. Spiral link  
> Take `GET /api/invoices/8812` sent by an agent for Priya. Say who acts, on what, and for whom. Then explain how this IDOR differs between a shared table and a database per tenant.

> [!check]- Answer & Why  
> The **agent** acts (the actor), on **invoice 8812** (the asset), with the action *read*, **for Priya** (the subject), within **Acme** (the tenant). The API must base the decision on verified facts about the agent and Priya, and the agent gets no more than the intersection of what it was granted and what Priya may do.
>
> In a shared table, a lookup by ID alone can return another tenant's invoice. In a correctly selected database per tenant, it can return only an Acme invoice, but possibly one Priya is not entitled to see. **The bug survives, while its blast radius shrinks.**

---

### Retention Anchors

**Primitives**

- **Tenant isolation invariant:** a successful action touches only assets of the verifiably acting tenant, on every path.
- **Pooled versus siloed:** shared container with per-row comparison, versus separate containers with a selection step.
- **Cross-tenant path:** a concrete, reachable counterexample to the invariant.
- **Audit questions:** selector, source, reach.

**Causal edges**

- Missing comparison in pooled data → rows cross tenants.
- Caller-controlled selector in siloed data → the wrong container is opened.
- Broad database account → a selection mistake has a wide blast radius.
- Verified source plus narrow, short-lived credential → one bug is less likely to become a leak.

**Refuted**

- A database per tenant removes the need for application authorization.
- A valid login or scope establishes access to a particular object.
- A signature removes the need for revocation state.
- Internal services and agents can safely rely on long-lived keys.
- A ticked checklist shows the invariant holds.
