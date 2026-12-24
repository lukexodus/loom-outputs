## Attack Trees: Working Backward from the Goal

### Advance Organizer

**Domain position:** Chapter 9 gives you formal ways to check a design before writing your own without templates.

**Prerequisite refresher:** STRIDE II covered information disclosure (data reaches someone it shouldn't), denial of service, and elevation of privilege (someone gains authority they weren't given).

**Problem solved:** A list of threats tells you what can go wrong at each component. It does not tell you which *combinations* of weaknesses get an attacker to what they want, or whether a proposed fix closes every route. An **attack tree** answers both by starting at the attacker's goal and working backward.

> [!question] Entry Prediction  
> Ledgerly is a multi-tenant invoicing app. Mallory has her own free account in tenant `t_evil`. With her own valid token she sends:
>
> 
>
```http
GET /api/invoices/inv_8812 HTTP/1.1
Host: api.ledgerly.example
Authorization: Bearer <Mallory's token, tenant=t_evil>

HTTP/1.1 200 OK
{"id":"inv_8812","tenant_id":"t_acme","amount":48200}
```
>
> The team proposes adding a tenant predicate to this handler. Ledgerly also has `POST /api/exports`, whose background worker uses a database role that bypasses row-level security (RLS).
>
> **Predict:** after the fix, can Mallory still read `inv_8812`? Write down your route.

> [!check]- Answer & Why  
> Yes, if the worker does not check the requester's tenant again when it runs. The fix changes one handler. Mallory's goal is the *data*, not that particular URL, so any other route to the same rows still counts.

### Concrete-to-Abstract Model

**Grounded case: four pieces of evidence**

**1. The export route.** The worker runs this query for whatever IDs the request supplied:

```sql
-- connected as export_worker, a role with BYPASSRLS
SELECT * FROM invoices WHERE id = ANY($1);
```

The query is parameterized, so SQL injection is not the problem. The problem is that it never asks *whose* invoices these are.

**2. A CI log.** CI (continuous integration) is the automated pipeline that builds and deploys code. One job printed a long-lived database key:

```text
[deploy] connecting with DB_URL=postgres://ci_admin:<static-password>@db...
```

**3. Acme's AI assistant.** An Acme admin granted it organization-wide consent. It acts for Acme users with tokens like this:

```json
{
  "sub": "user_dana",
  "act": { "sub": "agent:assistant" },
  "tenant": "t_acme",
  "aud": "https://api.ledgerly.example",
  "scope": "invoices.read mail.send",
  "exp": 1798200000
}
```

Every claim is legitimate. But the assistant also reads incoming documents, and it can email any address.

**4. Invitations.** The accept endpoint adds whoever presents the invitation link. It never compares their verified email with the invited one.

**Structural diagram**

A **node** is one statement in the tree. A **leaf** is a node with nothing under it: a concrete step or fact you can check against a request, a query, or a config line.

```mermaid
flowchart TD
  G["GOAL (OR): a non-member reads Acme invoice data"]
  G --> B1["B1 (AND): read through Ledgerly's API"]
  G --> B2["B2 (AND): use a leaked machine key"]
  G --> B3["B3 (AND): steer Acme's assistant"]
  G --> B4["B4 (AND): become an Acme member"]

  B1 --> L1["Learn an Acme invoice ID"]
  B1 --> R["OR: a route returns it without a tenant check"]
  R --> L2["GET handler lacks tenant predicate"]
  R --> L3["Export worker bypasses RLS, no re-check"]

  B2 --> L4["Read the CI job log"]
  B2 --> L5["Logged static key still works"]

  B3 --> L6["Send Acme a document with hidden instructions"]
  B3 --> L7["An Acme user asks the assistant to process it"]
  B3 --> L8["Assistant can email outsiders unchecked"]

  B4 --> L9["Obtain an invitation link"]
  B4 --> L10["Accept endpoint ignores invitee email"]
```

**The three ideas**

**Attacker goal as root.** The top node is your security invariant, broken. Here the invariant is: *Acme's invoice data reaches only current Acme members, or software acting within a member's delegated authority and purpose.*

**AND and OR nodes.**

| Node type | True when | Blocked when |
| --- | --- | --- |
| **OR** | *any one* child is true | *every* child is blocked |
| **AND** | *all* children are true | *any one* child is blocked |

**Cheapest complete path.** A **complete path** is a set of leaves that together make the goal true: pick one child at each OR, and take all children at each AND. Its **cost**, in this unit, is the number of distinct new things the attacker must obtain or wait for, beyond what they start with.

- Mallory starts with her own account and the ability to email Acme, so those steps cost 0.
- A weakness already present in the system also costs 0. A blocked leaf cuts every path that needs it.
- Invoice IDs here are sequential (`inv_8811`, `inv_8812`), so learning one costs 0.

This count is deliberately crude. It treats every new capability as equal.

### Worked -> Faded Practice + Misconception Repair

**Worked example: build, price, and test**

**Step 1. Write the root as an outcome.** "A non-member reads Acme invoice data."  
*Why:* "Exploit the GET endpoint" would name one route and hide all the others.

**Step 2. Work backward.** Ask, "What must be true just before this happens?" The reader needs an unguarded route, a powerful credential, a deputy that already has access, or membership.  
*Why:* these are different sources of authority, so a fix for one need not affect another.

**Step 3. Mark AND or OR.** A leaked key needs log access **and** a key that still works. Two API routes are alternatives, so they sit under **OR**.  
*Why:* this mark decides what a control can cut.

**Step 4. Stop at checkable leaves.** "Security is weak" cannot be checked. "Accept endpoint ignores invitee email" can.

**Step 5. Price every complete path.** We assume Mallory cannot yet read CI logs and the database accepts her connection.

| Path | What Mallory must newly obtain or wait for | Cost |
| --- | --- | --- |
| P1: guess ID + GET | nothing | **0** |
| P2: guess ID + export | nothing | **0** |
| P3: CI key | log access | 1 |
| P4: assistant | an Acme user triggering it | 1 |
| P5: invitation | an invitation link | 1 |

**Step 6. Apply a control, then recompute the whole tree.**

| Control | Effect | Cheapest remaining | Goal cut? |
| --- | --- | --- | --- |
| Tenant predicate on GET | blocks P1 | 0 (P2) | No |
| Random invoice IDs only | raises P1 and P2 to 1 | 1 | No |
| Fix GET **and** export | blocks P1, P2 | 1 (P3, P4, P5) | No |

Random IDs make a step harder but do not block it. IDs can still leak through emails, logs, or exported files.

**Misconception repair: "Blocking one leaf secures the goal"**

With only the GET handler fixed, this counterexample trace still works:

1. Mallory sends `POST /api/exports` with `{"invoice_ids":["inv_8812"]}` and gets `202 {"job_id":"job_77"}`.
2. The worker bypasses RLS and selects Acme's row.
3. Mallory sends `GET /api/exports/job_77/file` and gets `200` with Acme's data. The file check passes, because Mallory really does own the job.

Blocking a leaf under an **AND** kills that branch. Blocking a leaf under an **OR** leaves its siblings open. Even a dead branch leaves the root's other branches.

**Cutting every path in this tree**

- **P1 and P2:** enforce the tenant predicate in the handler. Make the worker re-authorize the requester when it runs, using a role that is subject to RLS.
- **P3:** remove and rotate the static key. Use workload identity federation, so each job gets a short-lived token under a claim-constrained trust policy. Someone reading logs *live* could still use a leaked token before it expires, so keep tokens out of logs and redraw this branch.
- **P4:** have the mail tool, outside the model, reject recipients who are not verified Acme members. A tenant predicate cannot help here, because the assistant's token really is for Acme.
- **P5:** bind each invitation to the invited, verified identity.

**What this repairs elsewhere**

- **"Logged in means allowed."** Mallory is correctly authenticated in P1. Authentication never established that she may read `inv_8812`.
- **"Internal services can keep long-lived keys."** P3 starts from exactly such a key, and it opens every tenant if `ci_admin` can bypass row security.
- **"Threat modeling is a checklist."** "TLS, signed JWTs, parameterized queries, RLS enabled" can all be ticked while P2 costs 0.

**Faded example: a removed contractor**

Raj was an Acme contractor. His access token (a JWT) has `iat: 1798196400` and `exp: 1798200000`. Acme removed him 600 seconds after it was issued.

```plaintext
B5 (AND): Raj keeps reading after removal
  ├─ L11: Raj holds his unexpired Acme access token
  └─ L12: API checks only signature, issuer, audience, and expiry
```

> [!question] Complete the analysis
>
> 1. What is B5's cost **for Raj**?
> 2. Control A revokes his refresh token family. Does it block B5?
> 3. Name a control that does, and the leaf it blocks.
> 4. Raj once had CI log access and saved a copy of the log. What is P3's cost for him, before the P3 fix?

> [!check]- Answer & Why
>
> 1. **Cost 0.** He already has the token. Cost depends on the attacker's starting position.
> 2. **No.** It stops new access tokens, but the current one stays valid for `1798200000 - 1798197000 = 3000` seconds, or 50 minutes (ignoring clock leeway).
> 3. Check **current membership** on every request, which blocks L12. A token denylist or per-user token version could also work. All three need server-side state. A stateless JWT does not remove that need if removal must take effect before expiry.
> 4. **Cost 0.** He already has the key. Removing his account does not revoke a shared secret he copied, so it must be rotated or eliminated.

### Exit Check (Production & Transfer)

> [!question] A new system: clinic records  
> **Goal:** read another clinic's patient report. The attacker has an ordinary account at a different clinic.
>
> - **Q1, download:** `GET /files/{path}` checks the token's signature but not which clinic owns the path. Paths are random, so the attacker must first obtain one.
> - **Q2, support agent:** anyone with an account can file a ticket. An AI agent answers it using a service account that reads all clinics, and sends the reply to the ticket's author.
> - **Q3, admin takeover:** compromise the victim clinic's admin account, then add yourself as a member.
>
> The team proposes phishing-resistant login for all admins.
>
> 1. Mark the AND/OR structure and price each path.
> 2. Does the proposal change the cheapest cost?
> 3. Design a cut for the cheapest path. Why is the prompt "never reveal other clinics' data" not enough?
> 4. Explain why one control can kill a branch yet leave the goal reachable.

> [!check]- Answer & Why
>
> 1. The root is an **OR** of Q1, Q2, and Q3, and each is an **AND** of its steps. Q1 costs **1** (obtain a path). Q2 costs **0** (file a ticket using existing access). Q3 costs **1** (take over an admin).
> 2. **No.** Assuming it stops the takeover, it blocks Q3, but Q2 still costs 0.
> 3. Give the agent a short-lived token through token exchange, limited to the **intersection** of the agent's authority and the ticket author's, and enforce the clinic at the records API. Remove the agent's all-clinic access. A prompt is not an enforcement point: the agent is a confused deputy that attacker text can steer. After this cut, Q1 is the cheapest at 1, so the download service also needs an ownership check.
> 4. Blocking one child of an AND defeats that AND. The root is an OR, so it stays true while any other branch is true.

### Retention Anchors

**Core primitives**

- **Root:** the attacker's goal, which is your invariant broken.
- **OR:** any child is enough. **AND:** every child is needed.
- **Cheapest complete path:** the set of leaves that reaches the root with the fewest new capabilities.

**Causal edges**

- Control → blocks a leaf → recompute upward → check whether the root is still reachable.
- Cheapest path blocked → the next-cheapest path becomes the cheapest.
- Harder step ≠ blocked step.
- Each complete path → a counterexample trace you can write as requests.

**Boundary conditions**

- "Goal cut" means cut **in this tree**. A missing branch is a coverage gap, and an uncut-looking tree can give false assurance.
- Costs change with the attacker: outsider, tenant user, former contractor, or tenant admin. Revisit administrative routes such as invitations and role grants for each.
- A control can add new leaves (a new token service, approver, or cache). Redraw that part of the tree.

**Next Steps:** ch09.it04, Ranking Threats and Accepting Risk, takes up what to do when several paths remain and they are not equally important.
