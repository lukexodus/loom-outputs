## Status codes and what they promise

### Advance Organizer

You are in Chapter 13, on how HTTP carries meaning. You already know that a **method** (GET, POST, PUT, and so on) says what the client wants done, and that methods are labeled *safe* (no change to the server), *idempotent* (doing it twice has the same effect as once), and *cacheable*. This unit covers the other half of the exchange: the first line of the reply.

That first line holds a three-digit **status code**. The code is a compact promise about what happened and what the client should do next. Read it wrongly and you make bad decisions, such as retrying a payment that may have already gone through, or hunting for a bug in the wrong machine.

Three terms first:

- **Origin**: the server that owns the resource and runs the application that produces the real answer.
- **Intermediary**: any machine in the middle that receives your request, passes it to the next machine, and passes the reply back.
- **Upstream**: the next machine toward the origin, from the point of view of whoever is speaking.

> [!question] Entry Prediction  
> You press "Pay" on a web form, which sends a POST. The browser shows **502 Bad Gateway**. Suppose the application on the origin has completely crashed and is not running at all.
>
> 1. Which machine wrote the words "502 Bad Gateway"?
> 2. Should you press "Pay" again right away?

> [!check]- Answer & Why
>
> 1. An **intermediary** wrote it. A crashed application cannot send any reply, so some other machine must have spoken on its behalf.
> 2. Not right away. The crash may have happened before or after the payment was recorded, and you can't tell which. POST is not idempotent, so a blind repeat could charge you twice. Check first, for example by looking at your order history.

### Concrete-to-Abstract Model

**Concrete case.** A records portal receives `GET /records/42`. Here are five different first lines it might send back:

```
HTTP/1.1 200 OK
HTTP/1.1 301 Moved Permanently
HTTP/1.1 404 Not Found
HTTP/1.1 500 Internal Server Error
HTTP/1.1 504 Gateway Timeout
```

The first digit is the **class**. It answers "is anyone in trouble, and who?" before you read anything else.

| Class | Name | What it promises | Likely responsible | Typical next move |
| --- | --- | --- | --- | --- |
| 1xx | Informational | Interim note; the final answer is still coming | Nobody | Keep waiting |
| 2xx | Success | The request was understood and handled at the HTTP level | Nobody | Use the result |
| 3xx | Redirection | The answer is elsewhere | Nobody; the server is giving directions | Follow the new URL |
| 4xx | Client error | The request, as sent, cannot be fulfilled | The sender | Fix the request; repeating it unchanged will fail again |
| 5xx | Server error | The request looked valid but the server side failed | The server side, which may be an intermediary or the origin | Maybe retry, but only if the method is safe or idempotent |

A 4xx points at the *request*, such as a bad URL or missing permission. A 5xx points at the *machinery*. Common examples are 400 (malformed request), 401 (identity not proven), 403 (identity known but not allowed), 404 (no such resource), and 405 (method not allowed on this resource).

### Redirects: where to go and with which method

A 3xx reply carries a `Location` header, an ordinary `name: value` line giving the new URL. Two questions separate the codes: is the move **permanent** or **temporary**, and must the client **keep the method and body** when it follows?

| Code | Move | Method on the follow-up request |
| --- | --- | --- |
| 301 Moved Permanently | Permanent | Not guaranteed; many clients turn POST into GET |
| 302 Found | Temporary | Not guaranteed; same history |
| 307 Temporary Redirect | Temporary | **Must** repeat the same method and body |
| 308 Permanent Redirect | Permanent | **Must** repeat the same method and body |
| 303 See Other | Result lives elsewhere | **Always** fetch the new URL with GET |

301 and 302 are older codes whose method rules were never pinned down, and clients developed inconsistent habits. 307 and 308 are the strict versions of 302 and 301. For a GET the choice rarely matters. For a POST or PUT it decides whether the body survives the trip. Because a repeated POST is not idempotent, a client should be careful about re-sending one to a new place without the user knowing.

### Who speaks when something breaks

```mermaid
flowchart LR
  C["Client"] -->|"request"| M["Intermediary"]
  M -->|"forwarded request"| O["Origin application"]
  O -->|"its own answers: 2xx, 3xx, 4xx, 500"| M
  M -->|"relays the answer"| C
  M -.->|"no valid or timely answer from upstream: 502, 504"| C
  M -.->|"cannot take the work right now: 503"| C
```

| Code | Meaning | Typical speaker |
| --- | --- | --- |
| 500 Internal Server Error | The application hit an unexpected failure | Origin |
| 502 Bad Gateway | I forwarded your request and got an invalid answer, or no connection | Intermediary |
| 503 Service Unavailable | I am temporarily unable to handle requests (overload or maintenance) | Either |
| 504 Gateway Timeout | I forwarded your request and gave up waiting | Intermediary |

**Spiral link (ICMP, ch05.it07).** You have seen this pattern at the network layer. A "time exceeded" message came from a *router in the middle*, while an echo reply came from the *destination*. Who speaks tells you where to look. HTTP works the same way, except the status line does not name its speaker. You infer the speaker from the code. Later units give you more clues.

### Worked -> Faded Practice + Misconception Repair

**Worked example.** A client sends `POST /orders` with a body and receives `504 Gateway Timeout`.

1. **Class:** 5xx. The request was probably fine, so the problem is on the server side.
2. **Speaker:** 504 means a machine *acting as a gateway* gave up waiting for its upstream. So an intermediary spoke, not the application.
3. **What is unknown:** The origin may have crashed, may be slow, or may have finished the order *after* the intermediary stopped waiting. The client cannot tell which.
4. **Next move:** POST is not idempotent, so a blind retry might create a second order. Look up whether the order exists, then retry only if it does not.

Now you try the next one.

> [!question] Faded Step  
> A client sends `PUT /profile` with a JSON body and receives `307 Temporary Redirect` with `Location: https://new.example/profile`.
>
> 1. Class: ______ . Anyone at fault? ______
> 2. The follow-up request uses method ______ , body ______ , and URL ______ .
> 3. Is it safe to repeat the request automatically? Why? (Hint: refresher above.)

> [!check]- Answer & Why
>
> 1. 3xx; nobody is at fault, the server is giving directions.
> 2. Method **PUT**, with the **same body**, to the new URL. 307 forbids changing the method, so the update is not silently turned into a GET that would discard your data.
> 3. Yes, reasonably. PUT is idempotent, so applying the same update twice leaves the same final state. If this had been a POST, the client would need more caution.

**Misconception 1: "200 means the business action succeeded."**

> [!question] Check  
> An API replies `200 OK` with the body `{"ok": false, "error": "insufficient funds"}`. Did the payment succeed? What did the 200 actually promise?

> [!check]- Answer & Why  
> No payment happened. The 200 promised only that the HTTP exchange worked: the request arrived, was understood, and a reply was produced. The application then chose to describe its own failure in the body. Some APIs do this, and the client must read the body to learn the business outcome. A status code gives the category of outcome, not the details.

**Misconception 2: "502 and 504 are always produced by the origin application."**

The refutation is a small thought experiment. Stop the application completely, then send a request. The client still gets `502`. A stopped program cannot write bytes, so a different machine, one that was still running, produced that reply. Strictly, any server can emit any code. But 502 and 504 are *defined* as reports about an upstream, so whoever sends them is acting as a gateway. A plain origin has no upstream to blame.

### Exit Check (Production & Transfer)

> [!question] Explain  
> A teammate sees `504` in the logs and says, "The application code is slow, so let's profile it." Explain why the 504 alone does not prove that. Name one test that would separate the possible causes.

> [!check]- Answer & Why  
> A 504 is the intermediary saying "I stopped waiting for my upstream." The application might be slow, but it might also be hung, unreachable from the intermediary, or even finished just after the intermediary gave up. The code names where the waiting ended, not why the answer was late. One discriminating test is to send the same request to the origin **directly**, bypassing the intermediary, and compare. If the direct request is fast, suspect the path between them. If it is also slow, profile the application. Another is to check whether the origin's own log shows the request arriving at all.

> [!question] Transfer  
> A script runs `POST https://example.org/api/items` with a JSON body and follows redirects. The server answers `301` with `Location: https://www.example.org/api/items`. Afterwards the script's items are never created, yet it sees `200 OK` and reports success. (a) What probably happened? (b) Which code should the server have sent, and why? (c) What can the script author do right now?

> [!check]- Answer & Why  
> (a) Many clients, curl with `-L` among them, historically switch POST to GET when following a 301. The follow-up was a bodiless GET to the new URL. It returned `200` with a list of items, so the script saw "success", but nothing was created. This is the 200 misconception from earlier, combined with a method change.  
> (b) **308 Permanent Redirect**. It says the move is permanent *and* requires the method and body to be repeated, so the POST would have reached the right place intact.  
> (c) Change the script to POST straight to the final URL, and check the *body* and the *status* instead of trusting any 200.

### Retention Anchors

- **Core primitives:** a status code is the first digit (the class) plus detail. The class tells you whether to wait, follow, fix the request, or suspect the server side. A redirect carries a `Location` and has two properties: permanent or temporary, and method kept or not.
- **Causal edges:**
  - A 4xx means the request itself must change, so repeating it unchanged fails again.
  - A 5xx may be transient, but a retry is only safe when the method is safe or idempotent. This is why 504 on a POST needs a check, not a repeat.
  - 307 and 308 preserve the method. 301 and 302 do not guarantee it, and 303 always becomes GET.
  - 502 and 504 are reports about an upstream, so they come from a gateway-acting machine, not from a dead application.
- **Boundary conditions:**
  - A 200 promises success at the HTTP level only, so the body may still say "failed".
  - The status code does not name its speaker. The speaker is an inference, and a later unit gives you more clues.
  - 503 can come from either an intermediary or the origin.
  - 4xx blames the request as sent, but the "fault" can sit in stale server state, for example a 404 for a resource that was just removed.
