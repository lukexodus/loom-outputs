## State-Machine Notation for Protocols

### Advance Organizer

**Where you are:** This is the last stretch of pre-training before you start analyzing the security of whole systems. Later you will apply this notation to third-party logins, credentials used by programs, and databases shared by many customers.

**What you bring:**

- From *Small Decision Functions*: a function can check its inputs one at a time and `return` as soon as a check fails.
- From *Cookies and Server-Side Sessions*: the server keeps a record, and the browser holds an ID that points to it.

**The problem:** A **protocol** is an agreed exchange of messages, plus the rules for what each side does with them. Messages don't always arrive once, on time, and in the expected order. People double-click, reopen old emails, and press Back. You need a way to write down what the server does in *all* of those cases.

**Our running case:** password reset. The reset link carries a **token**, a long random string that stands for permission to do one thing (here, set a new password for one account).

> [!question] Entry Prediction  
> A server handles the last step of a reset like this:
>
> 
>
```python
def confirm_reset(token, new_password):
    row = find_reset_by_hash(sha256(token))
    if row is None:
        return 400          # error: bad request
    set_password(row.user_id, new_password)
    return 204              # success, no body
```
>
> Maya resets her password at 10:05 on a library computer. At 14:00, a stranger finds the link in the browser history, opens it, and submits a new password. **What status code comes back, and whose password now works?** Commit to an answer before opening the next box.

> [!check]- Answer & Why  
> The server returns **204**, and the **stranger's** password now works.
>
> **Why:** The function asks only "does this token match a row?" The row still exists and still matches. Nothing records that the link was already used, and nothing checks how old it is. A test of "can Maya reset her password?" passes, so the flaw is easy to miss.

---

### Concrete-to-Abstract Model

#### Concrete: the successful exchange

```http
1)  POST /password-reset
    {"email": "maya@example.com"}
    → 202 Accepted
    {"message": "If that account exists, a link is on its way."}

2)  GET /reset?token=Qm9x...            (Maya clicks the emailed link)
    → 200 OK                            (page with a "new password" form)

3)  POST /password-reset/confirm
    {"token": "Qm9x...", "new_password": "..."}
    → 204 No Content
```

Request 1 gets the same reply whether or not the account exists, so the reply doesn't reveal who has an account.

This is the story everyone tells. It says nothing about what happens if request 3 is sent twice, or sent next week.

#### State: what the server remembers

For each reset request, the server stores a row:

| id | user_id | token_hash | expires_at | status |
| --- | --- | --- | --- | --- |
| 1 | 42 | `9f2c…` | 10:15 | `pending` |

The server stores a **hash** of the token, so someone who reads the table doesn't get a working link.

A **state** is what the server remembers about one thing that decides how it will answer the next message about it. Our reset request has three states:

- **Pending:** the link was issued and hasn't been used or replaced.
- **Used:** the password was changed with it.
- **Superseded:** a newer request replaced it.

#### Event-triggered transition: how state changes

An **event** is something that happens to the record, such as a request arriving. A **transition** is a move from one state to another, triggered by an event. We write it like this:

$$
\text{State} \xrightarrow{\ \text{event [guard] / effect}\ } \text{Next state}
$$

The *effect* is what the server does while moving. Nothing moves without an event.

#### Guard condition: when an arrow may be taken

A **guard** is a true-or-false check, written in `[brackets]`, made at the moment the event arrives. The arrow is taken only if the guard is true.

Our design gives a link 15 minutes, so the guard for confirming includes `[now is before expires_at]`. The row for an old link may still say `pending`, because no request has arrived to change it and we run no timer. The guard is what makes it useless. So "expired" here means *pending, but the time guard now fails*.

#### Rejected transition: the arrivals you refuse

A **rejected transition** happens when an event arrives and either:

1. no arrow for that event leaves the current state, or
2. the arrow exists but its guard is false.

The server returns an error, and **the state does not change**. (If you *want* a failure to change something, such as counting bad attempts, draw that as its own arrow.)

#### The structural picture

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Pending : request reset [account exists] / email link
    Pending --> Pending : open link [in time] / show form
    Pending --> Used : confirm [in time and password ok] / change password, end sessions
    Pending --> Superseded : newer request for same user
    Used --> Used : open or confirm / REJECT
    Superseded --> Superseded : open or confirm / REJECT
```

`[*]` means "before the record exists."

Two design choices deserve a reason:

- **Opening the link does not use it up.** Some email scanners and link previewers fetch links automatically. If a `GET` consumed the token, Maya could find her link dead before she clicked it.
- **Success ends all of Maya's sessions.** The server deletes her session records. An old browser still sends its cookie automatically, but the lookup now finds nothing.

#### Abstract: fill in every combination

The diagram shows the main arrows. A table forces you to answer **every event in every situation**.

| Event | Pending, in time | Pending, past expiry | Used | Superseded |
| --- | --- | --- | --- | --- |
| Open link | show form | reject | reject | reject |
| Confirm, good password | **→ Used** | reject | reject | reject |
| Confirm, weak password | reject | reject | reject | reject |
| Newer request, same user | **→ Superseded** | **→ Superseded** | no change | no change |

A token that matches no row is always rejected.

**The rule underneath:** a record changes only when an arrow for this event leaves its *current* state and that arrow's guard is true. To predict any arrival, ask in order:

1. What state is the record in **now**?
2. Is there an arrow for this event from that state?
3. Is its guard true?

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a messy morning

Maya's link lifetime is 15 minutes. "A", "B", and "C" are three different links.

| Time | Event | State before | Result | Why |
| --- | --- | --- | --- | --- |
| 10:00 | Request reset | none | A is Pending until 10:15 | The account exists, so a row is created. |
| 10:02 | Request again | A Pending | A Superseded; B Pending until 10:17 | Our design lets only the newest link work. |
| 10:03 | Open A | A Superseded | Rejected | **Out of order:** the older email was opened after a newer one was issued. |
| 10:04 | Scanner opens B | B Pending | Form returned; still Pending | The time guard passes, and opening changes nothing. |
| 10:06 | Confirm B, weak password | B Pending | 422 (content not acceptable); still Pending | The password guard fails. Maya can try again. |
| 10:07 | Confirm B, good password | B Pending | 204; B Used; sessions ended | All guards pass. |
| 10:07 | Same request resent | B Used | Rejected | **Twice:** no confirm arrow leaves Used. |
| 10:40 | Request again | B Used | C Pending until 10:55 | A new request creates a new row. |
| 11:00 | Confirm C | C Pending | Rejected | **Late:** 11:00 is not before 10:55. |

#### From diagram to code

Each rejection becomes an early return.

```python
def confirm_reset(token, new_password, now):
    row = find_reset_by_hash(sha256(token))
    if row is None:
        return 400                      # no such request
    if row.status != "pending":
        return 400                      # used or superseded
    if now >= row.expires_at:
        return 400                      # late
    if not password_ok(new_password):
        return 422                      # link stays usable
    if mark_used(row.id, now) != 1:
        return 400                      # someone else got there first
    set_password(row.user_id, new_password)
    end_all_sessions(row.user_id)
    return 204
```

The three 400 cases give the same answer, so the reply doesn't tell a stranger *why* a link failed.

#### Why `mark_used` matters: twice at the same instant

Suppose two confirm requests arrive milliseconds apart. Both can read `pending` before either one writes `used`, and then both pass the checks. The diagram assumes each arrow happens as **one indivisible step**, so your code must make that true.

SQL's `UPDATE` changes the rows that match its `WHERE` and reports how many it changed:

```sql
UPDATE reset_requests
SET status = 'used'
WHERE id = ? AND status = 'pending' AND expires_at > ?;
```

The database lets only one request change the row from `pending`. The other changes 0 rows and is rejected. The guard and the state change now happen together.

#### Faded practice: add a "This wasn't me" button

The reset email gets a button that cancels the request, adding a state called **Cancelled**.

> [!question] Fill the blanks
>
> 1. `Pending --cancel [ ______ ] / ______--> Cancelled`
> 2. Complete the query: `UPDATE reset_requests SET status = 'cancelled' WHERE token_hash = ? AND ______`
> 3. Should clicking the emailed link cancel immediately with a `GET`?
> 4. Maya's password was already changed with this link, and *then* "cancel" arrives. What happens?
> 5. Does `confirm_reset` need a new line to block cancelled links?

> [!check]- Answer & Why
>
> 1. `[status is pending] / mark the row cancelled`. Only a request that is still open can be cancelled. Adding a time guard is also defensible, but cancelling an expired link changes nothing useful.
> 2. `status = 'pending'`. Putting the guard in the `WHERE` makes check and change one step, so a cancel and a confirm cannot both succeed.
> 3. **No.** An automatic scanner could cancel every reset. The link should open a page whose button sends a `POST`.
> 4. **Rejected.** No cancel arrow leaves Used, and cancelling cannot undo a password change. The page should not claim "cancelled." It should tell Maya the password was already changed and how to get help.
> 5. **No.** `row.status != "pending"` already rejects it. Checking for the one state that is *allowed* means new states are refused by default. Checking `== "used"` would have let cancelled links through.

#### Misconception repair: "The successful path describes the protocol"

**This is false.** The server in your Entry Prediction and the finished server above both handle the successful exchange. They differ completely here:

| Arrival | First server | Finished server |
| --- | --- | --- |
| Normal reset | succeeds | succeeds |
| Same link again | **succeeds** | rejected |
| Link used a day late | **succeeds** | rejected |
| Superseded link | **succeeds**, if its row remains | rejected |

Since two very different servers share one successful path, that path cannot tell you which one you built. The rejections are part of the design.

**A related trap: "Sign the link, and the server needs no memory."** Suppose the link holds a user ID, an expiry time, and a MAC. The server can check that it made the link, that nobody altered it, and that it is still in time.

On the second use, though, the bytes are identical and every check passes again. To reject it, the server must consult **something it stores that changed after the first use**, such as a used-token list or a per-user counter included in the MAC. You will later meet a signed token format called JWT, and the same limit applies: a valid signature does not say whether a token has been used or cancelled.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Our reset link has a public-key signature and expires in 15 minutes, so it can't be reused." Explain what is wrong.

> [!check]- Answer & Why  
> The signature shows that the holder of the signing key produced the content and that it wasn't altered. Expiry limits *how long* it is accepted. Neither limits *how many times*.
>
> Within the 15 minutes, a second use presents the same valid signature and a still-future expiry. Rejecting it needs stored state that the first use changes and that the server checks on each confirm.

> [!question] 2. Transfer: releasing software  
> A build script sends `POST /releases` to propose a release. A person sends `POST /releases/7/approve`. The script then sends `POST /releases/7/run`.
>
> Rules: an approval lasts 30 minutes, each release runs at most once, and a newer proposal for the same app replaces any older one that hasn't started.
>
> **Write the states and arrows. Then predict:**
>
> - (a) run arrives before approve
> - (b) approve arrives twice
> - (c) run arrives 40 minutes after approval
> - (d) two run requests arrive at once
> - (e) approve arrives for a replaced release

> [!check]- Answer & Why  
> **States:** Requested, Approved, Running, Replaced.
>
> 
>
```text
[*]       --propose--> Requested
Requested --approve / save approved_at--> Approved
Requested --newer proposal--> Replaced
Approved  --newer proposal--> Replaced
Approved  --run [now before approved_at + 30 min] / start release--> Running
```
>
> A 409 status (the request conflicts with the current state) suits the rejections.
>
> - **(a) Rejected**, stays Requested. No run arrow leaves Requested.
> - **(b) The first succeeds and the second is rejected.** No approve arrow leaves Approved. If the second one rewrote `approved_at`, repeated approvals could stretch the 30-minute window.
> - **(c) Rejected** by the time guard. The stored state may still say Approved. Our default is to require a new proposal.
> - **(d) Exactly one runs**, provided the change is one step: `UPDATE ... SET status='running' WHERE id=? AND status='approved' AND approved_at > ?`, with the last value set to now minus 30 minutes. The request that changes 1 row starts the release.
> - **(e) Rejected.** No approve arrow leaves Replaced.
>
> **Why this transfers:** the subject changed from passwords to releases, but each prediction still comes from the same three questions: current state, matching arrow, true guard.

---

### Retention Anchors

**Core primitives**

- **State:** what is remembered that decides the next answer.
- **Event-triggered transition:** an arrival moves the record along an arrow.
- **Guard:** a check that must be true at the moment of arrival.
- **Rejected transition:** no matching arrow or a false guard; return an error and leave the state alone.

**Cause and effect**

- **Late** arrivals are stopped by a time guard.
- **Repeated** arrivals are stopped because the first one moved the state.
- **Out-of-order** arrivals are stopped because no arrow leaves the current state for them.
- **Simultaneous** arrivals are stopped only if checking and changing the state happen as one step.

**Limits to remember**

- A successful path shows what *can* work, not what is refused.
- Expiry limits time, not number of uses.
- A signature or MAC shows origin and integrity, not whether something was already used.
- Time passing changes no stored row by itself unless something runs to change it.
