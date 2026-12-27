## Three Outcomes, Not Two

### Advance Organizer

You have built a ledger whose entries balance and whose holds survive concurrent requests. All of that happens inside **your** database, where a transaction either commits or rolls back.

Charging a card happens somewhere else. You send an HTTP request to a payment provider, and your `ROLLBACK` cannot reach across it. You saw the damage in Crime Scene 3 (ch01.it05), where a repeated webhook and a crash left your records and the real money disagreeing.

This unit answers one question that comes before any fix: **when a charge call ends, what do you actually know?**

> [!question] Entry Prediction  
> Your server asks the provider to charge a customer USD 49.99. After 10 seconds your HTTP library gives up and raises a **timeout** error. Your code marks the order "failed" and shows "Payment failed, try again". The customer clicks again, and the second call succeeds.
>
> How many times was the customer charged?  
> (a) Once  
> (b) Twice  
> (c) Your program cannot tell from what it has seen

> [!check]- Answer & Why  
> **(c).** The true number is one or two. It is two if the first request reached the provider and was processed. It is one if the first request never caused a charge.
>
> A timeout tells you that *you stopped waiting*. It does not tell you what the provider did. The code treated "I heard nothing" as "nothing happened".

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the phone call that cuts out

You phone your bank and say, "Please send the money." The line goes dead. Did the clerk hear you? Did the clerk send it before, or after, the line dropped? You are holding a silent handset, and nothing in your hand can tell you.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![A caller holds a silent handset. The phone line is broken, and a bank clerk is only a blurred shape behind frosted glass, so it is impossible to tell whether money was sent.](Attachments/ch04_it01_v1.jpg)
*The line is dead. The clerk may or may not have acted.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

**How the analogy maps:** the caller is your server, the spoken request is your HTTP request, the clerk is the provider, and calling the bank back is asking the provider what happened.

**Where it breaks:** on a phone you often hear the line drop. In software, the connection may be perfectly fine and the answer merely late, because a timeout is a limit *you* chose. A clerk may also recognise your voice, while a provider can only find your request using identifiers such as a reference you sent.

#### Representational: one silence, three histories

Your server observes exactly the same thing in all three: a timeout. The money differs.

#### Abstract: the rule

A charge call has **three** possible outcomes from your side.

$$
\text{outcome}=\begin{cases}\text{succeeded} & \text{evidence shows the charge happened}\\ \text{failed} & \text{evidence shows it did not happen and will not}\\ \text{unknown} & \text{anything else}\end{cases}
$$

- An **unknown outcome** means what you have received does not settle whether the provider charged, or will charge. It is a fact about *your knowledge*. At any moment the card has or has not been charged, but you cannot see which.
- A **definitive failure** is an error that comes with proof that no charge happened and none can follow from this attempt.
- An **ambiguous failure** is an error without that proof. It leaves the outcome unknown.
- **Query before deciding** means that while an outcome is unknown, you ask the provider what happened before you treat the charge as succeeded or failed.

Notice that "failed" has to prove two things: *did not* and *will not*. History C shows why.

### First-Principles Mechanism & Misconceptions

#### Why the third outcome cannot be coded away

A remote call has three legs: the request travels, the provider acts, the reply travels back. Any leg can break while the others work. This is the **partial failure** you already know. Your only evidence is what comes back, so when nothing usable comes back, you have no evidence about the middle leg.

A longer timeout makes unknowns rarer, but never removes them. Wrapping the call in a database transaction does not help either: rolling back erases your rows, not the provider's charge. Public payment APIs also do not generally let your database and the provider commit together as one unit (the protocol for that is called *two-phase commit*).

#### Misconception 1: "A timeout means the charge did not happen"

> [!question] Predict  
> Your library raises a timeout. A teammate says, "We closed the connection, so the provider must have cancelled the charge." Is that safe to assume?

> [!check]- Answer & Why  
> **Refute:** No. Closing your end of a connection is not an instruction to undo work. The provider may already have charged the card (History B) or may charge it after you stop listening (History C).
>
> **Repair:** Read a timeout as "I stopped waiting". If the request may have been sent, record **unknown**.

#### Misconception 2: "Any error response means nothing happened"

An HTTP response carries a **status code**, a number summarising how the request went. Codes of 500 and above report trouble on the server side.

> [!question] Predict  
> The provider replies `500 Internal Server Error`. You did get an answer this time. Is the charge definitely not made?

> [!check]- Answer & Why  
> **Refute:** No. The provider might have charged the card and *then* crashed while preparing the reply. A `504 Gateway Timeout` is similar: a middle server (the gateway) gave up waiting for the service behind it, and that service may still finish the charge.
>
> **Repair:** Ask what the error *proves*. A documented "card declined" proves no charge was made. A generic server error proves nothing about the charge, so it is **unknown**.

#### Classifying in code

The safe design starts from "unknown" and leaves it only for a stated reason. This example uses Python's `requests` library and assumes `send()` makes exactly one attempt, with no hidden automatic retries.

```python
from requests.exceptions import ConnectTimeout, RequestException

# Fill from YOUR provider's documentation: "rejected, nothing processed".
REJECTED_UNPROCESSED = {400, 401}   # example values

def classify_charge(send):
    try:
        reply = send()
    except ConnectTimeout:
        return "failed"      # never connected, so nothing was sent
    except RequestException:
        return "unknown"     # may have been sent; no usable answer

    if reply.status_code in REJECTED_UNPROCESSED:
        return "failed"
    try:
        status = reply.json()["status"]
    except (ValueError, KeyError, TypeError):
        return "unknown"     # an unreadable reply proves nothing

    if reply.ok and status == "succeeded":
        return "succeeded"
    if reply.status_code in (200, 402) and status == "declined":
        return "failed"
    return "unknown"         # pending, 500, 502, 504, anything new
```

The status values and codes here belong to an imaginary provider. Check what yours promises. If your program crashes during `send()`, this function returns nothing at all, and that charge is unknown too.

#### Worked example: resolving order-1042

The provider in this example stores your own reference on each charge and lets you search by it. Not every provider does, so check.

| Step | What you do | Why |
| --- | --- | --- |
| 1 | Send a charge: `4999` minor units, USD, reference `order-1042` | Integer minor units, never floats; the reference lets you ask later |
| 2 | Get a **read timeout** (connected and sent, no reply in time) | The request may have arrived |
| 3 | Classify as **unknown** | No evidence either way |
| 4 | Show "We are confirming your payment". Do not resend | Resending could charge twice |
| 5 | Query: `GET /charges?reference=order-1042` | Query before deciding |
| 6 | Reply: one charge, `succeeded`, 4999 USD | This is evidence; check amount and currency match |
| 7 | Post the journal entry once, then mark the order paid | Records now follow the real money |

The entry for step 7 (debit positive, credit negative) is:

| Account | Signed amount (USD minor units) |
| --- | --- |
| Provider receivable | +4999 |
| Seller payable | −4499 |
| Platform fee revenue | −500 |
| **Sum** | **0** |

Give it the unique business reference `charge:order-1042`. If a webhook also reports this success, the database rejects a second posting of the same charge.

A balanced entry can still be false. Zero-sum checks arithmetic, not whether the card was really charged. That is why the entry waits for evidence.

#### What a query can and cannot settle

| Query result | Outcome | Reason |
| --- | --- | --- |
| Charge found, `succeeded` | succeeded | Positive evidence |
| Charge found, `declined` | failed | Positive evidence of refusal |
| Charge found, `pending` (not finished) | unknown | It may still go either way |
| No charge found | **usually still unknown** | The request may still be on its way (History C) |
| The query itself times out or errors | unknown | A failed question says nothing about the charge |

"Not found" becomes a definitive failure only if the provider guarantees that the original request can no longer take effect. Without that guarantee, ask again later or wait for other evidence:

- a **webhook** reporting the result (assume its sender is already verified; we hold that boundary fixed here);
- the provider's **settlement file**, a periodic list of money it actually moved. A missing line means little until you know the file covers the period in which your charge could have landed.

#### Faded example: your turn

A marketplace charges 12000 USD minor units for `order-2077`. Fill in each outcome before opening the answer.

> [!question] Complete the timeline
>
> 1. The call returns `504 Gateway Timeout`. Outcome: ____
> 2. Two seconds later, a query by reference finds no charge. Outcome: ____
> 3. Forty seconds later, a webhook reports `order-2077` succeeded for 12000 USD. Outcome: ____
> 4. The platform fee is 1200. Write the three signed posting lines.

> [!check]- Answer & Why
>
> 1. **Unknown.** The gateway gave up, which says nothing certain about the service behind it.
> 2. **Unknown.** The provider may not have finished, or even started, the charge.
> 3. **Succeeded.** You now have positive evidence with a matching reference, amount and currency.
> 4. Provider receivable +12000, seller payable −10800, platform fee revenue −1200. The sum is 0.
>
> Had you decided "failed" at step 2, the customer's card would have been charged for an order you had written off.

### Contrasting Cases

| How the call ended | Outcome | The deciding evidence |
| --- | --- | --- |
| Reply says `succeeded` | succeeded | The provider states it happened |
| Reply says card declined | **failed** (definitive) | The provider states it was refused |
| **Connect timeout**: no connection was ever made | **failed** (definitive) | The request never left |
| **Read timeout**: sent, no reply in time | **unknown** (ambiguous) | The request may have been acted on |
| Connection reset after sending | unknown (ambiguous) | Same reason |
| `200 OK` with status `pending` | unknown | No error, but no final answer |
| Reply arrives after 8 seconds, within your 10-second limit, saying `succeeded` | succeeded | Non-example of unknown: slow is not the same as unknown |

Two pairs deserve a second look:

- **Both are "timeouts".** A connect timeout and a read timeout differ in whether your request could have reached the provider. If your tool cannot tell you which occurred, choose unknown.
- **`200 OK` is not automatically success.** It can mean "I received your request" while the money is still undecided.

The same reasoning covers entitlements. If you ask an outside service to issue a software licence and the reply is lost, you do not know whether a licence now exists.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a read timeout cannot tell you whether a charge happened. Name two different histories that look identical to you.

> [!check]- Answer & Why  
> Your only evidence is what returns to you, and nothing returned. The request may have been lost before the provider saw it (no charge), or the provider may have charged and the reply was lost (charge made). A third history also works: the provider is slow and charges after you gave up. Because one observation fits histories with different results, it cannot choose between them.

> [!question] 2. Discrimination  
> Classify each as succeeded, failed or unknown.  
> A. The connection is refused before anything is sent.  
> B. `502 Bad Gateway` (a middle server got a bad reply from the service behind it).  
> C. `200 OK`, but the reply body is cut off and unreadable.  
> D. A first attempt timed out. A teammate sent a second, separate attempt, and it returned "card declined".

> [!check]- Answer & Why  
> A. **Failed.** Nothing was sent, so nothing can be charged from this attempt.  
> B. **Unknown.** The service behind the middle server may have charged.  
> C. **Unknown.** The status code alone does not say what happened to the charge. Query.  
> D. The second attempt **failed**, but the first is still **unknown**. A decline describes the attempt it answers. Marking the whole order failed could bury a successful first charge.

> [!question] 3. Novel transfer  
> A user withdraws 20000 USD minor units from their wallet. You place a hold, then ask a provider to send the money to their bank. The call hits a read timeout. Your hold normally expires after 15 minutes. What should happen to the hold, and what evidence would let you act?

> [!check]- Answer & Why  
> The outcome is **unknown**, so **neither capture nor release** the hold. Releasing it, including by automatic expiry, lets the user spend money that may already be on its way to their bank. That is a double-spend. Your expiry write must therefore exclude holds whose payout result is unknown.
>
> Query the payout by your reference, or use a webhook or settlement file. Proof of success: capture the hold and post the entry once. Definitive failure: release the hold. "Not found" without a guarantee, or `pending`: keep holding.

> [!question] 4. Spiral link (ch01.it02 and ch01.it05)  
> A provider can tell you a result through the response to your request or through a later webhook. In a Crime Scene 3 setting, the response is lost and then the success webhook arrives twice. What is the outcome, and how many journal entries should exist?

> [!check]- Answer & Why  
> The call alone left it **unknown**. The first webhook supplies evidence, so it becomes **succeeded**. The duplicate delivery repeats the same evidence and describes no new money, so there must be **one** journal entry. A unique business reference such as `charge:order-1042` makes the database refuse the second. Without any webhook, you would query; otherwise the charge could stay orphaned: money taken, nothing in your ledger.

### Retention Anchors

**Primitives**

- **Unknown outcome:** your evidence does not settle whether the charge happened or will happen.
- **Definitive failure:** proof that it did not and will not. **Ambiguous failure:** an error without that proof.
- **Query before deciding:** get evidence before capturing, releasing, posting or giving up.

**Causal edges**

- Request may have been sent, and no usable reply → unknown.
- Unknown treated as failed → possible orphaned charge, double charge or double-spend.
- Unknown treated as succeeded → ledger may show money that never arrived.
- Query returns positive evidence → decide, then post once.
- Query returns nothing, or fails → usually still unknown.

**Refuted misconceptions**

- ~~A timeout means no charge.~~ It means you stopped waiting.
- ~~Any error means nothing happened.~~ Only errors that prove non-processing do.

**Next:** you now know why blindly resending is dangerous. The next unit, ch04.it02, shows how to make a repeated outbound call safe.
