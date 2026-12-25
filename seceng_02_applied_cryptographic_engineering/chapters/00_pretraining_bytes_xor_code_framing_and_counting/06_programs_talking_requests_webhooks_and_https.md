## Programs Talking: Requests, Webhooks, and HTTPS

### Advance Organizer

In earlier units you turned text into **bytes** (values 0–255), saw that encodings such as UTF-8 hide nothing, and marked where each field starts and ends. Now those bytes travel between two programs.

| You already know | Where it appears here |
| --- | --- |
| Text becomes bytes (UTF-8) | A message travels as bytes |
| Length-prefixed fields | The message states how long its body is |
| Conditional checks, fail closed | The receiving program decides whether to act |

One question drives this unit: **when a message arrives and your code is about to act on it, what do you actually know about it?**

> [!question] Entry Prediction  
> Another company's program tells your shop's program "order A17 is paid." It sends this to a long, hard-to-guess web address on your site that starts with `https://`. What do you know for certain about who sent it? Commit to an answer before reading on.

> [!check]- Answer & Why  
> Very little. Someone who could reach that address sent it. The long address does not name a sender, and `https://` on your site does not, by itself, check who is calling. The rest of this unit shows why.

---

### Chunked Structure & Dual Coding

#### Start with the broken code

A shop ships goods when a payment company (here the made-up "PayCo") says an order is paid.

```python
def handle(method, path, headers, raw_body):
    if path != "/hooks/payments/9f3a1c7e5b2d":   # "only PayCo knows this"
        return 404                               # 404 = nothing here
    event = parse_json(raw_body)                 # turn bytes into named values
    if event["type"] == "payment.succeeded":
        ship_order(event["order_id"])            # real goods leave the building
    return 200                                   # 200 = received OK
```

**JSON** is a common text format that pairs names with values. **Parsing** means turning that text into values your program can use.

The code runs and passes a normal test. To see what is wrong, you need four ideas.

#### Chunk 1: Client, server, domain name

Take the address `https://shop.example/hooks/payments/9f3a1c7e5b2d`.

| Term | Meaning | Here |
| --- | --- | --- |
| **Client** | The program that *starts* the conversation by sending a **request** | PayCo's program |
| **Server** | The program that *waits* for requests and sends back a **response** | Your shop's program |
| **Domain name** | A readable name that the client looks up to find the server's numeric network address | `shop.example` |
| **Path** | Which item or function on that server is wanted | `/hooks/payments/9f3a1c7e5b2d` |

Client and server are **roles**, not kinds of machine. Your shop's program is a server when PayCo calls it, and a client when it calls PayCo.

#### Chunk 2: Headers and raw body

This is what arrives, written out as text:

```text
POST /hooks/payments/9f3a1c7e5b2d HTTP/1.1
Host: shop.example
User-Agent: PayCo-Hooks
Content-Length: 58

{"type":"payment.succeeded","order_id":"A17","amount":500}
```

| Part | What it is | Framing link |
| --- | --- | --- |
| First line | The verb (`POST` means "here is data for you"), the path, and the protocol version | Ends with bytes `0d 0a` |
| **Headers** | `Name: value` lines that describe the message | Each ends with `0d 0a` |
| Blank line | "Headers are finished" | A separator (delimiter) |
| **Raw body** | The content, as the exact bytes received | `Content-Length` gives its length in bytes |

`Content-Length: 58` is your length-prefixed field again. It tells the receiver where the body stops. (HTTP has another way to do this for streamed data, which you don't need yet.)

Two cautions:

- **Whoever builds the request writes the headers.** `User-Agent: PayCo-Hooks` is a claim that anyone can type.
- **Raw is not the same as parsed.** `{"a":1,"b":2}` and `{"b": 2, "a": 1}` parse to the same values but are different bytes. Later chapters run checks on exact bytes, so keep the raw body.

#### Chunk 3: Webhook callback

Normally your program asks another service a question. A **webhook** reverses this: the other service calls *you* when something happens.

| Step | Who acts | What happens |
| --- | --- | --- |
| 1. Register | You | Give PayCo your address |
| 2. Event | A customer | Pays through PayCo |
| 3. **Callback** | PayCo, now the client | Sends a request to your address |
| 4. Reply | You, the server | Answer `200` to say it arrived |

Many senders **send the same event again** if they get no timely success reply. So duplicates can happen even when nobody is misbehaving.

#### Chunk 4: HTTPS as an encrypted pipe (black box)

For now, treat HTTPS as a sealed pipe between two ends. **Encrypted** means scrambled so that only those two ends can read the contents. How it works comes later.

| The pipe does | The pipe does not |
| --- | --- |
| Stop people in between from reading the path, headers and body | Hide the contents from either end |
| Stop people in between from changing them unnoticed | Make the contents true |
| Let the client check that it reached a server entitled to that domain name (if the client does the check) | By default, let the server check who the client is |

People in between can usually still see the domain name, how much data moves, and when. They can also block or delay it.

The third row is one-sided. PayCo can check it reached `shop.example`. **Your shop gets no matching check on PayCo.** Anyone may open their own perfectly good HTTPS pipe to you. (Setups that check both ends exist and are covered later.)

#### The trace: four places to look

Also note that the pipe often ends *before your code*. Many sites put a **front server** first, which receives HTTPS and passes the request inward over a second connection.

```mermaid
flowchart LR
    S["① Sender's end<br/>PayCo's program (client)"]
    X["④ Anyone else<br/>(their own client)"]
    subgraph R["③ Receiving end"]
        F["Front server<br/>and its logs"]
        H["Your handler code"]
        F -->|"inner connection:<br/>protected or not?"| H
    end
    S -->|"HTTPS pipe 1<br/>② network in between"| F
    X -->|"HTTPS pipe 2<br/>just as acceptable"| F
```

"Yes" means possible for someone who has that position or access.

| Place | Read | Alter | Resend | Invent |
| --- | --- | --- | --- | --- |
| ① Inside the sender | Yes | Yes | Yes | Yes |
| ② Network, outside pipe 1 | No | No (unnoticed) | No, in ordinary setups | No |
| ③ Front server, inner connection, logs | Yes | Yes, with control of a machine or an unprotected connection | Yes, with a copy | Yes, with control or the address |
| ④ Their own pipe | Not others' messages | Not others' messages | Yes, with a copy | Yes, with the address |

HTTPS makes row ② safe. It does nothing about rows ①, ③ and ④.

---

#### Worked Example: audit the shop handler

**Step 1. Name the roles.** PayCo is the client and the shop is the server. *Why:* the server is the side that must decide whether to believe what arrived.

**Step 2. List what the code actually checks.** It checks the path and the event type. *Why:* a check you assume but never wrote protects nothing. The event type is text chosen by whoever wrote the body.

**Step 3. Ask how the path could get out.** It is stored in PayCo's settings and written in your code. Servers also commonly record request paths in logs. A screenshot or a support ticket can carry it too. *Why:* HTTPS hides the path on the network, but both ends handle it in readable form. Anything sent as an address tends to get copied.

**Step 4. Invent.** Someone who saw one log line sends:

```text
POST /hooks/payments/9f3a1c7e5b2d HTTP/1.1
Host: shop.example
User-Agent: PayCo-Hooks
Content-Length: 58

{"type":"payment.succeeded","order_id":"B02","amount":500}
```

The shop ships order B02, which was never paid. *Why it works:* every value the code looks at was chosen by the sender.

**Step 5. Resend.** The real A17 message arrives twice, from a retry or from someone holding a copy. The shop ships twice. *Why:* the code keeps no memory of what it has handled.

**Step 6. Repair with what you know now.** Treat the callback as a *hint*, then ask PayCo yourself. This assumes PayCo offers an order lookup.

```python
def handle(method, path, headers, raw_body):
    if path != HOOK_PATH:
        return 404
    order_id = parse_json(raw_body)["order_id"]     # a claim, not yet a fact
    record = ask_payco(order_id)                    # we are the client now
    if record.status != "paid" or record.amount != our_price(order_id):
        return 400                                  # 400 = rejected
    if claim_once(order_id):                        # true only the first time
        ship_order(order_id)
    return 200
```

*Why this helps:*

- `ask_payco` opens HTTPS to PayCo's domain name, so the server check now works in **your** favor.
- Shipping depends on PayCo's answer, not on the incoming body.
- `claim_once` records the order and returns true only once, as a single indivisible step, so two copies arriving together cannot both ship.
- If parsing or the lookup raises an error, execution never reaches `ship_order`. That is fail-closed control flow.

This does **not** show who sent the callback. It makes the shipping decision stop depending on that. Later chapters add evidence inside a request that lets you check the sender.

#### Faded Example: your turn

A code-hosting service sends a webhook when code changes, and your server then installs the new version on your live website. The only check is a hard-to-guess path. The body is `{"branch":"main","version":"4be9"}`.

Given: the hosting service is the client, your server is the server, and the only check is the path.

> [!question] Fill in the last two steps
>
> 1. What can a person who reads your front server's log do?
> 2. Which fact should your code confirm, and with whom, before installing?

> [!check]- Answer & Why
>
> 1. They can copy the path, then **resend** an old message or **invent** a new one through their own HTTPS pipe. An old version number could put a previously fixed fault back on your site. *Why:* HTTPS accepts their connection as readily as the real sender's.
> 2. As a client, ask the hosting service at its own domain name which version is currently on `main`, and install only that. *Why:* the decision then rests on an answer you fetched, not on text someone pushed to you.

---

### Discriminative Contrast

| Confusable pair | First | Second | Test to tell them apart |
| --- | --- | --- | --- |
| Knowing the address / being the expected sender | Anyone who got a copy | One particular party | "Could someone else have copied this?" |
| Encrypted pipe / trusted message | Protects bytes on the way | Says the content is true and from whom you expect | "Could a stranger send this through their own pipe?" |
| Checking the server / checking the client | Ordinary HTTPS does this | Ordinary HTTPS does not | "Which side did the checking?" |
| Raw body / parsed body | Exact bytes received | Values rebuilt from those bytes | "Would one extra space change it?" |

**"A secret URL proves the sender."** It shows only that the sender has the address. The address cannot tell the original holder from someone who copied it.

**"HTTPS on my endpoint proves who is calling."** (An *endpoint* is an address that accepts requests.) HTTPS on your endpoint lets callers check **you**. A stranger's request arrives just as encrypted as PayCo's. Encryption also says nothing about whether the sender wrote the truth.

---

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Count  
> The raw body is `{"name":"José"}` in UTF-8, where `é` takes 2 bytes. What should `Content-Length` be?

> [!check]- Answer & Why  
> **16.** There are 15 characters, and `é` adds one extra byte. The header counts bytes because the receiver reads bytes to find where the body ends.

> [!question] 2. Discriminate  
> Which does ordinary HTTPS stop?  
> A. Someone on café Wi-Fi reading a request body  
> B. A stranger sending a made-up request to your address  
> C. Your front server writing the path into a log  
> D. Someone on the network changing `500` to `5000` unnoticed

> [!check]- Answer & Why  
> **A and D.** Both happen between the two ends of the pipe. B uses a new pipe of the stranger's own. C happens at an end, where the contents are readable.

> [!question] 3. Refute  
> A colleague says: "Our address has 40 random characters and uses HTTPS, so every callback is from PayCo." Reply in two sentences and include one concrete route.

> [!check]- Answer & Why  
> Sample: "A long address is hard to guess, but someone who reads it in a log can copy it. They can then open their own HTTPS connection to us and send any body they like."  
> *Why this works:* it gets around the length without any guessing, and shows that HTTPS carries the stranger's request too.

> [!question] 4. Transfer  
> A parcel-locker company sends your server a webhook saying "parcel 88 collected," and your server then releases a refundable deposit. Name the client and the server, one **invent** risk, one **resend** risk, and two checks your code can make now.

> [!check]- Answer & Why
>
> - **Roles:** the locker company is the client and your server is the server.
> - **Invent:** someone with the address claims parcel 88 was collected when it was not.
> - **Resend:** a repeated message releases the deposit twice.
> - **Checks:** ask the locker company directly for parcel 88's status, assuming it offers a lookup. Record the release so it can happen only once.
>
> *Why both:* the lookup deals with false claims, but a repeated true claim would still pass it. The once-only record deals with repeats.

---

### Retention Anchors

- **Client starts, server waits.** These are roles that can swap.
- **Webhook:** they call you.
- **Headers are claims.** The sender types them.
- **Raw body:** the exact bytes, before parsing.
- **HTTPS:** protects the trip, not the ends and not the truth.
- **Server checked ≠ caller checked.**
- **Address known ≠ sender known.**
- **Trace four places:** sender, network, receiving end, anyone's own pipe.
- **Ask four verbs:** read, alter, resend, invent.

**Next unit:** how to put a number on "hard to guess." A better number makes guessing harder, but it does not help once the address has been copied.
