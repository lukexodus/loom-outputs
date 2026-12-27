## Requests, Responses and Webhooks at a Payment Provider

### Advance Organizer

In ch01.it01 you followed one marketplace order in which a buyer's payment is shared among several parties. Your database holds **records** about that money. A separate company, the **payment provider**, moves the **real money**.

This unit answers one question: **how does your system find out what happened to a charge?** (A *charge* is one attempt to collect money from a buyer.)

There are two channels:

1. **You ask, and the provider answers.**
2. **The provider contacts you later.**

Your program cannot see inside the provider. It knows only what these messages tell it.

*The provider "PayCo", its field names and all figures here are invented for this unit. Assume each message's sender has already been checked: your requests carry a secret key, and PayCo's messages carry a signature (a code that shows who sent them) which you verify.*

> [!question] Entry Prediction  
> Your program asks PayCo to charge a buyer USD 50.00. It waits 30 seconds and hears nothing. Was the buyer charged?  
> (a) No (b) Yes (c) You cannot tell yet
>
> Choose one and give a reason.

> [!check]- Answer & Why  
> **(c).** The silence has at least two explanations. Your message may never have reached PayCo, or PayCo may have charged the buyer and its answer got lost on the way back. From your side the two look identical.

### Chunked Structure & Dual Coding

#### Chunk 1: The two channels

**HTTP** is the set of message rules that web browsers and servers use. An **API** (application programming interface) is the set of web addresses a company offers so that *programs* can talk to it.

- An **HTTP API request** is a message your program sends to one of those addresses, asking for something.
- The **response** is the answer to that particular request.
- A **webhook callback** (or "webhook") is an HTTP request sent the other way. PayCo sends it to an address on *your* server when something happens.

|  | Request and response | Webhook |
| --- | --- | --- |
| Who starts it | You | The provider |
| When | When your code decides to | When the provider sends it |
| What it tells you | The state when the answer was written | An **event**: something that happened |

#### Chunk 2: What the messages carry

The data inside a message is its **payload**. A common format is **JSON**: text made of `"name": value` pairs inside braces.

Your request, sent to `https://api.payco.example/v1/charges`:

```json
{ "reference": "order_1001", "amount": 5000, "currency": "USD" }
```

PayCo's response:

```json
{ "id": "ch_77", "reference": "order_1001",
  "amount": 5000, "currency": "USD", "status": "pending" }
```

A later webhook, sent to `https://yourshop.example/webhooks/payco`:

```json
{ "event_id": "evt_2", "type": "charge.succeeded",
  "data": { "id": "ch_77", "reference": "order_1001",
            "amount": 5000, "currency": "USD", "status": "succeeded" } }
```

Read three things from these:

- **Money:** `5000` is a whole number of cents, paired with `"USD"`. Do not send `50.00` as a JSON number, because many programs read a decimal point into a binary fraction, which is only approximate for many amounts.
- **Your name for it:** `reference` is your order number. You have it before PayCo replies.
- **Their names:** `id` names the charge, and `event_id` names one piece of news.

```mermaid
sequenceDiagram
    participant S as Your server
    participant P as PayCo
    S->>P: Request A - charge order_1001, 5000 USD
    P-->>S: Response A - pending (may be lost)
    P->>S: Webhook evt_2 - succeeded (may repeat or never arrive)
    S-->>P: 200, meaning "I received it"
    S->>P: Request B - what happened to order_1001?
    P-->>S: Response B - succeeded
```

*This shows one possible order of arrival. Request B is a **status lookup**: you use the first channel again to ask what happened. PayCo lets you look up by your reference.*

#### Chunk 3: First, twice, never

| Message | Can it be the first news? | Can it arrive twice? | Can it never arrive? |
| --- | --- | --- | --- |
| Response | Yes | No, one request gets at most one response | Yes, the connection drops or you stop waiting |
| Webhook | Yes, even before the response | Yes | Yes |

**Why each webhook case happens:**

- **Before the response:** the two travel separately, so the response can be slower.
- **Twice:** you received it, but your "200" reply got lost. PayCo cannot tell that you got it, so it sends it again.
- **Never:** your server stays unreachable until PayCo stops trying, or the webhook address is set up wrongly.
- **Out of order:** "pending" is sent, delayed and resent, and lands after "succeeded".

Real providers behave this way. Stripe, for example, automatically retries undelivered events for up to three days. A summary of its documentation also reports that it doesn't guarantee order, and can deliver the same event twice. [docs.stripe.com](https://docs.stripe.com/webhooks/process-undelivered-events?locale=en-GB)[dev](https://dev.to/shannonllc/stripe-webhooks-retries-ordering-duplicates-timeouts-and-ips-46f0)

#### Chunk 4: Worked trace (the webhook wins the race)

The rule for this trace: **both channels update the same order, and the follow-up work happens only the first time the order becomes "succeeded".** Here the follow-up is recording the shares: 4500 cents to the seller and 500 to the marketplace.

| Step | What happens | What you do | Why |
| --- | --- | --- | --- |
| 1 | You send the request for `order_1001` | Record "outcome unknown" first | You need something to match news against |
| 2 | Webhook "succeeded" arrives while you still wait | Match by `reference`, mark succeeded, record shares, reply 200 | You may not know `ch_77` yet, but you do know your order number |
| 3 | The response arrives, saying "pending" | Keep "succeeded" | "Pending" is older news, even though it arrived later |
| 4 | The same webhook arrives again | Change nothing, reply 200 | The shares are already recorded, and 200 asks PayCo to stop resending |

This rule assumes your program handles one message at a time. The next unit starts on what can go wrong when two pieces of code act on the same record at once.

#### Faded trace (the response never comes)

> [!question] Complete steps 2 to 5  
> For each step, say **what you know** and **what you do**.
>
> 1. You send a charge of 7000 cents for `order_1002`. *Know:* nothing yet. *Do:* record "outcome unknown".
> 2. 30 seconds pass with no response.
> 3. Several minutes pass with no webhook.
> 4. You look up `order_1002`, and PayCo says "succeeded".
> 5. A "succeeded" webhook for `order_1002` then arrives.

> [!check]- Answer & Why  
> 2. **Know:** still unknown. **Do:** keep it as unknown, not "failed". Silence says nothing about the money. Do not blindly send the charge again, because PayCo might treat it as a second charge.  
> 3. **Know:** still unknown. **Do:** send a status lookup. A webhook may never come, so waiting alone can leave the order stuck.  
> 4. **Know:** succeeded. **Do:** mark it and record the shares once. The lookup is as good a source of news as the webhook.  
> 5. **Know:** nothing new. **Do:** reply 200 and change nothing. It repeats what you already learned by asking.

### Discriminative Contrast

| Confusable pair | The difference |
| --- | --- |
| HTTP **status code** 200 vs payment status "succeeded" | The code says the message exchange worked. The `status` field says how the charge stands. A 200 can carry "pending" or "failed". |
| **No response** vs a response saying **"failed"** | Silence means unknown. "Failed" is an actual answer from PayCo. |
| **Your response** to a webhook vs **payment success** | Your 200 only tells PayCo you received the news. You send it for "failed" news too. |
| Database **rollback** vs **undoing a charge** | A rollback removes your uncommitted record changes. It sends nothing to PayCo, so the buyer stays charged. Returning money takes a separate request, such as a refund. |

**Two beliefs to drop:**

- *"The API response is the final outcome."* It may say "pending", it may never arrive, and even a successful charge can later be refunded or disputed by the buyer.
- *"A webhook arrives exactly once and in order."* It may arrive twice, late, out of order or never.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Produce the trace  
> Without looking back, name both channels. For each, say whether it can be first, arrive twice, or never arrive.

> [!check]- Answer & Why  
> **Response to your request:** can be first, comes at most once per request, can be lost. **Webhook:** can be first, can repeat, can be missing. A status lookup is the first channel used again. You need it because neither of the first two messages is guaranteed to reach you.

> [!question] 2. Reversed news  
> You receive `evt_2` (succeeded) and then `evt_1` (pending) for the same charge. A colleague says, "The latest message wins, so mark it pending." What do you record, and why?

> [!check]- Answer & Why  
> **Succeeded.** Arrival order is not the order in which things happened. A charge that has succeeded does not go back to waiting to succeed. A later refund would be separate news, not a return to "pending".

> [!question] 3. Find the flaw  
> A program remembers each `event_id` and skips repeats. It records the seller's 4500 cents when the response says "succeeded", and again for every *new* webhook event that says "succeeded". Only one webhook arrives. Can the seller still be credited twice?

> [!check]- Answer & Why  
> **Yes.** The response and the webhook report the same success through different channels. Skipping repeated event IDs only catches a repeated webhook. The follow-up must depend on whether **this order** has already been handled as succeeded, whichever message says so.

> [!question] 4. Repair the design  
> "If PayCo doesn't answer, we roll back the order row we were about to save. No answer, no order." What goes wrong, and what should happen instead?

> [!check]- Answer & Why  
> The buyer may have been charged while you now have **no record of the order**. A webhook for it would match nothing, and you would have no note telling you to look it up. Instead, **commit** the order as "outcome unknown" before sending the request. Then update it from the response, webhook or lookup.

### Retention Anchors

- **Two channels:** you ask (request and response), or they tell you (webhook).
- **Silence ≠ failure:** no answer means **unknown**.
- **200 ≠ paid:** read the payment status in the payload.
- **Arrival order ≠ event order:** old news can land last.
- **Repeat news, single effect:** check the order, not only the message.
- **Your reference first:** save it before you send.
- **Nothing arrives? Ask:** use a status lookup.
- **Money in JSON:** whole minor units plus a currency code.
