## From Scattered Flags to Explicit States

### Advance Organizer

You can already record money in an append-only journal, hold a balance safely, retry a provider call with one key, and store webhooks in a durable inbox. One gap remains: **nothing yet says which changes to a payment make sense.** Any handler can write any status at any moment.

This unit fills that gap for one card payment:

`record the money → control concurrent changes → survive retries → **define the payment's life cycle**`

Two refreshers:

- **Correct by adding, never by editing:** a wrong or undone money record is fixed by a new reversing entry, and the original stays.
- **Three outcomes, not two:** a provider call ends in success, failure or *unknown*, and a timeout means unknown.

Three parties appear throughout. The **platform** is your business, collecting money for a seller. The **provider** is the payment company your server calls. The **issuer** is the bank that gave the customer her card.

> [!question] Entry Prediction  
> A payment row has three true/false columns: `paid`, `refunded` and `failed`.
>
> 1. How many on/off combinations can the row hold?
> 2. How many of them make sense?
> 3. Can the row tell "the issuer approved, but we have not taken the money" apart from "nothing has happened yet"?
>
> Write your answers down before reading on.

> [!check]- Answer & Why
>
> 1. **Eight**, because each column doubles the count: $2 \times 2 \times 2 = 8$.
> 2. **Four:** nothing set, `paid` only, `failed` only, and `paid` with `refunded`. The other four are `refunded` alone, `paid` with `failed`, `refunded` with `failed`, and all three.
> 3. **No.** Both are `false, false, false`.
>
> The columns allow situations that cannot happen and cannot express some that do.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: how Maya gets charged twice

Maya buys an item for $40.00, stored as `4000` minor units with currency `USD`.

| Step | What happens | `paid` | `refunded` | `failed` |
| --- | --- | --- | --- | --- |
| 1 | Order created | F | F | F |
| 2 | Issuer approves the card (no column records this) | F | F | F |
| 3 | Request to take the money times out, and the code writes "failed" | F | F | **T** |
| 4 | A retry job sees `failed` and starts a **new charge** with a new key | F | F | T |
| 5 | Webhooks report that both charges succeeded | **T** | F | T |
| 6 | Support sees the mess and refunds one charge | T | **T** | T |

The platform took `8000`, returned `4000` and still holds `4000`. Yet a report that counts `paid AND NOT refunded` says this order brought in nothing.

Step 3 treated *unknown* as *failure*. Step 4 trusted that flag, so "one key per business intent" was defeated: the job believed the first attempt was dead. No step asked, "Given where this payment already is, does this change make sense?"

#### Representational: switches versus a selector

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Left: toggle switches for paid, refunded and failed are all on together. Right: a one-way selector dial with stops for authorized, captured and refunded, pointing at captured only.](Attachments/ch05_it01_v1.jpg)
*Three switches can all be on. One pointer can rest in only one place.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

On the left, `paid`, `refunded` and `failed` move independently. On the right, the pointer rests at `authorized`, `captured` or `refunded`, never two at once.

The picture has two limits. The dial shows only the success path, while real payments also branch. And a metal notch enforces itself, but a software "notch" exists only if your code checks it.

#### Four ideas that name the parts

**State and event.** A **state** is the one named situation the payment is in now. An **event** is something that happened and may move it, such as the provider reporting that a capture succeeded. A timeout tells you nothing about what the issuer did, so by itself it moves nothing.

**Authorize versus capture.** A card payment usually has two money steps. You have seen this shape in *Balance Holds: Reserve, Capture, Release*.

|  | Authorize | Capture |
| --- | --- | --- |
| Plain meaning | Issuer agrees and reserves `4000` on Maya's card | Platform asks to take the reserved amount |
| Has money been taken? | No, it is only reserved | Yes, though the cash reaches the platform later, at settlement |
| Journal entry here | None | Yes |
| How you undo it | **Void:** cancel the reservation | **Refund:** send money back |

With debit positive and credit negative, the capture entry is:

| Account | Amount (USD minor units) |
| --- | --- |
| Provider receivable | $+4000$ |
| Seller payable | $-3600$ |
| Platform fee revenue | $-400$ |
| **Sum** | $0$ |

One difference from your own balance hold matters. The issuer holds these funds, so your state is your record of what the provider has *reported*, and it can lag behind reality.

**Legal transition.** A **transition** is a move from one state to another caused by an event. It is **legal** only if it is on your approved list. Anything not listed is refused.

**Terminal state.** A state with no legal move out of it.

*Scope of this teaching model:* one capture for the full amount and at most one full refund that also returns the platform fee. Real providers have more states.

```mermaid
stateDiagram-v2
    [*] --> created
    created --> authorized: auth_approved
    created --> declined: auth_declined
    authorized --> captured: capture_confirmed
    authorized --> voided: void_confirmed
    authorized --> expired: hold_expired
    captured --> refunded: refund_confirmed
    declined --> [*]
    voided --> [*]
    expired --> [*]
    refunded --> [*]
```

That is seven states and six legal moves. `declined`, `voided`, `expired` and `refunded` are terminal. **`captured` is a success but is not terminal**, because a refund can still follow. `hold_expired` exists because an issuer reserves funds only for a limited time.

#### Abstract: the rule

$$
\text{new state} = \text{move}(\text{current state},\ \text{event}), \quad \text{only if that move is on the approved list}
$$

1. A payment is in **exactly one** state.
2. It changes state **only** along a listed move.
3. A terminal state has **no** move out.

---

### First-Principles Mechanism & Misconceptions

#### Why one field beats many flags

Flags multiply. To express our seven states, you might add one "has happened" flag each for authorized, declined, captured, voided, expired and refunded.

- Six flags allow $2^6 = 64$ combinations.
- Only 7 are real situations.
- That leaves $64 - 7 = 57$ combinations that every report and job must either handle or silently get wrong.

One `status` column restricted to seven values can store exactly seven situations.

Overwriting `status` does erase the previous value. It is safe only as a summary of *where the payment is*. The history of *what money moved* stays in the append-only journal, and an audit trail should likewise keep an appended record of each move.

#### Misconception 1: "A few boolean columns are simpler and just as safe"

> [!question] Predict  
> A teammate keeps the flags and adds these rules to the table:
>
> 
>
```sql
CHECK (NOT (paid AND failed)),
CHECK (paid OR NOT refunded),
CHECK (NOT (refunded AND failed))
```
>
> A captured payment has `paid = true`. Can a buggy update change it to `paid = false, failed = true`?

> [!check]- Answer & Why  
> **Yes.** The new row is one of the four sensible combinations, so every check passes. A payment that took Maya's money now claims it failed.
>
> A plain `CHECK` constraint examines the **new row**, not where the row came from. It can reject a nonsense *combination* but not a nonsense *move*.

**Refute:** the checks remove the four impossible rows, but `authorized` still looks like `created`, and any row can still jump backwards.

**Repair:** use one status field, *and* check each move against the old state. Note that `CHECK (status IN (...))` alone has the same weakness, since it would accept `declined` written over `captured`.

#### Misconception 2: "The state diagram is documentation; code need not enforce it"

The diagram is on the team wiki. The webhook handler says:

```python
if event == "auth_approved":
    state = "authorized"
if event == "capture_confirmed":
    state = "captured"
```

> [!question] Predict  
> The server learned of approval from the provider's direct response and set `authorized`. It then captured, and `capture_confirmed` arrived. Now a delayed `auth_approved` webhook arrives, with an event ID your inbox has never seen. What is the state afterwards?

> [!check]- Answer & Why  
> **`authorized`.** The payment moved backwards, although the diagram has no such arrow. The code never read the diagram.
>
> Deduplication does not help, because this is not a repeat of a stored event. A capture job may now try to take the money again, and your records say it has not been taken.

**Refute:** a diagram cannot stop a write. Only something that runs can do that.

**Repair:** send every state change through one function, just as every journal entry goes through one posting function.

#### Worked example: making the diagram executable

```python
def next_state(state, event):
    if state == "created" and event == "auth_approved":
        return "authorized"
    if state == "created" and event == "auth_declined":
        return "declined"
    if state == "authorized" and event == "capture_confirmed":
        return "captured"
    if state == "authorized" and event == "void_confirmed":
        return "voided"
    if state == "authorized" and event == "hold_expired":
        return "expired"
    if state == "captured" and event == "refund_confirmed":
        return "refunded"
    raise ValueError(f"illegal move: {event} while {state}")
```

Each `if` is one arrow in the diagram. The last line stops with an error for everything else, so a move you forgot to consider is **refused by default**.

Now replay the delayed webhook:

| Current | Event | Result | Why |
| --- | --- | --- | --- |
| `created` | `auth_approved` | `authorized` | This arrow exists |
| `authorized` | `capture_confirmed` | `captured` | This arrow exists |
| `captured` | `auth_approved` (late) | refused, stays `captured` | No such arrow leaves `captured` |

#### Faded example

> [!question] Complete the last two rows
>
| Current | Event | Result |
| --- | --- | --- |
| `created` | `auth_approved` | `authorized` |
| `authorized` | `void_confirmed` | `voided` |
| `voided` | `capture_confirmed` | ? |
| ? | `auth_declined` | ? |

> [!check]- Answer & Why  
> Row 3 is **refused**, because `voided` is terminal. Row 4 starts at `voided`, since a refused event changes nothing, and is also **refused**. `auth_declined` is legal only from `created`.

#### Boundary conditions

- **Refused does not mean discarded.** If `capture_confirmed` arrives while your row still says `created`, the capture may well be real. Keep the event in the inbox, unapplied, and find out the provider's current state.
- **A timeout leaves the state alone.** After a capture timeout the row says `authorized`. That means "no capture confirmation recorded", not "the money was certainly not taken". This small model cannot yet show that a request is waiting for an answer.
- **The function decides but does not protect the stored row.** Two workers can both read `authorized`, then one writes `captured` and the other `voided`. That is the check-then-act gap again, and the next unit closes it for status changes.

---

### Contrasting Cases

|  | Card payment | Balance hold | Non-example: free-write `status` column |
| --- | --- | --- | --- |
| States | Seven | `held`, `captured`, `released`, `expired` | Has names such as `paid` and `failed` |
| Legal moves | Six | `held` to any one of the other three | Never stated |
| Terminal states | Four | `captured`, `released`, `expired` | None, since anything can be overwritten |
| What refuses a bad move | `next_state` | Single-winner status change | Nothing |

Compare the two meanings of `captured`. A captured **hold** is finished. A captured **card payment** can still move to `refunded`. Terminality comes from the listed moves, not from how final a name sounds.

The third column is the trap: **one status field is necessary but not sufficient.**

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> From memory, explain the difference between authorize and capture. Then explain why restricting `status` to valid names does not make a payment safe.

> [!check]- Answer & Why  
> Authorize reserves funds at the issuer and moves no money. Capture takes the reserved amount and, in this model, produces the journal entry.
>
> A restriction on names checks only the new value. `declined` is a valid name, but writing it over `captured` is an illegal move. Safety needs the old state **and** the event.

> [!question] 2. Discrimination  
> Judge each case as legal or refused, and give the resulting state.
>
> 1. `captured` + `void_confirmed`
> 2. `captured` + `refund_confirmed`
> 3. `expired` + `capture_confirmed`
> 4. `authorized`, and the capture request times out

> [!check]- Answer & Why
>
> 1. **Refused**, stays `captured`. A void cancels a reservation, and the money has already been taken, so the route back is a refund.
> 2. **Legal**, moves to `refunded`.
> 3. **Refused**, stays `expired`, which is terminal. The report still needs investigating, because refusing it does not prove no money moved.
> 4. **No move**, stays `authorized`. A timeout is an unknown outcome, not a report of what happened.

> [!question] 3. Novel transfer  
> A course platform sells access. An order waits for payment. The provider's webhook confirms or declines it. An unpaid order lapses after 30 minutes. A paid order can be fully refunded, which ends access.
>
> Write the states, legal moves and terminal states. Name one nonsense row that the flags `paid`, `access_granted` and `refunded` would allow.

> [!check]- Answer & Why  
> **States:** `awaiting_payment`, `active`, `declined`, `lapsed`, `refunded`.
>
> **Moves:**
>
> - `awaiting_payment` + `payment_confirmed` → `active`
> - `awaiting_payment` + `payment_declined` → `declined`
> - `awaiting_payment` + `order_lapsed` → `lapsed`
> - `active` + `refund_confirmed` → `refunded`
>
> **Terminal:** `declined`, `lapsed`, `refunded`.
>
> **Nonsense row:** `refunded = true` with `access_granted = true`, or `access_granted = true` with `paid = false`.
>
> A `payment_confirmed` arriving after `lapsed` is refused by this list, yet the customer may have been charged. It must stay visible for someone to resolve. Your names may differ; check that each state is one real situation and each move has a named event.

> [!question] 4. Spiral link  
> A captured payment was a mistake. A teammate proposes setting its status back to `created` and deleting the journal entry. What do you do instead?

> [!check]- Answer & Why  
> Request a refund. When it is confirmed, move `captured` → `refunded` and post a **reversing entry**: provider receivable $-4000$, seller payable $+3600$, fee revenue $+400$.
>
> No arrow leads back to `created`, and deleting the entry would erase the fact that money moved. Correct by adding, never by editing.

---

### Retention Anchors

**Primitives**

- **State:** the one situation the payment is in now.
- **Event:** something that happened and may move it.
- **Legal transition:** a move on the approved list.
- **Terminal state:** no legal move out.
- **Authorize:** reserve the funds. **Capture:** take them.

**Causal edges**

- Independent flags → combinations double with each flag → contradictory rows become storable.
- One status field → one situation at a time, but moves still need checking.
- Current state + event → checked against the list → move or refuse.
- Timeout → unknown → no state change on its own.
- Capture → journal entry. Undo by refund and a reversing entry.

**Refuted**

- "A few booleans are simpler and just as safe." They allow impossible rows, hide real states and do not restrict moves.
- "The diagram is just documentation." A move is prevented only when running code or a database rule refuses it.
