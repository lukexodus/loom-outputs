## Partial Failure, Timeouts, and Safe Retries

> **Refreshers.**
>
> - *Names and Requests (ch00.it08):* a client looks up a name with DNS, opens a TCP connection to an address and port, sends an HTTP request, and reads back a status code.
> - *A Small HTTP Service (ch00.it10):* a server is a program that listens on a host and port and runs a handler function for each request.

### Advance Organizer

When a function inside one program runs, you normally get a return value or an exception. When you ask **another program over a network** to do something, there is a third result: **silence**.

Everything you operate later in this course talks over networks. A tool asks a cloud provider to create a machine. A health check asks a service whether it is alive. A user asks a model server for an answer. Each of these can go silent, and you must decide what to do next.

This unit answers one question: **after silence, is it safe to ask again?**

> [!question] Entry Prediction  
> A shop program sends the request "charge this customer $20" to a payment server. It waits 1 second, hears nothing, and gives up.
>
> 1. Was the customer charged: yes, no, or can't tell?
> 2. Should the program send the request again?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Can't tell.** "I heard nothing" describes what the *shop* observed. It says nothing about what the *server* did.
> 2. **It depends on the server.** If the server can recognize the second request as a repeat of the first, send it again. If it can't, sending again may charge $40.
>
> The rest of the unit shows both outcomes on your own machine.

---

### Intuition to Formalism (Concreteness Fading)

#### Three words you need first

- **Timeout:** the longest time you are willing to wait before you stop waiting.
- **Retry:** sending the request again after an attempt did not succeed.
- **Header:** an extra labelled line sent along with an HTTP request, such as `Idempotency-Key: abc123`.

#### Worked example: a charge that goes silent

Do this in your lab VM. Save both files in one folder.

The server charges first and then, **on its first request only**, takes 1.5 seconds to reply. This stages a slow reply on purpose.

```python
# server.py
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

charges = []   # every charge actually applied
seen = {}      # idempotency key -> reply already produced
received = 0   # how many requests have been handled

class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        global received
        received += 1
        key = self.headers.get("Idempotency-Key")

        if key in seen:
            reply = seen[key]
            print("duplicate key: NOT charging again", flush=True)
        else:
            charges.append(20)
            reply = f"charges applied: {len(charges)}"
            if key:
                seen[key] = reply
            print(f"charged; total charges = {len(charges)}", flush=True)

        if received == 1:
            time.sleep(1.5)          # only the first reply is slow

        try:
            self.send_response(200)
            self.end_headers()
            self.wfile.write(reply.encode())
        except OSError:
            print("reply not delivered: client had hung up", flush=True)

    def log_message(self, *args):    # silence the default request log
        pass

HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

The client waits at most 1 second per step and tries at most 3 times.

```python
# client.py
import http.client, random, sys, time, uuid

def attempt(headers):
    conn = http.client.HTTPConnection("127.0.0.1", 8000, timeout=1.0)
    try:
        try:
            conn.connect()
        except OSError:
            return "NOT SENT", ""    # no connection, so no request left
        try:
            conn.request("POST", "/charge", headers=headers)
            response = conn.getresponse()
            return response.status, response.read().decode()
        except (OSError, http.client.HTTPException):
            return "UNKNOWN", ""     # sent (maybe), no usable answer
    finally:
        conn.close()

headers = {}
if "--key" in sys.argv:
    headers["Idempotency-Key"] = str(uuid.uuid4())   # ONCE per purchase

for n in range(1, 4):                # at most 3 attempts
    outcome, body = attempt(headers)
    print(f"attempt {n}: {outcome} {body}", flush=True)
    if outcome == 200:
        break
    if n < 3:                        # short random wait, explained later
        time.sleep(random.uniform(0, 0.1 * 2 ** (n - 1)))
```

`POST` is the HTTP method usually used to ask a server to *do* or *create* something. `uuid.uuid4()` makes a long random identifier that will, for practical purposes, never repeat.

#### Run 1: retry with no key

In terminal 1 run `python3 server.py`. In terminal 2 run `python3 client.py`.

```text
client                          server
attempt 1: UNKNOWN              charged; total charges = 1
attempt 2: 200 charges applied: 2   reply not delivered: client had hung up
                                charged; total charges = 2
```

The customer paid twice, **and the client saw a clean success**. Here is why, step by step:

| Time (approx.) | What happens | Why |
| --- | --- | --- |
| 0.0 s | Server receives attempt 1 and charges | The work happens *before* the reply |
| 1.0 s | Client gives up: `UNKNOWN` | Its timeout expired. The server is not told to stop |
| 1.0 to 1.1 s | Client waits, then sends attempt 2 | It waits in line: this server handles one request at a time |
| 1.5 s | Server finishes attempt 1; nobody is listening | The client closed that connection |
| 1.5 s | Server handles attempt 2 and charges again | Nothing marks it as a repeat |

Notice the line at 1.0 s. Attempt 2 could connect while the server program was busy, because the server's kernel accepts TCP connections and holds them until the program gets to them. **A successful connection does not mean the program has looked at your request.**

#### Run 2: retry with a key

Stop the server with Ctrl+C and start it again, which clears its memory. Then run `python3 client.py --key`.

```text
client                          server
attempt 1: UNKNOWN              charged; total charges = 1
attempt 2: 200 charges applied: 1   reply not delivered: client had hung up
                                duplicate key: NOT charging again
```

The client behaved the same way. The **server** behaved differently: it saw a key it had already handled and returned the stored reply without charging.

#### Run 3: server off

Stop the server and run `python3 client.py`. All three attempts print `NOT SENT`. No connection was ever made, so no charge request left the client.

#### The picture

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Attempt 1, key K (charge 20)
    Note over S: Charges, records K
    Note over C: Timeout. Outcome UNKNOWN
    C->>S: Attempt 2, same key K
    S--xC: Reply 1 arrives too late, nobody listening
    Note over S: K already recorded, no new charge
    S-->>C: Stored reply for K (200)
```

#### From this one case to all cases

Run 1 showed one cause of silence: a late reply. Other causes look **identical** to the client.

| What really happened | Was the work done? |
| --- | --- |
| Request was lost on the way | No |
| Request arrived and is still waiting in line | Not yet, but it may be later |
| Server is still working on it | Partly, and it may finish later |
| Server crashed midway | Possibly partly (charged, but no receipt saved) |
| Server rejected it, and the reply was lost | No |
| Server finished, and the reply was lost or late | Yes |

This is **partial failure**: one part of a system fails or stalls while other parts keep running, and a working part cannot tell what the other part did.

> **Invariant rule.** A timeout means **outcome unknown**, not "failed". Retry an unknown outcome only if doing the operation twice has the same intended effect as doing it once.

That property is called **idempotency**.

#### Faded example: your turn to fill the gaps

A program asks an email service to send a receipt. The request times out.

> [!question] Complete the three blanks
>
> 1. The client knows only that ______.
> 2. Two realities with opposite results are ______ (email sent) and ______ (email not sent).
> 3. To make a retry safe, the client should ______, and the service must ______.

> [!check]- Answer & Why
>
> 1. **No usable reply arrived in time.** That is an observation about the client's own waiting.
> 2. **Sent:** the service emailed the receipt and the reply was lost. **Not sent:** the request was lost on the way. The client sees the same silence in both.
> 3. The client should **create one key per receipt and reuse it on every attempt**. The service must **record handled keys and skip the send for a repeat**. Both halves are required: a key the server ignores does nothing.

---

### First-Principles Mechanism & Misconceptions

#### Why silence carries so little information

The client and server are separate processes, usually on separate machines. The client cannot inspect the server's memory. Its only evidence is the messages that come back. When none come back, "the server is slow", "the server is dead" and "the network dropped the reply" produce the same evidence.

A timeout is still necessary. Without one, a client can wait for a very long time, holding memory and an open connection while its own users wait too.

#### Misconception 1: "A timeout proves it didn't happen"

> [!question] Predict  
> In `server.py`, suppose you raise the client's timeout from 1 second to 5 seconds. Does that remove the unknown outcome?

> [!check]- Answer & Why  
> **No.** It removes it for *this* staged delay of 1.5 seconds. A 10-second stall, a crash after charging, or a lost reply still produces silence. A longer timeout makes false alarms rarer. It cannot turn silence into proof.

**Refute:** Run 1 is the counterexample. The client gave up, yet the charge existed.

**Repair:** Say "I don't know if it happened", never "it failed". Then either retry safely or ask the server what it has recorded. Asking has a trap: "no charge yet" does not prove there never will be one, because the original request may still be waiting in line.

#### Choosing a timeout

- **Too short:** healthy but slow requests are abandoned, and retries add load.
- **Too long:** failures are noticed late.

A sensible start is to measure normal latency and set the timeout comfortably above the slow end of it. For example, if 99 of 100 requests finish within 300 ms, a 1 s timeout rarely cuts off healthy work.

**Boundary:** Python's `timeout=1.0` here limits **each blocking step** (connecting, each wait for data), not the whole request. A server sending a reply a few bytes at a time could keep you longer than 1 second. A limit on the total time, often called a *deadline*, has to be enforced separately.

#### Misconception 2: "Retrying immediately and repeatedly always helps"

> [!question] Predict  
> A server can handle 100 requests per second and normally receives 80. It slows down, every request times out, and each client makes 3 attempts in total. What request rate can reach the server?

> [!check]- Answer & Why  
> Up to $80 \times 3 = 240$ requests per second, which is **2.4 times capacity**. The server was slow, and the retries gave it more work. Abandoned attempts may still be processed, so much of that work is wasted.

**Refute:** Retries help with a brief, passing fault. Against an overloaded server, they can keep it overloaded.

Retries also **multiply across layers**. If a web app, the service it calls, and the service behind that each make 3 attempts, one user click can become $3 \times 3 \times 3 = 27$ requests at the bottom.

**Repair:** use all of these.

1. **Limit attempts**, and preferably retry at only one layer.
2. **Back off:** wait longer after each failure.
3. **Add jitter:** make each wait random, so clients don't all return together.

#### Backoff with jitter

One common form (called "full jitter"), after failure number $n$:

$$
\text{window}_n = \min(\text{cap},\ \text{base} \times 2^{\,n-1})
$$

$$
\text{wait} = \text{random value between } 0 \text{ and } \text{window}_n
$$

**Base** is the first window. **Cap** is the largest window allowed.

**Worked:** base 100 ms, cap 2 s. The windows after failures 1, 2, 3 are 100, 200 and 400 ms. By failure 6 the doubling gives 3200 ms, so the cap limits it to 2000 ms.

Why jitter matters, for four clients that fail at the same moment with a 400 ms window:

| Client | Fixed wait, returns at | Jittered, returns at (sample) |
| --- | --- | --- |
| A | 400 ms | 70 ms |
| B | 400 ms | 310 ms |
| C | 400 ms | 180 ms |
| D | 400 ms | 390 ms |

Backoff alone moves the crowd later. Jitter **breaks the crowd apart**. Neither one reduces the total number of retries; the attempt limit does that.

> [!question] Faded calculation  
> Base 200 ms, cap 1 s, 5 attempts in total, and each attempt is cut off after 1 s at most.
>
> 1. List the backoff windows.
> 2. What is the longest the caller could wait overall?

> [!check]- Answer & Why
>
> 1. Five attempts have **four** gaps: **200, 400, 800, 1000 ms**. The fourth would be 1600 ms, so the cap applies. There is no wait after the last attempt.
> 2. Attempts take at most $5 \times 1 = 5$ s. Waits take at most $0.2 + 0.4 + 0.8 + 1.0 = 2.4$ s. Total: **7.4 s**.
>
> This matters because a user or calling service may give up long before 7.4 s. Retries must fit inside the time the caller can afford.

#### Where idempotency comes from

**Some operations have it naturally.** You already know two from the shell:

- `echo on > flag.txt` leaves the same file however often you run it.
- `echo on >> flag.txt` adds another line every time.

HTTP also defines intended behaviour by method. `GET` (read), `PUT` (replace with this) and `DELETE` (remove) are meant to be idempotent. `POST` is not assumed to be. These are promises the server's author must keep. A badly written `GET` handler can still change data.

Idempotent refers to the **effect**, not the reply. A first `DELETE` may answer "done" and a second "not found", while the end state is the same.

**Other operations need a key**, as in Run 2. Our server is a teaching model, and it breaks in these ways:

| Gap in `server.py` | What goes wrong | A real service needs to |
| --- | --- | --- |
| Keys are held in memory | A server restart forgets them | Store them on disk |
| Charge and record are separate steps | A crash between them loses the record | Make both succeed or fail together |
| It assumes one request at a time | Simultaneous duplicates could both pass the check | Let only one claim a given key |
| It never checks the request contents | A reused key could hide a different charge | Reject a key reused with different contents |

Real services also usually discard keys after some period, so a very late retry may count as new. Check the service's documentation.

#### The retry decision

```mermaid
flowchart TD
    A[Attempt did not succeed] --> B{Did the server reply that the request itself is wrong?}
    B -- Yes --> C[Do not retry unchanged. Fix it]
    B -- No --> D{Could the request have been acted on?}
    D -- No --> F{Attempts and time left?}
    D -- Yes or unsure --> E{Idempotent, naturally or by honoured key?}
    E -- No --> G[Do not retry blindly. Check state or report UNKNOWN]
    E -- Yes --> F
    F -- Yes --> H[Back off with jitter, then retry]
    F -- No --> I[Stop and report what is actually known]
```

A reply with a status code is evidence too:

| Reply | What it usually tells you | Retry? |
| --- | --- | --- |
| `400`, `401`, `403`, `404` | Request is wrong or not allowed | Not unchanged |
| `429` (too many requests), `503` (unavailable) | "Not now" | Later, with backoff. Obey a `Retry-After` header if present |
| `500` (server error), `502`, `504` (a middleman server got a bad or no answer) | Work may or may not have happened | Only if idempotent |

One subtlety: `NOT SENT` describes **one attempt**. If attempt 1 was `UNKNOWN` and attempt 2 was `NOT SENT`, the overall outcome is still unknown.

---

### Contrasting Cases

| Case | After a timeout | Deciding feature |
| --- | --- | --- |
| Read a product page (`GET`) | Retry with backoff | Reading changes nothing |
| "Set the room temperature to 22" | Usually safe to retry | Repeating it gives the same value |
| "Raise the temperature by 1" | Do not retry blindly | Each copy adds another degree |
| "Raise by 1", with a key the server honours | Safe to retry | The server discards the repeat |
| **Non-example:** server replies `400` | Not an unknown outcome | You have an answer: it was rejected |

**Boundary on row 2:** suppose your "set to 22" is delayed, someone else then sets 25, and your retry arrives. It puts the value back to 22. Idempotency protects against **your own duplicates**. It does not protect against overwriting **someone else's newer change**.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any answer.

> [!question] 1. Mechanism recall  
> A request timed out. List at least four things that may really have happened, and explain why the client cannot tell them apart.

> [!check]- Answer & Why  
> Any four: request lost; waiting in line; still being processed; server crashed midway; rejected with the reply lost; completed with the reply lost or late.
>
> The client's only evidence is what comes back, and in every case nothing came back in time. A good answer includes at least one "done", one "not done" and one "may still happen later".

> [!question] 2. Discrimination  
> Which are idempotent?  
> a) `mkdir -p /srv/data`  
> b) `echo "job ran" >> jobs.log`  
> c) `DELETE /files/42`, where the second call returns `404`  
> d) `POST /orders` with no key

> [!check]- Answer & Why
>
> - **a) Yes.** The directory exists afterward, whether this is the first run or the fifth.
> - **b) No.** Each run appends another line.
> - **c) Yes.** The reply differs, but file 42 is absent either way. This assumes 42 is never reassigned to a new file.
> - **d) Not safe to assume so.** `POST` carries no such promise, and two copies may create two orders.

> [!question] 3. Spot the bug  
> Someone moves the key creation so that `attempt()` begins with `headers = {"Idempotency-Key": str(uuid.uuid4())}`. Predict the server output when the first reply is slow. Explain.

> [!check]- Answer & Why  
> The server charges **twice**. Each attempt now carries a different key, so the second looks like a new purchase.
>
> A key identifies **the intention** ("this one purchase"), not the transmission. Create it once per intention and reuse it on every attempt. You can confirm this by making the edit and running it.

> [!question] 4. Novel transfer  
> Your script asks a cloud provider to create a rented machine using `POST /machines`. It times out. The provider accepts an idempotency key, but your script did not send one. Each machine costs money. What do you do now, and what do you change?

> [!check]- Answer & Why  
> **Now:** do not send another `POST`. List the existing machines and look for the one you asked for, using its name or creation time. If it is absent, look again after a delay, because creation may still be pending. If you still can't settle it, report the outcome as unknown.
>
> Sending a key *now* does not help: the provider has no record linking it to the first request.
>
> **Change:** create one key per intended machine, save it before sending, reuse it on every attempt, and use limited retries with backoff and jitter. Saving it first means a rerun after your script crashes can reuse it.

> [!question] 5. Spiral link: DNS, TCP and HTTP  
> For one attempt, which of these show the server never acted on it?  
> a) The DNS lookup fails.  
> b) The TCP connection is refused.  
> c) The connection is established, the request is sent, and no reply arrives.
>
> Then: TCP already resends lost data without duplicating it. Why doesn't that protect your retry?

> [!check]- Answer & Why
>
> - **a and b** show it: your program never had a connection to send the HTTP request on.
> - **c** does not: the server may have received and acted on it.
>
> TCP discards duplicates **within one connection**. Your retry opened a new connection and sent the request as new data, so TCP has no way to link the two. Only the application (your key and the server's record) knows they mean the same purchase.

> [!question] 6. Arithmetic transfer  
> Three layers each make up to 4 attempts. In the worst case, how many requests can one click cause at the bottom? If only the top layer retries, how many?

> [!check]- Answer & Why  
> $4^3 = 64$, compared with **4**. Attempts multiply because every attempt at one layer starts a full set of attempts in the layer below.

---

### Retention Anchors

**Primitives**

- **Partial failure:** part of a system stalls or fails, and the rest cannot see what it did.
- **Timeout:** a limit on *your waiting*. It does not cancel the server's work.
- **Backoff with jitter:** growing, randomized waits between a limited number of attempts.
- **Idempotency:** repeating the operation has the same intended effect as doing it once.

**Causal edges**

- No reply → outcome unknown → a retry may create a second copy.
- Second copy + idempotent operation → no extra effect.
- Overload → timeouts → retries → more load.
- One key per intention + a server that records it → a duplicate can be recognized.

**Refuted**

- ~~A timeout proves nothing happened.~~ It proves only that no reply arrived in time.
- ~~Immediate repeated retries always help.~~ They can multiply the load on a struggling server.

**One-line habit:** after silence, ask *"What might have happened, and what would a second copy do?"*
