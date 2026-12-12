## Networks, nodes, links, and protocols

### Advance Organizer

This is the first unit of the Networking series. Later units follow one web page from your keyboard to a distant machine and back, name each step, and show how to find where a step went wrong. Before any step can be named, you need three things:

- **The cast:** nodes, links, and paths.
- **The rulebook:** what a protocol is and what it must contain.
- **The parts played:** client, server, and peer.

The problem this solves is that a wire or radio signal only carries bits. Whether those bits are a request or noise, who speaks first, and what silence means are all agreements that someone must write down.

Two refreshers from earlier units:

- **State machines (ch00.it08):** behavior over time is described as *states*, *events*, and *transitions*, usually in a table.
- **Interfaces and contracts (ch00.it09):** a contract states what each side promises, without exposing how the promise is kept.

A protocol is a contract between two machines, and we will write one as a state table.

> [!question] Entry Prediction  
> Program A must ask Program B, on another machine, for the current time in seconds. The only thing joining them is a cable that carries bytes, and the two programs were written by strangers who never spoke. Before reading on, list at least three things that could go wrong even though the cable works perfectly.

> [!check]- Answer & Why  
> Likely failures:
>
> 1. **A's bytes are unreadable to B.** Is the request text or binary? Is a number sent as characters or as 4 bytes, and in which byte order? Where does one message end and the next begin?
> 2. **B reads the bytes but cannot tell what A wants.** Does "TIME" mean "send the time" or "set the time"?
> 3. **Both speak at once, or both wait.** No rule says who goes first.
> 4. **B never answers and A waits forever.** No rule says how long to wait or what to do afterward.
>
> The cable only moves bits. Everything else is agreement, and these four failures are exactly the four things a protocol must specify.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two walkie-talkies

Alice and Bob hike on different hills with walkie-talkies. Within a minute they invent rules without noticing:

- They speak the same language, and a message is one spoken sentence.
- "Over" means "I'm finished, your turn." Only one person talks at a time.
- "Bring rope" is a request, and "Copy" means "I understood."
- If Alice hears nothing for ten seconds after a question, she says "Bob, are you there?" and after two tries assumes the radio is dead.

Each rule is an agreement both sides rely on. Without any one of them, the radio still works but the conversation does not.

#### Representational: nodes, links, paths, and who runs what

Three terms, defined once:

- A **node** is any device or program that can send and receive messages, such as a laptop, a phone, a web-server machine, or a router. A *message* here means a run of bytes sent as one unit with one purpose.
- A **link** is a direct connection that carries bits between nodes with nothing in between: a cable, a fiber, or a Wi-Fi radio connection.
- A **path** is an ordered chain of links from one node to another, passing through intermediate nodes.

A *network* is a set of nodes and links managed together by one operator. The picture below shows what happens when you fetch a page from a university site:

```mermaid
graph LR
  subgraph HOME["Home network (you run it)"]
    L["Laptop"] --- HR["Home router"]
  end
  subgraph ISP["Provider network (the provider runs it)"]
    P1["Provider node A"] --- P2["Provider node B"]
  end
  subgraph UNI["University network (campus IT runs it)"]
    UR["Campus router"] --- S["Web server"]
  end
  HR --- P1
  P2 --- UR
```

A *router* is a node that sits on the edge of two networks and passes messages between them. The path from Laptop to Web server runs through six links, and three different organizations own the equipment along it.

### First-Principles Mechanism & Misconceptions

#### What a protocol must specify, and what breaks without each part

A **protocol** is an agreed rulebook for a conversation between nodes. It must pin down four things, which fall into three groups:

| Part | Group | Question it answers | Failure if missing |
| --- | --- | --- | --- |
| **Format** | syntax | How are bytes arranged into fields, and where does a message end? | Receiver cannot parse (wrong byte order, no delimiter) |
| **Meaning** | semantics | What does each message ask or state? | Parsed fine, then misread ("TIME" = get or set?) |
| **Order** | timing | Who may speak when, and what reply is expected? | Both talk at once, or both wait |
| **Timeouts** | timing | How long to wait before treating silence as an event? | Waiting forever on a lost message |

The causal reason is that machines cannot guess. Each node runs its own program with its own private memory, so the only shared knowledge is what the protocol states.

#### Roles in one conversation

A **client** is the node that starts a request/response conversation by sending the first message. A **server** is the node that waits and answers. A **peer** conversation is one where both sides may start, answer, and carry equal roles. A role belongs to the conversation, not to the machine.

#### Misconception 1: "The Internet is one big network"

> [!question] Predict → Refute  
> You fetch a page from a university site while on home Wi-Fi. How many separately operated networks does the path cross, and who decides the rules inside each?

> [!check]- Answer & Why  
> At least three (home, provider, university), as in the diagram above, often more. Each operator decides its own equipment and internal rules. **Repair:** the Internet is a *network of networks*. They are joined not by common ownership but by a small set of shared protocols at the borders, which later units name and open up. When the diagram shows one path, it hides many independent decision-makers.

#### Misconception 2: "Client and server are kinds of machine"

> [!question] Predict → Refute  
> A web-server machine receives your page request. To build the page, it asks a database machine for data. Is the web-server machine a client or a server?

> [!check]- Answer & Why  
> It is both, in two different conversations. For your browser it is the server, because it waits and answers. For the database it is the client, because it starts the request. **Repair:** ask "who started *this* conversation?" and never "what kind of hardware is it?" Your own laptop is a client when it fetches pages and a server if a friend downloads a file from it.

### Worked Example: Writing a Toy Protocol

We write the **TIME protocol** step by step. Assume the client already knows how to reach the server, since how it finds it is a later topic.

**Step 1, Format.** The client sends the text `GET TIME` followed by one LF byte. The server replies `OK <n>` followed by LF, where `<n>` is decimal digits, or the line `ERR` followed by LF. We choose text lines because ASCII is readable in a terminal and delimiter framing (LF) is simple. `GET TIME` plus LF is 3 + 1 + 4 + 1 = 9 bytes, and a reply such as `OK 1797033600` plus LF is 14 bytes.

**Step 2, Meaning.** `GET TIME` asks for the server's clock, in seconds since a fixed starting date. `OK n` carries that value. `ERR` means "I understood nothing."

**Step 3, Order.** The client speaks first, the server answers exactly once per request, and neither sends anything unprompted. This gives each side a clear turn, like "over."

**Step 4, Timeout.** Distance sets the floor. Suppose the link is 3,000 km long and signals travel at about 200,000 km/s:

$$
t = \frac{d}{v} = \frac{3000}{200000} = 0.015\ \text{s one way, so 0.030 s there and back.}
$$

Sending 14 bytes at 1 Mbit/s adds $112 / 1{,}000{,}000 \approx 0.0001$ s, which is negligible. We add generous slack for the server's own work and choose a **2 s timer**. Too short and healthy conversations are declared dead, and too long and failures take forever to notice.

#### The client as a state table

| State | Event | Action | Next state |
| --- | --- | --- | --- |
| IDLE | application asks for the time | send `GET TIME`+LF, start 2 s timer | WAITING |
| WAITING | `OK n` arrives | stop timer, give `n` to the application | DONE |
| WAITING | `ERR` arrives | stop timer | FAILED |
| WAITING | timer expires | give up | FAILED |
| FAILED | `OK n` arrives late | ignore it | FAILED |

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> WAITING: app asks, send request, start timer
  WAITING --> DONE: reply OK n
  WAITING --> FAILED: reply ERR
  WAITING --> FAILED: timer expires
  FAILED --> FAILED: late reply ignored
```

#### Tracing three runs

| Run | What happens | End state |
| --- | --- | --- |
| A: normal | Reply arrives at 0.04 s, inside the timer | DONE |
| B: request lost | Nothing arrives, the timer fires at 2 s | FAILED |
| C: reply slow | The reply would arrive at 3 s, but the timer fired at 2 s, so the client is already FAILED and ignores it | FAILED |

Runs B and C look identical to the client until the end. A timeout is a *decision made under uncertainty*. It does not prove that anything was lost, and the table must say what to do with late arrivals.

### Faded Examples

> [!question] Faded Example 1: add one retry  
> Extend the client so that after the first 2 s timeout it resends the request once and waits another 2 s before giving up. Use states IDLE, WAIT1, WAIT2, DONE, FAILED. Fill in the missing rows:
>
| State | Event | Action | Next |
| --- | --- | --- | --- |
| IDLE | app asks | send request, start 2 s timer | WAIT1 |
| WAIT1 | `OK n` arrives | stop timer, deliver `n` | DONE |
| WAIT1 | timer expires | **?** | **?** |
| WAIT2 | `OK n` arrives | **?** | **?** |
| WAIT2 | timer expires | **?** | **?** |
>
> Then explain why resending is safe for *this* protocol.

> [!check]- Answer & Why
>
> - WAIT1, timer expires: resend `GET TIME`+LF, start a new 2 s timer → WAIT2.
> - WAIT2, `OK n` arrives: stop timer, deliver `n` → DONE.
> - WAIT2, timer expires: give up → FAILED.
>
> In WAIT2 the arriving reply might answer the first request (it was slow) or the second, and the client cannot tell which. That is harmless here because asking for the time twice changes nothing. A request such as "ADD 1 TO COUNTER" would be applied twice, so a protocol with retries must consider whether its requests can safely repeat.

> [!question] Faded Example 2: the server's table  
> Write the server's state table. It has one state, LISTENING, and these events: (a) a complete line `GET TIME`+LF arrives, (b) a complete line with any other content arrives, (c) some bytes arrive but no LF has yet. State the action and next state for each.

> [!check]- Answer & Why
>
> - (a) Send `OK <current time>`+LF → LISTENING.
> - (b) Send `ERR`+LF → LISTENING.
> - (c) Keep the bytes in a buffer and do nothing → LISTENING.
>
> Case (c) exists because the format frames messages by the LF delimiter. The server cannot act until it sees the delimiter, so a partial line is not yet a message. The server never leaves LISTENING, since it keeps no per-conversation memory.

### Contrasting Cases

|  | **Case A: browser fetches a page** | **Case B: video call between two phones** | **Non-example: a file of bytes on a USB drive** |
| --- | --- | --- | --- |
| Nodes and links | Laptop, many networks, web server (path of several links) | Two phones, possibly in different networks | A drive carried by hand; no exchange of messages |
| Roles | Browser = client, site = server | Peers: either can send, answer, or end the call. Apps often use a helper server first to introduce the two phones, so one product can mix roles | None |
| Format | Text lines ending in CR+LF, e.g. `GET /hello.txt HTTP/1.1` | Mixed control and media messages | A file format fixes layout of the bytes |
| Meaning | `GET` = send me this item | "I'm ready," "here is audio," "hang up" | Meaning of fields, but no requests or replies |
| Order | Client speaks first, server replies | Both talk continuously | None, since nothing is sent back and forth |
| Timeout | Servers typically close a conversation that stays silent too long (the limit is a configuration choice) | Call is dropped after enough silence | None |

Case A, read at the byte level, is just a few lines:

```
GET /hello.txt HTTP/1.1␍␊
Host: example.org␍␊
␍␊
```

You do not need to decode every field yet. Notice only that it has a format (lines, CRLF), a meaning (`GET`), and an order (request first). Later units take it apart.

The non-example shows why a format alone is not a protocol. A file layout answers "what do these bytes mean?" but defines no conversation: no turns, no replies, no timer. Likewise two nodes joined by a working cable but with no shared protocol have a *link* and still have no *communication*.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Name the four things a protocol must specify. For each, describe one concrete failure that occurs when it is missing.

> [!check]- Answer & Why  
> **Format**: the receiver cannot parse the bytes or find where a message ends (e.g. no delimiter or length). **Meaning**: parsed fields are misread (e.g. "TIME" taken as "set the clock"). **Order**: both sides send at once or both wait. **Timeouts**: one side waits forever for a message that was lost, so the conversation never finishes or fails cleanly. Machines share no knowledge except what the protocol states, so every missing part becomes a guess.

> [!question] 2. Discrimination  
> A teammate says: "The database box is a server and the laptop is a client, so the web-server machine in the middle is just a server." Evaluate this. Then label the role of each node in each of the two conversations: (browser ↔ web server) and (web server ↔ database).

> [!check]- Answer & Why  
> The claim is wrong, because roles belong to conversations, not machines. In (browser ↔ web server): browser = client, web server = server. In (web server ↔ database): web server = client, database = server. The middle machine plays both roles at once. Deciding by who *started this conversation* resolves it.

> [!question] 3. Novel transfer  
> Design a **LEN protocol**: the client sends `LEN <text>`+LF and the server replies `OK <n>`+LF, where `n` is the number of bytes in `<text>`. Give the client's state table with one 1 s timer and no retry. Then name one problem that arises if `<text>` itself contains an LF byte, and one fix.

> [!check]- Answer & Why  
> Table: IDLE, app asks → send request, start 1 s timer → WAITING. WAITING, `OK n` → deliver `n` → DONE. WAITING, timer expires → FAILED. FAILED, late `OK` → ignore → FAILED.  
> Problem: the server treats the first LF it sees as the end of the message, so the request is cut short and the rest is read as a second, broken message. Fixes: *escape* LF inside the text (and escape the escape character), or *length-prefix* the text so the receiver knows how many bytes to read regardless of content. This is the same framing trade-off from the earlier byte-level units, now seen as a protocol design choice.

> [!question] 4. Spiral link  
> The server now sends the time as a 4-byte big-endian binary integer instead of text. The value 1797033600 is less than $2^{32} = 4{,}294{,}967{,}296$. What must the *format* part of the protocol now state that the text version did not need? Why does the LF delimiter become unnecessary?

> [!check]- Answer & Why  
> It must state the **byte order** (big-endian, i.e. network byte order) and the **fixed width of 4 bytes**, because a receiver given the bytes cannot otherwise tell which end is most significant. In the text version, the digits spell the number itself, so byte order was never an issue. The delimiter is unnecessary because framing is now by fixed size: the receiver reads exactly 4 bytes after any header fields. The value fits because it is below $2^{32}$.

### Retention Anchors

**Lean primitives**

- **Node:** a device or program that sends and receives messages.
- **Link:** a direct connection between nodes.
- **Path:** an ordered chain of links through intermediate nodes.
- **Network:** nodes and links managed together by one operator.
- **Protocol:** an agreed rulebook covering **format** (syntax), **meaning** (semantics), **order**, and **timeouts** (timing).
- **Client / server / peer:** roles in one conversation, not types of machine.

**Causal edges**

- Machines share no private knowledge, so every shared assumption must be written into the protocol.
- A working link gives movement of bits only, and the protocol gives those bits a conversation.
- A timeout turns silence into an event, but it is a decision made under uncertainty, so a late arrival needs a row in the table.
- A retry is safe only if repeating the request does no harm.

**Refuted misconceptions**

- *The Internet is one big network.* It is many independently run networks joined by shared protocols.
- *Client and server are kinds of machine.* They are roles per conversation, and one machine can hold both at once.
