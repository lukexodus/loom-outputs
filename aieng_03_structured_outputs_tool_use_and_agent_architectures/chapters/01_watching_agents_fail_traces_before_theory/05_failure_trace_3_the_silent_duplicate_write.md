## Failure Trace 3: The Silent Duplicate Write

### Advance Organizer

This is the third failure you take apart in this chapter. In the retry loop of Failure Trace 2, the agent repeated itself again and again, and you could see it happening. Here the agent retries **once**, reports success, and does real damage.

Two refreshers:

- A **side effect** is a change that persists outside the program, such as a new row in a database.
- The **first divergence** is the earliest step where a run departs from the correct one. A **symptom** is what you notice later.

This unit adds three ideas:

| Term | Plain meaning |
| --- | --- |
| **Lost reply after a successful write** | The change was saved, but the message saying so never reached the caller. |
| **Retried write** | A request that changes data is sent again. |
| **Silent failure** | The result is wrong, yet no error is raised for the wrong part. |

> [!question] Entry Prediction  
> An agent is told to charge order A17 $40, once. It sends the request, waits, and gets a timeout. It sends the request again and gets status 201 ("created"). It reports "Done." The script exits normally.
>
> How much was the customer charged?  
> (a) $40  
> (b) $80  
> (c) What the agent saw cannot tell you
>
> Commit to one answer and a one-sentence reason.

> [!check]- Answer & Why  
> **(c).** The timeout only says that no reply arrived. If the first request never reached the payment service, the total is $40. If it was saved and only the reply was lost, the total is $80. The agent sees the same thing in both cases.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the missing receipt

A sender ships a parcel. The courier delivers it, but the signed receipt blows away on the trip back. The sender sees no receipt, concludes that delivery failed, and ships an identical parcel. The first one is already on the recipient's table.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![A delivered parcel sits on a recipient's table while its signed receipt blows away. The sender, seeing an empty receipt tray, hands an identical second parcel to a courier.](Attachments/ch01_it05_v1.png)
*The delivery happened. Only the proof of it went missing.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

The mapping is: parcel = write, receipt = reply, sender = agent and its harness, recipient's table = database.

The analogy breaks in one place. A person who receives two identical parcels will probably say something. A database with no rule against it accepts the second row without complaint.

#### Worked example: replaying the charge

The key habit is to write down **the database contents after every step**, next to what the agent knows. The `charges` table starts empty.

| Step | What happens | What the agent knows | Rows in `charges` |
| --- | --- | --- | --- |
| 1 | Model writes a tool call; harness sends request 1 | Request sent | none |
| 2 | Payment service inserts a row | Request sent | #1 (A17, 40) |
| 3 | The reply is lost on the way back | Request sent | #1 |
| 4 | Timer expires; harness appends `error: request timed out` | "It timed out" | #1 |
| 5 | Model writes the same call; harness sends request 2 | Request sent again | #1 |
| 6 | Service inserts another row | Request sent again | #1, **#2** (A17, 40) |
| 7 | Reply arrives: 201, id 2 | "Charge 2 succeeded" | #1, #2 |
| 8 | Model answers: "Done. Charged 40." | "Task complete" | #1, #2 |

Why the important steps happen:

- **Step 2 comes before step 3.** The service must do the work before it can report that the work is done. Anything that breaks the report leaves the work in place.
- **Step 4 misleads.** The word "error" invites the reading "the charge failed." All that is known is that no reply came.
- **Step 5 looks sensible.** Trying again after an error is often right. Here nobody checked whether the first try had worked.
- **Step 8 is sincere and wrong.** The model's only input is the message list, and row #1 appears nowhere in it.

The intended total was $40. The table holds $2 \times 40 = 80$.

#### Representational: two directions, one blind spot

```mermaid
sequenceDiagram
    participant A as Agent and harness
    participant S as Payment service
    participant D as Database
    A->>S: request 1, charge A17 for 40
    S->>D: insert row 1
    S--xA: reply lost
    Note over A: waits, then times out
    A->>S: request 2, same charge
    S->>D: insert row 2
    S-->>A: 201 created, id 2
```

#### Run the replay

This script fakes the service with a list. It saves the row first and then "loses" the first reply.

```python
charges = []   # stands in for the database table

def create_charge(order_id, amount):
    new_id = len(charges) + 1
    charges.append({"id": new_id, "order": order_id, "amount": amount})
    if new_id == 1:
        raise TimeoutError          # row is saved, reply is lost
    return {"status": 201, "id": new_id}

def run_tool(call):
    try:
        return create_charge(call["order"], call["amount"])
    except TimeoutError:
        return {"error": "request timed out"}

call = {"order": "A17", "amount": 40}   # the model's tool call, already parsed
for step in [1, 2]:                     # the model sends the same call twice
    print(step, run_tool(call))
    print("   table:", charges)
```

Output:

```text
1 {'error': 'request timed out'}
   table: [{'id': 1, 'order': 'A17', 'amount': 40}]
2 {'status': 201, 'id': 2}
   table: [{'id': 1, 'order': 'A17', 'amount': 40}, {'id': 2, 'order': 'A17', 'amount': 40}]
```

#### Abstract: the rule

A caller can get the same timeout from very different events:

| Where request 1 went wrong | Row saved? | Caller sees |
| --- | --- | --- |
| Never reached the service | No | timeout |
| Reached it, failed before the write | No | timeout |
| Write succeeded, reply lost | **Yes** | timeout |
| Service is slow and still working | **Not yet, maybe later** | timeout |

> **A timeout reports a missing reply. It does not report a missing effect.**

So after a timeout on a write, the correct status is **unknown**, which is different from **failed**.

If the service reports success only after saving, and nothing deletes rows, then:

$$
\text{rows created} \ge \text{success replies received}
$$

The gap between the two sides is made of writes the caller never heard about.

#### Faded replay: your turn

> [!question] Fill in the last column  
> An agent must add one store credit of 15 to the `credits` table, which starts empty. Each success adds one row.
>
| Step | What really happens | Agent sees | Total rows |
| --- | --- | --- | --- |
| 1 | Request 1 is saved; reply lost | timeout | ___ |
| 2 | Request 2 never arrives | timeout | ___ |
| 3 | Request 3 is saved; reply arrives | 201 | ___ |
>
> What total credit did the customer receive?

> [!check]- Answer & Why  
> Rows: **1, 1, 2**. The customer received 30 instead of 15.
>
> Steps 1 and 2 look identical to the agent but have different effects. Count the requests that reached the write. Do not count the success replies: there was only one.

### First-Principles Mechanism & Misconceptions

#### The causal chain

1. A request and its reply are two separate trips.
2. The write happens **between** them.
3. The caller learns about the write only from the second trip.
4. If that trip fails, the database has changed and the caller's picture has not.
5. A retry based on that picture applies the change again.

An error status tells you more than silence does, but it is not always proof that nothing changed. A service can save a row, then hit a problem and reply 500 (a general server-side error).

#### Where did it first go wrong?

| Point in the run | Role in the diagnosis |
| --- | --- |
| Reply lost (step 3) | First departure from the normal path. Networks do this, so your design must expect it. |
| Resend without checking (step 5) | **First wrong decision.** This is what you can fix. |
| Customer reports a double charge | Later symptom |

#### Misconception: "No exception means the run was correct"

> [!question] Predict  
> Your test for the replay script is: "it finished without crashing, and the last status was 201." Does the test pass? Should it?

> [!check]- Answer & Why  
> It **passes**, and it **should not**. The table holds two charges.

**Refute.** An exception is raised only when some line of code detects a problem. In this script, no line compares the table with the task. The one timeout that did occur was caught and turned into an ordinary observation. The duplicate insert was, from the database's point of view, a perfectly valid insert.

**Repair.** Judge a run by the state it leaves behind. Here the question is: "Is there exactly one charge for order A17, for 40?"

You can also look before every send. Replace `run_tool` with this:

```python
def run_tool(call):
    for row in charges:                  # look before sending
        if row["order"] == call["order"]:
            return {"status": "already saved", "id": row["id"]}
    try:
        return create_charge(call["order"], call["amount"])
    except TimeoutError:
        return {"error": "no reply; the charge may or may not exist"}
```

The replay now ends with one row. The new error text also avoids claiming that the charge failed, although wording alone cannot force a model to behave.

This repair has limits. It assumes one charge per order. A real harness would have to ask the service with a read request. And if request 1 is still being processed, the read finds nothing, so both requests can still be saved. Looking first narrows the gap without closing it.

### Contrasting Cases

#### Case A: the model retries (your worked example)

The trace shows two tool calls: a timeout, then a success. The clue is visible if you know to look.

#### Case B: the tool code retries

```python
def run_tool(call):
    try:
        return create_charge(call["order"], call["amount"])
    except TimeoutError:
        return create_charge(call["order"], call["amount"])  # model never sees this
```

With one tool call, the table gets **two rows**, while the model's trace shows one call and one clean success. To catch this, record every request your code sends, not only every tool call the model writes.

#### Case C: an update instead of an insert

Stock is 50. The agent sends "add 10 units," the reply is lost, and it sends the request again. Stock ends at 70 instead of 60. No extra row appears, but the value is wrong.

#### Non-examples

| Situation | Why it is not a duplicate write |
| --- | --- |
| A timed-out **read** of an order is retried | Reading changes no data. |
| Request 1 never arrived, and the retry is saved | One row results. The retry was right. |
| "**Set** status to shipped" is sent twice | The end value is the same, if nothing else changed it in between. |

Compare the second row with Case A. The agent's message list can be identical in both, while the databases differ. That is why the trace alone cannot settle it.

#### Connect back to Failure Trace 2

|  | Infinite retry loop | Silent duplicate write |
| --- | --- | --- |
| What goes wrong | Repeats keep failing | A repeat succeeds when it should not happen |
| Retries needed to cause harm | Many | One |
| What you notice | A run that does not end | A normal-looking finish |
| What is damaged | Time and tokens spent | Data outside the program |

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a timeout cannot tell you whether a write happened.

> [!check]- Answer & Why  
> The write occurs after the request arrives and before the reply returns. A timeout says only that no reply reached the caller. The break could have happened before the write or after it, and the request could even still be in progress.

> [!question] 2. Discrimination  
> Each request below times out and is sent again. Which ones can leave the data wrong?  
> (a) Read the account balance  
> (b) Insert a refund row  
> (c) Set the delivery address to a given value  
> (d) Add 1 to loyalty points

> [!check]- Answer & Why  
> **(b) and (d).** Each saved attempt adds something more. (a) changes nothing. (c) leaves the same value after one or two saves, provided no one else changed the address between them.

> [!question] 3. Novel transfer: write the check  
> A clinic agent books appointments. Each row in `bookings` is a dictionary with `patient_id` and `slot`. Write `run_is_correct(bookings, patient_id, slot)` from a blank file. It returns `True` only if the intended booking exists exactly once. Then say what it returns for zero, one, and two matching rows.

> [!check]- Answer & Why
>
> 
>
```python
def run_is_correct(bookings, patient_id, slot):
    count = 0
    for row in bookings:
        if row["patient_id"] == patient_id and row["slot"] == slot:
            count = count + 1
    return count == 1
```
>
> It returns `False`, `True`, `False`. It checks the stored effect, so it works whether the model retried, the tool code retried, or neither. It does not detect unwanted bookings in *other* slots, which would need a separate check.

> [!question] 4. Spiral link  
> To fix the retry loop, you add a stop condition that allows at most two sends. Does this also prevent the duplicate charge? Why?

> [!check]- Answer & Why  
> **No.** The duplicate needs only two sends: one saved with its reply lost, and one more that is saved. A stop condition limits **how many times** you repeat. It does not tell you **whether repeating is safe**.

### Retention Anchors

**Primitives**

- Lost reply after a successful write: the effect exists, but the caller has no evidence of it.
- Retried write: a change request is sent again.
- Silent failure: a wrong result with no error raised for it.

**Causal edges**

- Write saved → reply lost → timeout → caller assumes failure → resend → effect applied twice.
- Timeout on a write → outcome **unknown** → find out what is stored before acting.
- Retry hidden in tool code → clean model trace → record the requests and check the stored data.

**Refuted misconception**

- "No exception means the run was correct." A run is correct when the state it leaves behind matches the task.
