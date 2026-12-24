## Bearer Tokens: Possession Is Authority

### Advance Organizer

You can already tie a request to a **principal** (the person or program the server treats as acting). This unit asks what that tie is worth when the proof is a string anyone can copy.

| Where you are | Question answered |
| --- | --- |
| Authentication | Which principal does this request get bound to? |
| **This unit** | What can someone do with a *copy* of the proof, and where can they get one? |
| Next unit | What do some tokens carry inside them? |

**Two refreshers**

- **HTTP over TLS:** a request has a method, path, headers and body, and TLS protects those bytes while they travel between the two ends of a connection.
- **Authentication:** the server binds a request to a principal by checking a credential that came with it.

**Three new terms**

- A **bearer access token** is a string that grants access to an API (a program's request interface) to whoever *bears*, meaning carries, it. It usually travels in a header: `Authorization: Bearer <token>`.
- **Token replay** is someone sending a copied token in requests that its rightful holder never made.
- A **leakage surface** is any place where a token can be read and copied, such as a log, a URL or browser storage.

*Assumption for this unit:* the token is a random-looking string that the server looks up in its own records, much like a session ID. The server demands nothing else from the sender.

> [!question] Entry Prediction  
> Alice's script calls an invoice API with `Authorization: Bearer tk_7QmX`. Mallory finds that line in a log file and sends it from his own laptop, in another country, over his own TLS connection. What happens?
>
> - A. `401`, because the server can tell he is not Alice
> - B. `200` with Alice's company's invoices
> - C. `200` with Mallory's own invoices
> - D. TLS blocks the request

> [!check]- Answer & Why  
> **B.** The server reads the string, finds Alice's record and answers accordingly. TLS gives Mallory a private channel to the server, but it does not say who Mallory is. Option A would require the server to check something besides the token, and under our assumption it checks nothing else.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two requests

Alice's script sends:

```http
GET /api/tenants/acme/invoices HTTP/1.1
Host: api.ledger.example
Authorization: Bearer tk_7QmX
```

Mallory sends:

```http
GET /api/tenants/acme/invoices HTTP/1.1
Host: api.ledger.example
Authorization: Bearer tk_7QmX
```

The server's records hold:

| token | principal | tenant | allows | accepted until |
| --- | --- | --- | --- | --- |
| `tk_7QmX` | alice | acme | read invoices, create invoices | 17:00 today |

Both requests get the same answer:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"invoices": [{"id": 81, "total": 4200}]}
```

It works like a hotel key card: the door opens for whoever holds the card.

Mallory is also not limited to repeating Alice's request. He has her **token**, so he can write new requests, such as a `POST` that creates an invoice. His limit is what the record allows, for as long as the server accepts the string.

#### Representational: follow the copies

```mermaid
flowchart LR
  I["Login service<br/>issues token"] -->|"1. response body"| C["Client program"]
  C -->|"2. saves token"| S[("Browser storage<br/>or config file")]
  C -->|"3. header inside TLS"| G["Gateway<br/>TLS ends here"]
  G -->|"4. header readable"| A["Invoice API"]
  A -->|"5. forwards header"| R["Report service"]
  G -.->|"may write"| L1[("Access logs")]
  A -.->|"may write"| L2[("Error reports")]
  R -.->|"may write"| L3[("Debug logs")]
```

A **gateway** is a front-door server that receives requests and passes them inward. Every box and cylinder above can hold a full copy. TLS covers the connection, not what either end does with the bytes after receiving them.

| Leakage surface | How the copy gets there | Who can take it |
| --- | --- | --- |
| **Logs** | Verbose logging or an error-reporting tool records all headers | Anyone who can read the logs or the tool |
| **URLs** (`?access_token=...`) | The address is saved in browser history and in server access logs | Anyone with that browser or those logs |
| **Browser storage** (`localStorage`, a key-value store for a site's pages) | The page's code saves the token there | Any script running on that origin, including an XSS payload |
| **Files and build output** | A token is committed in a config file or printed by a script | Anyone who can read the repository or output |
| **Shared debugging material** | A screenshot, or a HAR file (a browser's saved record of requests), is attached to a ticket | Anyone who can open the ticket |
| **Receiving services** | A service is sent the header in order to handle a request | That service, its staff, or whoever breaks into it |

A typical default access log records the path and query string but not the `Authorization` header. That is one reason a token in a URL leaks so easily. Current OAuth security guidance ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700); OAuth is a widely used standard for giving programs access tokens) says not to put access tokens in URL query strings.

#### Abstract: the rule

$$
\text{authority of a request} = \text{Record}[\,\text{token in the request}\,]
$$

Read it as: *what a request may do is whatever the server has filed under the string it contains.* The sender appears nowhere on the right side.

So the **security invariant** to defend is:

> No unintended party can obtain a copy of a token while the server still accepts it.

The **violation condition** is any reachable path to such a copy. Each path you find is a threat.

### First-Principles Mechanism & Misconceptions

#### Why possession is enough

A server can judge a request only from what arrives and what it already stores. With a bearer token, the sender proves access by **handing over the secret itself**. Anyone holding the same string can hand it over identically, and every receiver gets a copy able to do the same.

Boundaries of this rule:

- **It does not create new permissions.** A thief gets what the record allows, plus whatever the server's authorization bugs allow.
- **It ends when acceptance ends.** Once the server stops accepting the string, the copy is useless. Harm already done remains.
- **Extra checks change the picture.** If the server also demands proof of a private key that stays with the client, the token is no longer a pure bearer token. A network-address restriction makes theft harder to exploit but still does not identify a person.

#### Misconception 1: "A valid token proves the sender is the person it names"

> [!question] Predict  
> An audit log says `user=alice action=export_invoices`, and the token was valid. May you conclude that Alice exported the invoices?

> [!check]- Answer & Why  
> **No.** **Refute:** Mallory's request above would write exactly this log line. **Repair:** the server-verified fact is "this request presented a token issued for Alice". "Alice sent it" is a further claim that depends on an assumption: only Alice's programs ever held the token. Write that assumption in your assumption ledger, then test it against every leakage surface.

#### Misconception 2: "Authenticated means authorized"

A valid `acme` token sent to `/api/tenants/globex/invoices` must be refused (`403`, or `404` to hide that the resource exists). The tenant used in the database query comes from the server's record:

```sql
SELECT id, total
FROM invoices
WHERE tenant_id = :tenant_from_token_record;
```

The server must also check that the record allows this action. These checks limit what a stolen token can reach.

#### Misconception 3: "A long-lived API key is fine for internal services and agents"

An **API key** sent to prove access is also a bearer secret. Programs have identities too: a **service account** (an identity for a program), a **CI token** (used by an automated build server), or an **agent** (software, often AI-driven, acting for a user). Their keys land in logs and files just as human tokens do, and "internal" does not stop an insider or a compromised internal machine from copying one.

Prefer a token created when the task needs it, allowing only that task, and accepted only briefly.

The same applies when a user approves an app on a consent screen:

```text
"ReportBot" asks to:
  - read your invoices
  - delete your invoices
```

OAuth calls such a list of permissions the **scope**. It sets the **blast radius**, meaning how much damage one copied token can do. A reporting bot has no reason to delete.

#### Misconception 4: "Threat modeling means completing a checklist"

"Uses TLS: yes. Requires a valid token: yes." Both boxes can be ticked while a debug log records every token. Start from the invariant instead, trace each copy, and look for a path that breaks it.

#### Worked example: a nightly export job

```http
GET /api/tenants/acme/invoices/export?access_token=tk_ci_93 HTTP/1.1
Host: api.ledger.example
```

The record says: service account `ci-export`, tenant `acme`, allows read and delete, no end date.

| Step | Finding | Why this step matters |
| --- | --- | --- |
| 1. State the invariant | Only the export job can use `tk_ci_93` | Without a rule, nothing counts as a violation |
| 2. Trace the flow | Secret store → job machine → script's URL → job output → gateway → API | A copy can exist only where the token goes or is written |
| 3. Find readable copies | The script prints the URL to job output; the gateway logs the query string | Each gives a reader a route that bypasses the job |
| 4. Write the counterexample trace | A contractor who can read job output copies the URL and sends `DELETE` for an `acme` invoice | This shows the violation is reachable with a stated capability and precondition |
| 5. Size the blast radius | Read and delete all of `acme`'s invoices, indefinitely | This tells you how urgent the repair is |
| 6. Mitigate | Move the token to the header; allow read only; issue it per run and accept it for minutes; keep headers out of output and logs; retire `tk_ci_93` | Each change removes a copy point, reduces power, or shortens use. The old leaked copy must stop working |
| 7. State residual risk | An attacker controlling the job machine can still copy a fresh token and read invoices | The job must hold the token to do its work |

> [!question] Faded example: an agent acting for a user  
> Dana asks an agent to summarize her open support tickets. The agent holds her token (tenant `initech`; read and close tickets). It fetches tickets from the ticket API, then sends their text **and the same header** to an outside summarizing tool. The agent saves every outgoing request in a transcript.
>
> **Invariant (given):** only the agent and the ticket API may hold a token that can act on Dana's tickets.
>
> You complete: (1) the violating copies, (2) what a thief can do, (3) the repair and residual risk.

> [!check]- Answer & Why
>
> 1. **Copies:** the outside tool receives the token, which already breaks the invariant. The tool's own logs may copy it again. The transcript holds another copy, readable by whoever can read transcripts.
> 2. **Power:** read **and close** tickets as Dana within `initech`. The task only needed reading.
> 3. **Repair:** never send the header to the summarizer, since it needs only the text. Remove secrets from transcripts. Give the agent a brief, read-only token. **Residual:** a compromised agent can still read the tickets, and the outside tool still receives their contents.
>
> The path Dana → agent → tool is a **delegation chain**: work passed along on someone's behalf. Passing the whole token down the chain passes all of its power.

### Contrasting Cases

| Case | Does a copy of what is sent grant access? | Can page script read it? | Sent automatically by the browser? |
| --- | --- | --- | --- |
| Bearer token held in `localStorage` | Yes | Yes | No, code attaches it |
| Session ID in an `HttpOnly` cookie | Yes | No | Yes, when cookie rules match |
| API key in a service's config file | Yes | Not applicable | Not applicable |
| **Non-example:** request signed with a private key that stays on the client | Not for new requests | Not applicable | Not applicable |

A session ID also works by possession. Its cookie settings change *how it can be taken or misused*, not what a copy is worth.

In the non-example, a captured signature cannot sign a different request. The identical request might still be resent unless the server rejects repeats.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an API cannot tell a thief's bearer request from the rightful one.

> [!check]- Answer & Why  
> Access is decided by looking up the presented string, and both senders present the same string. Nothing required by the server stays exclusively with the rightful sender. Differences such as location are clues for spotting abuse, not proof of identity.

> [!question] 2. Discrimination  
> Which is token replay?
>
> - A. A hostile page makes Alice's browser send her cookie with a money transfer.
> - B. Mallory puts a token from a log into his own script.
> - C. Mallory, using his own token, changes an invoice ID and sees another company's invoice.

> [!check]- Answer & Why  
> **B.** Mallory holds a copy and sends it himself. A is CSRF: the attacker causes the victim's browser to send a credential he never reads. C is IDOR/BOLA: the credential is Mallory's own, and the object-level authorization check is missing. The three need different repairs.

> [!question] 3. Novel transfer  
> A login provider run by another company issues Priya a token (tenant `globex`; read and delete projects). Her browser sends it to a gateway. The gateway forwards the header to a project service, which forwards it to an outside PDF renderer that logs all headers. State the invariant, the worst violation, and your first repair.

> [!check]- Answer & Why  
> **Invariant:** only Priya's browser session and the services that must act for her hold a token carrying her authority.
>
> **Violation:** the renderer crosses a trust boundary and records the header. Anyone reading that log can read and delete `globex` projects from any machine that can reach the API, while the token is accepted.
>
> **First repair:** stop forwarding the header to the renderer and send it only the content to be rendered. This removes the copy instead of hoping the outside company protects it. Then stop accepting tokens already sent there, and narrow what remaining tokens allow. The gateway, project service and browser are still places a copy can be taken.

> [!question] 4. Spiral link: cookies and verified facts  
> A team replaces an `HttpOnly` session cookie with a bearer token in `localStorage`, saying "no more CSRF, and every valid request is provably the user". Assess both claims.

> [!check]- Answer & Why  
> **First claim:** largely right if the server accepts *only* the header, because the browser no longer attaches the credential automatically. The cost is that an XSS payload can now read the token and send it elsewhere for later use. With `HttpOnly`, injected script could still act through the open page but could not read the session ID.
>
> **Second claim:** false. The server verifies that a matching token was presented. Who presented it remains an assumption.

### Retention Anchors

**Primitives**

- Bearer token: the string is enough to use the authority filed under it.
- Replay: a copied token sent by someone else, possibly in entirely new requests.
- Leakage surfaces: logs, URLs, browser storage, files, shared debugging material and every receiving service.

**Causal edges**

- Token travels or is written → a copy exists there.
- Someone unintended can read it → they can exercise its authority while it is accepted.
- Narrower permissions → smaller blast radius.
- Shorter acceptance → less time to use a copy.
- Fewer recipients and writes → fewer places to steal it.

**Refuted**

- A valid token does **not** prove who sent it.
- Authentication does **not** grant every action.
- "Internal" does **not** make a long-lived key safe.
- A ticked checklist does **not** show the invariant holds.
