## Membership and Grant Lifecycles as State Machines

### Advance Organizer

**Where you are:** Chapter 8, Authorization Models and Lifecycles. Earlier units asked, "May this principal do this action right now?" This unit asks what happens to that answer when a person **joins, pauses, or leaves**.

**Refreshers:**

- **Escalation through administration (ch08.it06):** the power to grant access is itself a permission, and weak rules on it let someone gain authority they were never meant to have.
- **State-machine notation (ch00.it07):** `State --event [guard] / effect--> NextState` means the event moves the state only if the guard is true, and any move not listed is rejected.
- **ID tokens are not access tokens (ch04.it07):** an ID token tells your app *who signed in*, and it does not authorize API calls.

**Problem solved:** A company offboards an employee and disables their account at its **identity provider (IdP)**, the service that handles the company's sign-ins. Your app may still be honoring that person's sessions, keys, scheduled jobs, and AI agents. You will design the transitions that close those paths, and audit a system to find the ones left open.

> [!question] Entry Prediction  
> Dana works at Acme, which signs in to a project app called Relay through Acme's IdP. At 10:00, Acme's IT team disables Dana **at the IdP only**. Relay receives no message.
>
> At 10:05, which of these still work?
>
> 1. Dana's already-open Relay browser tab
> 2. The refresh token in Dana's Relay mobile app
> 3. A Relay API key Dana created last month
> 4. A nightly export job Dana scheduled
>
> Write down your answer and the reason before opening the next block.

> [!check]- Answer & Why  
> **By default, all four still work.**
>
> Relay issued the session, the refresh token, and the API key **itself**, and it checks them against **its own** records. The job runs from Relay's own job table. Disabling Dana at the IdP changes the IdP's records, which stops *new* sign-ins there. Nothing in those four paths asks the IdP anything.
>
> A path would fail only if Relay were designed to re-check with the IdP on that path, or were told about the change.

### Concrete-to-Abstract Model

#### Case part 1: joining

Priya, an Acme admin, invites Dana.

```http
POST /tenants/t_17/invitations HTTP/1.1
Host: relay.example
Cookie: sid=<Priya's session>
Content-Type: application/json

{"email":"dana@acme.example","role":"editor"}
```

```http
HTTP/1.1 201 Created

{"invitation_id":"inv_81","status":"pending","expires_in":259200}
```

Relay emails a link containing a random token. Suppose the only acceptance rule is "whoever presents the token joins." Dana forwards the mail, or it lands in a shared inbox, and a stranger signs in with their own account and becomes an editor in Acme's tenant.

The repair is an **invitation bound to a verified identity**: the token alone is not enough. The signed-in identity must be proven to be the one invited.

Here is the validated ID token payload from Dana's sign-in:

```json
{
  "iss": "https://login.acme.example",
  "sub": "00u9f3",
  "aud": "relay-web",
  "email": "dana@acme.example",
  "email_verified": true,
  "nonce": "n-7c1",
  "exp": 1798164300
}
```

Acceptance requires **all** of these guards:

| Guard | What it blocks |
| --- | --- |
| Token is pending, unexpired, and single-use (stored as a hash) | Replay of an old link |
| `iss` equals the IdP bound to tenant `t_17` | Another IdP asserting Dana's email |
| `email` matches the invitation and `email_verified` is true | A forwarded link used by someone else |
| Priya is **still** allowed to grant `editor` | A pending invitation outliving the inviter's authority |

After acceptance, Relay identifies Dana by `(iss, sub)`. The email was only used to match the invitation, because email addresses can be changed or reassigned. For a tenant without an IdP, Relay must verify the email address itself before accepting.

Make single use atomic, so that two simultaneous requests cannot both succeed:

```sql
UPDATE invitations
SET status = 'accepted'
WHERE id = 'inv_81' AND status = 'pending' AND expires_at > now()
RETURNING tenant_id, role, invited_by;
```

Zero returned rows means reject. The other guards are checked in the same transaction, and the membership is created there.

#### Case part 2: the membership has a lifecycle

**Membership states** are the named conditions a person's relationship to one tenant can be in. Each state determines what their grants may do.

```mermaid
stateDiagram-v2
    [*] --> Invited: invite [inviter may grant role]
    Invited --> Active: accept [all identity guards pass]
    Invited --> Removed: cancel or expire
    Active --> Suspended: suspend (admin or IdP)
    Suspended --> Active: reinstate [all suspensions cleared]
    Active --> Removed: remove (admin or IdP)
    Suspended --> Removed: remove (admin or IdP)
```

| State | May exercise grants? | What happens to the grants |
| --- | --- | --- |
| Invited | No | None exist yet, only a pending invitation |
| Active | Yes, within role | In use |
| Suspended | No | Frozen and recoverable |
| Removed | No | Revoked, or transferred to a new owner |

Two design defaults matter here:

- **Removed is final.** Rehiring creates a new membership with a new ID, so old keys and shares cannot come back to life.
- **Suspensions have sources.** Track "suspended by admin" and "suspended by IdP" separately. An IdP reactivation must not lift a suspension that a security admin set.

#### Case part 3: the IdP as a trigger

**IdP-driven deprovisioning** means the customer's IdP causes your app to suspend or remove a member. It needs a channel. A common one is **SCIM** (System for Cross-domain Identity Management), a standard HTTP API that your app exposes so an IdP can create, update, and deactivate users.

```http
PATCH /scim/v2/Users/m_552 HTTP/1.1
Host: relay.example
Authorization: Bearer <Acme's SCIM token>
Content-Type: application/scim+json

{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
  "Operations": [{"op": "replace", "path": "active", "value": false}]
}
```

This endpoint is a powerful door:

- The SCIM token is a **non-human identity**. Give it an owner, a rotation plan, and permission to manage one tenant only.
- Derive the tenant **from the token**. Look up `m_552` within that tenant, so Acme's token can never suspend another company's member.
- Default mapping: `active: false` becomes **Suspended**, and SCIM `DELETE` becomes **Removed**. Confirm what each customer's IdP actually sends.
- IdPs may retry or delay. Handlers must be **idempotent** (applying a message twice has the same effect as once). Some IdPs sync on a schedule measured in tens of minutes.

A related standard, **OpenID Connect Back-Channel Logout**, lets an IdP tell an app to end login sessions. It does not by itself remove memberships or API keys.

#### Case part 4: what hangs off a membership

```mermaid
flowchart TD
    M["Dana's membership in t_17"]
    M --> S["Browser sessions"]
    M --> R["Refresh token families"]
    R --> J1["Short-lived access JWTs"]
    M --> K["Personal API keys"]
    M --> L["Share links she created"]
    M --> Q["Scheduled jobs that run as her"]
    M --> D["Agent delegation"]
    D --> X["Token exchange"]
    X --> H["Per-hop tokens with act claim"]
    M --> C["Third-party consent with offline access"]
    M --> I["Invitations she sent"]
    M --> O["Service accounts and CI trust she owns"]
```

An **orphaned grant** is a grant that still works after the membership that justified it is no longer active, or a non-human identity left with no accountable owner.

#### The invariant

> **Every path:** a request whose authority derives from membership $m$ succeeds only while $m$ is Active, allowing at most a stated delay $L$ after the change.

**Violation condition:** more than $L$ after a suspend or remove, *any* request, job, or agent call still succeeds on authority from that membership. A threat is a reachable way to make that happen.

### Worked → Faded Practice + Misconception Repair

#### Worked example: remove Dana

**Requirement:** access ends within 5 minutes of Priya clicking Remove.

**Step 1: Name the transition and its guard.**  
`Active --remove [caller may remove members of t_17] / revoke and reassign--> Removed`

*Why:* without the guard, the removal endpoint becomes a way to lock out other people.

**Step 2: Make every artifact point to a membership.**

```sql
CREATE TABLE memberships (
  id        text PRIMARY KEY,
  tenant_id text NOT NULL REFERENCES tenants(id),
  user_id   text NOT NULL REFERENCES users(id),
  state     text NOT NULL CHECK (state IN ('active','suspended','removed')),
  version   int  NOT NULL DEFAULT 1,
  UNIQUE (tenant_id, id)
);

CREATE UNIQUE INDEX one_live_membership
  ON memberships (tenant_id, user_id) WHERE state <> 'removed';

CREATE TABLE api_keys (
  key_hash            text PRIMARY KEY,
  tenant_id           text NOT NULL,
  owner_membership_id text NOT NULL,
  expires_at          timestamptz NOT NULL,
  revoked_at          timestamptz,
  FOREIGN KEY (tenant_id, owner_membership_id)
    REFERENCES memberships (tenant_id, id)
);
```

The index allows only one non-removed membership per person per tenant. The Invited state lives in the `invitations` table.

*Why:* you cannot revoke what you cannot find. The composite foreign key also prevents a key from pointing at another tenant's membership.

**Step 3: Check the state at the time of use.**

```sql
SELECT m.id
FROM api_keys k
JOIN memberships m
  ON m.tenant_id = k.tenant_id AND m.id = k.owner_membership_id
WHERE k.key_hash = $1
  AND k.revoked_at IS NULL
  AND k.expires_at > now()
  AND m.state = 'active';
```

*Why:* the key stops working the moment the state changes, even if later cleanup crashes. This fails closed.

**Step 4: Handle self-contained tokens.**

```json
{
  "iss": "https://auth.relay.example",
  "sub": "u_301",
  "aud": "relay-api",
  "tenant": "t_17",
  "mv": 4,
  "scope": "tasks:read tasks:write",
  "exp": 1798164900
}
```

`mv` is the membership version. The API compares it with the current row, which must also be Active. Let $T$ be the access token lifetime (15 minutes) and $c$ the time a membership lookup may be cached (30 seconds). The worst-case window after an in-app removal is:

$$
W_{\text{no check}} = T = 15 \text{ min} \qquad W_{\text{with check}} = c = 0.5 \text{ min}
$$

*Why:* only the second meets the 5-minute requirement.

**Step 5: Change everything local in one transaction.**

```sql
BEGIN;
SET LOCAL app.tenant_id = 't_17';

UPDATE memberships SET state = 'removed', version = version + 1
 WHERE tenant_id = 't_17' AND id = 'm_552' AND state <> 'removed';

UPDATE sessions SET revoked_at = now()
 WHERE tenant_id = 't_17' AND membership_id = 'm_552';
UPDATE refresh_families SET revoked_at = now()
 WHERE tenant_id = 't_17' AND membership_id = 'm_552';
UPDATE api_keys SET revoked_at = now()
 WHERE tenant_id = 't_17' AND owner_membership_id = 'm_552';
UPDATE delegations SET revoked_at = now()
 WHERE tenant_id = 't_17' AND membership_id = 'm_552';
UPDATE jobs SET status = 'paused_owner_removed'
 WHERE tenant_id = 't_17' AND run_as_membership_id = 'm_552';
UPDATE invitations SET status = 'cancelled'
 WHERE tenant_id = 't_17' AND invited_by = 'm_552' AND status = 'pending';

INSERT INTO outbox (tenant_id, membership_id, task)
VALUES ('t_17', 'm_552', 'external_cleanup');
COMMIT;
```

An **outbox** is a table of pending work, written in the same transaction and retried until it succeeds.

*Why:* calls to outside services can fail. Recording them with the state change means they are not silently forgotten.

**Step 6: Decide the items that need judgment.**

| Artifact | Default on removal | Reason |
| --- | --- | --- |
| Documents Dana authored | Keep, transfer ownership | They belong to the tenant |
| Public or external share links | Revoke, or require an active member to re-approve | Dana may have shared outward |
| Third-party consent holding Dana's refresh token | Revoke | It acts on her authority |
| Org-wide consent Dana approved as admin | Review, do not auto-revoke | It is the tenant's grant, though its blast radius is large |
| Roles Dana granted to others | Review using `granted_by` | A misused admin role may have planted access |
| Service accounts and CI trust she owned | Assign a new owner, narrow or disable if unused | Ownerless identities are orphans |
| Secrets Dana could read | Rotate | You cannot revoke a copy from her laptop |
| Open live connections and signed download URLs | Close connections, keep URL lifetimes short | They may not pass through the normal check again |

**Step 7: Replay each path as a negative test.** Here Dana's agent tries to get a fresh token on her behalf. The agent's own client authentication is omitted for brevity.

```http
POST /oauth/token HTTP/1.1
Host: auth.relay.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<token representing Dana>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&audience=relay-api
```

```http
HTTP/1.1 400 Bad Request

{"error":"invalid_request"}
```

Job workers must also **re-authorize at execution**. A job that was valid when scheduled may no longer be valid when it runs.

#### Faded step: suspend Marco

Acme's IdP sends `active: false` for Marco. He has a browser session, a refresh token family, a personal API key, an agent delegation, a nightly job, and a pending invitation that he sent yesterday. He also created a CI service account, and he has seen its client secret.

Given:

1. **Transition:** `Active --suspend [SCIM token is bound to this tenant] / freeze--> Suspended`
2. **Invariant:** nothing succeeds on Marco's authority while he is suspended.

> [!question] Your turn  
> Complete step 3 (what you change) and step 4 (what you deliberately leave intact). Then say what you do about the CI service account.

> [!check]- Answer & Why  
> **Step 3, change:**
>
> - Set the state to Suspended with the source "IdP", and increment `version`, so outstanding JWTs fail the check.
> - Revoke sessions and refresh families. Signing in again after reinstatement is cheap.
> - Pause the job.
>
> **Step 4, leave intact but unusable:**
>
> - The API key, delegation, and role assignments stay. Their use-time checks require `state = 'active'`, so they fail now and can recover later.
> - The pending invitation can stay, because acceptance checks that the inviter still has authority. Cancelling it is also a safe, stricter choice.
>
> **CI service account:** it does *not* stop just because Marco is suspended, since it authenticates as itself. Its secret is something Marco may have copied. Rotate the secret now and name an acting owner. Then move the pipeline to **workload identity federation**, where the pipeline trades a short-lived platform-issued identity token for access, so no reusable secret exists to copy.
>
> **Why:** suspension must stop both authority that *derives from* Marco and credentials that Marco *holds*. These are different sets.

#### Misconception repair

**"Disabling a user at the IdP immediately ends their access everywhere."**  
It stops new sign-ins at that IdP. Your app's sessions, tokens, and keys have their own lifetimes. Even with SCIM, the delay is:

$$
W = D_{\text{sync}} + c
$$

With a 40-minute sync and a 30-second cache, $W = 40.5$ minutes. Shortening token lifetimes cannot fix a slow signal. As in your offboarding deadline design (ch03.it07), a strict deadline needs a faster trigger, such as an immediate in-app Suspend button. Also check for side doors: a tenant that requires IdP sign-in must reject local passwords for those members.

**"Removing a member removes everything they created or delegated."**  
Deleting one row does only what your schema and code say it does. API keys, jobs, consent grants, and service accounts often live in other tables or other services. Blind cascading deletion is also wrong, because it can destroy the tenant's own documents.

**"They signed in successfully, so they may come in."**  
Authentication is not authorization. Some apps do **just-in-time user creation**, making an account automatically at first sign-in. If that code sees no live membership and creates one, a member removed in-app walks back in through SSO. Guard it: a previously removed identity needs an explicit new invitation or provisioning event.

**"Stateless JWTs mean no revocation state."**  
A valid signature cannot report that Dana was removed a minute ago. You need current state, or you must accept the full token lifetime as your window.

**"An internal agent can just hold a long-lived API key."**  
That key outlives the reason it was issued. Use short-lived, scoped, per-audience tokens whose authority is the intersection of the agent's permissions and the member's current permissions.

**"This is an offboarding checklist."**  
The table above comes from tracing every route to one invariant. A new feature, such as webhooks or embed links, adds a new route. A frozen checklist would miss it.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A multi-tenant analytics service has:
>
> - SCIM from the customer's IdP, delivering changes within 4 minutes
> - 20-minute access JWTs with no membership check
> - public dashboard links that members can create
> - an AI report agent that exchanges a member's delegation for tokens to a query service
> - a requirement that offboarding takes effect within **10 minutes**
>
> Ravi is deprovisioned with SCIM `DELETE`. Two weeks later he is rehired under the same IdP `sub`.
>
> 1. Explain causally why the design misses the deadline, and calculate the window. Assume refresh tokens are revoked when the SCIM message arrives.
> 2. Change the design so it meets the deadline.
> 3. What should happen to his dashboard links and agent, both at removal and at rehire?

> [!check]- Answer & Why  
> **1. Why it fails.** The services accept a JWT on signature and claims alone, so learning of the removal does not affect tokens already issued. A token issued just before Relay-style revocation of refresh tokens stays valid for its full lifetime:
>
> $$
> W = 4 + 20 = 24 \text{ min} > 10 \text{ min}
> $$
>
> **2. Repair.** Put a membership version in the token. Require both a matching version and an Active state at the API, the query service, and token exchange. With a 60-second cache:
>
> $$
> W = 4 + 1 = 5 \text{ min} \le 10 \text{ min}
> $$
>
> Shortening the token lifetime to 5 minutes would also give $4 + 5 = 9$ minutes. That leaves little margin and increases refresh load. Either way, the 4-minute delivery time is an assumption to monitor, with an in-app removal as the fallback. Long-running queries need re-authorization or a time limit, so that results are not delivered after the deadline.
>
> **3. At removal:** revoke his public links, or hold them until an active member takes ownership and re-approves. A public link needs no sign-in, so disabling Ravi alone does nothing to it unless link resolution checks its owner. Revoke the delegation, refuse new token exchanges, stop queued agent runs, and make the query service check membership too, since per-hop tokens already issued may still be alive.
>
> **At rehire:** create a **new** membership. `(iss, sub)` recognizes the same person, but the old grants stay bound to the removed membership and remain dead. Ravi creates new links and gives new consent. This prevents authority from an earlier role returning unnoticed.

### Retention Anchors

**Core primitives**

- **Invitation bound to a verified identity:** the token plus the matching identity from the right issuer, used once, with the inviter's authority still valid.
- **Membership states:** Invited → Active ⇄ Suspended → Removed, where Removed is final.
- **Orphaned grant:** authority or a non-human identity that outlives its justification or owner.
- **IdP-driven deprovisioning:** the IdP sends a change, and *your app* must enforce it.

**Causal edges**

- IdP disable → blocks new IdP sign-ins → says nothing to your sessions or keys by itself.
- State change + use-time check → derived grants fail promptly.
- Explicit revocation and reassignment → removal stays permanent and ownership stays clear.
- Delivery delay + token lifetime or cache time → exposure window.

**Boundary conditions**

- A use-time check protects only the paths that run it, including workers, agents, and downstream services.
- Suspension cannot recall exported data or copied secrets. Rotate the secrets.
- Credentials that act as *themselves* (service accounts, shared keys) do not stop when a person's membership does.

**Audit question to carry forward:** *"After this transition, what can still succeed, by which path, and for how long?"*
