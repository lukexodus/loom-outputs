## Messages on an Unreliable Network

### Advance Organizer

**Where this fits.** A *distributed system* is a set of programs, usually on different machines, that cooperate on one job. Later you will study how they keep copies of data, split data among machines, and agree on decisions. All of that is built from one primitive: **one program sends a message and hopes another receives it.**

**The problem this unit solves.** When you send a request and hear nothing back, what do you actually know? Far less than most people assume.

**Two refreshers:**

- From ch00.it01: a server is a running program that holds *state* (variables, dictionaries) and runs a *handler* (a function) when a request arrives.
- In a client-server app, the *client* (your phone) asks and the *server* (a machine elsewhere) answers.

**After this unit you can** draw a request and its reply over time, mark every place something can go wrong, and say what each side knows.

> [!question] Entry Prediction  
> Ana has 100 credits. Her phone sends the server "add 50 credits." Three seconds pass with no reply, and the app stops waiting.
>
> What is Ana's balance on the server now: 100, 150, or something else? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **It could be 100 or 150, and the phone cannot tell which.**
>
> If the request never reached the server, the balance is 100. If the server added the credits and the reply got lost on the way back, it is 150. The phone observes the same thing in both cases: nothing.
>
> If you answered "100, because it failed," notice the jump. What failed is *hearing back*. That does not show that the *work* failed.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two programs, two separate memories

Here is Ana's server:

```python
balance = {"ana": 100}

def handle(request):
    if request["action"] == "add":
        user = request["user"]
        balance[user] = balance[user] + request["amount"]
        return {"status": "ok", "balance": balance[user]}
```

The dictionary `balance` lives in the server process's memory. The phone's program cannot read it or change it. The phone has its own memory, which the server cannot read either.

This is **message passing without shared memory**: the only way one process learns anything about another is by receiving a *message* (a bundle of data sent from one to the other).

Compare this with calling `handle(...)` inside a single program. There, the call runs the function and hands you the result directly. Across a network, "calling the server" is really two separate messages: a **request** going out and a **reply** coming back.

For now, picture each message as a separate letter that travels on its own. We add the networking software that real apps use (TCP) later in the unit.

#### Step 2: Draw it as a space-time diagram

A **space-time diagram** shows who did what, and when:

| Mark | Meaning |
| --- | --- |
| Vertical line | One process. "Space" is which line you are on. |
| Moving down | Time passing |
| Slanted arrow | A message, from the moment sent to the moment received |
| Steepness of the slant | How long the message took |
| Box on a line | The process is doing work |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 290" width="100%" font-family="sans-serif" font-size="13" role="img">  
<title>Healthy round trip between phone and server (svg_diagram)</title>  
<rect width="560" height="290" fill="`#ffffff`" />  
<g fill="`#111111`">  
<text x="130" y="22" text-anchor="middle" font-weight="bold">Phone (client)</text>  
<text x="390" y="22" text-anchor="middle" font-weight="bold">Server</text>  
<text x="134" y="45">t=0 send</text>  
<text x="134" y="268">t=100 receive</text>  
<text x="402" y="127">t=40 receive</text>  
<text x="402" y="145">balance 100 → 150</text>  
<text x="402" y="163">t=50 send</text>  
<text x="264" y="80">request: add 50</text>  
<text x="264" y="217">reply: ok, 150</text>  
<text x="38" y="146">round trip</text>  
<text x="44" y="163">100 ms</text>  
<text x="8" y="288">time runs downward</text>  
</g>  
<g stroke="`#111111`" stroke-width="2" fill="none">  
<line x1="130" y1="32" x2="130" y2="272" />  
<line x1="390" y1="32" x2="390" y2="272" />  
<path d="M118,50 L108,50 L108,250 L118,250" stroke-width="1" />  
</g>  
<rect x="384" y="130" width="12" height="20" fill="`#f2b134`" stroke="`#111111`" />  
<g stroke="`#1f5fbf`" stroke-width="2">  
<line x1="130" y1="50" x2="390" y2="130" marker-end="url(#a1)" />  
<line x1="390" y1="150" x2="130" y2="250" marker-end="url(#a1)" />  
</g>  
</svg>

*Figure 1 (svg_diagram): a healthy request and reply. "ms" means milliseconds, thousandths of a second.*

The **round trip** is everything from sending the request to receiving the reply. Its duration is the *round-trip time*:

$$
\text{round-trip time} = \text{request travel} + \text{server work} + \text{reply travel}
$$

In Figure 1 that is $40 + 10 + 50 = 100$ ms.

#### Step 3: Waiting has to end

A reply might never come, so the client cannot wait forever. A **timeout** is a limit the sender sets: "if no reply arrives within $T$, stop waiting."

Say $T = 300$ ms. When the timeout *fires* (the limit is reached), the client learns exactly one fact: **no reply arrived within 300 ms.** It may then *retry*, meaning send the same request again.

A timeout is a decision made by the sender. It does not cancel the message, and it does not notify the server.

#### Step 4: Worked example (lost reply, then retry)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 390" width="100%" font-family="sans-serif" font-size="13" role="img">  
<title>Lost reply followed by a retry that adds the credits twice (svg_diagram)</title>  
<rect width="560" height="390" fill="`#ffffff`" />  
<g fill="`#111111`">  
<text x="130" y="20" text-anchor="middle" font-weight="bold">Phone</text>  
<text x="390" y="20" text-anchor="middle" font-weight="bold">Server</text>  
<text x="92" y="45">t=0</text>  
<text x="402" y="80">balance = 150</text>  
<text x="272" y="124">reply 1 LOST</text>  
<text x="14" y="277">t=300 timeout</text>  
<text x="48" y="293">retry</text>  
<text x="402" y="322">balance = 200</text>  
<text x="76" y="364">t=400</text>  
<text x="180" y="315">request (again)</text>  
<text x="220" y="362">reply 2: ok, 200</text>  
</g>  
<g stroke="`#111111`" stroke-width="2">  
<line x1="130" y1="28" x2="130" y2="378" />  
<line x1="390" y1="28" x2="390" y2="378" />  
<line x1="118" y1="280" x2="142" y2="280" />  
</g>  
<g stroke="`#1f5fbf`" stroke-width="2">  
<line x1="130" y1="40" x2="390" y2="72" marker-end="url(#a3)" />  
<line x1="390" y1="80" x2="260" y2="112" />  
<line x1="130" y1="280" x2="390" y2="312" marker-end="url(#a3)" />  
<line x1="390" y1="320" x2="130" y2="360" marker-end="url(#a3)" />  
</g>  
<g stroke="`#c0392b`" stroke-width="3">  
<line x1="252" y1="104" x2="268" y2="120" />  
<line x1="268" y1="104" x2="252" y2="120" />  
</g>  
</svg>

*Figure 2 (svg_diagram): the work happens twice although Ana asked once. An X marks a lost message.*

| Time (ms) | Event | Server balance | What the phone knows | Why |
| --- | --- | --- | --- | --- |
| 0 | Phone sends "add 50" | 100 | "I sent it." | Sending gives no information about arrival. |
| 40–50 | Server receives and handles it | 150 | "I sent it." | The server's memory changed; no news has reached the phone. |
| 50 | Reply is sent, then lost | 150 | "I sent it." | A lost message leaves no trace at the receiver. |
| 300 | Timeout fires, phone retries | 150 | "No reply yet." | Silence does not say whether the add happened. |
| 340–350 | Server handles the retry | 200 | "No reply yet." | The handler sees an ordinary "add 50" and runs again. |
| 400 | Reply 2 arrives | 200 | "Balance is 200." | First news to get back. |

Each component did what it was told, yet Ana has 50 extra credits.

#### Faded example: now you finish it

Same setup, with one change. Reply 1 is **not lost**. It is merely slow, taking **400 ms** to travel back. Everything else keeps Figure 2's timing.

> [!question] Fill in the blanks
>
> 1. At t=50, reply 1 leaves the server. It arrives at t = ____.
> 2. At t=300 the phone does ____ because ____.
> 3. The server's balance after t=350 is ____.
> 4. The phone receives the reply saying ____ first, then the reply saying ____.
> 5. If the app displays each reply as it arrives, the screen ends on ____ while the server holds ____.

> [!check]- Answer & Why
>
> 1. **t = 450** ($50 + 400$).
> 2. **Times out and retries**, because no reply has arrived within 300 ms. It cannot know that one is still on its way.
> 3. **200.** The retry is handled exactly as before.
> 4. **200** first (t=400), then **150** (t=450). The second reply overtook the first.
> 5. The screen shows **150** while the server holds **200**.
>
> One slow message caused two problems: repeated work (through the retry) and out-of-order arrival. The last message to *arrive* is not necessarily the one describing the newest state.

#### Step 5: The general rule

Strip away Ana and the credits:

> **A process knows only its own memory and what has arrived in messages. The absence of a message does not tell it what happened elsewhere.**

With timeout $T$, the timeout fires when the reply has not arrived by $T$. That happens if the round-trip time exceeds $T$, or if no reply will ever come. At the moment of firing, the sender cannot tell these two apart.

---

### First-Principles Mechanism & Misconceptions

#### Why messages misbehave

Data crosses a network in *packets* (small chunks), passed along by *routers* (machines that forward packets toward their destination).

| Fault | What you observe | One cause | On the diagram |
| --- | --- | --- | --- |
| **Delay** | Arrives late | A busy router holds the packet while it sends others | A steeper arrow |
| **Loss** | Never arrives | A full router throws it away; a wireless signal drops | Arrow ends in X |
| **Duplication** | Arrives more than once | A sender resends something that had in fact arrived | Two arrows from one original |
| **Reordering** | A later send arrives first | Two messages take different paths, or one is held up | Arrows cross |

#### Why silence is ambiguous

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 290" width="100%" font-family="sans-serif" font-size="13" role="img">  
<title>Lost request and lost reply look identical to the client (svg_diagram)</title>  
<rect width="660" height="290" fill="`#ffffff`" />  
<g fill="`#111111`">  
<text x="160" y="18" text-anchor="middle" font-weight="bold">A: request lost</text>  
<text x="480" y="18" text-anchor="middle" font-weight="bold">B: reply lost</text>  
<text x="60" y="40" text-anchor="middle">Phone</text>  
<text x="260" y="40" text-anchor="middle">Server</text>  
<text x="380" y="40" text-anchor="middle">Phone</text>  
<text x="580" y="40" text-anchor="middle">Server</text>  
<text x="252" y="150" text-anchor="end">balance stays 100</text>  
<text x="572" y="120" text-anchor="end">balance 150</text>  
<text x="70" y="235">timeout: heard nothing</text>  
<text x="390" y="235">timeout: heard nothing</text>  
</g>  
<g stroke="`#111111`" stroke-width="2">  
<line x1="60" y1="48" x2="60" y2="270" />  
<line x1="260" y1="48" x2="260" y2="270" />  
<line x1="380" y1="48" x2="380" y2="270" />  
<line x1="580" y1="48" x2="580" y2="270" />  
<line x1="320" y1="10" x2="320" y2="280" stroke="`#999999`" stroke-dasharray="4 4" />  
<line x1="48" y1="230" x2="68" y2="230" />  
<line x1="368" y1="230" x2="388" y2="230" />  
</g>  
<g stroke="`#1f5fbf`" stroke-width="2">  
<line x1="60" y1="60" x2="170" y2="98" />  
<line x1="380" y1="60" x2="580" y2="105" />  
<line x1="580" y1="128" x2="480" y2="168" />  
</g>  
<g stroke="`#c0392b`" stroke-width="3">  
<line x1="162" y1="90" x2="178" y2="106" />  
<line x1="178" y1="90" x2="162" y2="106" />  
<line x1="472" y1="160" x2="488" y2="176" />  
<line x1="488" y1="160" x2="472" y2="176" />  
</g>  
</svg>

*Figure 3 (svg_diagram): the server's side differs, but the phone's side is identical.*

A crashed server adds more possibilities. All six histories below look the same to the phone at time $T$:

| What really happened | Did the handler run? |
| --- | --- |
| Request lost | No |
| Request still on its way | Not yet, but it may later |
| Server process crashed before handling | No |
| Server crashed partway through, or after handling and before replying | Partly or fully |
| Reply lost | Yes |
| Reply still on its way | Yes |

**Choosing $T$ is a trade-off.** A short timeout reacts quickly to real failures but often gives up on messages that are only slow. A long timeout raises fewer false alarms but leaves users waiting. No value of $T$ reveals which history occurred.

#### Misconception 1: "TCP guarantees the server processed my request exactly once"

First, the term. **TCP** (Transmission Control Protocol) is software in the operating system that most apps send data through. A **connection** is one ongoing TCP conversation between two programs. TCP sends back **acknowledgments** (receipts) for data that arrives.

> [!question] Predict  
> The phone sends "add 50" over TCP. The server machine's TCP receives it and sends an acknowledgment. Has the balance changed?

> [!check]- Answer & Why  
> **Not necessarily.** The acknowledgment comes from the server's *operating system*, saying the data reached that machine. Your handler is a separate step that may not have run yet.

**Refute.** Follow one history:

1. The phone sends "add 50" on connection 1.
2. The server's TCP acknowledges it.
3. The handler saves the new balance, 150, to durable storage with `fsync`.
4. The server process crashes before sending a reply.
5. The phone sees an error or a timeout. It reconnects and retries on connection 2.
6. The restarted server handles the request. The balance is 200.

Move the crash to just after step 2 and the first request is never processed. So "exactly once" (one time, no more, no less) can fail in both directions: zero times, or twice after a retry.

**Repair.** Within one connection, TCP resends missing data, discards repeated copies, and delivers data to the receiving program in the order sent. It *cannot* promise that your handler ran, and it does not recognize a retry on a new connection as a repeat. Only a reply written by the server *program* tells you the work was done, and a missing reply leaves the question open.

#### Misconception 2: "Messages arrive in the order sent, even across reconnections"

> [!question] Predict  
> Ana sets her nickname to "Bo" on connection 1. It stalls. The app gives up, opens connection 2, and sends "set nickname to Bea." Can the final nickname be "Bo"?

> [!check]- Answer & Why  
> **Yes.** TCP's ordering applies within one connection. It says nothing about which of two connections delivers first.

**Refute.**

| Time (ms) | Event | Server nickname |
| --- | --- | --- |
| 0 | "Bo" sent on connection 1; the network stalls it | old name |
| 300 | Phone times out, closes connection 1, opens connection 2 | old name |
| 320 | "Bea" sent on connection 2 | old name |
| 360 | "Bea" arrives and is handled | **Bea** |
| 900 | The stalled "Bo" finally arrives and is handled | **Bo** |

Closing a connection in your program does not pull back data already on its way. The operating system may keep trying to deliver it.

**Repair.** "In order" means *in order within one connection*. Across connections, assume an older message can arrive after a newer one.

#### Boundary conditions: when this model applies

- **It applies** when processes communicate by messages and there is no guaranteed upper limit on delay.
- **It does not apply** to a plain function call inside one process, since no message can be lost between caller and function.
- **Within one healthy TCP connection,** your program will not see duplicated or reordered data. It can still see long delays, and the connection can break.
- **If delay and server work had guaranteed limits,** silence past those limits would prove that *something* failed. It still would not show whether the handler ran.
- **Not covered here:** messages altered in transit, or forged by an attacker.

---

### Contrasting Cases

| Case | Fault | Result | What it teaches |
| --- | --- | --- | --- |
| **Non-example:** one program calls `handle(request)` directly | No message, so no message faults | The caller gets the result directly | If the whole process crashes, caller and handler stop together. No surviving caller is left guessing. |
| "Read Ana's balance" is delivered twice | Duplication | Balance unchanged | Repeating a read does no damage to stored data. |
| "Add 50" is delivered twice | Duplication | 100 → 200 instead of 150 | Each delivery changes the state again. |
| "Set nickname to Bea" is delivered twice | Duplication | Still "Bea" | Repeating this particular write gives the same result. |
| "Set Bo," then "Set Bea," arriving swapped | Reordering | Ends as "Bo" | Surviving repeats does not mean surviving reordering. |

The same network fault can be harmless or harmful. To judge it, ask **what the handler does to the state** if a message arrives twice, late, or out of order.

---

### Exit Check (Unassisted Production)

Close the sections above. Use paper where asked.

> [!question] 1. Recall: draw it from a blank page  
> Draw a two-process space-time diagram of one request and its reply. Mark every point where a message can be delayed, lost, or duplicated. Then mark where a server crash would matter, and say what extra ingredient reordering needs.

> [!check]- Answer & Why  
> Your drawing should have two vertical lines, time running downward, and two slanted arrows with server work between them.
>
| Location | Delayed | Lost | Duplicated |
| --- | --- | --- | --- |
| Request arrow | Server acts late, possibly after the client gave up | Handler never runs | Handler may run twice |
| Reply arrow | Client may time out although the work was done | Client never learns the outcome | Client receives the same answer twice |
>
> **Crash points:** before handling, during handling, and after handling but before the reply is sent.
>
> **Reordering** needs at least two messages in flight, drawn as crossing arrows. A single message has nothing to be out of order with.
>
> If you marked only the request arrow, redo the drawing. The reply is a message too and can fail in the same ways.

> [!question] 2. Discrimination: name the fault, or say "cannot tell"  
> Ana starts at 100, nobody else changes her balance, the server does not crash, and messages travel on their own without TCP. The phone sends "add 50" **once** and never retries.
>
> - (a) It receives two replies: "150" and "200."
> - (b) It receives two replies: "150" and "150."
> - (c) It receives nothing for 10 seconds.
> - (d) A colleague says: "`send` returned without an error, so the credits were added." Is that right?

> [!check]- Answer & Why
>
> - (a) **The request was duplicated.** The two different balances show the handler ran twice.
> - (b) **The reply was duplicated.** The handler ran once, and one answer was copied. A second run would have reported 200.
> - (c) **Cannot tell.** The request or the reply may be lost or still traveling. With no crash, those remain the possibilities.
> - (d) **No.** A successful `send` means your operating system accepted the data for sending. It does not show that the data arrived, much less that the handler ran.

> [!question] 3. Transfer: the smart lamp  
> A lamp is **off**. Your app sends "toggle" (flip on to off, or off to on). The timeout fires, and the app sends "toggle" once more. Assume the second request and its reply arrive normally, and nothing crashes.
>
> Give the lamp's final state if the first (i) request was lost, (ii) reply was lost, (iii) request was only delayed and arrives last. Then say what changes if the command is "turn on" instead.

> [!check]- Answer & Why
>
> - (i) **On.** Only the retry reached the lamp, so it flipped once.
> - (ii) **Off.** Both requests ran, so it flipped twice.
> - (iii) **Off.** The retry turns it on, then the late original flips it back.
>
> Your app cannot distinguish these at the moment of the timeout, so it cannot predict the result of retrying.
>
> With **"turn on,"** the lamp ends on in all three, because running it again does not change the result. A hazard remains: if you later send "turn off" and the delayed "turn on" arrives after it, the lamp ends on.

> [!question] 4. Link back: crashes and memory  
> The server keeps `balance` **only in memory**. It handles "add 50," sends "ok, 150," and the phone receives it. Then the server process crashes and restarts, running the starting code again. What is the balance, and what does the phone believe? Is this a network fault?

> [!check]- Answer & Why  
> The server's balance is **100** again. The phone believes it is **150**.
>
> This is **not a network fault**, since both messages arrived correctly. The process crash erased in-memory state. A reply reports what was true when it was sent. For the change to survive a restart, the server must save it to durable storage (including `fsync`) before replying, and load it again on restart.

---

### Retention Anchors

**Primitives**

- **Message passing without shared memory:** you learn about another process only through what arrives.
- **Four message faults:** delay, loss, duplication, reordering.
- **Round trip:** request travel, then server work, then reply travel.
- **Timeout:** the sender's decision to stop waiting.
- **Space-time diagram:** process lines, time downward, slanted message arrows.

**Causal edges**

- Lost or slow reply → timeout → retry → handler may run twice.
- Delay → an old message can arrive after a newer one → stale value shown or stored.
- Timeout → "I have not heard," never "it did not happen."

**Refuted**

- ✗ "TCP means processed exactly once." ✓ TCP delivers data within a connection; it does not vouch for your handler.
- ✗ "Arrival order equals send order, even after reconnecting." ✓ Ordering stops at the connection's edge.

**Next (ch00.it04):** you will build a toy unreliable network and watch these faults happen in code.
