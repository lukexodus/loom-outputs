## Refresh Tokens, Rotation, and Reuse Detection

**[Inference] Label for the whole unit:** the scenarios, token values, state machine, code and design advice are a teaching model that I built. Protocol rules taken from RFC 9700, the IETF's OAuth security best practice, are cited. Predictions in the answers follow from the model as stated. HTTP field names and bodies are simplified.

### Advance Organizer

**Where you are.** Short-lived access tokens shrink the damage from a stolen token. But a 10-minute token alone would make Maria log in every 10 minutes. This unit solves that problem without handing a thief permanent access.

**Two refreshers:**

- **Exposure window:** the time during which a token still works after you wish it had stopped. For a self-contained token with no server lookup, it can last until expiry plus clock leeway.
- **State-machine notation:** a *state* changes when an *event* arrives and its *guard condition* is true. Written here as `event [guard] / effect`. A *rejected transition* is a request the machine refuses.

**The learning arc.** We need the *refresh token* first, because *rotation* is a rule about it. We need rotation before *reuse detection*, because only a used-up token can be reused. *Family revocation* is the response to that detection.

### Entry Prediction

> [!question] Commit to an answer before reading on  
> Maria's app holds a secret string that can fetch new access tokens. Each time the string is used, the server issues a replacement, and the old string stops working. A thief copies the current string.
>
> 1. The thief uses it first, and Maria's app uses it later. What should the server do?
> 2. The thief uses it, and Maria's app never runs again. When does the server notice?

> [!check]- Answer & Why
>
> 1. The server sees one single-use string presented twice, so two parties hold it. It cannot tell which one is honest, so it should shut down every string descended from that login.
> 2. Never, from this signal alone. Detection needs a *second* use of the same string. A thief who is the only one using the chain looks exactly like a normal app.

### Concrete-to-Abstract Model

#### Step 1: The refresh token

Maria logs in to a ticketing app. `auth.example` is the **issuer**, the service that creates tokens. It could be your own service or a third-party identity provider.

```http
POST /login HTTP/1.1
Host: auth.example

HTTP/1.1 200 OK
{"access_token": "AT1", "expires_in": 600, "refresh_token": "rt_A1"}
```

`AT1` stands for a signed JWT with this payload:

```json
{"iss": "https://auth.example", "sub": "maria",
 "aud": "https://tickets.example", "tenant_id": "t-acme",
 "exp": 1798189800}
```

It expires at 09:10 UTC. Shortly before then, the app asks for a new one, with no password:

```http
POST /token HTTP/1.1
Host: auth.example

{"refresh_token": "rt_A1"}

HTTP/1.1 200 OK
{"access_token": "AT2", "expires_in": 600, "refresh_token": "rt_A2"}
```

A **refresh token** is a credential that the app sends *only to the issuer* to get new access tokens without another login. In this design it is a random, opaque string.

| Question | Access token | Refresh token |
| --- | --- | --- |
| Who receives it? | The tickets API | Only the issuer |
| What does it get you? | API actions that policy allows | New tokens |
| How is it checked here? | Signature and claims | Lookup in issuer's records |
| How often can it be used? | Many times until expiry | Once (Step 2) |

> [!question] Checkpoint 1  
> The tickets API receives `Authorization: Bearer rt_A1`. What should it do, and why?

> [!check]- Answer & Why  
> Reject it. The token was made for a different purpose and recipient. Accepting it would be *token purpose confusion*, and would turn a long-lived credential into direct API access.

#### Step 2: One-time rotation

Think of a counter where you hand in your ticket and receive a new one. The clerk records every ticket handed in. A photocopy is good only until one of the copies is used.

**One-time rotation** means each successful refresh spends the old token and issues a new one. The server keeps the information linking the old token to the new one. [ietf](https://www.ietf.org/ietf-ftp/rfc/bcp/bcp240.txt)

A **token family** is every refresh token descended from one login: `rt_A1 → rt_A2 → rt_A3`. The issuer stores a record for it:

```text
family F7
  user: maria          tenant: t-acme
  status: ACTIVE
  current: hash(rt_A3)
  also belongs to F7: hash(rt_A1), hash(rt_A2)   <- spent
  expires_at: login + 30 days
```

It stores hashes, so a copy of this table does not contain usable tokens.

**Link to "where the state hides":** the access token can be a self-contained JWT, yet the refresh path depends on server memory.

> [!question] Checkpoint 2  
> To save space, an issuer deletes each hash once its token is spent. What breaks when `rt_A1` is presented again?

> [!check]- Answer & Why  
> The request is still rejected, but the token now looks *never issued*. The issuer cannot tell which family it came from, so it cannot shut that family down. Rotation remains, and detection is lost.
>
> An alternative to storing every old hash is to encode the family identity inside the token and protect its integrity, for example with a signature. [ietf](https://www.ietf.org/ietf-ftp/rfc/bcp/bcp240.txt)

#### Step 3: Reuse detection and family revocation

**Reuse detection** is noticing that a spent token has been presented. **Token family revocation** is the response: mark the whole family dead, including the newest, unused token.

RFC 9700 explains that the server cannot tell which party sent the invalid token, so it revokes the active one. The real user then has to authorize again. [ietf](https://www.ietf.org/ietf-ftp/rfc/bcp/bcp240.txt)

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : login / create family
    ACTIVE --> ACTIVE : present current token / rotate
    ACTIVE --> REVOKED : present spent token / revoke family
    ACTIVE --> REVOKED : logout / revoke family
    ACTIVE --> EXPIRED : expiry time reached
    REVOKED --> REVOKED : present any family token / reject
    EXPIRED --> EXPIRED : present any family token / reject
```

Now place the same machine across trust boundaries:

```mermaid
flowchart LR
    subgraph D["Maria's device"]
        APP["Real app"]
    end
    subgraph X["Attacker's machine"]
        T["Thief"]
    end
    subgraph I["Issuer"]
        EP["POST /token"] <--> DB[("Family record")]
    end
    subgraph S["Tickets service"]
        API["API checks JWT only, never the family record"]
    end
    APP -->|refresh token| EP
    T -->|copied refresh token| EP
    APP -->|access token| API
    T -->|any access token obtained| API
```

**The security invariant:** a refresh token yields new tokens at most once, and a family yields nothing after reuse is seen.

**What it does not promise:** that only the real app ever receives tokens. That gap is where your threat model has work to do.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the thief goes first

- **Attacker capability:** can read a backup of the app's storage.
- **Precondition:** the backup holds the current token, `rt_A1`, copied at 09:02.
- **Settings:** access tokens last 10 minutes. The API allows 30 seconds of clock leeway.

| Time | Event | Guard that is true | Result | Family F7 afterward |
| --- | --- | --- | --- | --- |
| 09:00 | Maria logs in | none | App gets `AT1`, `rt_A1` | ACTIVE, current `A1` |
| 09:03 | Thief presents `rt_A1` | token is current | **200**: thief gets `AT2`, `rt_A2` | ACTIVE, current `A2` |
| 09:09 | App presents `rt_A1` | token is spent | **400**: reuse detected | REVOKED |
| 09:11 | Thief presents `rt_A2` | family revoked | **400** | REVOKED |
| 09:13:30 | Thief calls API with `AT2` | past expiry plus leeway | **401** | REVOKED |

The causal reasoning, step by step:

1. **09:03 succeeds** because possession is all this design checks. The thief's request matches a legitimate one.
2. **09:09 is the first evidence.** One token has now been presented twice.
3. **09:11 fails** because revocation covers the family, so the thief's unused `rt_A2` is dead too.
4. **The thief can still use `AT2` from 09:09 to 09:13:30.** The API never consults the family record. That is 4 minutes 30 seconds of exposure *after* detection, and 10 minutes 30 seconds in total.

**Residual risk:** if that window is unacceptable, the API needs a per-request check, such as introspection or a denylist. Also, logging in again creates a new family but does not close the leak in the backup.

#### Faded example: the real app goes first

Maria lets `triage-agent`, a non-human identity, act for her. That delegation gets its own family, F9, so revoking it leaves her phone's family alone.

> [!question] Fill in the guard, result and family state
>
| Time | Event | Guard | Result | Family F9 afterward |
| --- | --- | --- | --- | --- |
| 10:00 | Agent is set up | none | gets `rt_B1` | ACTIVE, current `B1` |
| 10:05 | Agent presents `rt_B1` | ? | ? | ? |
| 10:07 | Thief presents `rt_B1` | ? | ? | ? |
| 10:20 | Agent presents `rt_B2` | ? | ? | ? |

> [!check]- Answer & Why
>
| Time | Guard | Result | Family F9 afterward |
| --- | --- | --- | --- |
| 10:05 | current | accepted, gets `rt_B2` | ACTIVE, current `B2` |
| 10:07 | spent | rejected, reuse detected | REVOKED |
| 10:20 | revoked | rejected | REVOKED |
>
> The thief gets nothing. The agent still loses access, because the issuer only knows that `rt_B1` arrived twice. From inside the issuer, this order and the thief-first order both look like "accepted once, then presented again".

#### Faded code: complete the reuse branch

`token_index` is a dictionary from token hash to family record.

> [!question] Fill the two blanks
>
> 
>
```python
def refresh(presented, now):
    h = hash(presented)
    family = token_index.get(h)        # None if never issued
    if family is None:
        return REJECT
    if family.status == "REVOKED" or now >= family.expires_at:
        return REJECT
    if __________:                     # 1: guard for reuse
        __________                     # 2: effect
        return REJECT
    new_rt = random_token()
    family.current = hash(new_rt)
    token_index[family.current] = family   # old entries are kept
    return make_access_token(family.user, family.tenant), new_rt
```

> [!check]- Answer & Why
>
> 1. `h != family.current`: the token belongs to this family but has already been replaced.
> 2. `family.status = "REVOKED"`: returning `REJECT` alone would leave the other holder's newest token alive.
>
> The user and tenant come from the stored record, which is a server-verified fact, and never from the request.

**One more requirement: the check and the replacement must be atomic**, meaning no other request can slip between them. Otherwise two simultaneous requests could both see `rt_A1` as current and both succeed. A database can do both in one conditional `UPDATE`, a statement that changes only the rows matching its `WHERE`:

```sql
UPDATE token_families
SET current_hash = :new_hash
WHERE family_id = :family_id
  AND current_hash = :presented_hash
  AND status = 'ACTIVE'
  AND expires_at > CURRENT_TIMESTAMP;
```

One changed row means rotation succeeded. Zero rows means refuse, then check whether this was reuse of a token in a live family.

#### Misconception repair

**"A refresh token is just a longer-lived access token."** It has a different recipient, purpose, check and use limit. If you treat it as a long access token, you may send it to APIs, where it can leak through more services and logs. It is a high-value target because, as RFC 9700 notes, a thief who can replay it can create access tokens and act as the user. [ietf](https://www.ietf.org/ietf-ftp/rfc/bcp/bcp240.txt)

**"Rotation exposes theft immediately, even if the real app never returns."** Here is the counterexample. The thief presents `rt_A1`, then `rt_A2`, then `rt_A3`, and so on. Every token presented is current, so the reuse guard is never true.

Other controls have to end that chain:

- RFC 9700 says refresh tokens should expire after a period of inactivity. [Inference] This does not stop a thief who keeps refreshing. [ietf](https://www.ietf.org/ietf-ftp/rfc/bcp/bcp240.txt)
- [Inference] A fixed maximum family lifetime does bound the chain, because rotating does not extend it.
- Servers may also revoke on events such as logout or a password change. [ietf](https://www.ietf.org/ietf-ftp/rfc/bcp/bcp240.txt)

**"A JWT design needs no server-side revocation state."** The family record is exactly that state. Revoking it stops future refreshes, but does not recall JWTs already issued.

**"A successful refresh means the request is authorized."** It shows that someone holds the current token. [Inference] Recheck at each refresh that the user still belongs to the tenant and may still delegate, then enforce authorization again at the API.

**"Internal agents can safely use long-lived API keys."** [Inference] A stolen static key produces no second-use signal and keeps working until someone revokes it. A service that can authenticate as itself usually needs no refresh token at all. It can request a new short-lived access token each time, which matches RFC 6749 §4.4.3 advice against issuing refresh tokens in that case.

**When is rotation required?** For apps that cannot keep their own secret, such as mobile and browser apps, RFC 9700 requires either rotation or cryptographically tying the refresh token to the app instance. The second method is outside this unit. [ietf](https://www.ietf.org/ietf-ftp/rfc/bcp/bcp240.txt)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why revoke the whole family instead of only rejecting the spent token?

> [!check]- Answer & Why  
> The spent token is already unusable, so rejecting it changes nothing. The danger is the *newest* token, which the thief holds if the thief refreshed first. Since the issuer cannot tell who holds it, it must kill it. The cost is that the honest user may have to log in again.

> [!question] 2. A nightly job  
> A job runs on a temporary machine. It reads a refresh token from a secret store, refreshes, does its work, and is destroyed. It never saves the new token. Predict nights 1, 2 and 3. Was there a theft? What would you change?

> [!check]- Answer & Why
>
> - Night 1 succeeds, and the replacement token is lost with the machine.
> - Night 2 presents a spent token, so the family is revoked.
> - Night 3 is rejected.
>
> There was no theft. Reuse shows that a spent token came back, not why. A retry after a lost response can do the same.
>
> If the job acts as itself, drop the refresh token and have it authenticate for a short-lived access token. If it acts for a user, save the new token durably before continuing, and allow only one run to refresh at a time.

> [!question] 3. A grace window  
> To tolerate retries, an issuer accepts the *just-spent* token again for 30 seconds and returns fresh tokens without flagging reuse. Construct an attack.

> [!check]- Answer & Why  
> The app spends `rt_A1` at time 0. A thief holding a copy presents it at second 10. The issuer treats this as a retry, so the thief gets tokens and no alarm fires. The window weakens the invariant "at most once".
>
> [Unverified] Some identity products offer such a window. Check your provider's documentation for its length and exactly what it returns.

> [!question] 4. Tenant switching  
> A request arrives: `{"refresh_token": "rt_A2", "tenant_id": "t-globex"}`. Family F7 is for `t-acme`. Which tenant may appear in the new access token?

> [!check]- Answer & Why  
> Only `t-acme`, or nothing if the request is refused. The body field is attacker-controlled input, while the family record is the source of authority. Maria's membership in `t-acme` should also still be checked. Copying the requested tenant into a signed token would let the issuer vouch for an unverified claim.

**Ready to advance** when you can trace either presentation order from memory *and* explain why a thief acting alone is not detected.

### Retention Anchors

**Core primitives**

- **Refresh token:** shown only to the issuer, to get new tokens.
- **One-time rotation:** each use replaces the token.
- **Reuse detection:** a spent token arrives again.
- **Token family revocation:** every descendant of that login is rejected.

**Causal edges**

- Two holders **and** both present the same token → reuse → family revoked.
- Thief first → thief gets tokens until detection, and issued access tokens survive until expiry.
- Real app first → the thief's copy triggers revocation and gets nothing.
- Only the thief refreshes → no reuse → no detection.

**Boundary conditions**

- Detection needs remembered or recoverable family membership, plus an atomic rotation.
- Reuse is evidence of a second presentation, not proof of theft.
- Revoking a family does not revoke self-contained access tokens.

**Next:** you will design a token lifecycle unaided, to meet a deadline for cutting off a departed user.
