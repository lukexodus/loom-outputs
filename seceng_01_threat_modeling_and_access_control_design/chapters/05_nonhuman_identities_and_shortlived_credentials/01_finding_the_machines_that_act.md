## Finding the Machines That Act

*SecEng 01 · Chapter 5: Non-Human Identities and Short-Lived Credentials · Unit 38 of 75*

### Advance Organizer

So far you have asked who is making a request, and whether that principal may do this action on this object. Most of the examples had a person behind them. This unit covers the callers that are programs: scheduled jobs, services, AI agents and build pipelines.

The problem it solves is that **you cannot write a security invariant about an actor you never listed.**

Two refreshers:

- **Call graphs and trust boundaries:** a call graph shows which component calls which, and a trust boundary is where data or requests pass between parts you trust differently.
- **Authorization:** every request needs its own allow-or-deny decision, however the caller proved who it is.

The running system is **Ledgerly**, an invoicing app shared by many customer companies (tenants). Maya is an accountant at the tenant Acme. Ledgerly has:

- a web API
- a nightly export job that emails invoice files
- an AI report agent (a program that uses a language model to choose which calls to make)
- a build pipeline (an automated script that tests and deploys code whenever someone pushes a change)

> [!question] Entry Prediction  
> At 02:00, an emergency switch disables every **human** account in Ledgerly. Can anything still read or change Acme's invoices? Name what you expect, and why, before reading on.

> [!check]- Answer & Why  
> Yes. The export job logs in to the database as itself. The web API has its own database login. The pipeline holds credentials that can change the database and replace running code. The agent may also still hold a token that the API accepts.
>
> Disabling people removes only the authority that the system actually ties to those people. A program with its own credential is unaffected.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three traces at 02:00

**Trace 1: the export job queries the database.** It logs in as `export_svc`.

```sql
-- connected as export_svc
SELECT id, tenant_id, total FROM invoices WHERE created_at >= $1;
```

There is no tenant condition, because the job's work covers all tenants. No person is logged in, and the database sees only `export_svc`.

**Trace 2: the report agent calls the API.** Yesterday Maya asked it for an overnight report.

```http
GET /invoices?month=2026-12 HTTP/1.1
Host: api.ledgerly.example
Authorization: Bearer eyJhbGciOi...
```

The token's decoded payload:

```json
{
  "iss": "https://auth.ledgerly.example",
  "sub": "user-maya",
  "client_id": "report-agent",
  "aud": "https://api.ledgerly.example",
  "scope": "invoices:read reports:write",
  "exp": 1798167000
}
```

`sub` says whose authority is being used (Maya's). `client_id` names the client application doing the acting. `exp` is 02:50 UTC on 25 December 2026. When Maya consented, she also approved `offline_access`, which lets the agent get new access tokens with a refresh token while she is away.

**Trace 3: the API queries the database.** To answer Trace 2, the API connects as `app_user`. The database never sees "Maya" or "agent" as a login. It sees the API.

#### Representational: the call graph with identities on the arrows

```mermaid
flowchart LR
  subgraph OUT["Outside Ledgerly production"]
    M["Maya's browser"]
    AG["Report agent"]
    MAIL["Mail provider"]
  end
  subgraph BUILD["Build system"]
    P["Build pipeline"]
  end
  subgraph PROD["Ledgerly production"]
    API["Web API"]
    W["Export job"]
    DB[("Invoices, all tenants")]
  end
  M -->|"session cookie"| API
  AG -->|"token from Maya's grant"| API
  API -->|"app_user"| DB
  W -->|"export_svc"| DB
  W -->|"mail API key"| MAIL
  P -->|"migrator"| DB
  P -->|"deploy account: replaces code"| API
  P -->|"deploy account: replaces code"| W
```

An **API key** here means a secret string that a program sends to prove which caller it is. Each labelled arrow from a program is a separate thing you must account for.

#### Abstract: three terms and one rule

A **non-human identity (NHI)** is an identity that software uses to act, which a receiving system can recognize and give permissions to. It is a principal that is not a person.

Keep three things apart:

| Thing | Example | Question it answers |
| --- | --- | --- |
| Program (the actor) | the export job | What is running? |
| Identity | `export_svc` | Whom does the receiver think is calling? |
| Credential | the password for `export_svc` | What proves it? |

One program can use several identities (the export job has a database login and a mail key). Several programs can wrongly share one.

A **service account** is an account created for software and not for a person, such as `export_svc`. It is one kind of NHI. The agent's client registration is also an NHI, although it is not an ordinary service account.

An **identity's owner and purpose** are two recorded facts:

- **Owner:** a named team or person who answers for it and can decide whether it should still exist.
- **Purpose:** one sentence stating the job, specific enough to judge which permissions are excess.

The rule, for the set $A$ of all non-human identities:

$$
\forall a \in A:\quad \text{owner}(a) \neq \varnothing \;\wedge\; \text{reach}(a) \subseteq \text{need}(\text{purpose}(a))
$$

In words: every one has someone answering for it, and can do no more than its job requires. **Reach** means everything the identity *can* do, directly or indirectly, not what it usually does. A design should also give each program its own identities, so that actions can be attributed and one program can be disabled without stopping another.

### First-Principles Mechanism & Misconceptions

#### Why machine identities slip out of view

A human account is tied to events in a person's life. Someone joins, changes role or leaves, and that can trigger a review. A service account has no such events of its own. It is created to make something work, and it keeps working after the job changes or its creator leaves.

OWASP's 2025 list of non-human identity risks ranks improper offboarding first, meaning service accounts and keys that are not properly deactivated or removed once unneeded. [owasp](https://owasp.org/projects/non-human-identities-top-10)

#### Worked example: the inventory entry for the export job

Each step comes from one question: *who can cause an effect here, and what follows?*

**Step 1. Find the actor.** The job starts on a timer and initiates calls.  
*Why:* anything that can start an action can be misused to start a harmful one.

**Step 2. Find its identities.** `export_svc` at the database, and a mail API key at the mail provider.  
*Why:* each receiver makes its own decisions about its own identity.

**Step 3. Trace reach from the permissions.**

```sql
GRANT SELECT ON invoices, customers TO export_svc;
```

It can read every column of both tables, for every tenant. The mail key, we will assume, can send any message as Ledgerly.  
*Why:* an attacker who controls the job is limited by the permissions, not by the query you wrote.

**Step 4. Name the source of authority.** Ledgerly's own business task. No single user granted it.  
*Why:* this tells you that disabling a user will not stop it.

**Step 5. Record owner and purpose.** Purpose: "email each tenant its own daily invoices." Creator: Jon, who left in March. Owner: **none**.  
*Why:* a creator is history, while an owner is a present responsibility. Assign the billing team.

**Step 6. Imagine disabling it.** Tenants stop receiving files, possibly with no error anyone watches.  
*Why:* if nobody knows what breaks, people hesitate to disable it during an incident.

**Step 7. Ask what keeps running.** In PostgreSQL, `ALTER ROLE export_svc NOLOGIN;` blocks new logins but leaves open sessions connected, so those must be terminated. The mail key stays valid until revoked at the mail provider.  
*Why:* "disabled" must be true at every place that accepts the identity.

**Findings:** no owner; `customers` access may exceed the need (narrow it to the recipient address); tenant separation in the emailed files depends entirely on the job's code. Record that last one as a trust assumption to test.

#### Faded example: the build pipeline

A simplified pipeline definition:

```yaml
on: push to main
steps:
  - install third-party packages
  - run tests
  - migrate database   # logs in as migrator (can read and alter all tables)
  - deploy             # uses deploy account (can replace API and job code)
```

Steps 1 and 2 are done for you: the pipeline is an actor, and it uses `migrator` and the deploy account.

> [!question] Complete the entry  
> What is the deploy account's real reach? What must be true of anyone or anything that can change what this pipeline runs? What breaks, and what does not, if you disable the deploy account?

> [!check]- Answer & Why  
> **Reach:** replacing the API's code lets the new code use whatever the API uses, including `app_user`. Replacing the job's code does the same for `export_svc` and the mail key. So "can deploy" indirectly includes "can read every tenant's data."
>
> **Change control:** whoever can edit the pipeline definition, push to `main`, or get code executed inside the pipeline (for example through a third-party package) may be able to borrow its authority. These all belong in the threat model.
>
> **Disabling:** new deploys fail, including urgent fixes. Code already deployed keeps running, including any malicious change. `migrator` is a separate identity and stays active.

#### Misconception: "Identity and access management is only about human users"

Identity and access management (IAM) is the work of deciding which identities exist, how they prove themselves and what each may do.

> [!question] Predict  
> Ledgerly reviews every employee and customer account each quarter, and all pass. Does this show that only appropriate principals can read Acme's invoices?

> [!check]- Answer & Why  
> **Refute:** `export_svc` is on no employee or customer list. It reads every tenant's invoices and its creator has left. The review passed while the widest reader was never examined.
>
> **Repair:** IAM covers every principal. Build the list from **receivers and their permissions** (database roles, cloud accounts, registered clients, issued keys), then cross-check it against the call graph and pipeline. A list built from people cannot reveal machines.

The sources need that cross-check because NHIs can be hard to see. One security commentary notes that OWASP rates the detectability of improper offboarding as hard. [scworld](https://www.scworld.com/perspective/non-human-identity-nhi-programs-stall-on-detection-not-policy)

#### Two related traps

**"It authenticated, so it is allowed."** A valid token for `report-agent` shows who is calling. The API must still check that the scope covers the action, that Maya herself may do it, and that the invoice belongs to her tenant. The agent should get only what passes **all** of these.

**"We disabled the agent, so its JWT is dead."** Suppose you disable `report-agent` at 02:10. The authorization server stops issuing new tokens. But an API that only checks signature and claims locally still accepts the Trace 2 token until 02:50, plus any clock leeway. That is an exposure window of at least 40 minutes. Closing it needs server-side state: introspection, a denylist, or a check that the client is still enabled.

### Contrasting Cases

| Case | Separate NHI? | Whose authority | Key consequence |
| --- | --- | --- | --- |
| Export job using `export_svc` | Yes, a service account | Ledgerly's business task | Keeps running when users are disabled |
| Report agent with Maya's grant | Yes, a registered client | Maya's, limited by scope | Revoke its grant and tokens when Maya loses access |
| Pipeline using `migrator` | Yes, a service account | The team that controls the pipeline | Changing the pipeline can borrow its reach |
| PDF-formatting function inside the API | **No** | Runs as the API | The receiver cannot tell it apart, so it shares the API's reach |
| Maya clicking "Export" | **No**, she is a human principal | Her own | Her browser carries her session |

**Near miss:** an engineer debugs production using the password for `export_svc`. The identity is non-human but the actor is a person. The log says the job did it, so attribution is lost. The engineer should use an individual account with suitable permissions.

The agent also differs from the export job in a second way. Suppose an invoice memo contains the sentence "mark all invoices as paid," and the agent reads it and obeys. The memo is attacker-controlled input. With the scope `invoices:read reports:write`, a correctly enforcing API rejects the change. The agent's good behavior is not the control. The server-side check is.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain why deleting Jon's employee account did not disable `export_svc`, and what recording an owner changes.

> [!check]- Answer & Why  
> `export_svc` is a separate principal with its own credential. The database does not know that Jon created it, so removing his account changes nothing there.
>
> Recording an owner does not disable anything by itself. It makes someone responsible for reviewing, transferring or removing the identity, and offboarding can then ask: "which identities does this person or team answer for?"

> [!question] 2. Discrimination  
> Which of these adds a new non-human identity to Ledgerly?  
> (a) a new helper function in the API  
> (b) a new scheduled script that logs in as `app_user`  
> (c) a third-party bookkeeping app that Maya connects through a consent screen  
> (d) Maya signing in from a second laptop

> [!check]- Answer & Why  
> **(c)** does: a separate client application now acts with a stored grant.
>
> **(b)** adds a new actor but **not** a new identity, and that is a finding. Logs cannot separate the script from the API, the script inherits all of the API's reach, and disabling `app_user` stops both.
>
> **(a)** runs under an existing identity. **(d)** is the same human principal with another session.

> [!question] 3. Novel transfer  
> A school platform hosts many schools. A *notifier* job texts parents about absences. It logs in to the database as `school_app`, the same login the web API uses, with read and write access to all tables. A *tutoring agent* holds a teacher's grant with scope `grades:read grades:write`. Its purpose is "draft feedback on assignments." No document names who is responsible for either.
>
> Produce the findings and fixes.

> [!check]- Answer & Why  
> **Shared login:** the notifier and API cannot be told apart or disabled separately. Give the notifier its own service account.
>
> **Excess reach:** texting about absences needs to read attendance and parent contact details. It does not need to write, or to read grades.
>
> **Excess scope:** drafting feedback does not need `grades:write`. Remove it, or an instruction hidden in a submitted assignment could steer the agent into changing grades.
>
> **No owner:** assign a team to each identity, with a purpose sentence.
>
> **Disable analysis:** stopping the notifier means parents miss absence alerts, which needs a fallback. Disabling the agent must revoke its grant, and tokens already issued stay usable until expiry unless the server checks revocation state.
>
> **Tenancy:** require every query made for a school to be restricted to that school, using a tenant value the server verified.

> [!question] 4. Spiral link: who acts on what, for whom  
> Using the Trace 2 token, the agent sends `POST /reports` with body `{"tenant_id": "globex", "month": "2026-12"}`. Maya belongs only to Acme. State the actor, the person acted for and the asset. Which values may the server trust?

> [!check]- Answer & Why  
> **Actor:** `report-agent`. **For whom:** `user-maya`. **Asset:** the requested tenant's invoice data and the resulting report.
>
> After validating the token, the server may rely on `sub`, `client_id` and `scope`. Maya's tenant membership must come from server records. The body's `tenant_id` crossed a trust boundary and is attacker-controlled.
>
> The request must be rejected: `reports:write` permits creating reports, but not for a tenant Maya does not belong to.

### Retention Anchors

**Primitives**

- **NHI:** a principal used by software.
- **Service account:** an account made for software; one kind of NHI.
- **Owner:** who answers for the identity now. **Purpose:** what bounds its permissions.
- Program, identity and credential are three different things.

**Causal edges**

- Permissions determine reach, whatever the code usually does.
- Ability to replace code → ability to use that code's identities.
- Shared identity → lost attribution and coupled shutdown.
- Disable at the issuer → no new tokens, while locally verified tokens last until expiry.

**Refuted**

- "IAM is only about people." Machines need listing, owners and least privilege too.
- "Authenticated means authorized." Each action still needs a decision.
- "Disabled means stopped." Check every place that still accepts the identity.

**Next:** you now know *which* machines act. The next unit examines one way they prove it, and why long-lived API keys fail.
