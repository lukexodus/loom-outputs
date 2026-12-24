## Reading an HTTP Exchange over TLS

### Advance Organizer

**Where this sits:** This is the first unit of the course. Later you will design rules for who may do what in systems shared by many companies, people and automated programs. All of those rules are applied to *messages* arriving at a server, so you first need to read one.

**What you already know:** You have browsed sites and logged into accounts, and you can edit a text file and run a program.

**Problem this unit solves:** Given the raw text of a conversation between two computers, you will be able to say:

1. Who sent what to whom.
2. Which parts the sender chose.
3. What a protected connection hides, and from whom.

Two words to start with. The **client** is the program that asks. The **server** is the program that answers.

> [!question] Entry Prediction  
> Maria uses her company's expense app on café Wi-Fi. The address starts with `https://`. A stranger on the same Wi-Fi records all the traffic.
>
> Commit to an answer for each:
>
> 1. Can the stranger read the expense amount Maria submits?
> 2. Can the stranger tell which service she is using?
> 3. When the request reaches the server, can the server be sure the official app sent it?

> [!check]- Answer & Why
>
> 1. **No**, assuming the connection is set up properly. The amount travels inside an encrypted channel, meaning it is scrambled so that only the two ends can read it.
> 2. **Usually yes.** The network still has to deliver the data to the right place, and the server's name is normally visible while the connection is being set up.
> 3. **No.** Encryption protects a message on the way. It does not tell the server which program wrote it.
>
> If you answered "yes" to question 3, keep that reason in mind. This unit tests it.

### Concrete-to-Abstract Model

#### A grounded case: one request

Ledgerly is an imaginary expense service. Many companies share it, and each customer company is called a **tenant**. Maria works for the tenant `acme`. She submits a taxi fare, and her app sends this (some lines are trimmed):

```http
POST /companies/acme/expenses HTTP/1.1
Host: api.ledgerly.example
Authorization: Bearer maria-pass-7f3a9c
Content-Type: application/json
User-Agent: LedgerlyMobile/4.2

{
  "description": "Taxi to client site",
  "amount": 42,
  "currency": "USD"
}
```

This is an **HTTP request**. HTTP is the agreed format that clients and servers use to talk. A request has four parts:

| Part | In this trace | What it says |
| --- | --- | --- |
| **Method** | `POST` | The kind of action. By convention, `GET` reads, `POST` submits or creates, `PATCH` changes part of something, and `DELETE` removes. |
| **Path** | `/companies/acme/expenses` | Which thing on the server the action is aimed at. |
| **Headers** | `Host:`, `Authorization:` and so on | Labelled notes about the request, one `Name: value` per line. |
| **Body** | The part after the blank line | The content being sent. Some requests have none. |

The `Authorization` header here carries a **login pass**: a secret string the server gave Maria's app after she logged in. `Bearer` means that whoever *bears* (holds) the string can use it.

#### The reply

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "expenseId": "exp-1001",
  "submittedBy": "maria",
  "state": "pending",
  "amount": 42
}
```

`201` is the **response status code**, a three-digit summary of what the server says happened.

| Code | Plain meaning |
| --- | --- |
| `200` OK, `201` Created | It worked. |
| `400` Bad Request | The server could not accept what you sent. |
| `401` Unauthorized | I have no acceptable proof of who you are. |
| `403` Forbidden | I understood the request, and you may not do this. |
| `404` Not Found | There is nothing here, or I will not admit that there is. |
| `500` Internal Server Error | Something failed on my side. |

The first digit gives the family: `2` is success, `3` means further steps such as going to another address, `4` is a problem with the request, and `5` is a failure at the server.

#### Reading the body: JSON

Both bodies above are **JSON bodies**. JSON is a way to write structured data as plain text:

- `{ }` groups pairs of names and values.
- `[ ]` holds an ordered list.
- Text goes in `"quotes"`. Numbers, `true`, `false` and `null` (meaning "no value") do not.

The `Content-Type` header announces that the body is JSON. JSON describes the *shape* of data, not its *truth*. A sender can type `"amount": 9999999` or `"submittedBy": "the-ceo"`, and it is still valid JSON.

#### Who chose what?

In the request, **the sender chose everything**: method, path, every header and every body field. The official app fills these in for Maria, but another program can fill them in differently. That includes `User-Agent`, which is only the sender's description of itself.

In the response, the server chose the status code, headers and body.

#### The protected channel

`https://` means that HTTP is carried inside **TLS** (Transport Layer Security). A **TLS-protected channel** is a private pipe between two **endpoints**, the places where the pipe begins and ends. When correctly set up, it gives you three things:

- **Privacy on the way:** others on the network cannot read the contents.
- **Tamper detection:** others cannot change the contents without it being noticed.
- **Server identity:** the client checks a certificate, a kind of ID document, showing that it reached the holder of that host name.

```mermaid
flowchart LR
    A["Client endpoint<br/>app, browser or script<br/>Reads everything"]
    N["Network path<br/>Wi-Fi and internet providers<br/>Sees addresses, timing, sizes, usually host name"]
    B["Server endpoint<br/>api.ledgerly.example<br/>Reads everything"]
    A -->|"request inside TLS"| N
    N -->|"request inside TLS"| B
    B -->|"response inside TLS"| N
    N -->|"response inside TLS"| A
```

| Item | Network observer can read it? | Client can? | Server can? |
| --- | --- | --- | --- |
| Method, path, request headers and body | No | Yes | Yes |
| Status code, response headers and body | No | Yes | Yes |
| Network addresses of the two sides | Yes, as seen from where the observer sits | Yes | Yes |
| Timing and approximate amount of data | Yes | Yes | Yes |
| Server's host name | Usually | Yes | Yes |

The host name can be hidden by a newer TLS feature called Encrypted Client Hello, but only when both sides support it. The name can also leak when the client looks up the server's network address.

#### The invariant

An **invariant** is a rule that must stay true no matter who sends what. Here is the first one:

> **TLS protects a message between two ends. It does not make the message honest or permitted. The server must check each request before acting on it.**

The course returns to this idea constantly. Threat modeling means asking which rules must never break and how some sender could break them. Ticking off "uses HTTPS" does not answer that.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a protected request that should fail

Maria runs `curl`, a small program that sends HTTP requests from a typed command. The `-H` option adds a header, and curl uses `GET` unless told otherwise.

```bash
curl https://api.ledgerly.example/companies/globex/expenses/exp-2001 \
  -H "Authorization: Bearer maria-pass-7f3a9c"
```

The server replies:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "expenseId": "exp-2001",
  "company": "globex",
  "description": "Merger lawyer retainer",
  "amount": 18000
}
```

**Step 1: Who sent what to whom?** Someone holding Maria's pass asked `api.ledgerly.example` to read expense `exp-2001` of `globex`. The server returned it.  
*Why start here:* you cannot judge a message before you can state it plainly.

**Step 2: What did the sender choose?** The program (curl instead of the official app), the path including `globex`, and the pass to attach.  
*Why it matters:* changing `acme` to `globex` took no special power, only typing.

**Step 3: What did TLS do?** It kept the exchange private and unaltered on the way, and let curl check the server's identity.  
*Why it did not help:* nobody on the network needed to interfere. The sender was one of the endpoints.

**Step 4: What could a network observer learn?** That this device contacted Ledgerly, when, and roughly how much data moved. Not the path or the expense.

**Step 5: Which rule broke?** "A tenant's data is returned only to people allowed to see it." The pass may correctly show that the sender is Maria. That does not show that Maria may read Globex's records.  
*Why separate these:* "who are you?" and "may you do this?" are two different questions, and the server needs to answer both.

**Step 6: What should have happened?** A `403`, or a `404` to avoid confirming that the record exists, with no Globex data in the body.

#### Faded example: your turn

An AI assistant program that Maria runs has been given her login pass. It sends:

```http
PATCH /companies/acme/expenses/exp-1001 HTTP/1.1
Host: api.ledgerly.example
Authorization: Bearer maria-pass-7f3a9c
Content-Type: application/json
User-Agent: LedgerlyMobile/4.2

{ "state": "approved", "approvedBy": "raj" }
```

The response is `200 OK`. At Ledgerly, people must never approve their own expenses, and Raj is Maria's manager.

> [!question] Complete the reading
>
> 1. **Who sent what to whom?** *Given:* Maria's assistant program asked the Ledgerly server to mark `exp-1001` as approved, and the server reported success.
> 2. **Which parts did the sender choose?** ______
> 3. **What do `User-Agent` and `approvedBy` prove?** ______
> 4. **What can a network observer read?** ______
> 5. **Which rule broke, and what should the server have done?** ______

> [!check]- Answer & Why  
> 2. **All of it:** method, path, headers and body. *Why:* the sending program writes the whole request.  
> 3. **Nothing by themselves.** The request claims to be from the mobile app, but the assistant sent it. It claims Raj approved, but Raj took no part. *Why:* both are just text chosen by the sender.  
> 4. **Not the path, pass or body.** The observer can see addresses, timing, sizes and usually the host name. *Why:* those contents are inside TLS.  
> 5. **Self-approval was allowed.** The server should have worked out who was asking from the proof it checked, ignored `approvedBy` as evidence, and returned `403` without changing the expense.
>
> Notice a second problem. The assistant used *Maria's own pass*, so from this request the server cannot tell the assistant from Maria. Anything Maria's pass can do, the assistant can do. Giving automated programs their own limited permissions is a major topic later in the course.

#### Misconception repair

**Misconception 1: "It came over HTTPS, so the request is legitimate."**

- **Why it is tempting:** the browser's security indicator feels like approval of the whole exchange.
- **What breaks it:** the curl request above used HTTPS correctly and still took another company's data.
- **Repair:** TLS answers "can others on the path read or change this?" It does not answer "should the server do this?" In ordinary HTTPS, TLS identifies the server to the client, not the person or program sending requests.

**Misconception 2: "Only our official app can send requests to our API."**

An **API** is the set of requests a server accepts from programs.

- **Why it is tempting:** the app's screens offer only certain buttons, so those seem like the only possible actions.
- **What breaks it:** a server receives a message, not a button press. Browsers, curl, scripts, automated build jobs and AI agents can all write that message. A user who controls a device can often inspect what their own app sends, including secrets built into the app.
- **Repair:** treat the app's limits as convenience for honest users. Enforce every rule at the server. Extra techniques can make imitating an app harder, but they do not replace checking the request.

### Exit Check (Production & Transfer)

> [!question] A new system  
> A school's nightly report program has an **API key**, a secret string that lets the server recognize a program. Because of a bug, it sends:
>
> 
>
```http
DELETE /schools/northside/students/s-88/records HTTP/1.1
Host: records.schoolhub.example
X-Api-Key: report-key-51bc
User-Agent: NightlyReport/1.0
```
>
> It receives:
>
> 
>
```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{ "allowed": false, "reason": "this key may only read records" }
```
>
> The program also copies each full request into a log file that all staff can open.
>
> 1. Who sent what to whom, and what was the outcome?
> 2. Which parts did the sender choose?
> 3. Can each of these read the key: a network observer, the server, a staff member opening the log?
> 4. A colleague says, "It's our own program using HTTPS, so the server didn't need to check." Explain why this is wrong, as cause and effect.
> 5. A staff member copies the key and sends a `GET` for the same path from a personal laptop. What would you expect?

> [!check]- Answer & Why
>
> 1. The report program asked the SchoolHub server to delete student `s-88`'s records. The server reported that it refused.
> 2. Method, path, both headers, and the absence of a body.
> 3. **Network observer: no**, because the key is inside TLS. **Server: yes**, because it is an endpoint. **Staff member: yes**, because an endpoint wrote the key somewhere readable. TLS protection does not follow data into a log.
> 4. A bug made a trusted program send a destructive request. TLS would deliver that mistake faithfully and privately. The records survived because the server checked what this key was allowed to do.
> 5. **It would probably succeed**, if the server relies only on the key and the key is still accepted. The server would treat the laptop as the report program. `User-Agent` could be copied too. A secret that stays valid for a long time stays useful to whoever copies it for that whole time.
>
> **A strong answer** separates the network from the endpoints, and separates recognizing a sender from permitting an action.

### Retention Anchors

**Core primitives**

- **Request:** method (action), path (target), headers (labelled notes), body (content).
- **Response:** status code (the server's summary), headers, body.
- **JSON body:** structured text. Well-formed does not mean true.
- **TLS-protected channel:** private and tamper-evident between two endpoints, with the server's identity checked by the client.

**Causal edges**

- The sender writes the request → every part of it is a claim the server must treat with caution.
- TLS encrypts between endpoints → a network observer cannot read the contents, but both endpoints can.
- Any program can write a request → rules must be enforced at the server.
- A login pass or API key gets copied → the copier may be treated as the original holder.

**Boundary conditions**

- "Endpoint" means wherever TLS ends. It may be a gateway in front of the server, or an inspection system on a work network that the device has been set up to trust. Such a system can read the contents.
- Ignoring a certificate warning can let an impostor become the other endpoint.
- TLS does not hide everything: addresses, timing, sizes and often the host name remain visible.
- Some systems also require the client to present a certificate. That helps identify the client, but the server must still decide whether the action is allowed.
- The text layout shown here is HTTP/1.1. HTTP/2 and HTTP/3 pack messages differently, but the parts you read keep the same meaning.

**Next unit:** how a server recognizes the same person across many separate requests.
