## DNS records and messages on the wire

### Advance Organizer

**Where you are.** In Chapter 10, DHCP handed your host the address of a DNS resolver, and the last unit showed how a recursive resolver walks root, TLD, and authoritative servers to answer a question. This unit opens that conversation and shows the actual bytes.

**Three refreshers you need:**

- **DNS hierarchy:** a name like `example.com` is answered by a chain of servers, and your host asks one recursive resolver to do the walking.
- **Text as bytes:** a message must say where one piece of data ends, by delimiter, by length prefix, or by fixed size.
- **Multi-byte integers:** numbers wider than one byte go on the wire in network byte order (big-endian, most significant byte first).

**The problem this unit solves.** "What is the address of `example.com`?" has to become a short byte string that any resolver can parse without guessing. The answer has to come back in a form that says what kind of fact it is (an address? an alias? a mail server?) and whether the lookup worked at all. By the end you should be able to hand-encode a query, decode a response from hex, write a small query-and-parse program, and pick the right record type for a job.

> [!question] Entry Prediction  
> A DNS query travels in one UDP datagram. The name `example.com` contains a dot, and the dot separates its parts (`example` and `com`). Using what you know about framing, how might the message mark where `example` ends and `com` begins? Also, which two pieces of information must the client put in the query besides the name?
>
> > [!check]- Answer & Why  
> > DNS does not store the dots. It writes each part (called a **label**) as a **length byte** followed by that many characters, and ends the name with a zero-length label. This is framing by length prefix, and it avoids the escaping problem a delimiter would create. Besides the name, the client must say which **type** of record it wants, because one name can hold several kinds of facts, and which **class**, which is always Internet (IN, value 1) in practice. A query must also carry an **ID** so the client can match the response to it. UDP keeps message boundaries but gives no ordering or reliability, so the program has to do its own matching.

---

### Concrete-to-Abstract Model

#### Concrete: a 29-byte query

Here is a complete query for the IPv4 address (type A) of `example.com`, as hex:

```
12 34 01 00 00 01 00 00 00 00 00 00 07 65 78 61 6d 70 6c 65 03 63 6f 6d 00 00 01 00 01
```

| Offset | Bytes | Meaning |
| --- | --- | --- |
| 0–1 | `12 34` | **ID**: a 16-bit number the client picks; the response echoes it |
| 2–3 | `01 00` | **Flags**: only the RD bit is set (see below) |
| 4–5 | `00 01` | QDCOUNT: 1 question |
| 6–7 | `00 00` | ANCOUNT: 0 answers (this is a query) |
| 8–9 | `00 00` | NSCOUNT: 0 authority records |
| 10–11 | `00 00` | ARCOUNT: 0 additional records |
| 12 | `07` | next label is 7 bytes long |
| 13–19 | `65 78 61 6d 70 6c 65` | ASCII `example` |
| 20 | `03` | next label is 3 bytes long |
| 21–23 | `63 6f 6d` | ASCII `com` |
| 24 | `00` | end of name |
| 25–26 | `00 01` | QTYPE = 1 (A) |
| 27–28 | `00 01` | QCLASS = 1 (IN) |

Every multi-byte number is big-endian, so QTYPE 1 is `00 01`, not `01 00`.

#### The flags word

The two flag bytes are 16 bits, and you extract fields with shifts and masks:

| Bit field | Name | Meaning |
| --- | --- | --- |
| top bit | **QR** | 0 = query, 1 = response |
| next 4 | Opcode | 0 for a normal query |
|  | **AA** | the answer came from the zone's own authoritative server |
|  | **TC** | **truncated**: the response did not fit, so ask again over TCP |
|  | **RD** | **recursion desired**: "please do the whole walk for me" |
|  | **RA** | **recursion available**: the server says it offers recursion |
| low 4 | **RCODE** | **response code**, the verdict on the lookup |

The query's `01 00` is `0x0100`, which is only RD. A typical response flags word is `0x8180`, which is QR, RD, and RA set with RCODE 0.

#### Representational: the message shape

```mermaid
flowchart LR
  H["Header (12 bytes)<br/>ID, flags, four counts"] --> Q["Question<br/>QDCOUNT entries"]
  Q --> AN["Answer<br/>ANCOUNT records"]
  AN --> AU["Authority<br/>NSCOUNT records"]
  AU --> AD["Additional<br/>ARCOUNT records"]
  H -. "counts tell the parser how many entries to read" .-> AN
```

#### Abstract: the invariant

> **A DNS message is a fixed 12-byte header followed by sections whose entry counts are in the header. Every name inside is self-delimiting.**
>
> A parser never searches for an end. It reads the counts, then reads exactly that many entries, and each name ends itself with a zero byte or a pointer.

#### The answer record and name pointers

Each answer entry is a **resource record** with these fields:

| Field | Width | Role |
| --- | --- | --- |
| NAME | variable | which name this fact is about |
| TYPE | 2 bytes | which kind of fact (table below) |
| CLASS | 2 bytes | 1 = IN |
| TTL | 4 bytes | seconds a cache may keep it |
| RDLENGTH | 2 bytes | byte count of RDATA |
| RDATA | RDLENGTH bytes | the fact itself |

Because the question already spelled out `example.com`, the answer does not repeat it. It writes a **pointer**, a 2-byte name whose top two bits are `11`. The remaining 14 bits are an offset into the message where the name already appears. For example, `c0 0c` is `0xC00C`. Masking off the top two bits (`& 0x3FFF`) gives offset 12, which is where the question's name starts. So the length-byte rule has a second case: a byte whose top two bits are `11` is a pointer, not a length.

---

### Record types and CNAME semantics

| Type | Value | Maps a name to | Choose it when you need |
| --- | --- | --- | --- |
| **A** | 1 | a 32-bit IPv4 address | to connect over IPv4 |
| **AAAA** | 28 | a 128-bit IPv6 address | to connect over IPv6 |
| **CNAME** | 5 | another *name* (an alias) | one name to be "just another name for" a second name |
| **NS** | 2 | the name of an authoritative server | to learn who answers for a zone |
| **MX** | 15 | a mail-server name plus a preference number | to find where email for a domain goes |
| **TXT** | 16 | free-form text strings | to publish a note, such as a verification token |

**CNAME in one rule.** A CNAME record says "this name is an alias; the real name is over there." The resolver takes the target name and restarts the lookup for the type it was originally asked. A name that has a CNAME should hold no other record types, since the alias is supposed to stand in for the whole name.

```mermaid
sequenceDiagram
  participant C as Client (ephemeral port)
  participant R as Resolver (port 53)
  C->>R: UDP query, ID 0x1234
  R-->>C: UDP response with TC=1 (truncated)
  C->>R: TCP connect to port 53
  C->>R: 2-byte length, then the same query
  R-->>C: 2-byte length, then the full response
```

**Transport.** Queries go to **UDP port 53**. This fits DNS: one question and one answer, each a single datagram, with no handshake before the first byte. The older UDP-size limit is 512 bytes of DNS message. If an answer won't fit, the server sets **TC** and the client retries over **TCP port 53**. TCP is a byte stream with no message boundaries, so DNS-over-TCP prefixes each message with a 2-byte length. That is framing by length prefix again. [Inference] Modern resolvers often avoid truncation by negotiating larger UDP sizes through an extension called EDNS0, which this unit leaves out.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: decode a response

The server answers our query with these 45 bytes:

```
12 34 81 80 00 01 00 01 00 00 00 00
07 65 78 61 6d 70 6c 65 03 63 6f 6d 00 00 01 00 01
c0 0c 00 01 00 01 00 00 01 2c 00 04 c0 00 02 0a
```

(The address is from a range reserved for documentation, standing in for a real one.)

1. **Header (bytes 0–11).** The ID `12 34` matches our query, so this is our answer. Flags `81 80` mean QR=1 (a response), RD and RA set, and RCODE = `0x80 & 0x0F`... more precisely the low 4 bits of `0x8180` are 0, so **NOERROR**. QDCOUNT=1 and ANCOUNT=1, so after the question exactly one record follows.
2. **Question (bytes 12–28).** The server echoes the question, so the client can confirm what was asked. It ends at offset 28.
3. **Answer name (`c0 0c`).** The top bits are `11`, so this is a pointer to offset 12, which holds `example.com`.
4. **TYPE and CLASS (`00 01`, `00 01`).** The record is type A, class IN.
5. **TTL (`00 00 01 2c`).** This is $0x012C = 300$ seconds, so any cache may reuse the answer for five minutes.
6. **RDLENGTH (`00 04`) and RDATA (`c0 00 02 0a`).** Four bytes is an IPv4 address: $192.0.2.10$.

#### The same logic as code

This Python reads the structure exactly as above. In `struct.pack`, `"!HHHHHH"` means "network byte order, six 2-byte unsigned integers."

```python
import socket, struct

def build_query(name, qtype=1, qid=0x1234):
    header = struct.pack("!HHHHHH", qid, 0x0100, 1, 0, 0, 0)
    question = b""
    for label in name.split("."):
        data = label.encode("ascii")
        question += bytes([len(data)]) + data      # length prefix + label
    question += b"\x00"                             # end of name
    question += struct.pack("!HH", qtype, 1)        # QTYPE, QCLASS=IN
    return header + question

def read_name(msg, pos):
    labels, end = [], None
    while True:
        n = msg[pos]
        if n == 0:                                  # end of name
            pos += 1
            break
        if n & 0xC0 == 0xC0:                        # pointer: top bits 11
            if end is None:
                end = pos + 2                       # parsing resumes after the pointer
            pos = ((n & 0x3F) << 8) | msg[pos + 1]
            continue
        labels.append(msg[pos + 1 : pos + 1 + n].decode("ascii"))
        pos += 1 + n
    return ".".join(labels), (end if end is not None else pos)

def parse_response(msg):
    qid, flags, qd, an, ns, ar = struct.unpack("!HHHHHH", msg[:12])
    rcode, tc = flags & 0xF, (flags >> 9) & 1
    pos = 12
    for _ in range(qd):                             # skip echoed question(s)
        _, pos = read_name(msg, pos)
        pos += 4                                    # QTYPE + QCLASS
    answers = []
    for _ in range(an):
        name, pos = read_name(msg, pos)
        rtype, rclass, ttl, rdlen = struct.unpack("!HHIH", msg[pos : pos + 10])
        pos += 10
        answers.append((name, rtype, ttl, msg[pos : pos + rdlen]))
        pos += rdlen
    return qid, rcode, tc, answers

def ask(name, qtype=1, server="1.1.1.1"):          # any recursive resolver you can reach
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.settimeout(2)                              # UDP will not retry for us
    sock.sendto(build_query(name, qtype), (server, 53))
    data, _ = sock.recvfrom(4096)
    return parse_response(data)
```

Two honest limits: `read_name` would loop forever on a hostile pointer cycle, so production code caps the number of jumps. For a CNAME, RDATA is itself an encoded name, so you call `read_name` at the RDATA offset rather than printing raw bytes.

#### Faded practice 1: encode a question

> [!question]  
> Complete the question section for an **MX** lookup of `mail.test`. The first label is filled in.  
> `04 6d 61 69 6c` `__ __ __ __ __ __` `__` `__ __` `__ __`  
> (ASCII hints: `t`=74, `e`=65, `s`=73.)
>
> > [!check]- Answer & Why  
> > `04 6d 61 69 6c | 04 74 65 73 74 | 00 | 00 0f | 00 01`. The second label `test` has 4 letters, so its length byte is `04`. The zero byte ends the name. MX is type 15, which is `0x000F`, and the class is still IN. The question is 15 bytes, so with the 12-byte header the query is 27 bytes. Only QTYPE differs from the A query.

#### Misconception 1: "A CNAME is an HTTP redirect"

|  | HTTP redirect | DNS CNAME |
| --- | --- | --- |
| Layer | application, inside an HTTP response | name lookup, before any connection exists |
| When | after connect and request | in the **resolve** phase, the first step of a web fetch |
| Who follows it | the browser issues a *new* request | the *resolver* restarts the lookup itself |
| Visible effect | the address bar can change | none; the client just receives the final address |

A CNAME never touches HTTP. By the time any HTTP request exists, the name has already been turned into an address.

#### Faded practice 2: two "no" answers

> [!question]  
> Two responses come back. Both have QDCOUNT=1 and ANCOUNT=0. Response X has flags `81 83`; response Y has flags `81 80`. Using RCODE values 0 = NOERROR, 2 = SERVFAIL, 3 = NXDOMAIN, decide what each says. Then say what a lookup of AAAA for a name that has only an A record would return.
>
> > [!check]- Answer & Why  
> > The low 4 bits of `0x8183` are 3, so X is **NXDOMAIN**: the name does not exist at all, for any type. The low 4 bits of `0x8180` are 0, so Y is **NOERROR with an empty answer**: the lookup worked and the name exists, but it holds no record of the type you asked for. A name with only an A record, queried for AAAA, gives Y. The code `SERVFAIL` (2) is a third case, meaning the resolver could not produce an answer, and it does not say why. NXDOMAIN and "NOERROR, zero answers" are different facts: *no such name* versus *no such type at this name*. Working out the cause of each in practice is the job of the next unit.

---

### Exit Check (Production & Transfer)

> [!question]  
> **Part 1 (causal).** Explain why DNS names use length-prefixed labels instead of dots, and what role the ID field plays when the transport is UDP.
>
> **Part 2 (transfer).** Decode this 61-byte response. Name the question, each record (name, type, TTL), and the final address. Say what the pointer `c0 25` refers to and what the client should connect to.
>
> 
>
```
ab cd 81 80 00 01 00 02 00 00 00 00
02 67 6f 04 74 65 73 74 00 00 01 00 01
c0 0c 00 05 00 01 00 00 00 3c 00 08 01 77 04 74 65 73 74 00
c0 25 00 01 00 01 00 00 00 3c 00 04 c0 00 02 07
```
>
> **Part 3 (choose).** Which record type do you query for: (a) where email for `team.test` should be delivered, (b) a string that proves you control `team.test`, (c) the IPv6 address of `team.test`?
>
> > [!check]- Answer & Why  
> > **Part 1.** A delimiter such as `.` would need escaping whenever a label contained one. A length prefix makes each label self-delimiting, so the parser reads exactly $n$ bytes and never searches. UDP gives no ordering and no connection, so a client could have several queries outstanding or receive a stray datagram. The 16-bit ID, together with the ports, lets it match each response to the query it sent. UDP will not retransmit, so the program must set a timeout and resend itself.
> >
> > **Part 2.** The header gives ID `abcd`, flags `0x8180` (response, NOERROR), one question and two answers. The question is `go.test`, type A (`00 01`). Answer 1: name `c0 0c` points to offset 12, so `go.test`; type `00 05` is **CNAME**; TTL `0x3c` = 60 s; RDATA is the name `w.test` (`01 77 04 74 65 73 74 00`, length 8). Answer 2: name `c0 25` points to offset $0x25 = 37$, which is where that CNAME RDATA begins, so the name is `w.test`; type A; TTL 60 s; RDATA `c0 00 02 07` = $192.0.2.7$. The resolver followed the alias on its own. The client connects to `192.0.2.7`. No HTTP redirect was involved, and `go.test` is still the name the client is fetching.
> >
> > **Part 3.** (a) **MX**, (b) **TXT**, (c) **AAAA**. Each maps to the kind of fact needed, and none of them is a CNAME, which only says one name stands in for another.

---

### Retention Anchors

**Core primitives**

- A DNS message is a 12-byte header (ID, flags, four counts) followed by Question, Answer, Authority, and Additional sections.
- A name is a series of length-prefixed labels ending in `00`, or a 2-byte pointer whose top bits are `11`.
- A record has NAME, TYPE, CLASS, TTL, RDLENGTH, and RDATA.
- Types to know: A=1, NS=2, CNAME=5, MX=15, TXT=16, AAAA=28.
- RCODE lives in the low 4 flag bits: 0 NOERROR, 2 SERVFAIL, 3 NXDOMAIN.

**Causal edges**

- Counts in the header tell the parser how many entries to read, so no search for an end is needed.
- Length prefixes avoid delimiter escaping, which is why dots never appear on the wire.
- UDP gives no reliability, so the ID matches responses to queries, a timeout drives retry, and TC pushes oversized answers to TCP with a 2-byte length prefix.
- A CNAME makes the resolver restart the lookup at the target name, so an HTTP client never sees it.

**Boundary conditions**

- NXDOMAIN means no such name; NOERROR with zero answers means the name exists but has no record of that type.
- A name with a CNAME should carry no other record types.
- A pointer cycle can loop a naive parser, so real code limits jumps.
- Larger-UDP negotiation (EDNS0) is not covered here.

**Spiral link (UDP).** DNS is the textbook fit for UDP: one datagram out, one back, boundaries preserved, and everything else (retry, matching, size fallback) built by the application. **Next:** ch10.it04, diagnosing name resolution.
