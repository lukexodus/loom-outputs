## Writing Security Invariants

### Advance Organizer

You can already take one request apart and mark trust boundaries on a service call graph. Both skills tell you **where to look**. This unit tells you **what must be true** there, in a sentence that a fact can prove wrong.

- **Dissecting a request (refresher):** every request has a principal who acts on an asset, sometimes for someone else, and each claim in it is either attacker-controlled input or a server-verified fact.
- **Call graphs and trust boundaries (refresher):** a trust boundary is where data or requests pass between parts that are trusted differently.

The running system is **Ledgerly**, an invoicing web app shared by several customer companies (**tenants**). Users log in through an outside company's login service, called an **identity provider (IdP)**, like a "Sign in with…" button.

Not every principal in Ledgerly is a person:

| Non-human identity | Plain meaning |
| --- | --- |
| **Service account** | An identity belonging to a program, such as a background worker |
| **CI runner and CI token** | CI (continuous integration) is the machine that automatically builds and ships code, and its token is the secret string it shows to get access |
| **Agent** | A program, such as an AI assistant, that sends requests for a user |
| **Delegation chain** | The record of who is acting for whom: user → agent → service |

> [!question] Entry Prediction  
> Ledgerly's design document makes three statements:
>
> 1. All traffic uses TLS.
> 2. All data is encrypted at rest (stored scrambled on disk).
> 3. Every user must log in.
>
> The server's records say session `9f2c` belongs to Mia, and Mia is a member of tenant `acme` only. Then this happens:
>
> 
>
```http
GET /api/invoices/7001 HTTP/1.1
Host: app.ledgerly.example
Cookie: sid=9f2c
```
>
> 
>
```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":7001,"tenant_id":"globex","amount":48000}
```
>
> **Which of the three statements did this exchange break?** Commit to an answer.

> [!check]- Answer & Why  
> **None of them.** The channel used TLS, the disk can still be encrypted, and Mia did log in. Yet she read another company's invoice.
>
> The three statements list things that are **installed**. None of them says what must **never happen**, so none can be broken by the thing that just went wrong.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: The concrete event

Strip the exchange down to what actually happened:

| Question | Answer | How the server knows |
| --- | --- | --- |
| Who acted? | Mia | Session lookup (server-verified) |
| What did she do? | Read | `GET` returned the contents |
| To what? | Invoice 7001, owned by `globex` | Database row (server-verified) |
| What should have been required? | Membership in `globex` | Memberships table: she has none |

The number `7001` in the path is attacker-controlled input. Anyone can type a different number.

#### Stage 2: From vague goal to testable sentence (complete worked example)

The team's goal is: *"Customers' data should stay separate."* Nobody can test that yet. Sharpen it one slot at a time.

| Step | Draft | Why this step is needed |
| --- | --- | --- |
| 1. Name the asset (Y) | "the contents of an invoice belonging to tenant T" | "Data" is too broad to check. "Contents" also covers copies, such as an exported file. |
| 2. Name the action (X) | "read" | Reading and changing can have different rules, so each gets its own sentence. |
| 3. Name who is restricted | "No principal" | This covers people, workers, agents, and tools nobody has built yet. |
| 4. Add the exception (Z) | "unless it is that user, or acts for a user, who is a member of T at that moment" | Z uses only server-verified facts. A header such as `X-Tenant-Id: globex` is typed by the sender and proves nothing. |
| 5. Say how it breaks | "Someone got T's invoice contents, and Z was false then" | If you cannot describe the breaking event, you cannot test the sentence. |

The result, called **I-1**:

> **No principal may read the contents of tenant T's invoice unless it is, or acts for, a user who is a member of T at that moment.**

#### Stage 3: The abstract rule

This is a **security invariant**: a statement about what must remain true at all times, written in this shape.

> **No principal may do X to Y unless Z.**

Its **violation condition** is the exact situation that makes it false:

$$
\text{Violation} = (\text{X was done to Y}) \ \text{AND} \ (\text{Z was false at that moment})
$$

Both halves are required:

| Was X done to Y? | Was Z true? | Verdict on the invariant |
| --- | --- | --- |
| Yes | Yes | Holds |
| **Yes** | **No** | **Violated** |
| No | Yes | Holds (though a user may have a broken feature to report) |
| No | No | Holds. An attempt was refused. |

---

### First-Principles Mechanism & Misconceptions

#### Why "No … unless" works

Compare it with *"Members of T can read T's invoices."* A system that lets **everyone on the internet** read them still satisfies that sentence, because members can indeed read them. It describes a feature and cannot detect excess access.

The "No … unless" form puts the limit first. A single event with X done and Z false disproves it. That is what makes it testable.

#### Every-path scope

I-1 names no URL, service, or database table. That omission is deliberate. **Every-path scope** means the invariant applies to every route by which X can be done to Y, including routes added later.

(svg_diagram) Mermaid source for the routes that reach invoice contents:

```mermaid
flowchart LR
    U["Browser (user)"] -->|"GET invoice"| API["Web API"]
    AG["AI assistant (agent)"] -->|"acts for user"| API
    API -->|"SELECT"| DB[("Invoices")]
    API -->|"export job"| W["Export worker (service account)"]
    W -->|"SELECT"| DB
    W -->|"writes CSV copy"| F["File store"]
    U -->|"download link"| F
    S["Support tool"] -->|"direct SQL"| DB
    CI["CI runner"] -->|"backup job"| DB
```

A check in the Web API protects only the requests that pass through it. The invariant still applies to the support tool, which never does.

The same asset, two queries:

```sql
-- Web API. $1 comes from the URL; $2 comes from the server's session lookup.
SELECT i.id, i.amount
FROM invoices i
JOIN memberships m ON m.tenant_id = i.tenant_id
WHERE i.id = $1 AND m.user_id = $2;

-- Export worker. $1 is copied from the job message.
SELECT id, amount FROM invoices WHERE tenant_id = $1;
```

The first query enforces Z. The second does not check who asked. Both are parameterized, which stops input being run as SQL but says nothing about tenants.

So you can reach one of three verdicts about a path:

- **Violated:** you have an event where X happened and Z was false.
- **Holds here:** something on this path makes sure Z is true.
- **Not guaranteed:** no bad event is shown, but nothing on this path ensures Z. For the worker, you must check what happens before the job is created *and* when the file is downloaded.

#### Invariants and state machines

A state machine has states and event-triggered transitions. An invariant must be true **after every transition, in every state**. Guards are how you keep it true.

```mermaid
stateDiagram-v2
    [*] --> Requested : ask for export [requester is member of T]
    Requested --> FileReady : worker builds file
    FileReady --> Delivered : download [downloader is member of T now]
```

The first guard alone is not enough. Membership can change between `Requested` and `Delivered`, and I-1 says "at that moment".

#### Misconception 1: "Naming a control states what must be true"

A **control** is a mechanism you install, such as TLS or encryption.

> [!question] Predict  
> The team adds: "Invoices are encrypted with a strong algorithm." Does Mia's request for invoice 7001 now fail?

> [!check]- Answer & Why  
> **Refute:** No. The server decrypts the row in order to answer, then sends it to her. Encryption at rest protects against someone reading the raw disk, and Mia is asking the application.
>
> **Repair:** write the outcome first ("No principal may read … unless …"), then ask which mechanisms keep it true on each path. This is also why threat modeling is not a compliance checklist. Every box can be ticked while I-1 is being violated.

#### Misconception 2: "Logged in means allowed"

> [!question] Predict  
> Which fact did Mia's login establish: who she is, or which invoices she may read?

> [!check]- Answer & Why  
> **Refute:** only who she is. Her session maps to `mia`, and nothing about that mentions invoice 7001.
>
> **Repair:** Z must state a **relationship between this principal and this asset**, such as "is a member of the tenant that owns it". "Unless logged in" would have accepted Mia's request.

#### Misconception 3: "A signed stateless token removes the need for revocation records"

A **JSON Web Token (JWT)** is Base64url text carrying JSON facts plus a signature or message authentication code. "Stateless" means the service checks it without looking anything up. Here is a decoded payload signed by the IdP:

```json
{"iss":"https://login.idp.example", "sub":"mia", "aud":"ledgerly-api",
 "tenant":"acme", "scope":"invoices:read",
 "iat":1798200000, "exp":1798203600}
```

`iss` is who issued it, `sub` is whom it is about, `aud` is which service it is for, and `scope` lists permitted kinds of action. `iat` and `exp` are issue and expiry times in seconds, so it lasts 3600 seconds (one hour).

> [!question] Predict  
> The token is issued at 10:00. Mia is removed from `acme` at 10:05. At 10:20 she reads an `acme` invoice. The signature is valid and the token has not expired. Is I-1 violated?

> [!check]- Answer & Why  
> **Yes.** X happened, and Z ("is a member at that moment") was false.
>
> **Refute:** the signature shows what the issuer stated at 10:00. It cannot report an event at 10:05.
>
> **Repair:** choose openly. Either the API looks up current membership or a list of revoked (cancelled) tokens, both of which are server-side records, or you weaken the sentence to "was a member within the last 5 minutes" and make tokens expire that fast. Short lifetimes limit how stale the facts get. They do not give immediate removal.

#### Misconception 4: "Long-lived keys are fine for internal services"

An **API key** is a secret string a program sends to get access. Ledgerly's CI runner uses one that was created 14 months ago and can change anything in the production database.

The invariant, **I-CI**:

> No principal may change the production database unless it is a CI job running a reviewed change, using a token issued for that job less than 15 minutes ago and limited to that change.

> [!question] Predict  
> A developer copies the old key to a laptop and fixes one row. The laptop is on the company network. Violated?

> [!check]- Answer & Why  
> **Yes.** A change happened, and Z fails: no CI job, no reviewed change, no freshly issued token.
>
> **Refute:** "internal" describes a network location, not who is calling or why. Anyone holding the string can use it.
>
> **Repair:** issue a **just-in-time** token (created only when the job starts) that is **short-lived** and **scoped** (limited to named actions).

#### Delegation and consent grants

A **consent grant** is what you approve on an "Allow this app to…" screen, a pattern standardized by **OAuth**. Mia approves: *Assistant may `invoices:read` and `invoices:write`.* The assistant then receives a token like this:

```json
{"sub":"mia", "act":{"sub":"assistant-agent"},
 "aud":"ledgerly-api", "tenant":"acme",
 "scope":"invoices:read invoices:write", "exp":1798200600}
```

`sub` says **for whom**, and `act` (actor) says **who is actually acting**. The grant's **blast radius** is everything that could be touched if the agent misbehaves. Here that includes changing invoices, even if Mia only wanted summaries.

The invariant for agents, **I-2**, has a two-part Z:

> No agent may read tenant T's invoice contents for user U unless U is a member of T **and** U's grant to that agent covers reading in T.

A valid grant cannot give the agent more than Mia has, and Mia having access does not mean the agent was given it.

One limit on all of this: an invariant is only as complete as its exceptions. If a nightly billing job must read invoices with no user involved, Z has to name that case and its conditions. Otherwise the sentence declares a required behaviour to be a violation, and people stop taking it seriously.

---

### Contrasting Cases

| Sentence | Invariant? | Why | Repair if needed |
| --- | --- | --- | --- |
| "No principal may change an invoice's amount unless it acts for a current billing manager of the owning tenant." | **Yes** | Has X, Y, and a checkable Z | None |
| "No agent may send a payment reminder for U unless U granted that agent the send action." | **Yes** | Covers delegation on any path | None |
| "The system shall be secure." | No | Nothing specific could disprove it | Name an asset and an action |
| "All data is encrypted." | No | Names a control | "No one may read stored invoice contents from a disk copy unless they hold the decryption key." |
| "Members can read their invoices." | No | Grants access but limits none | "No principal may read … unless …" |
| "No user may access data they should not." | No | Z just repeats the goal | State the relationship that makes access right |

#### Judging system states (complete worked example)

**Records:** Mia was in `acme` until 10:05. Lena is in both `acme` and `globex`. Sam is a support engineer and belongs to no tenant. Invoice 7001 is `globex`, and 7002 is `acme`.

**Method:** (1) Did the action actually happen? (2) Which tenant owns the asset? (3) Who was it done for? (4) Was Z true at that time?

| Event | Reasoning against I-1 | Verdict |
| --- | --- | --- |
| E1: at 09:50 Mia reads 7002 | Read happened. Owner `acme`. Mia was a member then. | Holds |
| E2: at 10:20 Mia downloads an `acme` export she requested at 10:00 | Contents delivered. Mia was no longer a member. Request time does not rescue it. | **Violated** |
| E3: Sam reads 7001 with direct SQL | Read happened. Sam is in no tenant and acts for no member. | **Violated** |
| E4: Mia requests 7001 and gets `404 Not Found` | No contents were returned. | Holds |

If the business wants support access, E3 shows the sentence is incomplete. It should be amended deliberately, for example: "…or is a support engineer handling an open ticket from a member of T."

#### Your turn (faded example)

> [!question] Complete the last step  
> E5: Lena's assistant holds a token with `"tenant":"acme"` and reads invoice 7001. Steps 1 to 3 are done: the read happened, the owner is `globex`, and it was done for Lena. Give the verdict under **I-1** and under **I-2**.

> [!check]- Answer & Why  
> **I-1: holds.** Lena is a member of `globex`, which is all I-1 asks.
>
> **I-2: violated.** Her grant covered `acme` only. The agent used her wider membership to go beyond what she handed over.
>
> A verdict is always **about a particular sentence**. If E5 looks wrong to you but I-1 allows it, you need I-2 as well.

---

### Exit Check (Unassisted Production)

Answer in writing before opening each block.

> [!question] 1. Mechanism recall  
> Why can "Managers can approve refunds" never expose an unwanted approval? What two things must a violation contain?

> [!check]- Answer & Why  
> It only says one group **can** act. It stays true if everyone else can too. A violation needs **X actually done to Y** and **Z false at that moment**. The "No … unless" form sets a limit that one such event breaks.

> [!question] 2. Discrimination  
> Which of these is an invariant? Rewrite the other one.
>
> - (a) "All service-to-service traffic uses TLS."
> - (b) "No principal may delete a tenant unless it acts for a current owner of that tenant."

> [!check]- Answer & Why  
> **(b)** is an invariant: it has an action, an asset, and a checkable condition.
>
> **(a)** names a control. One rewrite: "No principal may read or alter data travelling between two services unless it is one of those two services." This states what TLS was there to achieve, and applies to paths where someone forgot to turn it on.

> [!question] 3. Novel transfer  
> **FixIt** serves property-management firms (each firm is a tenant). Users log in through an outside IdP. A maintenance bot with a service account creates work orders and sends them to repair companies. Orders can also arrive through a bulk file import and a phone-line service.
>
> The goal is: *"The bot must not spend a firm's money without a human's say-so."*
>
> a. Write the invariant and its violation condition.  
> b. List the paths it must cover.  
> c. A manager approves order 55 at $300. The bot then changes it to $3,000 and sends it. Judge this.  
> d. The bot tries to send an unapproved order and gets `403 Forbidden`. Nothing is sent. Judge this.

> [!check]- Answer & Why  
> **a.** A strong answer: "No principal may send a work order that commits firm T's money unless a current manager of T approved **that order at that amount**." Violation: an order was sent, and no such approval existed at the time of sending. Saying "no principal" matters because a restriction on the bot alone leaves import and phone routes open. If you kept it to the bot to match the goal exactly, say so and write a second sentence for the other senders.
>
> **b.** The bot's own requests, bulk import, the phone-line service, any web page or admin tool that sends orders, and any other program that can contact repair companies.
>
> **c.** **Violated.** The approval covered $300. If your Z was only "a manager approved the order", your sentence would accept this event, so tie approval to the amount.
>
> **d.** **Holds.** The action did not happen. This was a rejected transition.

> [!question] 4. Spiral link  
> In the export state machine, someone puts the membership guard only on `ask for export`. Using states, transitions, and I-1, explain what is wrong. Then name which slots of the invariant come from dissecting a request.

> [!check]- Answer & Why  
> Membership can be removed while the job sits in `Requested` or `FileReady`. The unguarded download transition can then deliver contents when Z is false. The guard must be on the transition that **does X**, using facts current at that moment.
>
> Dissecting a request supplies the **principal** (who acts, and for whom), **X** (action), **Y** (asset), and the server-verified facts from which **Z** is built.

---

### Retention Anchors

**Primitives**

- **Security invariant:** "No principal may do X to Y unless Z."
- **Every-path scope:** the sentence applies to every route to Y, including copies, background jobs, tools, and agents.
- **Violation condition:** X was done to Y **and** Z was false at that moment.

**Causal edges**

- Vague goal → no breaking event can be described → nothing to test.
- Z built from attacker-controlled input → the sender can make Z look true.
- Check on one path only → other paths are not guaranteed.
- Facts copied into a token → they can go stale before it expires.
- Broad consent grant → larger blast radius if the agent misbehaves.

**Refuted misconceptions**

- Encryption or TLS does not state what must be true.
- A login does not say what someone may do.
- A valid signature does not show that a fact is still current.
- "Internal" does not make a long-lived key safe.
- A ticked checklist does not show that an invariant holds.

**Next:** you will take a sentence like I-1 and work out the exact series of requests that would make it false.
