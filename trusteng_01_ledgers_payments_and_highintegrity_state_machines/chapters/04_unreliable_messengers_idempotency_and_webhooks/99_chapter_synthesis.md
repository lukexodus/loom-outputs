## Chapter 4 Synthesis: Unreliable Messengers: Idempotency and Webhooks

The chapter in one line: **messages can be lost, repeated, forged, delayed or reordered, but one business fact must move money at most once, and an unresolved one must stay visible.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Client request with idempotency key"] --> R{"Key already claimed?"}
    R -->|"Yes, same fingerprint"| S["Replay saved answer"]
    R -->|"Yes, different fingerprint"| T["Reject: move nothing"]
    R -->|"No"| B["One transaction: claim key, save pending intent and outbound key, save answer"]
    B --> C["After commit, call provider with saved key"]
    C --> D{"Definitive answer?"}
    D -->|"Yes"| K["Shared apply function"]
    D -->|"No: outcome unknown"| E["Stay pending"]
    E -.->|"Resend only while key is remembered"| C
    E --> F["Sweeper picks up aging pending rows"]
    F --> G["Query provider"]
    G -->|"Definitive"| K
    G -->|"No definitive answer"| H{"Retries left?"}
    H -->|"Yes: backoff with jitter"| F
    H -->|"No"| I["Escalate: still pending and visible"]
    C -.->|"Provider may notify"| W["Webhook: verify signature on raw bytes, then freshness"]
    W --> X["Commit to inbox, unique on provider and event_id"]
    X --> Y["Reply 2xx"]
    X -->|"Check current state if order is in doubt"| K
    K --> L{"Status update changed 1 row?"}
    L -->|"Yes"| M["Post one balanced journal entry in the same transaction"]
    L -->|"No"| N["Already handled: move no money"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or conclude A when | Use or conclude B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Definitive failure **B:** Unknown outcome | You have proof the charge did not and will not happen | Your evidence does not settle it (timeout, `no_reply`, `not_found`) | You release money that was actually taken |
| **A:** Resend with same key **B:** Query | The provider still remembers the key | The key may be forgotten, or you only need the current state | A late resend becomes a second charge |
| **A:** Idempotency key **B:** Request fingerprint | Identifying one *intent* | Checking that a reused key carries the same *content* | Two real purchases merge, or changed content gets an old answer |
| **A:** Event ID **B:** Business reference | Catching redelivery of one *message* | Ensuring one journal entry per *fact* | Two different events post the same money twice |
| **A:** Fingerprint (no key) **B:** HMAC (secret key) | Comparing content | Proving the sender holds the shared secret | Anyone can compute a matching hash and forge a message |
| **A:** Timestamp window **B:** Inbox uniqueness | Limiting how long a captured message can be replayed | Stopping the same event being stored twice | Duplicates inside the window get through |
| **A:** Stored **B:** Applied | The event is durably in the inbox, so you may reply `2xx` | The effect and processed mark have committed | An event sits in the inbox and is never acted on |
| **A:** Webhook **B:** Sweeper | The provider tells you something | Your own records show something still unanswered | A lost message leaves an intent `pending` forever |
| **A:** Backoff **B:** Jitter | Spacing one client's attempts further apart | Spreading many clients' attempts apart from each other | Clients retry together in waves |

### Interleaved Practice Set

> [!question] 1. The late worker  
> On Monday at 10:00 your worker sends a charge and times out. The provider remembers idempotency keys for 24 hours. The worker next runs on Wednesday. A query by your reference returns `not_found`. One teammate says "resend with the same key." Another says "mark it `failed`." What do you do?

> [!check]- Answer & Why  
> Do neither.
>
> - **No resend:** the key may have been forgotten, so the provider could treat it as a new charge.
> - **No `failed`:** `not_found` is not proof that the charge did not and will not happen.
>
> Keep it `pending`, schedule another query with backoff and jitter, and escalate if retries run out. No money moves without evidence.

> [!question] 2. Audit this handler  
> The provider signs the timestamp and the body. Find at least four defects.
>
> 
>
```python
def handle(request):
    event = json.loads(request.body)
    body = json.dumps(event).encode()
    t = request.headers["Timestamp"]
    if not hmac_ok(secret, t, body, request.headers["Signature"]):
        return 400
    if event["id"] in seen:
        return 200
    seen.add(event["id"])
    memory_queue.put(event)
    return 200
```

> [!check]- Answer & Why
>
> 1. **It parses before verifying.**
> 2. **It verifies re-serialized bytes.** Spacing or field order can differ from what was signed. Use the raw body.
> 3. **It never checks freshness.** After the signature passes, check `t` against the allowed window.
> 4. **`seen` lives in memory.** A restart loses it, and a second server does not share it.
> 5. **It replies `2xx` before durable storage.** A crash loses the queued event.
>
> The order should be: raw bytes → signature → freshness → parse → insert into an inbox unique on `(provider, event_id)` → commit → `2xx`. A duplicate also gets `2xx`, because the first copy is already committed. Apply the event with its processed mark in one transaction.

> [!question] 3. The ten-minute outage  
> Your policy has `base = 2 s`, `cap = 60 s`, full jitter, and six retries (`n = 0` to `5`). The provider is down for 10 minutes, starting just before the first retry is scheduled. Ignore request time.  
> (a) What is the longest possible total wait? (b) What is the average total wait? (c) What is the payment's status after the sixth retry fails?

> [!check]- Answer & Why  
> The values of $d_n$ are 2, 4, 8, 16, 32 and 60 seconds. The last one is capped from 64.
>
> (a) $2+4+8+16+32+60 = 122$ seconds.  
> (b) Full jitter averages half of each limit, so **61 seconds**.  
> (c) Still **`pending`** (unresolved), and now in the escalation queue.
>
> All six retries finish well inside the 600-second outage. Running out of retries tells you about your policy, not about the charge.

> [!question] 4. Three messengers, one capture  
> At nearly the same moment, the sweeper learns that a capture succeeded and a webhook reports it. Later, a second event with a *different* event ID reports the same capture. Which protection stops a double posting?

> [!check]- Answer & Why  
> All paths call **one apply function**. In one transaction, it changes the status only if it is still `pending`, and posts only if that update changed 1 row. A **unique business reference** on the journal entry backs this up.
>
> Inbox uniqueness is not enough: the sweeper does not go through the inbox, and the second event has a new ID.
>
> Note that a *status* condition like this allows one winner. A *balance* condition such as `balance >= amount` only prevents overspending, and could pass twice.

### Novel Transfer Challenge

> [!question] The prepaid electricity token  
> Your app sells electricity tokens from a customer's wallet. An issued token cannot be taken back. The utility remembers your idempotency keys for **6 hours**, sends signed webhooks, and offers lookup by your reference.
>
> 1. A customer buys 500 credits. Their phone times out, and the app sends the request again with the same key.
> 2. Your call to the utility times out.
> 3. Your systems then go down for 7 hours.
> 4. On recovery, a `token.issued` webhook is delivered twice, followed by a delayed `token.processing`.
>
> Describe what happens to the money and the records at each step.

> [!check]- Answer & Why  
> **Step 1.** In one transaction, claim `(client_id, key)`, save the `pending` intent and the utility key, post a hold, and save the answer. Commit before calling the utility. The repeat request with matching content gets the saved answer and creates no second hold.
>
| Hold entry | Amount |
| --- | --- |
| Customer wallet | −500 |
| Held funds | +500 |
>
> **Step 2.** The outcome is unknown. The intent stays `pending` and the money stays held. Refunding now could give the customer both the money and a usable token.
>
> **Step 3.** The utility key may now be forgotten, so **do not resend**. The sweeper queries by your reference. If there is no definitive answer, it backs off and eventually escalates.
>
> **Step 4.** Verify each delivery and store it before replying `2xx`. The duplicate `token.issued` hits the inbox's unique key. The first copy goes to the apply function:
>
| Success entry | Amount |
| --- | --- |
| Held funds | −500 |
| Payable to utility | +500 |
>
> If the sweeper got there first, the status update changes 0 rows and nothing more is posted. The late `token.processing` must not move the intent back to `pending`: arrival order is not event order.
>
> **If the utility had instead proved that no token was or will be issued,** you would post held funds −500 and customer wallet +500, once, through the same apply function.
