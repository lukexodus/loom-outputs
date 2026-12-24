## STRIDE I: Spoofing, Tampering, Repudiation

### Advance Organizer

You can already trace attacks on sessions, tokens, OAuth flows, delegation chains and tenant data. This chapter adds **lenses**: fixed questions you point at a design you have never seen, so that you find traces without being told which attack to look for.

**STRIDE** is a six-letter memory aid for kinds of threat, created at Microsoft by Loren Kohnfelder and Praerit Garg. This unit covers the first three letters:

| Letter | Plain question | Promise at stake |
| --- | --- | --- |
| **S**poofing | Is the sender really who the receiver thinks? | Identity |
| **T**ampering | Is this value really what an entitled party set? | Integrity (no unapproved change) |
| **R**epudiation | Can we later prove who did what? | Accountability |

Three refreshers:

- **Passing checklist, still breached (ch01.it06):** a checklist can confirm that controls exist without showing that your security invariant holds on every path.
- **Cross-tenant paths (ch07.it07):** you followed data through a multi-service graph and checked every route for a missing tenant boundary.
- **Authorization layer (ch08.it08):** you chose an authorization model, enforced it, and attacked it with negative tests.

> [!question] Entry Prediction  
> An invoice was paid to the wrong bank account. Dana, a user at tenant `t_acme`, says, "I never approved that." The server log reads:
>
> `2026-12-21T09:14:02Z INFO approve inv_881 user=u_dana status=200`
>
> Does this line settle the dispute? Commit to yes or no, and name the one fact you would need to check.

> [!check]- Answer & Why  
> **No.** The line shows that the server *wrote down* `u_dana`. It does not show how the server came to believe that. If the name came from a request header that the caller typed, anyone able to call the endpoint could have produced this exact line. The fact to check is **which verified credential the name was derived from**.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the request behind that log line

The app has an AI agent that helps users process invoices. Dana connected it by approving this consent screen:

`invoices:read invoices:write payments:approve offline_access`

(`offline_access` lets the agent keep getting new tokens while Dana is away.) The agent calls the payments service like this:

```http
POST /v1/invoices/inv_881/approve HTTP/1.1
Host: payments.internal.example
X-Api-Key: sk_live_7f3a...
X-User-Id: u_dana
X-Tenant-Id: t_acme
Content-Type: application/json

{"payee_account": "ACC-9920", "amount": "4800.00"}
```

```http
HTTP/1.1 200 OK

{"status": "approved"}
```

The API key is 14 months old. The agent, a background worker and a scheduled script all share it. The service then runs:

```sql
UPDATE invoices
SET status = 'approved', payee_account = $1, amount = $2   -- from the body
WHERE id = $3;                                             -- from the path
```

Three separate things are wrong:

1. The service believes "this is Dana" because the caller **said so**.
2. The service pays the account **in the request**, whether or not anyone approved that account.
3. Afterwards, **nothing can show** which of the three key holders sent it, or whether Dana was involved.

#### Representational: where the crossings are

A **crossing** is any arrow that passes data across a trust boundary, meaning from one level of trust into another.

```mermaid
flowchart LR
  subgraph OUT["Outside: attacker can influence"]
    B["Dana's browser"]
    V["Vendor's uploaded PDF"]
  end
  subgraph EXT["Third party"]
    I["Identity provider"]
  end
  subgraph APP["Our services"]
    W["Web backend (BFF)"]
    AS["Authorization server"]
    A["AI agent"]
    P["Payments API"]
  end
  subgraph DATA["Data"]
    DB[("Database shared by all tenants")]
    L[("Audit log")]
  end
  B -->|"C1 session cookie"| W
  W <-->|"C2 OIDC login"| I
  V -->|"C3 file text"| A
  W -->|"C4 task"| A
  A <-->|"C5 token request"| AS
  A -->|"C6 approve call"| P
  P -->|"C7 SQL"| DB
  P -->|"C8 log record"| L
```

The request above is crossing **C6**. Notice C8: writing to the log is also a crossing, so the log can be attacked too.

#### Abstract: three invariants

A receiver only ever sees bytes. Everything it concludes from them is an inference, and each letter is one inference going wrong. At each crossing, require:

$$
\textbf{S:}\quad \text{receiver believes the sender is } p \;\Rightarrow\; \text{the sender proved it is } p
$$

$$
\textbf{T:}\quad \text{receiver acts on value } v \;\Rightarrow\; v \text{ was set by a party entitled to set it, and not changed since}
$$

$$
\textbf{R:}\quad \text{effect } e \text{ happens} \;\Rightarrow\; \text{a trustworthy record shows who caused } e \text{ and how}
$$

Read $\Rightarrow$ as "must imply." A **threat** is a reachable trace where the left side is true and the right side is false.

You can rebuild all three without any template by asking what the receiver relies on: *who sent this, is this what was meant, and could we prove it to someone else later?*

**Repudiation** means a party can deny an action (or be wrongly blamed for it) and the system cannot settle which account is true. Its audience differs from the other two: S and T concern what the receiver accepts *now*, while R concerns what an auditor can check *later*.

### First-Principles Mechanism & Misconceptions

#### Sorting traces you already know

Two are done for you:

| Trace | Letter | Why |
| --- | --- | --- |
| Token with `"alg":"none"` is accepted | **S**, reached by altering the token (**T**) | The receiver ends up wrong about *who* is calling. |
| Mass assignment: `PATCH` body adds `"status":"approved"` | **T** | The caller is who they say, but sets a field they are not entitled to set. |

One trace can carry more than one letter. The letters help you **find** problems; they are not exclusive filing drawers.

> [!question] Faded practice: you sort these
>
> 1. A thief replays a stolen refresh token, and no reuse detection exists.
> 2. A worker takes `{tenant_id, invoice_id}` from a job queue (a waiting line of tasks) that any service can write to.
> 3. A token exchange returns `sub: u_dana` with no `act` claim, although the agent is the caller.
> 4. Text hidden in a vendor's PDF makes the agent change the payee account.
> 5. An account is linked to an outside login because an unverified email matched.

> [!check]- Answer & Why
>
> 1. **S.** The server issues tokens to the thief as if the thief were the legitimate client.
> 2. **T** (and **S**). Job contents can be rewritten, and the worker cannot tell which service wrote them.
> 3. **R.** Records will show Dana acting directly, so agent actions and Dana's own actions look identical.
> 4. **T.** Data from an untrusted author changed what the agent did, and so changed a stored value. The agent used its own valid credential, so this is also a confused deputy.
> 5. **S.** Someone else is accepted as the account holder.

#### Worked example: all three questions at C6

**Step 1: State what must be true.** A payment goes only to the account and amount that an entitled user approved, and we can later show who approved it.  
*Why first:* without an invariant, you cannot say whether a trace is harmful.

**Step 2: Ask S.** Who does the receiver think is calling, and what proved it? Nothing proves `X-User-Id`. Any holder of the key can name any user in any tenant.  
*Why it happens:* the key identifies a *secret*, while the headers merely *claim* a person.

**Step 3: Ask T.** Which values does the receiver act on, and who could have set them? Payee and amount come from the body. A hijacked agent or a key holder chooses them freely.  
*Why TLS does not help:* TLS protects bytes between the two ends of a connection. It says nothing about whether the sending end put honest bytes in.

**Step 4: Ask R, including "what log would settle a denial?"** The log copies a claimed header. Dana's true denial and a false denial produce the same evidence.

**Step 5: Repair each broken inference.**

The agent now gets a token for this one task by token exchange (C5). It lasts five minutes and is bound with DPoP to a key the agent holds:

```json
{
  "iss": "https://auth.invoices.example",
  "sub": "u_dana",
  "act": { "sub": "agent-assist" },
  "aud": "https://payments.internal.example",
  "tenant": "t_acme",
  "scope": "payments:execute",
  "jti": "tk_9c2e",
  "iat": 1797844440,
  "exp": 1797844740,
  "cnf": { "jkt": "0ZcOCORZ..." }
}
```

Here `sub` is whose authority is used, `act` is who is actually calling, `jti` is the token's unique ID, and `cnf` names the key the caller must prove it holds. The agent authenticates to the authorization server with its own platform-attested workload identity, so the shared key disappears.

*Fixes S:* identity now comes from a verified, audience-restricted token, and a thief who copies the token alone cannot use it.

Before this call, Dana sees the payee and amount on screen and approves with her passkey. The server sets the passkey's challenge (the value it signs) to a hash of those details plus a random value, and stores the result as approval `apr_51c`. The request body shrinks to `{"approval_id": "apr_51c"}`.

```sql
UPDATE invoices i
SET status = 'approved'
FROM approvals a
WHERE i.id = $1              -- from the path
  AND i.tenant_id = $2       -- from the verified token
  AND i.status = 'pending'
  AND a.id = $3              -- from the body
  AND a.tenant_id = i.tenant_id
  AND a.invoice_id = i.id
  AND a.payee_account = i.payee_account
  AND a.amount = i.amount
  AND a.used_at IS NULL;
-- Zero rows updated: reject. Otherwise mark the approval used
-- in the same transaction.
```

*Fixes T:* the caller can no longer state a payee or amount. It can only point at an approval, and the database checks that the approval still matches. If the payee changed after Dana approved, the update fails closed.

The API still checks authorization: Dana must be allowed to approve in `t_acme`, **and** the agent must be allowed to execute for her.

Then write the record that would settle a denial:

```json
{
  "event": "payment.approved",
  "at": "2026-12-21T09:14:02Z",
  "tenant": "t_acme",
  "subject": "u_dana",
  "actor": "agent-assist",
  "token_jti": "tk_9c2e",
  "approval_id": "apr_51c",
  "invoice": "inv_881",
  "payee_account": "ACC-1204",
  "amount": "4800.00",
  "decision": "allow",
  "prev_hash": "9af1c7..."
}
```

*Fixes R:* the record links to the stored passkey signature over these details. The log is **append-only** (the services can add records but cannot edit them), and `prev_hash` holds the previous record's hash, so a quiet edit breaks the chain (provided the latest hash is also kept somewhere the log's operator cannot rewrite). Log the token's ID, never the token itself.

**Step 6: Name what remains.** A compromised page could display one payee while having Dana sign another. Dana could also approve a fraudulent account without noticing. These are residual risks to write down, with the assumption that Dana alone controls her passkey.

#### Why the signature type matters for R

A message authentication code uses a key that **both** sides hold. It convinces the receiver at the time, but the receiver could have made it too, so it cannot show an outsider which side did. A public-key signature can be made only by the private key holder, so it can settle that question, as far as you trust how that key was guarded.

#### Faded example: the deployment pipeline

A CI pipeline (an automated system that builds and releases code) deploys the payments service:

```http
POST /v1/deployments HTTP/1.1
Host: deploy.internal.example
Authorization: Bearer <static token stored as a CI secret>

{"service": "payments-api",
 "image": "registry.example/payments:latest",
 "requested_by": "dana"}
```

Log: `deploy payments-api image=latest requested_by=dana`

**S (done for you):** anyone who copies the static token is "the pipeline." Repair: the pipeline presents its pipeline-issued identity token, and a claim-constrained trust policy (repository, branch, workflow) exchanges it for a deploy token lasting minutes.

> [!question] Your turn: finish T and R  
> Give one violating trace and one repair for each. For R, name the fields the log needs.

> [!check]- Answer & Why  
> **T:** `latest` is a movable label. Someone who can push to the image store swaps what it points to, and the deploy service runs their code. A valid caller token does not protect the thing the label refers to. **Repair:** deploy by content hash (`payments@sha256:...`) and require the build's signature on it.
>
> **R:** `requested_by` is a claim typed into the body, and `latest` does not say which code ran. Dana can deny it and nobody can check. **Repair:** record the verified pipeline claims (repository, branch, workflow, run ID), the image hash, the token ID, the approving person's verified identity and the decision, in a log the pipeline cannot edit.

#### Misconception: "Threat modeling means filling every STRIDE cell"

> [!question] Predict  
> A team makes a table of every component against every letter. For the payments API it says: S, "API key required"; T, "TLS everywhere"; R, "logging enabled." Every cell is filled and the audit passes. Can the wrong-account payment still happen?

> [!check]- Answer & Why  
> **Refute:** yes, unchanged. All three statements are true of the flawed request above. A key *is* required, TLS *is* on, and a line *is* logged. None of them says what must never happen or tries to make it happen.
>
> **Repair:** a finding needs a crossing, an invariant, an attacker capability, a violating trace, a control mapped to that invariant, and what remains. For R it also needs the denial and the record that settles it. A table can prompt the search, but a filled cell is not evidence. If you find no trace, state the assumption that blocks it. That is more useful than filler.

#### Three related traps

> [!question] True or false? Give a trace for each false one.
>
> 1. "Our tokens are stateless JWTs, so the server needs no revocation state."
> 2. "The S question passes, so the request is safe to perform."
> 3. "A long-lived API key is fine because the service is internal."

> [!check]- Answer & Why  
> All three are false.
>
> 1. Dana's access token is stolen and then she reports it. Its signature and expiry are still valid, so it is accepted: **spoofing** continues until `exp`. If that window is too long for your requirement, keep server state such as a token-ID denylist or a per-user token version. Revoking the refresh token only stops *new* tokens.
> 2. Authentication says who is calling, not what they may do. A correctly authenticated viewer can still call `/approve`. You need a separate authorization decision on every request.
> 3. "Internal" describes the network, not who holds a copy. A key leaked through a log or repository allows **spoofing**, and a shared key causes **repudiation** because it cannot say which holder called. Use workload identity and short-lived scoped tokens.

#### Blast radius of the consent grant

Ask the three questions assuming the agent itself is hijacked:

| Grant | What a hijacked agent can do | Narrower design |
| --- | --- | --- |
| `invoices:write` | **Tamper** with payee details before approval | Limit writable fields; exclude payee account |
| `payments:approve` | **Tamper** by approving payments on its own | Remove it; issue `payments:execute` just in time per approval |
| `offline_access` | Keep doing both while Dana is away | Grant only if unattended work is required; support grant revocation |

Proving the agent's identity does not limit any of these. A hijacked agent is still authentically itself.

### Contrasting Cases

Each pair differs in one fact:

| Case | Threat present | No threat (non-example) | The deciding fact |
| --- | --- | --- | --- |
| Caller's tenant | **S/T:** API trusts `X-Tenant-Id` | Header is sent but ignored; tenant comes from verified token and membership | Does the receiver *rely* on the claim? |
| Amount | **T:** server pays the body's `amount` | User edits `amount` in browser tools; server uses the stored approved value | Changing your own request is harmless unless the server believes it |
| Dispute | **R:** shared key, log says `user=u_dana` | Dana denies it, but her verified signature over the details is on record | The threat is an *unsettleable* denial, not a denial |
| Delegation | **R:** `act` is dropped at the second hop | Each hop records subject, actor chain and token ID | Can you reconstruct who acted for whom? |

A tenant boundary can also hold while integrity fails. Row-level security stops `t_birch` from writing `t_acme` rows, yet a hijacked `t_acme` agent can still tamper with `t_acme` invoices.

### Exit Check (Unassisted Production)

Answer from memory, without looking back at the tables.

> [!question] 1. Mechanism recall  
> State the three questions. Then explain why two services sharing a MAC key cannot settle a dispute about which of them created a message.

> [!check]- Answer & Why  
> Is the sender who the receiver believes? Is the value what an entitled party set? Can we later prove who did what? With a shared MAC key, either service can produce a valid code, so a valid code narrows the author only to "a key holder." It may support integrity and authentication against outsiders, but not attribution between the two holders.

> [!question] 2. Discrimination  
> Classify each, or answer "none of the three":  
> (a) A service accepts a token whose `aud` names a different service.  
> (b) A database operator can edit audit rows.  
> (c) A user adds `"role":"admin"` to a profile update and the server rejects unknown fields.

> [!check]- Answer & Why  
> (a) **S.** Another service holding that token can replay it and be treated as the user, a use the token was never issued for.  
> (b) **T** on the log, which creates **R**: once records can change, they no longer settle disputes.  
> (c) **None.** The capability exists, but the control blocks the violating trace.

> [!question] 3. Novel transfer  
> A bank confirms payments by calling your public URL over TLS:
>
> `POST /callbacks/bank` with body `{"invoice": "inv_881", "status": "paid"}`
>
> Your service marks that invoice paid. No other check exists. Give an S, T and R finding with repairs, including the record that would settle "we never sent that."

> [!check]- Answer & Why  
> **S:** anyone on the internet can call the URL and be taken for the bank, because TLS here authenticates *your* server to the caller, not the caller to you. Require mutual TLS or a bank signature.
>
> **T:** the invoice ID and status can be anything the caller chooses. Verify a signature over the body, match it to a payment you actually initiated (tenant, amount, reference), and reject invalid state transitions and repeats.
>
> **R:** store the exact received bytes, the bank's public-key signature, the key ID, the time and your decision in an append-only log. Keep the public key that was valid then. A shared-key MAC would not settle the dispute, since you could have produced it yourself.

> [!question] 4. Spiral link: token validator (ch03.it03)  
> Your validator checks the pinned algorithm, signature, issuer, audience and expiry. All pass. What has this settled for S, T and R?

> [!check]- Answer & Why  
> **S:** the issuer vouched for this subject for this audience. It does not show that the presenter is the rightful holder of a bearer token; that needs proof of possession or an assumption that the token has not leaked.
>
> **T:** the header and payload are unchanged since signing. The method, path and request body are **not** covered.
>
> **R:** little by itself. The token shows authority was issued, not that a particular action was performed with a particular payload. You still need the record.

> [!question] 5. Spiral link: delegation chain (ch06.it08) and checklist (ch01.it06)  
> A design review says: "Delegation chain: implemented. `act` claim: present. Logging: on." What one test would show whether repudiation is actually handled?

> [!check]- Answer & Why  
> Run one action by Dana directly and one by the agent for her, then give only the logs to someone who did not watch. They must be able to tell which was which, name every actor in the chain, identify the approval and the exact values, and confirm the records could not have been edited by those actors. This tests the invariant; the three review statements only show that features exist.

### Retention Anchors

**Primitives**

- **Spoofing:** the receiver is wrong about who sent something.
- **Tampering:** the receiver acts on a value that an entitled party did not set, or that changed afterwards.
- **Repudiation:** who did what cannot be settled later.

**Causal edges**

- Claimed identity trusted → spoofing → logs blame the wrong party.
- Caller can state sensitive values → tampering. Shrink what a request can say.
- Shared secret → holders are indistinguishable → no attribution.
- Editable log → tampering → repudiation.
- Broad consent grant → a hijacked agent can tamper widely with a valid identity.

**Refuted**

- A filled STRIDE table is not evidence; a violating trace or a stated blocking assumption is.
- Stateless tokens do not provide immediate revocation without server state.
- Authentication does not imply authorization.
- "Internal" does not make a long-lived key safe.

**The move:** at every crossing, ask *who proved it, who could have set it, and what record would settle a denial?*
