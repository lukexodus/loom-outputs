## Names Before Connections: DNS Query Logs

### Advance Organizer

You can already read process records and cloud API records. This chapter adds network evidence, starting with the question a program often asks *before* it connects anywhere.

**Refresher:** an IP address picks out a machine's network interface, a port picks out a service on it, and a connection links a client to a listening server.

People and programs usually work with **domain names** such as `updates.example.com`, but connections are made to addresses. The **Domain Name System (DNS)** is the service that turns names into addresses. A record of those questions can tell an investigator which name led to a bare address, provided you know which questions the record misses.

> [!question] Entry Prediction  
> A sensor shows a process on host `web-09` connecting to `203.0.113.50`. The DNS log you have shows no lookup from `web-09` that returned that address. Which is justified?
>
> - (a) The program had the address written into it.
> - (b) The DNS log is broken.
> - (c) Neither can be concluded yet.

> [!check]- Answer & Why  
> **(c).** A written-in address is one possible explanation, but there are others: a saved copy of an earlier answer, a local file on the host, or a question sent to a different DNS service. A missing line does not mean the log is broken either. It records only what reached it and what it was set to keep.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three records from one moment

On host `web-07` (address `10.0.4.17`), a web application's shell runs `curl`, a command-line download tool. The records below are teaching examples; real products name fields differently.

**Record 1: Linux audit (two records sharing serial `8841`)**

```text
type=SYSCALL msg=audit(1798102931.204:8841): syscall=59 success=yes ppid=2210 pid=4471 auid=4294967295 uid=33 comm="curl" exe="/usr/bin/curl"
type=EXECVE  msg=audit(1798102931.204:8841): argc=3 a0="curl" a1="-s" a2="http://files.cdn-assets.example/a"
```

The audit time is 2026-12-24 09:02:11.204 UTC. The `auid` value shown means "unset": no login session started this process.

**Record 2: resolver query log**

```json
{"ts":"2026-12-24T09:02:11.219Z","client":"10.0.4.17","qname":"files.cdn-assets.example","qtype":"A","rcode":"NOERROR","answers":["203.0.113.50"]}
{"ts":"2026-12-24T09:02:11.220Z","client":"10.0.4.17","qname":"files.cdn-assets.example","qtype":"AAAA","rcode":"NOERROR","answers":[]}
```

**Record 3: eBPF sensor, connection attempt**

```json
{"ts":"2026-12-24T09:02:11.231Z","event":"connect","pid":4471,"start":"2026-12-24T09:02:11.204Z","daddr":"203.0.113.50","dport":80}
```

#### Representational: who asks whom

```mermaid
sequenceDiagram
    participant P as curl on web-07
    participant R as Resolver 10.0.0.2
    participant A as Authoritative server
    participant S as Server 203.0.113.50
    P->>R: Address for files.cdn-assets.example
    Note over R: No saved copy, so the resolver must ask
    R->>A: Same question
    A-->>R: 203.0.113.50, may be saved for 300 seconds
    R-->>P: NOERROR, 203.0.113.50
    Note over R: Query log line records this exchange with P
    P->>S: Connect to port 80
```

The diagram shortens one thing: a resolver may consult several servers before it reaches the right authoritative one.

#### The three ideas in the picture

**1. Resolver and authoritative server**

| Role | Job | Analogy to your records |
| --- | --- | --- |
| **Resolver** | Takes your machine's question, finds the answer on its behalf, and often saves it for reuse | The witness that wrote Record 2 |
| **Authoritative server** | Holds the official records for a domain (a branch of the name system, such as `example.com`) | The source the resolver consults |

The saved copy is called a **cache**. Each answer carries a **time to live (TTL)**: the number of seconds it may be reused. A TTL of 300 received at 09:02:11 runs out at 09:07:11.

**2. Query name, type, and answer**

- **Query name** (`qname`): the name being asked about.
- **Query type** (`qtype`): the kind of information wanted.
- **Answer**: the records returned. There may be none, one, or several.

| Type | Asks for |
| --- | --- |
| `A` | An IPv4 address (the dotted-number form) |
| `AAAA` | An IPv6 address (the longer, newer form) |
| `CNAME` | An alias: "this name stands for that other name" |
| `MX` | Which server receives mail |
| `TXT` | Free-form text |

**3. DNS response code** (`rcode`): the server's status for the lookup.

| Code | Plain meaning |
| --- | --- |
| `NOERROR` | The lookup was processed; the answer list may still be empty |
| `NXDOMAIN` | The name does not exist |
| `SERVFAIL` | The server could not complete the lookup |
| `REFUSED` | The server declines to answer this request |

#### Abstract: the invariant

A resolver log line is a witness statement with this shape:

> At time **T**, a client at address **H** asked me for type **Q** of name **N**. I replied with code **C** and answer **R**.

It does **not** say which process or user asked, whether a connection followed, or what was sent over it.

#### Worked example: join the three records

| Step | What you do | Why |
| --- | --- | --- |
| 1 | Read the process: PID 4471, parent 2210, user ID 33, arguments naming `files.cdn-assets.example` | The arguments give a candidate name. They are self-reported, so treat them as a claim. |
| 2 | Find resolver lines where `client` is `10.0.4.17`, the name matches, and the time is shortly after 09:02:11.204 | Host address plus name is the join key. The time window stops an unrelated older lookup from matching. |
| 3 | Read type, code, and answer: the `A` query returned `203.0.113.50`; the `AAAA` query returned nothing | This gives the address the program could use. The empty `AAAA` answer is not a failure. |
| 4 | Find a connection by PID 4471, with the same start time, to an address in the answer | PID plus start time pins the process. The destination ties it to the lookup. |
| 5 | Separate what was observed from what was inferred | A report must not claim more than its witnesses saw. |

**Observed:** `curl` started with that name in its arguments; `web-07` asked for the name; PID 4471 attempted a connection to the returned address.

**Inferred (strongly):** the lookup was made by PID 4471. The resolver line has no PID, so the link rests on name, address, and timing.

**Not shown:** whether the download succeeded or what file came back.

#### Faded example: you finish the join

```text
type=EXECVE ... argc=2 a0="python3" a1="/tmp/.u.py"          (same event: pid=5102)
```

```json
{"ts":"2026-12-24T09:14:03.101Z","client":"10.0.4.17","qname":"ntp.example.org","qtype":"A","rcode":"NOERROR","answers":["192.0.2.123"]}
{"ts":"2026-12-24T09:14:03.140Z","client":"10.0.4.17","qname":"api.telemetry-sync.example","qtype":"A","rcode":"NOERROR","answers":["198.51.100.23"]}
{"ts":"2026-12-24T09:14:03.152Z","event":"connect","pid":5102,"start":"2026-12-24T09:14:02.980Z","daddr":"198.51.100.23","dport":443}
```

> [!question] Faded Step  
> Which resolver line belongs with the connection? Is the link stronger or weaker than in the worked example, and why?

> [!check]- Answer & Why  
> The `api.telemetry-sync.example` line. Its answer matches the connection's destination, it comes from the same host, and it comes just before the connection. The link is **weaker**: the arguments contain no name, so nothing from the process itself points to that lookup. Another process on the host could have asked, and one address can serve several names. Report it as a likely association.

### First-Principles Mechanism & Misconceptions

#### Why the log has edges

A resolver can record only a question that **arrives at it**, and it keeps only what its logging feature is designed to keep. Every gap follows from one of those two conditions.

```mermaid
flowchart TD
    P[Program needs an address] --> Q{Where does it get one}
    Q -->|Written into command or code| X[No line in this resolver log]
    Q -->|Hosts file or cache on the host| X
    Q -->|Another DNS service| X
    Q -->|The logged resolver| R{Does logging keep this query}
    R -->|No| X
    R -->|Yes| L[Log line]
```

- **Written-in address:** there is no name to look up.
- **Answered on the host:** the hosts file (`/etc/hosts` on Linux) lists name-to-address pairs and is normally consulted before DNS. Some hosts also keep their own cache.
- **Another DNS service:** a program can question an outside resolver directly. **DNS over HTTPS** carries the question inside an encrypted web connection, usually on port 443.
- **Logging policy:** this varies by product. For example, Amazon's VPC Resolver (the default DNS service for a private cloud network in AWS) logs only unique queries, not those it can answer from its cache. A repeat from the same instance's network interface within the cache lifetime is not logged. [aws.amazon.com](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-query-logs.html)[docs.amazonaws.cn](https://docs.amazonaws.cn/en_us/Route53/latest/DeveloperGuide/resolver-query-logs.html)

#### Misconception: every lookup passes through the logged resolver

> [!question] Predict  
> An analyst writes: "The resolver log has no query for `files.cdn-assets.example` from `web-09`, so `web-09` never contacted that site." Is this sound?

> [!check]- Answer & Why  
> No. The log supports only "no logged query for that name from that address in the period searched." Contacting a site and asking this resolver about it are different events.

**Refute.** The audit record from `web-09` shows:

```text
type=EXECVE ... argc=4 a0="curl" a1="--resolve" a2="files.cdn-assets.example:80:203.0.113.50" a3="http://files.cdn-assets.example/a"
```

The `--resolve` option hands `curl` the address for that name and port. `curl` has no need to ask DNS.

**Repair.** Read silence as evidence only after checking the other routes: process arguments, the hosts file, connection records, lookups sent elsewhere, and what your resolver skips.

#### Two more boundaries

- **A log line does not prove a connection.** Software can look up a name and then do nothing with it.
- **`client` may not be the original host.** If an internal DNS server relays questions onward, the logged address can be the relay's. Check where in the chain your log is written.

This also shows a weakness of blocking by address alone. The same name can later return a different address, so a block on `203.0.113.50` may miss it. A block on the name at the resolver has its own limit: `--resolve` never asks.

### Contrasting Cases

| Case | Record | What it supports | What it does not support |
| --- | --- | --- | --- |
| Direct answer | `A`, `NOERROR`, `["192.0.2.10"]` | The resolver returned that address | That anyone connected |
| Alias | `A`, `NOERROR`, `["CNAME edge.example.net", "192.0.2.10"]` | The asked name stands for another name, which has that address | That the two names have the same owner |
| Empty answer | `AAAA`, `NOERROR`, `[]` | No record of this type was returned | That the name is missing |
| Missing name | `A`, `NXDOMAIN`, `[]` | The server replied that the name does not exist | That it never existed or never will |
| Failed lookup | `A`, `SERVFAIL`, `[]` | This attempt did not complete | Anything about whether the name exists |
| **Non-example** | A hosts file entry: `192.0.2.10 build.example.com` | The host has a local name-to-address mapping | That any DNS question was asked |

> [!question] Discriminate  
> Two lines have empty answers for `backup.example.net`: one says `NOERROR` (type `AAAA`), one says `NXDOMAIN` (type `A`), seconds apart an hour after an earlier successful `A` lookup. Do they tell the same story?

> [!check]- Answer & Why  
> No. `NOERROR` with an empty answer says the lookup was processed but returned no record of that type. `NXDOMAIN` says the name itself does not exist. Together they are inconsistent for one moment, so look for a change between them or a difference in which server answered. An earlier success does not override a later reply, because records can be changed or removed.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: what do a resolver and an authoritative server each do? Name two facts an incident responder might want that a resolver log line does not contain.

> [!check]- Answer & Why  
> The resolver takes the client's question and obtains the answer on its behalf, often reusing a saved copy. The authoritative server holds the official records for the domain. A query log line lacks the asking process and user, proof of a connection, and the content exchanged. It lacks them because the resolver only sees a question arrive from an address and sends back a reply.

> [!question] 2. Discrimination  
> A host asks for `repo.example.com` at 10:00:00 and gets `192.0.2.44` with TTL 600. At 10:04:00 the host connects to `192.0.2.44` again, and no second query is logged. Name the most ordinary explanation and one thing you would check before relying on it.

> [!check]- Answer & Why  
> The saved answer was still valid: 600 seconds lasts until 10:10:00. Check that something on the path actually caches (on the host, in the application, or at a resolver whose log skips cache hits). A TTL permits reuse; it does not prove that reuse happened. A written-in address would produce the same silence.

> [!question] 3. Novel transfer  
> At 14:00 an audit file-write watch shows a root process changing `/etc/hosts` on `db-02`. At 14:10 a program on `db-02` connects to `198.51.100.99`. The resolver log has no line returning that address. What is your leading hypothesis, and what would confirm or weaken it?

> [!check]- Answer & Why  
> **Hypothesis:** an entry added to the hosts file points a name at `198.51.100.99`, so no DNS question was needed. **Confirm** by reading the file (and preserving a copy) for that address, and by checking the program's arguments or code for the matching name. **Weaken** it if the file has no such entry and shows no sign of a later revert, or if the program contains the bare address. Also search earlier resolver lines and look for connections to other DNS services. The file change and the connection being close in time is a lead, not proof that one caused the other.

> [!question] 4. Spiral link  
> Treat a resolver line as a witness statement. What did the witness see directly? Why can it not tell you which port the program then used?

> [!check]- Answer & Why  
> It saw a question arrive from a client address and the reply it sent, with a time, name, type, code, and answer. An `A` or `AAAA` answer supplies an address only. The program chooses the port when it connects, so you need a connection record for that. A claim such as "it downloaded malware over port 80" goes well beyond this witness.

### Retention Anchors

**Primitives**

- **Resolver:** finds answers for clients. **Authoritative server:** holds the official records.
- **Query:** name plus type. **Reply:** response code plus zero or more answer records.
- **`NOERROR` + empty** is not **`NXDOMAIN`**, and neither is **`SERVFAIL`**.

**Causal edges**

- Question reaches the logged resolver **and** logging keeps it → a line exists.
- Name, client address, time, and answer → link a lookup to a connection.
- Saved or locally supplied address → a connection can occur with no new line.

**Refuted**

- "Every lookup passes through the logged resolver."
- "No line means no contact."
- "A line means a connection happened."

The next unit turns from the question about a name to records of the connections themselves.
