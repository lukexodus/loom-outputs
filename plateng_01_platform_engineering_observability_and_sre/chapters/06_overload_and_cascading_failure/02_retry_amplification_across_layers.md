## Retry Amplification Across Layers

### Advance Organizer

**Goal.** By the end you can do two things:

1. Count how many calls reach a dependency when several services each retry.
2. Write code that decides whether a failed call **may** be sent again.

**What you already have.**

- **Deadline propagation (ch06.it01):** each request carries the time it has left, so services further down can stop working once the caller has given up.
- **The retry storm (ch01.it02):** client retries add load to a struggling service, which causes more failures and so more retries. This is a self-feeding failure loop.

This unit puts a number on that loop and adds rules for each individual retry.

**When to use this procedure.** Use it whenever code is about to send a failed call again, and whenever you review a chain of services in which more than one can retry.

**Three words used precisely here.**

| Word | Meaning |
| --- | --- |
| **Layer** | One step in a call chain that can send a call again (an app, a service, a library) |
| **Attempt** | Any sending of a call, including the first |
| **Retry** | Any attempt after the first. "3 attempts" means 1 original plus 2 retries |

---

> [!question] Entry Prediction  
> A user clicks once. The request travels **Gateway → Orders → Inventory → Database**. (The gateway is the front service that receives user requests.)
>
> Gateway, Orders and Inventory each make up to **3 attempts**. The database fails every call.
>
> 1. How many calls reach the database: 3, 9 or 27?
> 2. A "charge the customer's card" call times out. Is it safe to send it again?

> [!check]- Answer & Why
>
> 1. **27.** Each attempt by an upper layer makes the layer below start its full set of attempts again. The counts multiply: $3 \times 3 \times 3 = 27$. The answer 9 comes from adding $3 + 3 + 3$.
> 2. **You cannot tell from the timeout.** It only says that no answer arrived in time. The charge may already have happened, so sending it again could charge twice.

---

### Conceptual Why + Worked Example

#### Part A: Attempts multiply per layer

A retry at an upper layer does not repeat one database call. It repeats **everything below that layer**, including all the retries down there. Inventory keeps no memory that it already tried three times for this user. Each new call from Orders looks like fresh work.

```mermaid
flowchart LR
    U["1 user click"] --> G["Gateway<br/>up to 3 attempts"]
    G --> O1["Orders run 1"]
    G --> O2["Orders run 2"]
    G --> O3["Orders run 3"]
    O1 --> I1["Inventory run 1"]
    O1 --> I2["Inventory run 2"]
    O1 --> I3["Inventory run 3"]
    I1 --> D1["DB call 1"]
    I1 --> D2["DB call 2"]
    I1 --> D3["DB call 3"]
    I2 -.-> N2["3 DB calls"]
    I3 -.-> N3["3 DB calls"]
    O2 -.-> M2["3 Inventory runs<br/>9 DB calls"]
    O3 -.-> M3["3 Inventory runs<br/>9 DB calls"]
```

You can reproduce this with a short program. Run it and it prints `27`.

```python
db_calls = 0

def call_database():
    global db_calls          # update the counter defined above
    db_calls += 1
    return False             # the database is failing

def with_retries(call, attempts):
    for _ in range(attempts):
        if call():
            return True      # success: stop trying
    return False             # every attempt failed

def inventory():
    return with_retries(call_database, 3)

def orders():
    return with_retries(inventory, 3)

def gateway():
    return with_retries(orders, 3)

gateway()
print(db_calls)              # 27
```

In general, with $a_i$ attempts at layer $i$, the most calls one request can send to the bottom is:

$$
N = a_1 \times a_2 \times \cdots \times a_k
$$

#### Why "only a few extra calls" is wrong

| Question | Intuitive guess | Actual worst case |
| --- | --- | --- |
| Database calls per click | $3+3+3 = 9$ | $3 \times 3 \times 3 = 27$ |
| Extra calls per click | $2+2+2 = 6$ | $27 - 1 = 26$ |
| At 100 clicks per second | 900 calls/s | 2,700 calls/s |

Suppose this database can serve 400 calls per second. A healthy system sends it 100 per second. A failing one can receive 2,700 per second, almost seven times its service rate. The largest multiplication arrives exactly when the database is least able to handle it.

Adding a fourth retrying layer, such as the user's app, gives $3^4 = 81$.

#### Choosing one owner for the retry

To keep the product small, give each failure **one layer that owns its retry**. A good default is the layer directly above the thing that failed:

- Inventory makes 3 attempts against the database.
- When those are used up, Inventory returns an error meaning "retries exhausted, do not retry".
- Orders and the gateway pass that error upward without trying again.

The database now receives at most 3 calls per click, or 300 per second, which is within its 400.

---

#### Part B: Retryable versus final errors

A **retryable** error is one where the same request might succeed if sent again, because the cause may be temporary. A **final** error is one where the same request should be expected to fail the same way.

The numbers below are HTTP status codes, the three-digit result that a web server returns.

| What the caller sees | Class | Reason |
| --- | --- | --- |
| Connection refused | Retryable | Nothing accepted the connection. A restarted or different instance might |
| Timeout | Retryable | The slowness may pass, but **the outcome is unknown** |
| 502, 503, 504 (bad gateway, unavailable, gateway timeout) | Retryable | Usually a temporary inability to serve |
| 429 (too many requests) | Retryable, **not immediately** | The server is asking you to slow down |
| 400 (bad request) | Final | The request itself is wrong |
| 401, 403 (not authenticated, not allowed) | Final | The same request gets the same refusal |
| 404 (not found) | Final | Asking again does not create the item |
| 500 (internal error) | Final by default here | It is often a bug that will repeat. Change this only if the dependency documents it as temporary |

This table is a starting policy. The dependency's own documentation takes priority. This unit decides **whether** a retry is allowed. **When** to send it is the next unit's subject.

#### Part C: Idempotency

A retryable error answers "could a repeat succeed?" It does not answer "could a repeat do harm?"

An operation is **idempotent** if doing it several times leaves the system in the same state as doing it once.

| Idempotent | Not idempotent |
| --- | --- |
| Read the stock level | Create a new charge |
| Set order 42's status to "shipped" | Add 10 to a balance |
| Delete cart item 7 | Send an email |

The second delete may answer "not found". It is still idempotent, because the **state** is the same. In HTTP, GET, HEAD, OPTIONS, TRACE, PUT and DELETE are defined as idempotent methods. POST and PATCH carry no such promise.

Here is why "any failed request is safe to send again" is false:

```mermaid
sequenceDiagram
    participant O as Orders
    participant P as Payments
    participant D as Payments database
    O->>P: Attempt 1, charge order 42
    P->>D: Insert charge row
    D-->>P: Saved
    P--xO: Reply is too late
    Note over O: Timeout, outcome unknown
    O->>P: Attempt 2, charge order 42
    P->>D: Insert charge row
    D-->>P: Saved
    P-->>O: Success
    Note over D: Two charges for one order
```

The caller saw one failure and one success. The customer paid twice.

#### Making an unsafe operation safe

The caller creates an **idempotency key**: a unique ID for one intended action. It sends the **same key on every attempt** of that action, and a new key for a new action.

The server records the key together with the effect. The sketch below uses a **transaction** (a group of database writes that all happen or none do) and a **unique column** (the database refuses a second row with the same value). The `db` functions are illustrative, not a real library.

```python
def charge(key, order_id, cents):
    with db.transaction():
        # "claim" fails if this key was already claimed (unique column)
        if not db.claim(key):
            return db.saved_result(key)   # repeat: do not charge again
        charge_id = db.insert_charge(order_id, cents)
        db.save_result(key, charge_id)
        return charge_id
```

The unique column matters because attempt 2 can arrive while attempt 1 is **still running**. Code that first looks for the key and writes it later lets both attempts find nothing, and both charge.

#### Part D: The complete retry decision

```mermaid
flowchart TD
    F["Call failed"] --> A{"Could a repeat succeed?"}
    A -- No --> S["Give up"]
    A -- Yes --> B{"Is a repeat harmless?"}
    B -- No --> S
    B -- Yes --> C{"Attempt left at this layer?"}
    C -- No --> S
    C -- Yes --> E{"Enough time before deadline?"}
    E -- No --> S
    E -- Yes --> R["Retry allowed"]
```

```python
RETRYABLE = {"connect_refused", "timeout", 429, 502, 503, 504}
# 429 is allowed, but never immediately

def may_retry(error, idempotent, server_honors_key,
              attempt, max_attempts, remaining_ms, needed_ms):
    # Gate 1: a final error will not improve
    if error not in RETRYABLE:
        return False
    # Gate 2: a repeat must not duplicate an effect
    if not (idempotent or server_honors_key):
        return False
    # Gate 3: this layer's limit (set to 1 if it does not own the retry)
    if attempt >= max_attempts:
        return False
    # Gate 4: do not start work the caller will not wait for
    if remaining_ms < needed_ms:
        return False
    return True
```

Here `attempt` is the number of the attempt that just failed, and `needed_ms` is the time one more attempt realistically takes.

Trace it with `max_attempts = 3` and `needed_ms = 200`:

| Case | Attempt, time left | Result | Deciding gate |
| --- | --- | --- | --- |
| Read stock, timeout | 1, 900 ms | `True` | All pass |
| Charge without key, timeout | 1, 900 ms | `False` | 2 |
| Charge with honored key, timeout | 1, 900 ms | `True` | All pass |
| Read stock, 404 | 1, 900 ms | `False` | 1 |
| Read stock, 503 | 3, 900 ms | `False` | 3 |
| Read stock, 503 | 1, 50 ms | `False` | 4 |

---

### Faded Example

A seat-booking system has the chain **Mobile app → Gateway → Booking service → Database**.

| Layer that retries | Attempts |
| --- | --- |
| Mobile app (calls Gateway) | 2 |
| Gateway (calls Booking) | 3 |
| Booking service (calls Database) | 4 |

Users make 50 booking actions per second. The database can serve 300 calls per second.

> [!question] Faded Step 1: Count the multiplication  
> The database fails every call. For **one** booking action, fill in:
>
> - Calls received by the Gateway: `____`
> - Calls received by the Booking service: `____`
> - Calls received by the Database: `____`
> - Worst-case database calls per second: `____`
>
> Then give retries to the Booking service only, with 3 attempts. What is the new rate?

> [!check]- Answer & Why
>
> - Gateway: **2**. The app sends it 2 attempts.
> - Booking service: $2 \times 3 =$ **6**. Each gateway run makes 3 attempts.
> - Database: $2 \times 3 \times 4 =$ **24**. Each booking run makes 4 attempts.
> - Rate: $50 \times 24 =$ **1,200 calls/s**, which is 4 times the database's service rate.
>
> With one owner: $50 \times 3 =$ **150 calls/s**, within 300. This holds only if the app and gateway are set to 1 attempt for this failure.

> [!question] Faded Step 2: Complete the decision  
> "Reserve seat" creates a **new** reservation each time it runs. The Booking service can see these errors from the database side: `"timeout"`, `503`, `400`, `409` (here: seat already taken). This layer allows 3 attempts, and one attempt needs 200 ms. Fill in the four blanks.
>
> 
>
```python
def may_retry_reserve(error, attempt, remaining_ms, server_honors_key):
    if error not in {____}:
        return False
    if not ____:
        return False
    if attempt >= ____:
        return False
    if remaining_ms < ____:
        return False
    return True
```
>
> Also decide: should each attempt carry a new key or the same key?

> [!check]- Answer & Why
>
> 
>
```python
def may_retry_reserve(error, attempt, remaining_ms, server_honors_key):
    if error not in {"timeout", 503}:
        return False
    if not server_honors_key:
        return False
    if attempt >= 3:
        return False
    if remaining_ms < 200:
        return False
    return True
```
>
> - `400` and `409` are **final**. A malformed request stays malformed, and a taken seat stays taken for this request.
> - Creating a reservation is not idempotent by itself, so only an honored key makes a repeat safe.
> - Use the **same key** on every attempt of one reservation. A new key tells the server this is a new reservation, which defeats the protection.

---

### Boundary Conditions & Failure Modes

#### When the count is different from what you expect

- **27 is a ceiling, not an average.** A healthy database gets 1 call per click. You reach 27 when every attempt fails and each layer treats the failure as retryable.
- **Hidden layers count.** Client libraries, database drivers, load balancers and proxies may retry by default. Check their settings and include each one in the product.
- **Deadlines limit slow failures much more than fast ones.** Say the total deadline is 1,000 ms, each database attempt times out at 300 ms, and every layer checks `needed_ms = 300`. Attempts start at 0, 300 and 600 ms. At 900 ms only 100 ms remain, so only 3 calls happen. If the database instead refuses connections in 1 ms, all 27 fit easily.
- **An outer timeout can restart the product.** If Orders gives up while Inventory is still retrying, Orders never receives "do not retry". Timeouts must leave the inner layer time to finish and report.

#### When "safe to repeat" is not really safe

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| A GET that also sends an email | The method name promises something the code does not do | Judge the actual effects |
| Key saved separately from the effect | A crash between the two writes leaves a repeat unprotected | Write both in one transaction |
| Old keys are deleted | A very late retry looks new | Keep keys longer than any caller can retry |
| One request performs several steps | A retry redoes the steps that already succeeded | Every step must be safe to repeat |
| Effect happens in an outside system | Your transaction cannot undo or include it | Pass the key to that system, if it supports one |

A refused connection means your request was never delivered to that server, so repeating even a non-idempotent call can be safe. The code above is deliberately stricter. Loosen it only if you can prove that nothing ran, including behind any proxy in between.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: Chat messages  
> The chain is **Phone app → Gateway → Message service → Database**.
>
> - The app makes up to 3 attempts and the gateway up to 2.
> - The Message service makes up to 3 attempts.
> - The database driver inside the Message service silently makes up to 2 attempts for each of those.
>
> The database serves 100 calls per second, and users send 20 messages per second.
>
> 1. What is the worst-case number of database calls per message, and per second?
> 2. The service inserts a message and gets a timeout. The insert has no key. May it retry?
> 3. Name a change that would make that retry safe.
> 4. Change the settings so one message causes at most 3 database calls.

> [!check]- Answer & Why
>
> 1. $3 \times 2 \times 3 \times 2 =$ **36 calls per message**, or $20 \times 36 =$ **720 per second**. That is 7.2 times the service rate. The driver is a real layer even though nobody wrote a retry loop for it.
> 2. **No.** A timeout is retryable, but the insert may already have succeeded. A repeat could show the message twice.
> 3. The app creates one message ID when the user presses send and reuses it on every attempt. The database enforces uniqueness on that ID and treats a repeat as already saved.
> 4. One valid answer: driver 1, Message service 3, gateway 1, app 1 for this failure. The service returns "retries exhausted" so the layers above do not retry. Giving the driver the 3 attempts instead also works, if the driver can apply the safety and deadline rules.

> [!question] Transfer: A queue that delivers again  
> Orders puts "send receipt for order 42" on a queue. A consumer takes it and must **confirm** to the queue when done. Without a confirmation in 30 seconds, the queue delivers the message again, up to 5 deliveries in total. On each delivery, the consumer makes up to 3 attempts to call an email provider.
>
> 1. What is the most provider calls for one receipt?
> 2. The provider accepts the email, then the consumer crashes before confirming. What happens?
> 3. What key would you use? What if the provider does not support keys?

> [!check]- Answer & Why
>
> 1. $5 \times 3 =$ **15**. Redelivery is a retry layer, even though it is a queue and not a caller waiting for a reply.
> 2. The queue delivers again and the customer can receive a **second email**. The queue knows only that no confirmation arrived, much as a caller knows only that it timed out.
> 3. Derive the key from the intended action, such as `receipt-order-42`. It must stay the same across deliveries, so a delivery number is a bad key.
>
> Without provider support, your own database cannot close the gap between sending and recording:
>
> - **Record after sending:** a crash in the gap can cause a duplicate.
> - **Record before sending:** a crash in the gap can lose the email.
>
> Choose which harm is more acceptable and write that choice down. For a receipt, an occasional duplicate is usually the milder one.

---

### Retention Anchors

**Decision triggers**

- You see a retry setting: ask which other layers also retry, then **multiply**.
- You see a timeout on a write: treat the outcome as **unknown**.
- You see a new queue, library or proxy: check whether it retries or redelivers.

**Invariants**

- Worst-case calls equal the product of attempts at every layer.
- Retry only if **all four** hold: retryable error, harmless repeat, attempt left, time left.
- One intended action has one idempotency key across all its attempts.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Three attempts per layer adds a few calls" | Three layers can turn 1 call into 27 |
| "It failed, so send it again" | It may be final, or it may already have happened |
| "A timeout means nothing happened" | It means no answer arrived in time |
| "An idempotency key alone protects us" | The server must record it atomically (all or nothing) with the effect |

**Next:** you can now decide *whether* a retry is allowed. The next unit decides *when* to send it and how to limit retries across many requests at once.
