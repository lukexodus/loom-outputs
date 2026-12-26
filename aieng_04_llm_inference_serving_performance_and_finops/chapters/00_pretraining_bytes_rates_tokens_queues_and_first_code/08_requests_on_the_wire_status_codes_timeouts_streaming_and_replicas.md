## Requests on the Wire: Status Codes, Timeouts, Streaming, and Replicas

### Advance Organizer

In the last unit, a model wrote its answer one token at a time in a loop. Now that loop runs on a **server** (a program on another machine that waits for work). Your app is the **client** (the program that asks for the work).

Putting a network between them raises four questions:

| Question | Idea that answers it |
| --- | --- |
| Did the server take my request? | **Status code** |
| When do the tokens reach me? | **Streaming** |
| How long will I wait? | **Timeout** |
| Which machine did the work? | **Replica** |

All numbers below are made up for teaching, and network travel time is ignored.

> [!question] Entry Prediction  
> A server has its first token ready 1 s after you send a request. After that it produces one token every 0.05 s. The answer is 101 tokens long. Your app gives up after 4 s in total and is **not** streaming.
>
> 1. What text does the user have at 4 s?
> 2. Does the server stop generating at 4 s?

> [!check]- Answer & Why
>
> 1. **None.** The full answer needs $1 + 100 \times 0.05 = 6$ s, and without streaming nothing is delivered until it is complete.
> 2. **Not necessarily.** The 4 s timer lives in your app, while the token loop runs on the server. The server stops early only if it finds out you left *and* is built to stop.

---

### Chunked Structure & Dual Coding

#### 1. One request, one reply, one status code

**HTTP** is a shared set of rules for how programs send messages over a network. The client sends a **request**, and the server sends back a **response** (the reply).

```text
REQUEST
POST /v1/chat/completions            <- "here is some work", and where to send it
Content-Type: application/json       <- a header: a labelled setting about the message
{"model": "demo-8b", "messages": [...], "max_tokens": 200}    <- the body

RESPONSE
200 OK                               <- the status code
{ ... generated text ... }           <- the body
```

The body is written in **JSON**, a text format that looks much like a Python dictionary. `max_tokens` is the most output tokens you allow.

A **status code** is a three-digit number that summarizes what happened.

| Code | Name | Plain meaning | Sensible client move |
| --- | --- | --- | --- |
| **200** | OK | The request succeeded (for a stream: it was accepted) | Use the answer |
| **429** | Too Many Requests | *You* have used up your allowance for now | Wait, then resend; send less often |
| **503** | Service Unavailable | The *service* cannot take the work now (for example, overload or maintenance) | Wait, then retry, or use a backup service |

A 429 or 503 may include a `Retry-After` header saying how long to wait. It is not guaranteed. Exact rules for when each code is sent differ between services, so check the documentation.

#### 2. Streaming: deliver each piece as it is made

With **token streaming**, the server keeps one response open and sends text as the loop produces it. Many LLM services turn this on with `"stream": true` in the request body.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 215" width="100%" role="img" aria-label="Timeline comparing non-streamed and streamed replies (svg_diagram)">  
<title>Same generation, two delivery styles (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="8" y="18" font-weight="bold">Same work, two deliveries (svg_diagram)</text>  
<text x="8" y="79">Not streamed</text>  
<text x="8" y="139">Streamed</text>  
<rect x="120" y="62" width="480" height="24" fill="`#888888`" fill-opacity="0.25" />  
<rect x="600" y="62" width="10" height="24" fill="`#2f7ed8`" />  
<text x="130" y="79">no text yet</text>  
<text x="610" y="54" text-anchor="end">all 101 tokens at 6 s</text>  
<rect x="120" y="122" width="80" height="24" fill="`#888888`" fill-opacity="0.25" />  
<line x1="200" y1="134" x2="602" y2="134" stroke="`#2f7ed8`" stroke-width="24" stroke-dasharray="2 2" />  
<text x="200" y="114" text-anchor="middle">first token 1 s</text>  
<text x="610" y="114" text-anchor="end">last token 6 s</text>  
<line x1="440" y1="42" x2="440" y2="166" stroke="`#d9534f`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="440" y="36" text-anchor="middle">4 s total limit</text>  
<line x1="120" y1="174" x2="600" y2="174" stroke="currentColor" />  
<text x="120" y="194" text-anchor="middle">0 s</text>  
<text x="200" y="194" text-anchor="middle">1 s</text>  
<text x="280" y="194" text-anchor="middle">2 s</text>  
<text x="360" y="194" text-anchor="middle">3 s</text>  
<text x="440" y="194" text-anchor="middle">4 s</text>  
<text x="520" y="194" text-anchor="middle">5 s</text>  
<text x="600" y="194" text-anchor="middle">6 s</text>  
</g>  
</svg>

Read the two rows against each other. Both finish at **6 s**. Streaming changes *when the first text arrives* (1 s instead of 6 s), not how fast the model works.

A simplified view of what the streaming client receives:

```text
0.10 s   200 OK            <- status comes first, before the answer exists
1.00 s   data: "Paris"
1.05 s   data: " is"
  ...
6.00 s   data: [DONE]      <- end signal
```

Three facts follow from this trace:

- **200 does not mean "finished".** The status is sent before generation is done, so a stream can begin with 200 and still break halfway. Check for the end signal (`data: [DONE]` in OpenAI-style services).
- **The status may arrive before any token.** This example server sends it on accepting the request. Others send it later, around the first token.
- **Middle layers can spoil streaming.** A program between you and the server may hold the pieces back (**buffering**) and release them together. If a streamed reply shows up in one lump, look for this.

#### 3. Timeouts: the waiting side gives up

A **timeout** is a limit on how long one side will wait. When it expires, that side stops waiting and reports an error. Two kinds are easy to confuse:

- **Total limit:** "The whole reply must be done within 4 s."
- **Silence limit** (often called a *read* or *idle* timeout): "Never go more than 4 s without receiving *something*." This timer restarts whenever data arrives.

For the 101-token answer above:

| 4 s limit | Not streamed | Streamed |
| --- | --- | --- |
| **Total** | Error at 4 s, no text | About 61 tokens, then error at 4 s |
| **Silence** | Error at 4 s, no text | Completes at 6 s |

Where 61 comes from: the first token, plus $3\text{ s} \times 20 \text{ tokens/s} = 60$ more.

A library setting named `timeout` may mean either kind. In Python's `requests` library, for example, it limits silence, not total time.

##### Worked example: which timer fires?

Streaming is on. The status arrives at 0.1 s and the first token at 3 s. The server then makes 25 tokens/s, for 201 tokens in all. The client has a 2 s silence limit and a 10 s total limit.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. When would it finish? | $3 + 200 \div 25 = 11$ s | Tells us whether the total limit is a threat |
| 2. When does the silence timer fire? | $0.1 + 2 = 2.1$ s | The next data is due at 3 s, which is too late |
| 3. Which limit fires first? | 2.1 s is before 10 s | The first expired timer ends the wait |
| 4. What does the client see? | 200, **zero tokens**, timeout error | 200 promised only that the request was accepted |

Now raise the silence limit to 5 s. That problem disappears, but the 10 s total limit still cuts the answer before 11 s. You would need to raise both limits to receive everything.

> [!question] Faded example: you finish it  
> Streaming is on. The status arrives at 0.1 s and the first token at 2 s. The server makes 10 tokens/s, for 101 tokens in all. The silence limit is 3 s and the total limit is 8 s.
>
> Step 1 is done for you: the full answer would finish at $2 + 100 \div 10 = 12$ s.
>
> Which timer fires, when, and how many tokens has the client received?

> [!check]- Answer & Why
>
> - **Silence timer: never fires.** The longest gap is 1.9 s (from 0.1 s to 2 s), under 3 s. Later gaps are 0.1 s.
> - **Total timer: fires at 8 s**, before the 12 s finish.
> - **Tokens received: about 61.** That is the first token plus $(8 - 2) \times 10 = 60$.
>
> Why: tokens arriving steadily keep resetting the silence timer, but nothing resets the total timer.

##### Giving up is not the same as stopping the server

A client can close its connection, but the server must *notice* and *act on it*. A middle layer may keep its own connection to the server open. Here is a trace where nobody tells the model to stop:

```text
time     where    event
 0.0 s   client   sends request (max_tokens = 500)
 1.0 s   server   first token ready, then 20 tokens/s
 4.0 s   client   TIMEOUT: shows error, closes connection
 4.0 s   client   retries (a brand-new request)
 ...     server   still generating the FIRST request
26.0 s   server   first request reaches 500 tokens
```

The client read none or about 61 of those tokens (depending on streaming). At least $500 - 61 = 439$ tokens were GPU work that nobody read, and the retry adds the same work again.

If the server *does* detect the disconnect and stops, most of that waste is avoided. Do not assume either behavior. Test it: disconnect on purpose and check whether the server's logs or GPU activity show generation continuing.

#### 4. Replicas behind one address

A **replica** is one of several identical copies of the model server. Clients use **one address**, and a front door (a **load balancer**) passes each request to one replica.

```mermaid
flowchart LR
    C["Client app"] -->|"request to one address"| F["Front door (load balancer)"]
    F -->|"request A"| R1["Replica 1: own GPU, own weights"]
    F -->|"request B"| R2["Replica 2: own GPU, own weights"]
    F -.->|"skipped"| R3["Replica 3: down"]
    F -.->|"429: caller over allowance"| C
    F -.->|"503: no replica can take it"| C
```

The dashed arrows back to the client show typical cases. A replica itself can also be the source of an error code.

| Fact | Consequence |
| --- | --- |
| Each replica loads its own weights | 16 GB of weights on 3 replicas takes 48 GB of VRAM for weights alone |
| One request normally goes to one replica | More replicas serve more requests, but do not speed up one answer |
| Same address, possibly a different machine | A retry may land on a healthy replica |
| A retry is a new request | A broken stream does not normally resume; generation starts over |

A **gateway** is a front door with extra rules, such as sending work to a backup model after a 503. This is called a **fallback**.

---

### Discriminative Contrast

**What did the client learn?**

| Confusable pair | First | Second | How to tell them apart |
| --- | --- | --- | --- |
| 429 vs 503 | Your allowance is used up | The service cannot take work | Ask: is the limit on *me*, or is the trouble *there*? |
| 503 vs client timeout | The server answered "not now" | Your app stopped waiting | A 503 is a reply with a code. A timeout before any reply has **no code** |
| 200 whole vs 200 streamed | Comes with the complete body | Comes before the body is complete | For streams, look for the end signal |

**What actually changes?**

| Tempting belief | What is true |
| --- | --- |
| "A streamed reply arrives all at once when generation finishes." | Pieces arrive during generation. One lump suggests streaming is off or something is buffering. |
| "Streaming makes the model faster." | The first text arrives sooner; the finish time is about the same. |
| "If the client gives up, the server stops." | Only if the server learns of it and is built to stop. |

---

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Triage three reports  
> For each, say what happened and name one next move.
>
> - **A:** status 429, `Retry-After: 12`
> - **B:** no status code, error after 30 s
> - **C:** status 200, 40 tokens, connection drops, no `[DONE]`

> [!check]- Answer & Why
>
> - **A:** You are over your allowance. Wait at least 12 s before resending, and reduce how often you send. Retrying immediately ignores the server's instruction.
> - **B:** Your timer expired with no reply. Find out whether the server was still working, and check what kind of limit the 30 s is. There is no status because no response arrived.
> - **C:** The request was accepted but the stream broke. Treat the text as partial. The 200 was sent before the failure, so it could not report it.

> [!question] 2. Predict both timelines  
> The first token is ready at 1.5 s. The server then makes 40 tokens/s, for 201 tokens in all. When does the user see the first text and the full answer, with and without streaming?

> [!check]- Answer & Why  
> The finish time is $1.5 + 200 \div 40 = 6.5$ s.
>
|  | First text | Full answer |
| --- | --- | --- |
| Streamed | 1.5 s | 6.5 s |
| Not streamed | 6.5 s | 6.5 s |
>
> Streaming changes delivery, not generation speed.

> [!question] 3. Find the cost leak  
> A teammate says, "Our 5 s total limit protects the GPU bill." The app makes 3 attempts in total. Each asks for up to 300 tokens. A server needs 1 s for the first token, then makes 20 tokens/s. Assume every attempt produces all 300 tokens and the server never notices disconnects. What happens?

> [!check]- Answer & Why  
> Each attempt needs $1 + 299 \div 20 \approx 16$ s, so every one times out at 5 s. The servers still generate $3 \times 300 = 900$ tokens, and the user never gets a complete answer.
>
> The limit controls how long the **client waits**, not how much the **server generates**. Possible fixes: confirm the server stops on disconnect, set `max_tokens` to what you need, set a time limit that fits the expected answer, and restrict retries.

> [!question] 4. Would this help?  
> One user's answer takes 6 s. A teammate proposes going from 1 replica to 3 to get it in 2 s. The weights are 16 GB. Evaluate the plan.

> [!check]- Answer & Why  
> It would not give a 3× speedup. In the standard setup, one request runs on one replica, so that answer still takes about 6 s if the replica was otherwise free. The plan raises weight memory from 16 GB to 48 GB. It does help when many requests need serving, or when one replica fails.

---

### Retention Anchors

- **429:** *you* are over the limit. **503:** *the service* cannot take it.
- **Timeout:** *I* stopped waiting. It says nothing certain about the server.
- **200 on a stream:** started, not finished.
- **Streaming:** earlier first text, about the same finish.
- **Total limit** keeps counting. **Silence limit** restarts when data arrives.
- **Replicas:** more copies, more memory, not a faster single answer.

**Next:** you will use Python to read log files containing many request records like these.
