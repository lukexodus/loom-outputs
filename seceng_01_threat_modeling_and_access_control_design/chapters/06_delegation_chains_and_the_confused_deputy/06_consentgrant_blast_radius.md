## Consent-Grant Blast Radius

### Advance Organizer

**Where you are.** You know how a user delegates authority to an app. This unit asks the defender's next question: **if that app is taken over tonight, what does the attacker get?** The answer is called the grant's *blast radius*.

**What you already have:**

- **Scopes and the consent grant:** a scope names a permission, and the authorization server stores a record (the grant) of which client was allowed which scopes.
- **Refresh tokens and rotation:** a refresh token buys new access tokens, rotation replaces it on each use, and reuse of an old one reveals that two parties hold copies.
- **Attenuation:** delegated authority is the *intersection* of what was delegated and what the delegator can already do.

**Four new ideas, in plain words:**

| Term | Plain meaning |
| --- | --- |
| **Offline access** | The app can keep getting tokens while the user is away. |
| **Organization-wide admin consent** | One administrator approves an app for everyone in the organization. |
| **Incremental authorization** | The app asks for each permission only when a feature first needs it. |
| **Grant revocation** | The authorization server withdraws the stored permission, so it issues no more tokens under it. |

**The running case.** Acme has 400 employees and uses a hosted office suite for calendar, mail, and files. **MeetNotes** is a third-party AI agent that summarizes meetings. It is a *non-human identity*: software with its own credentials. The scope names below are invented for this unit, and real providers use different ones.

> [!question] Entry Prediction  
> Priya connects MeetNotes and approves file access plus offline access. An attacker later copies MeetNotes' database (refresh tokens) and its client secret. Priya then **changes her password** and **logs out of MeetNotes**. The attacker sends her refresh token to the authorization server. What happens?
>
> A. Rejected, because her password changed.  
> B. Rejected, because she logged out.  
> C. It may well succeed.
>
> Commit to one, and name the *record* that decides.

> [!check]- Answer & Why  
> **C.** The server decides by looking at the state of the refresh token and its grant. Logging out of MeetNotes ends a session between Priya's browser and MeetNotes. It need not touch anything at the authorization server. A password change replaces her login credential, and a refresh token is a separate credential.
>
> Some providers *do* revoke some tokens on password change. That is a provider policy, and you cannot assume it.

---

### Concrete-to-Abstract Model

#### 1. Concrete: what Priya approves

Her browser is sent to the authorization server:

```http
GET /authorize?response_type=code&client_id=meetnotes
    &scope=calendar.read%20mail.read%20mail.send%20files.readwrite.all%20offline_access
    &redirect_uri=https%3A%2F%2Fmeetnotes.example%2Fcb
    &state=af0ifj&code_challenge=E9Mel...&code_challenge_method=S256 HTTP/1.1
Host: login.suite.example
```

After she approves and MeetNotes exchanges the code, it receives:

```json
{
  "access_token": "eyJhbGciOi...",
  "expires_in": 3600,
  "refresh_token": "rt_9f2c...",
  "scope": "calendar.read mail.read mail.send files.readwrite.all offline_access"
}
```

The decoded access token payload:

```json
{
  "iss": "https://login.suite.example",
  "sub": "priya",
  "aud": "https://api.suite.example",
  "client_id": "meetnotes",
  "scope": "calendar.read mail.read mail.send files.readwrite.all",
  "iat": 1798156800,
  "exp": 1798160400
}
```

The token expires in one hour. The *access* does not, because of offline access. In OpenID Connect, the `offline_access` scope asks for a refresh token that works even when the user is not logged in. Some providers use a different switch; Google's libraries, for example, take an `access_type` of `offline` to get a refresh token. [at.internet2.edu](https://spaces.at.internet2.edu/x/MYXmBQ)[developers.google.cn](https://developers.google.cn/identity/protocols/oauth2/resources/granular-permissions.md.txt)

Weeks later, with Priya asleep, whoever holds MeetNotes' secrets can send:

```http
POST /token HTTP/1.1
Host: login.suite.example
Authorization: Basic <meetnotes client id and secret>
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=rt_9f2c...
```

The response is a fresh access token. Priya is not involved.

#### 2. Representational: where the reach comes from

```mermaid
flowchart LR
    X["Attacker inside MeetNotes"] --> S["Client secret and stored refresh tokens"]
    S -->|"POST /token"| AS{"Authorization server: is the grant live?"}
    AS -->|"yes"| AT["New access token"]
    AS -->|"no"| STOP["Rejected"]
    AT --> API["Suite APIs"]
    API --> U["WHO: which users"]
    API --> D["WHAT DATA: calendar, mail, files"]
    API --> A["WHAT ACTIONS: read, send, write, delete"]
    AS -.->|"repeats while grant is live"| T["HOW LONG"]
```

Each output on the right is a separate dial: **users, data, actions, duration**. They come from one question, "what requests will the servers accept from whoever holds this client?"

"Compromised" includes more than stolen secrets. MeetNotes is an AI agent that reads meeting text written by other people. An invite containing hidden instructions (*indirect prompt injection*) can steer it into mailing files. The model cannot be trusted to refuse. The API can refuse, if `mail.send` was never granted.

#### 3. Organization-wide admin consent: the "who" dial

Instead of 400 consent screens, the administrator Dana approves once:

```http
POST /admin/consents HTTP/1.1
Host: login.suite.example
Cookie: session=<Dana, Acme administrator>
X-CSRF-Token: <token tied to Dana's session>
Content-Type: application/json

{"client_id": "meetnotes", "applies_to": "all_users",
 "scope": "calendar.read mail.read mail.send files.readwrite.all offline_access"}
```

The stored grants can be modeled like this:

```sql
CREATE TABLE grants (
  grant_id   text PRIMARY KEY,
  tenant_id  text NOT NULL,     -- which organization
  client_id  text NOT NULL,
  user_id    text,              -- NULL means EVERY user in that organization
  scopes     text NOT NULL,
  expires_at timestamptz,       -- NULL means no end date
  revoked_at timestamptz
);
```

This query answers "which users are exposed through this client?"

```sql
SELECT u.user_id, g.grant_id, g.scopes
FROM grants g
JOIN users u
  ON u.tenant_id = g.tenant_id
 AND (g.user_id IS NULL OR u.user_id = g.user_id)
WHERE g.client_id = $1
  AND g.revoked_at IS NULL
  AND (g.expires_at IS NULL OR g.expires_at > now());
```

One row with `user_id = NULL` expands to all 400 employees, including people who have never opened MeetNotes, and new hires later.

Admin consent can cover two different things:

- **Delegated permission:** the app acts *as each user*, so attenuation still limits it to what that user can do.
- **Application permission:** the app acts *as itself* (client credentials grant, a token with no end user). There is no user to intersect with, so the scope alone may reach the whole organization.

#### 4. Incremental authorization: ask later, ask less

MeetNotes starts with `calendar.read transcripts.read`. Only when Priya clicks "Email this summary" does it redirect her again, asking for `mail.send`.

This shrinks the radius for everyone who never clicks. But note what happens to those who do. With Google, the client can set `include_granted_scopes` to true to enable incremental authorization, and the new authorization then includes the earlier scopes too. In that style **the grant accumulates**. A permission needed once remains until something removes it. [developers.google.com](https://developers.google.com/identity/protocols/oauth2/resources/granular-permissions?authuser=252)

#### 5. Grant revocation: closing the door

Four events that sound alike change different things:

| Event | What it changes | Does it stop the app? |
| --- | --- | --- |
| Logout from the app | App session | Not by itself |
| Password change | Login credential | Depends on provider policy |
| Token revocation | A token, and possibly related tokens | That token, yes; the consent record may survive |
| Grant revocation | The stored permission | No new tokens under that grant |

OAuth has a standard token revocation request (RFC 7009):

```http
POST /revoke HTTP/1.1
Host: login.suite.example
Authorization: Basic <meetnotes client id and secret>
Content-Type: application/x-www-form-urlencoded

token=rt_9f2c...&token_type_hint=refresh_token
```

Notice who sends it: **the client**. A compromised client will not politely revoke itself. Users and administrators need their own control at the authorization server, such as a "Connected apps" page that marks `revoked_at` and kills the grant's refresh tokens.

```mermaid
stateDiagram-v2
    [*] --> Active: consent
    Active --> Active: incremental consent widens scopes
    Active --> Active: app logout, no guaranteed change
    Active --> Active: password change, provider dependent
    Active --> Revoked: user or admin revokes grant
    Active --> Expired: grant end date passes
    Revoked --> [*]
    Expired --> [*]
```

**Already-issued access tokens are a separate problem.** For Microsoft Graph delegated grants, for instance, after deletion existing access tokens stay valid until their lifetime ends, while new ones are refused. A self-contained signed token (JWT) passes signature and expiry checks with no call to the authorization server. To cut it off early, the API needs server-side state: a denylist, or introspection (asking the authorization server whether the token is still active). Using JWTs does not remove the need for revocation state. [learn.microsoft.com](https://learn.microsoft.com/et-EE/graph/api/oauth2permissiongrant-delete?view=graph-rest-1.0)

The same page also warns that one app can hold both a user's own grant and an administrator's grant for all users. Deleting one leaves the other. [learn.microsoft.com](https://learn.microsoft.com/et-EE/graph/api/oauth2permissiongrant-delete?view=graph-rest-1.0)

#### 6. Abstract: the invariant

For all live grants $G$ of one client, what a compromised client can reach through delegated grants is:

$$
\text{Reach}=\bigcup_{g\in G}\ \bigcup_{u\in \text{users}(g)}\big(\text{rights}(g)\cap\text{rights}(u)\big)
$$

For an application permission, the term is simply $\text{rights}(g)$.

If local JWT checks are used and revocation stops refreshing immediately, access lasts:

$$
T_{\text{exposed}}=(t_{\text{revoke}}-t_{\text{compromise}})+L_{\text{left}},\qquad 0\le L_{\text{left}}\le L_{\text{access token}}
$$

Data already copied or mail already sent stays that way after $T_{\text{exposed}}$ ends.

> **Security invariant:** every request accepted from a client falls within the users, data, actions, and time that its current features need.
>
> **Violation condition:** the servers would accept even one request outside that set.

That makes threat modeling a search for a reachable violation. Ticking "OAuth is used" and "users consented" does not perform that search.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit MeetNotes

**Facts.** Dana granted all 400 users `calendar.read mail.read mail.send files.readwrite.all offline_access`. Only 30 salespeople use MeetNotes. It needs to know when meetings happen, read their transcripts, and save summaries.

**Step 1: write one counterexample trace.** Attacker takes over MeetNotes → refreshes the token of Ravi, in finance, who never used it → `GET /files` returns payroll spreadsheets Ravi can open. The invariant is violated.

**Step 2: shrink each dial, and give the causal reason.**

| Dial | Before | Change | Why it works |
| --- | --- | --- | --- |
| Users | 400 | Grants for the 30 only (92.5% fewer accounts) | With no grant for Ravi, no token for Ravi can be issued. |
| Data | All mail, all reachable files | `calendar.read transcripts.read files.appfolder` (the last covers only a folder the app owns) | The API rejects mail and other file requests. |
| Actions | Read, send, write, delete | Drop `mail.send`; writes confined to the app's folder | Injected instructions cannot use a permission that is absent. |
| Duration | No end date | Keep offline access, but end grants at 90 days, expire refresh tokens after 14 idle days, issue 10-minute access tokens | Forgotten grants die, and leftovers after revocation are brief. |

Offline access stays because summaries are produced after meetings, when users may be away. Remove it only if the feature works without it. If emailing summaries matters, add it by incremental authorization and accept that those users' radius grows.

**Step 3: do the duration arithmetic.** The compromise is discovered after 3 days.

- With 60-minute tokens: at most $72\text{ h}+1\text{ h}=73\text{ h}$.
- With 10-minute tokens: at most $72\text{ h }10\text{ min}$.

Shorter tokens saved only 50 minutes, because the attacker could keep refreshing for 3 days. **Token lifetime bounds the tail after revocation. Detection and revocation bound the rest.**

**Step 4: state what remains.** A compromised MeetNotes can still read 30 people's calendars and transcripts until revoked. That is *residual risk*. Record it with an owner.

#### What does *not* shrink a compromised client

| Control | Why it falls short here |
| --- | --- |
| Client authentication, even with signed assertions | It proves the caller is MeetNotes. An attacker controlling MeetNotes passes. Authentication is not authorization. |
| Refresh rotation and reuse detection | It fires when two parties use copies from one family. An attacker operating *as* the client may be the only one refreshing. |
| Sender-constrained tokens (DPoP, mutual TLS) | They defeat copied tokens, not an attacker who can use the client's key. |
| Audience restriction | It limits one stolen access token. A refresh token may still obtain tokens for other audiences the grant allows. |

These controls still matter against narrower theft. For example, keeping the client's signing key where it cannot be exported makes a stolen database much less useful than a stored long-lived secret would.

#### Faded practice

**PatchPilot** is a third-party AI code reviewer at a company with 80 code repositories. It needs to read proposed code changes and post comments in **6** of them.

It holds:

- **G1**, admin-approved *application* permission over all repositories: `code.read code.write secrets.read`, obtained with a client secret that never expires.
- **G2**, developer Sam's *delegated* grant: `code.read code.write offline_access`.

The "who" dial is done for you: G1 reaches all 80 repositories with no user limit. G2 reaches whatever Sam can reach, within its scopes.

> [!question] Complete the audit
>
> 1. What data and actions can a compromised PatchPilot reach?
> 2. Shrink them.
> 3. Shrink duration.
> 4. An incident is confirmed. What must be done beyond deleting G1?

> [!check]- Answer & Why
>
> 1. **Reach:** all code in 80 repositories, the ability to change it, and stored secrets such as deployment keys. Changing code can plant a backdoor. Reading secrets can give the attacker *other identities*.
> 2. **Shrink:** install on the 6 repositories only, with `code.read pr.comment`. Remove `code.write` and `secrets.read`. Remove G2 if no feature needs to act as Sam. Otherwise narrow it equally, or G2 still provides the write access you removed from G1.
> 3. **Duration:** replace the permanent secret with a short-lived proof, such as a signed client assertion backed by a protected key (or workload identity federation, if both sides support it). Issue short tokens limited to one repository, and give the grant an end date for review. A short access token alone is useless if a permanent secret can mint another.
> 4. **Beyond G1:** revoke G2 and its refresh tokens; invalidate PatchPilot's client credential; block live access tokens or wait out their lifetime; **rotate every secret it could read**; and review code it could have changed. Grant revocation cannot take back a copied deployment key.

#### Misconception repair

> **❌ "Resetting the password or logging out removes third-party access."**

A grant is separate state. In Microsoft's published table for its identity platform, a user's own password change leaves tokens held by confidential clients (apps with their own secret) alive. Google, by contrast, announced that password changes invalidate Gmail-related tokens. Behavior varies by provider, scope, and client type. **Repair:** during an incident, revoke the grants and tokens explicitly, then verify that a refresh attempt fails. [learn.microsoft.com](https://learn.microsoft.com/en-nz/entra/identity-platform/refresh-tokens)[cloud.google.com](https://cloud.google.com/blog/products/application-development/increased-account-security-via-oauth-2-0-token-revocation)

> **❌ "The user clicked Approve, so the broad scope is safe."**

Consent records that someone *permitted* the access. It does not make MeetNotes harder to hack or its token any weaker. An attacker holding the client inherits exactly what was approved. Under admin consent, most affected users may never have seen a screen. **Repair:** judge a scope by its blast radius, then ask whether a feature needs it.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A vendor says: "We rotate refresh tokens and use 5-minute access tokens, so asking for `files.readwrite.all` with offline access is low risk." In a few sentences, explain what is wrong.

> [!check]- Answer & Why  
> If the attacker controls the vendor's running system, they can refresh just as the vendor does, getting a new 5-minute token each time. Reuse detection may never fire, because no second holder presents an old token. So duration is set by when the grant ends or is revoked, plus up to 5 minutes. Neither control reduces **users, data, or actions**: each new token can still change every file its user can.

> [!question] 2. Transfer: design it  
> You run a multi-tenant invoicing platform and its authorization server. Each customer organization is a tenant, and users sign in through a third-party identity provider. **LedgerSync**, an outside accounting service used by 200 of your tenants, asks each tenant administrator for `invoices.*`, `customers.*`, `payouts.write`, and `offline_access`. Its only feature is a nightly copy of paid invoices.
>
> Produce: (a) the radius if LedgerSync itself is breached, (b) a narrower design, (c) how access is cut off, (d) one test that must fail.

> [!check]- Answer & Why  
> **(a) Radius.** The breach is at the *vendor*, so take the union over all 200 tenants with live grants. The attacker can read or alter invoices and customers, and write payouts, with no end date. Looking at one tenant's consent screen hides this total.
>
> **(b) Design.**
>
> - Data and actions: one scope, `invoices.paid.read`. No customer scope beyond the fields the invoice response must include, and no payouts.
> - Users and tenants: each grant is bound to one client and one tenant. Only that tenant's authorized administrator can create it. Signing in through the identity provider proves who the person is; your platform must separately check that they may approve integrations.
> - Token: a nightly job needs no user present, so use the client credentials grant with a signed client assertion. Issue a short token naming **one** tenant and your invoice API as audience, only if that tenant's grant is live.
> - Duration: give each grant an end date and require renewal.
>
> Dropping the refresh token does **not** remove offline ability. LedgerSync's signing key now provides it, so the key needs protection and a way to be disabled. A breach of that key can still read paid invoices in all 200 tenants. That is the residual risk.
>
> **(c) Cutoff.** A tenant administrator revokes that tenant's grant. During a vendor breach, your operators disable the LedgerSync client, stopping issuance for all tenants. The invoice API checks a denylist or uses introspection if waiting for expiry is too long.
>
> **(d) Negative tests** (any one):
>
> - A token for Globex requests another tenant's invoice → `403` or `404`.
> - `POST /payouts` with a LedgerSync token → `403`.
> - A token request for a tenant whose grant was revoked → rejected.

---

### Retention Anchors

**Core primitives**

- **Blast radius** = users × data × actions, held for a duration. Count across every live grant.
- **Offline access:** the app continues without the user present.
- **Admin consent:** one decision covers many users; an application permission has no user intersection.
- **Incremental authorization:** request late; watch for accumulation.
- **Grant revocation:** stops new issuance for that grant.

**Causal edges**

- Broader scope → more requests accepted → larger loss from the same breach.
- Live grant + usable client credential → new tokens → short expiry does not end access.
- Revoke grant → no new tokens → self-contained tokens linger until expiry unless checked against server state.
- Secrets copied out → grant revocation does not disable them → rotate them.

**Boundary conditions**

- Password change and logout effects vary; never treat them as revocation.
- Revoking one grant may leave another for the same app.
- Rotation and proof of possession help against copied tokens, much less against a controlled client.
- Revocation ends future access, not the harm from data already taken.

**The question to carry:** *If whoever holds this client turned hostile now, whose what could they do what to, and until when?*
